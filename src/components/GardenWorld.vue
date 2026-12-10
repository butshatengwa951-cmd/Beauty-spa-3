<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'

const emit = defineEmits<{ (event: 'discover', payload: { title: string; body: string }): void }>()
const host = ref<HTMLDivElement | null>(null)
const isReady = ref(false)
const failed = ref(false)
let renderer: THREE.WebGLRenderer | undefined
let scene: THREE.Scene | undefined
let camera: THREE.PerspectiveCamera | undefined
let raf = 0
let resizeObserver: ResizeObserver | undefined
let pointer = { x: 0, y: 0 }
let target = { x: 0, y: 0 }
let previousTime = 0
const swayers: Array<{ group: THREE.Group; amount: number; phase: number }> = []
const clickable: THREE.Object3D[] = []
const raycaster = new THREE.Raycaster()
const ndc = new THREE.Vector2()
const pollenPositions = new Float32Array(320 * 3)
let pollenGeometry: THREE.BufferGeometry | undefined
let pollenPoints: THREE.Points | undefined
let pollenTime = 0

const palette = {
  forest: 0x17291e,
  leaf: [0x526f43, 0x789258, 0x9aaa65, 0x354e36, 0x91a77d],
  flower: [0xd88c78, 0xf0d58a, 0xe9e4c9, 0xabb77a],
  soil: 0x45513a,
  path: 0xc3b996,
  water: 0x6d9682
}

function makeLeafGeometry() {
  const rows = 16
  const cols = 8
  const positions: number[] = []
  const uvs: number[] = []
  const indices: number[] = []
  for (let row = 0; row <= rows; row++) {
    const t = row / rows
    const half = Math.sin(Math.PI * t) * 0.5
    for (let col = 0; col <= cols; col++) {
      const across = (col / cols) * 2 - 1
      const cup = (1 - across * across) * 0.07
      positions.push(across * half, Math.sin(Math.PI * t) * 0.13 + cup, (t - 0.5))
      uvs.push(col / cols, t)
      if (row < rows && col < cols) {
        const a = row * (cols + 1) + col
        const b = a + cols + 1
        indices.push(a, b, a + 1, b, b + 1, a + 1)
      }
    }
  }
  const geometry = new THREE.BufferGeometry()
  geometry.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3))
  geometry.setAttribute('uv', new THREE.Float32BufferAttribute(uvs, 2))
  geometry.setIndex(indices)
  geometry.computeVertexNormals()
  return geometry
}

function addStem(group: THREE.Group, height: number, color = 0x627b4e) {
  const curve = new THREE.CatmullRomCurve3([
    new THREE.Vector3(0, 0, 0),
    new THREE.Vector3(0.04, height * 0.32, 0.01),
    new THREE.Vector3(-0.02, height * 0.72, 0),
    new THREE.Vector3(0, height, 0)
  ])
  const mesh = new THREE.Mesh(
    new THREE.TubeGeometry(curve, 12, 0.014, 5, false),
    new THREE.MeshStandardMaterial({ color, roughness: 0.9 })
  )
  group.add(mesh)
}

function addFlower(group: THREE.Group | THREE.Scene, y: number, scale: number, tone: number, clickableFlower = false) {
  const flower = new THREE.Group()
  flower.position.y = y
  const petalGeometry = new THREE.SphereGeometry(1, 12, 8)
  const petalMaterial = new THREE.MeshStandardMaterial({ color: tone, roughness: 0.66, side: THREE.DoubleSide })
  for (let i = 0; i < 7; i++) {
    const petal = new THREE.Mesh(petalGeometry, petalMaterial)
    const angle = (i / 7) * Math.PI * 2
    petal.position.set(Math.cos(angle) * scale * 0.18, 0, Math.sin(angle) * scale * 0.18)
    petal.scale.set(scale * 0.10, scale * 0.045, scale * 0.24)
    petal.rotation.y = angle
    petal.rotation.z = Math.cos(angle) * 0.22
    flower.add(petal)
  }
  const centre = new THREE.Mesh(
    new THREE.SphereGeometry(scale * 0.075, 12, 10),
    new THREE.MeshStandardMaterial({ color: 0xd6c17a, roughness: 0.7 })
  )
  centre.position.y = 0.015
  flower.add(centre)
  group.add(flower)
  if (clickableFlower) {
    flower.userData.discover = {
      title: 'A wild little bloom',
      body: 'A flower in the middle of the path. No appointment, no plan — just a moment to notice something beautiful.'
    }
    clickable.push(flower)
  }
}

function createPlant(
  leafGeometry: THREE.BufferGeometry,
  x: number,
  z: number,
  size: number,
  index: number,
  special = false
) {
  const group = new THREE.Group()
  group.position.set(x, 0, z)
  const material = new THREE.MeshStandardMaterial({
    color: palette.leaf[index % palette.leaf.length],
    roughness: 0.84,
    side: THREE.DoubleSide
  })
  const height = size * (0.9 + (index % 4) * 0.12)
  addStem(group, height, index % 2 ? 0x607b4f : 0x455f40)
  const count = 5 + (index % 4)
  for (let i = 0; i < count; i++) {
    const leaf = new THREE.Mesh(leafGeometry, material)
    const angle = (i / count) * Math.PI * 2 + index * 0.71
    const tier = 0.22 + (i % 3) * 0.2
    leaf.position.set(Math.cos(angle) * size * 0.12, height * tier, Math.sin(angle) * size * 0.12)
    leaf.scale.set(size * (0.75 + (i % 2) * 0.2), 1, size * (0.72 + (i % 3) * 0.12))
    leaf.rotation.set(-0.18 + (i % 2) * 0.3, angle, Math.cos(angle) * 0.5)
    group.add(leaf)
  }
  if (special || index % 3 === 0) {
    addFlower(group, height + size * 0.08, size, palette.flower[index % palette.flower.length], special)
  }
  scene?.add(group)
  swayers.push({ group, amount: 0.035 + (index % 4) * 0.012, phase: index * 1.37 })
}

function makeRibbon(points: THREE.Vector3[], width: number, material: THREE.Material) {
  const curve = new THREE.CatmullRomCurve3(points)
  const divisions = 180
  const vertices: number[] = []
  const indices: number[] = []
  for (let i = 0; i <= divisions; i++) {
    const t = i / divisions
    const point = curve.getPoint(t)
    const tangent = curve.getTangent(t).normalize()
    const side = new THREE.Vector3(-tangent.z, 0, tangent.x).normalize().multiplyScalar(width / 2)
    vertices.push(point.x - side.x, point.y, point.z - side.z)
    vertices.push(point.x + side.x, point.y, point.z + side.z)
    if (i < divisions) {
      const n = i * 2
      indices.push(n, n + 2, n + 1, n + 1, n + 2, n + 3)
    }
  }
  const geometry = new THREE.BufferGeometry()
  geometry.setAttribute('position', new THREE.Float32BufferAttribute(vertices, 3))
  geometry.setIndex(indices)
  geometry.computeVertexNormals()
  return new THREE.Mesh(geometry, material)
}

function addArch(z: number, x: number, height: number, width: number) {
  const curve = new THREE.CatmullRomCurve3([
    new THREE.Vector3(x - width / 2, 0, z),
    new THREE.Vector3(x - width / 2, height * 0.78, z),
    new THREE.Vector3(x - width * 0.22, height, z),
    new THREE.Vector3(x + width * 0.22, height, z),
    new THREE.Vector3(x + width / 2, height * 0.78, z),
    new THREE.Vector3(x + width / 2, 0, z)
  ])
  const arch = new THREE.Mesh(
    new THREE.TubeGeometry(curve, 36, 0.045, 8, false),
    new THREE.MeshStandardMaterial({ color: 0x8b9970, roughness: 0.76 })
  )
  scene?.add(arch)
  const vine = new THREE.Mesh(
    new THREE.TubeGeometry(curve, 36, 0.015, 5, false),
    new THREE.MeshStandardMaterial({ color: 0x496c43, roughness: 0.9 })
  )
  vine.position.x = 0.09
  scene?.add(vine)
}

function addPollen() {
  pollenGeometry = new THREE.BufferGeometry()
  for (let i = 0; i < 320; i++) {
    pollenPositions[i * 3] = (Math.random() - 0.5) * 22
    pollenPositions[i * 3 + 1] = Math.random() * 6 + 0.2
    pollenPositions[i * 3 + 2] = (Math.random() - 0.5) * 25
  }
  pollenGeometry.setAttribute('position', new THREE.BufferAttribute(pollenPositions, 3))
  const material = new THREE.PointsMaterial({
    color: 0xdce7a0,
    size: 0.035,
    transparent: true,
    opacity: 0.78,
    depthWrite: false,
    sizeAttenuation: true
  })
  pollenPoints = new THREE.Points(pollenGeometry, material)
  scene?.add(pollenPoints)
}

function buildWorld() {
  if (!host.value) return
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x1c3023)
  scene.fog = new THREE.FogExp2(0x1c3023, 0.046)

  camera = new THREE.PerspectiveCamera(43, 1, 0.1, 90)
  camera.position.set(0, 3.2, 10.8)
  camera.lookAt(0, 1.3, -4)

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false, powerPreference: 'high-performance' })
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 1.65))
  renderer.outputColorSpace = THREE.SRGBColorSpace
  renderer.toneMapping = THREE.ACESFilmicToneMapping
  renderer.toneMappingExposure = 1.15
  renderer.shadowMap.enabled = true
  renderer.shadowMap.type = THREE.PCFShadowMap
  renderer.domElement.className = 'garden-canvas'
  renderer.domElement.setAttribute('aria-label', 'Interactive three-dimensional botanical garden. Move your pointer to look around and click a flower to discover it.')
  host.value.appendChild(renderer.domElement)

  const hemisphere = new THREE.HemisphereLight(0xd8e6c3, 0x293a2a, 2.0)
  scene.add(hemisphere)
  const sun = new THREE.DirectionalLight(0xffd8a4, 3.1)
  sun.position.set(-5, 9, 6)
  sun.castShadow = true
  sun.shadow.mapSize.set(1024, 1024)
  sun.shadow.camera.left = -14
  sun.shadow.camera.right = 14
  sun.shadow.camera.top = 14
  sun.shadow.camera.bottom = -14
  scene.add(sun)
  const backLight = new THREE.PointLight(0xa4c782, 25, 23)
  backLight.position.set(0, 5.5, -12)
  scene.add(backLight)

  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(70, 70, 1, 1),
    new THREE.MeshStandardMaterial({ color: 0x314a34, roughness: 1 })
  )
  ground.rotation.x = -Math.PI / 2
  ground.position.y = -0.08
  ground.receiveShadow = true
  scene.add(ground)

  const pathMaterial = new THREE.MeshStandardMaterial({ color: palette.path, roughness: 0.96, side: THREE.DoubleSide })
  const waterMaterial = new THREE.MeshPhysicalMaterial({ color: palette.water, roughness: 0.23, metalness: 0.05, clearcoat: 0.7, transparent: true, opacity: 0.82 })
  const path = makeRibbon([
    new THREE.Vector3(-0.7, 0.015, 12),
    new THREE.Vector3(0.1, 0.02, 7),
    new THREE.Vector3(-1.7, 0.02, 2),
    new THREE.Vector3(0.5, 0.02, -3),
    new THREE.Vector3(2.4, 0.02, -9),
    new THREE.Vector3(-0.5, 0.02, -18)
  ], 2.8, pathMaterial)
  scene.add(path)
  const stream = makeRibbon([
    new THREE.Vector3(2.3, 0.03, 12),
    new THREE.Vector3(3.2, 0.04, 7),
    new THREE.Vector3(1.4, 0.04, 2),
    new THREE.Vector3(4.1, 0.04, -4),
    new THREE.Vector3(5.1, 0.04, -11),
    new THREE.Vector3(2.5, 0.04, -18)
  ], 0.48, waterMaterial)
  scene.add(stream)

  const leafGeometry = makeLeafGeometry()
  let index = 0
  for (let z = 11; z >= -20; z -= 2.2) {
    const spread = 3.2 + Math.min(3.5, (11 - z) * 0.14)
    for (const side of [-1, 1]) {
      const jitter = Math.sin(index * 13.4) * 1.1
      createPlant(leafGeometry, side * (spread + jitter), z + Math.cos(index * 2.7) * 0.7, 1.1 + (index % 4) * 0.25, index, index % 9 === 0)
      index++
    }
  }

  for (let i = 0; i < 18; i++) {
    const z = -4 - i * 0.88
    const x = Math.sin(i * 1.8) * 7.5
    const trunk = new THREE.Mesh(
      new THREE.CylinderGeometry(0.12 + (i % 3) * 0.04, 0.2 + (i % 3) * 0.04, 3.4 + (i % 4) * 0.5, 7),
      new THREE.MeshStandardMaterial({ color: 0x554d37, roughness: 1 })
    )
    trunk.position.set(x, 1.6, z)
    trunk.rotation.z = Math.sin(i * 3) * 0.08
    scene.add(trunk)
    const crown = new THREE.Group()
    crown.position.set(x, 3.3 + (i % 4) * 0.25, z)
    for (let j = 0; j < 6; j++) {
      const orb = new THREE.Mesh(
        new THREE.IcosahedronGeometry(0.9 + (j % 3) * 0.28, 1),
        new THREE.MeshStandardMaterial({ color: palette.leaf[(i + j) % palette.leaf.length], roughness: 0.94 })
      )
      orb.position.set(Math.sin(j * 2.4) * 0.85, Math.cos(j * 1.9) * 0.5, Math.cos(j * 2.2) * 0.8)
      orb.scale.y = 0.75 + (j % 2) * 0.3
      crown.add(orb)
    }
    scene.add(crown)
    swayers.push({ group: crown, amount: 0.012, phase: i * 0.63 })
  }

  addArch(-4, -0.6, 4.3, 7.5)
  addArch(-12, 0.6, 5, 8.7)

  const rockGeometry = new THREE.IcosahedronGeometry(0.55, 1)
  const rockMaterial = new THREE.MeshStandardMaterial({ color: 0x76836b, roughness: 1 })
  for (let i = 0; i < 40; i++) {
    const rock = new THREE.Mesh(rockGeometry, rockMaterial)
    const side = i % 2 ? 1 : -1
    rock.position.set(side * (1.8 + Math.random() * 4.5), 0.08 + Math.random() * 0.08, 10 - Math.random() * 27)
    rock.scale.set(0.65 + Math.random() * 1.3, 0.25 + Math.random() * 0.45, 0.65 + Math.random() * 1.15)
    rock.rotation.set(Math.random(), Math.random() * 2, Math.random())
    scene.add(rock)
  }

  addFlower(scene, 0, 1.4, 0xd98b77, true)
  const foregroundFlower = new THREE.Group()
  foregroundFlower.position.set(-2.2, 1.15, 3.2)
  addFlower(foregroundFlower, 0, 1.45, 0xe1c879, true)
  scene.add(foregroundFlower)
  createPlant(leafGeometry, 2.8, 4.7, 1.4, 22, true)

  addPollen()
  resize()
  isReady.value = true
}

function resize() {
  if (!host.value || !renderer || !camera) return
  const width = host.value.clientWidth
  const height = host.value.clientHeight
  if (!width || !height) return
  camera.aspect = width / height
  camera.updateProjectionMatrix()
  renderer.setSize(width, height, false)
}

function animate(time: number) {
  raf = requestAnimationFrame(animate)
  if (!renderer || !scene || !camera) return
  const delta = Math.min((time - (previousTime || time)) / 1000, 0.04)
  previousTime = time
  const elapsed = time * 0.00035
  target.x += (pointer.x - target.x) * 0.025
  target.y += (pointer.y - target.y) * 0.025
  camera.position.x += (target.x * 1.05 - camera.position.x) * 0.018
  camera.position.y += (3.2 + target.y * 0.48 - camera.position.y) * 0.018
  camera.lookAt(target.x * 0.28, 1.25 + target.y * 0.12, -4.2)
  for (const plant of swayers) {
    plant.group.rotation.z = Math.sin(elapsed + plant.phase) * plant.amount
    plant.group.rotation.x = Math.cos(elapsed * 0.7 + plant.phase) * plant.amount * 0.45
  }
  if (pollenGeometry) {
    const positions = pollenGeometry.attributes.position as THREE.BufferAttribute
    for (let i = 0; i < 320; i++) {
      let y = positions.getY(i) + delta * (0.1 + (i % 4) * 0.03)
      if (y > 7) y = 0.1
      positions.setY(i, y)
      positions.setX(i, positions.getX(i) + Math.sin(elapsed + i) * delta * 0.06)
    }
    positions.needsUpdate = true
  }
  pollenTime += delta
  if (pollenPoints) pollenPoints.rotation.y = Math.sin(pollenTime * 0.1) * 0.04
  renderer.render(scene, camera)
}

function setPointer(event: PointerEvent) {
  if (!host.value) return
  const rect = host.value.getBoundingClientRect()
  pointer.x = ((event.clientX - rect.left) / rect.width - 0.5) * 1.2
  pointer.y = ((event.clientY - rect.top) / rect.height - 0.5) * -0.8
  ndc.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  ndc.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
  if (!camera) return
  raycaster.setFromCamera(ndc, camera)
  const hits = raycaster.intersectObjects(clickable, true)
  if (host.value) host.value.style.cursor = hits.length ? 'pointer' : 'grab'
}

function selectPlant(event: PointerEvent) {
  if (!camera || !host.value) return
  const rect = host.value.getBoundingClientRect()
  ndc.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  ndc.y = -((event.clientY - rect.top) / rect.height) * 2 + 1
  raycaster.setFromCamera(ndc, camera)
  const hit = raycaster.intersectObjects(clickable, true)[0]
  const targetObject = hit?.object
  const holder = targetObject ? clickable.find(item => item === targetObject || item === targetObject.parent || item.getObjectById(targetObject.id)) : undefined
  if (holder?.userData.discover) emit('discover', holder.userData.discover)
}

onMounted(() => {
  try {
    buildWorld()
    if (host.value) {
      resizeObserver = new ResizeObserver(resize)
      resizeObserver.observe(host.value)
      host.value.addEventListener('pointermove', setPointer)
      host.value.addEventListener('pointerdown', selectPlant)
    }
    raf = requestAnimationFrame(animate)
  } catch (error) {
    console.error('The botanical garden could not start in WebGL.', error)
    failed.value = true
  }
})

onUnmounted(() => {
  cancelAnimationFrame(raf)
  resizeObserver?.disconnect()
  if (host.value) {
    host.value.removeEventListener('pointermove', setPointer)
    host.value.removeEventListener('pointerdown', selectPlant)
  }
  if (scene) {
    scene.traverse(object => {
      if (object instanceof THREE.Mesh || object instanceof THREE.Points) {
        object.geometry.dispose()
        const materials = Array.isArray(object.material) ? object.material : [object.material]
        materials.forEach(material => material.dispose())
      }
    })
  }
  renderer?.dispose()
  renderer?.domElement.remove()
})
</script>

<template>
  <div ref="host" class="garden-world-canvas" :class="{ 'world-ready': isReady, 'world-failed': failed }">
    <div v-if="failed" class="world-fallback"></div>
    <div class="world-loader" v-if="!isReady && !failed"><span>growing a little world</span><i></i></div>
    <div class="world-instruction" v-if="isReady"><span class="instruction-orbit"></span><span>MOVE TO WANDER · TAP A BLOOM TO DISCOVER</span></div>
  </div>
</template>
