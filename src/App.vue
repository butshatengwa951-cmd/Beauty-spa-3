<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import {
  ArrowDown, ArrowUpRight, CalendarDays, Check, ChevronRight, Clock3,
  Flower2, Leaf, Menu, Minus, Plus, Sparkles, Sprout, Sun, Wind, X
} from '@lucide/vue'

type Ritual = { id:string; name:string; kind:string; duration:string; price:number; line:string; detail:string; image:string; tag:string }
type Specimen = { name:string; latin:string; number:string; note:string; ritual:string; image:string; palette:string }

const rituals: Ritual[] = [
  { id:'moss', name:'Moss / Mineral', kind:'BODY', duration:'75 MIN', price:890, line:'For the ones carrying too much.', detail:'A slow, grounding massage with warm basalt stones, forest oils and long, unhurried pressure. The kind of quiet that reaches all the way down.', image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1400&q=90', tag:'GROUND' },
  { id:'dew', name:'Dew Theory', kind:'FACE', duration:'60 MIN', price:720, line:'A fresh start, but softer.', detail:'A cool, water-rich facial with gentle touch and botanical hydration. Imagine the first light settling on a leaf.', image:'https://images.unsplash.com/photo-1570172619644-dfd03ed5d881?auto=format&fit=crop&w=1400&q=90', tag:'REPLENISH' },
  { id:'wild', name:'Wildflower Static', kind:'BODY', duration:'90 MIN', price:1050, line:'A little less ordinary.', detail:'A flower-and-mineral body polish followed by a nourishing wrap and slow massage. Shed the week like a winter coat.', image:'https://images.unsplash.com/photo-1519823551278-64ac92734fb1?auto=format&fit=crop&w=1400&q=90', tag:'RENEW' },
  { id:'still', name:'Still / Water', kind:'SOAK', duration:'45 MIN', price:560, line:'Nothing to do. Nowhere to be.', detail:'A private botanical soak with mineral salts, quiet steam and a small pot of garden tea. Your only task is to be here.', image:'https://images.unsplash.com/photo-1540555700478-4be289fbecef?auto=format&fit=crop&w=1400&q=90', tag:'UNWIND' },
  { id:'hush', name:'The Hush Hour', kind:'RITUAL', duration:'110 MIN', price:1390, line:'A whole afternoon in miniature.', detail:'Our signature sequence: a warm foot ritual, full-body massage, slow facial and a tea pause in the glasshouse.', image:'https://images.unsplash.com/photo-1544161515-4ab6ce6db874?auto=format&fit=crop&w=1400&q=90', tag:'SURRENDER' }
]

const specimens: Specimen[] = [
  { name:'Blue tansy', latin:'Tanacetum annuum', number:'S-014', note:'A rare blue oil with a soft, herbaceous scent. We keep it for the days that need gentleness, a reminder that not every kind of strength has to be loud.', ritual:'A note for sensitive days', image:'https://images.unsplash.com/photo-1499002238440-d264edd596ec?auto=format&fit=crop&w=1100&q=90', palette:'blue' },
  { name:'Wild rosemary', latin:'Salvia rosmarinus', number:'S-021', note:'Bright, green and a little unruly. Its aromatic leaves bring a crisp edge to our garden steam and help wake up the senses without rushing them.', ritual:'A note for new beginnings', image:'https://images.unsplash.com/photo-1600326145552-327f74b9c189?auto=format&fit=crop&w=1100&q=90', palette:'green' },
  { name:'Evening primrose', latin:'Oenothera biennis', number:'S-008', note:'A flower that opens as the day softens. We love its quiet symbolism: there is no need to bloom on anyone else’s schedule.', ritual:'A note for slower evenings', image:'https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1100&q=90', palette:'apricot' },
  { name:'Aloe', latin:'Aloe barbadensis', number:'S-003', note:'Sculptural, resilient and full of cool clarity. Aloe is a familiar garden companion in our soothing skin rituals and after-sun care.', ritual:'A note for restoration', image:'https://images.unsplash.com/photo-1509423350716-97f9360b4e09?auto=format&fit=crop&w=1100&q=90', palette:'sage' }
]

const gardenPlaces = [
  { id:'A', name:'The Fern Tunnel', type:'A slow entrance', text:'A cool green passage where the light arrives in pieces. Shake off the outside world here. There is no need to bring it in with you.', x:17, y:63 },
  { id:'B', name:'The Listening Pond', type:'A pocket of stillness', text:'Water moves in small circles beneath the leaves. Sit for a moment. Watch what happens when you stop trying to get somewhere.', x:46, y:27 },
  { id:'C', name:'The Glasshouse', type:'The ritual rooms', text:'Warm stone, soft linen, open windows and the scent of crushed herbs. This is where the garden comes indoors.', x:72, y:57 },
  { id:'D', name:'The Tea Clearing', type:'A place to linger', text:'An outdoor table, something steeping and absolutely no reason to check the time. Stay until you feel ready.', x:37, y:82 }
]

const selectedRitualId = ref('moss')
const activeFilter = ref('ALL')
const selectedSpecimen = ref(0)
const selectedPlace = ref(0)
const bookingOpen = ref(false)
const mobileOpen = ref(false)
const finderOpen = ref(false)
const finderFeeling = ref('unravel')
const finderResult = ref('')
const selectedDate = ref('')
const selectedTime = ref('10:30')
const guestName = ref('')
const guestEmail = ref('')
const guestMessage = ref('')
const addTea = ref(true)
const addGardenSoak = ref(false)
const bookingSent = ref(false)
const toast = ref('')
const cursor = ref({x:50,y:50})
const pageProgress = ref(0)
const breathing = ref(false)
const breathPhase = ref('INHALE')
const breathCount = ref(0)
const breathSeconds = ref(4)
const breathProgress = ref(0)
const chosenRitual = computed(() => rituals.find(item => item.id === selectedRitualId.value) ?? rituals[0])
const filteredRituals = computed(() => activeFilter.value === 'ALL' ? rituals : rituals.filter(item => item.kind === activeFilter.value))
const total = computed(() => chosenRitual.value.price + (addTea.value ? 85 : 0) + (addGardenSoak.value ? 220 : 0))
const filters = ['ALL','BODY','FACE','SOAK','RITUAL']
let observer: IntersectionObserver | undefined
let breathTimer: ReturnType<typeof setInterval> | undefined
let toastTimer: ReturnType<typeof setTimeout> | undefined
let phaseElapsed = 0

function chooseRitual(id:string) {
  selectedRitualId.value = id
  finderResult.value = ''
}
function openBooking(id?:string) {
  if (id) selectedRitualId.value = id
  bookingSent.value = false
  bookingOpen.value = true
  mobileOpen.value = false
}
function notify(message:string) {
  toast.value = message
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => toast.value = '', 2800)
}
function submitBooking() {
  if (!guestName.value.trim() || !guestEmail.value.trim() || !selectedDate.value) {
    notify('Add your name, email and a date to continue.')
    return
  }
  bookingSent.value = true
}
function findMyRitual() {
  const match:Record<string,string> = { unravel:'moss', bright:'dew', shed:'wild', disappear:'still', held:'hush' }
  chooseRitual(match[finderFeeling.value] ?? 'moss')
  finderResult.value = chosenRitual.value.name
}
function jumpTo(id:string) {
  mobileOpen.value = false
  document.getElementById(id)?.scrollIntoView({behavior:'smooth'})
}
function moveCursor(event:PointerEvent) {
  cursor.value = {x:(event.clientX/window.innerWidth)*100,y:(event.clientY/window.innerHeight)*100}
}
function updateProgress() {
  const max = document.documentElement.scrollHeight - window.innerHeight
  pageProgress.value = max > 0 ? window.scrollY/max : 0
}
function startBreathing() {
  if (breathing.value) {
    stopBreathing()
    return
  }
  breathing.value = true
  breathPhase.value = 'INHALE'
  breathSeconds.value = 4
  phaseElapsed = 0
  breathProgress.value = 0
  breathCount.value = 0
  breathTimer = setInterval(() => {
    phaseElapsed += 1
    breathProgress.value = phaseElapsed / 4
    breathSeconds.value = Math.max(0,4-phaseElapsed)
    if (phaseElapsed >= 4) {
      phaseElapsed = 0
      if (breathPhase.value === 'INHALE') breathPhase.value = 'HOLD'
      else if (breathPhase.value === 'HOLD') breathPhase.value = 'EXHALE'
      else {
        breathPhase.value = 'INHALE'
        breathCount.value += 1
        if (breathCount.value >= 3) {
          stopBreathing()
          notify('Three slow cycles. Take that feeling with you.')
        }
      }
    }
  },1000)
}
function stopBreathing() {
  breathing.value = false
  if (breathTimer) clearInterval(breathTimer)
  breathTimer = undefined
  breathProgress.value = 0
  breathPhase.value = 'INHALE'
  breathSeconds.value = 4
}
function handleKey(event:KeyboardEvent) {
  if (event.key === 'Escape') {
    bookingOpen.value = false
    finderOpen.value = false
    mobileOpen.value = false
  }
}

onMounted(() => {
  observer = new IntersectionObserver(entries => entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('seen')
      observer?.unobserve(entry.target)
    }
  }),{threshold:.12})
  document.querySelectorAll('.reveal').forEach(el => observer?.observe(el))
  window.addEventListener('scroll',updateProgress,{passive:true})
  window.addEventListener('pointermove',moveCursor,{passive:true})
  window.addEventListener('keydown',handleKey)
  updateProgress()
})
onUnmounted(() => {
  observer?.disconnect()
  window.removeEventListener('scroll',updateProgress)
  window.removeEventListener('pointermove',moveCursor)
  window.removeEventListener('keydown',handleKey)
  if (breathTimer) clearInterval(breathTimer)
  if (toastTimer) clearTimeout(toastTimer)
})
</script>

<template>
  <div class="world" :style="{ '--cursor-x': cursor.x + '%', '--cursor-y': cursor.y + '%' }">
    <div class="reading-line" :style="{transform:'scaleX('+pageProgress+')'}"></div>
    <div class="cursor-glow"></div>
    <div class="paper-grain"></div>
    <header class="masthead">
      <a class="wordmark" href="#top" @click.prevent="jumpTo('top')"><span class="wordmark-flower">✳</span><span>SŌMA<small>FIELD GUIDE TO FEELING GOOD</small></span></a>
      <nav class="main-nav">
        <button @click="jumpTo('atlas')">THE GROUNDS <i>01</i></button>
        <button @click="jumpTo('rituals')">RITUAL INDEX <i>02</i></button>
        <button @click="jumpTo('herbarium')">HERBARIUM <i>03</i></button>
        <button @click="jumpTo('pause')">A SMALL PAUSE <i>04</i></button>
      </nav>
      <button class="reserve-top" @click="openBooking()">FIND YOUR MOMENT <ArrowUpRight :size="14" /></button>
      <button class="mobile-toggle" @click="mobileOpen=!mobileOpen" :aria-label="mobileOpen?'Close menu':'Open menu'"><X v-if="mobileOpen"/><Menu v-else/></button>
    </header>
    <Transition name="drop"><nav v-if="mobileOpen" class="mobile-nav"><button @click="jumpTo('atlas')">The grounds</button><button @click="jumpTo('rituals')">Ritual index</button><button @click="jumpTo('herbarium')">Herbarium</button><button @click="jumpTo('pause')">A small pause</button><button @click="openBooking()">Find your moment ↗</button></nav></Transition>

    <main>
      <section id="top" class="opening">
        <div class="opening-topline"><span>BOTANICAL SANCTUARY / CAPE TOWN</span><span>VOL. 01 — THE UNWINDING ISSUE</span></div>
        <div class="opening-scene">
          <div class="opening-copy">
            <p class="micro-label"><b></b> A PLACE TO GET A LITTLE LOST</p>
            <h1>COME<br/>UND<span class="eye-letter">E</span>R<br/><em>GROW</em></h1>
            <div class="opening-foot"><p>Not a spa with a garden.<br/>A garden that learned how to hold you.</p><button class="round-arrow" @click="jumpTo('manifesto')" aria-label="Scroll to explore"><ArrowDown/></button></div>
          </div>
          <div class="opening-art">
            <div class="hero-photo"><img src="https://images.unsplash.com/photo-1441974231531-c6227db76b6e?auto=format&fit=crop&w=1500&q=90" alt="A dense forest canopy lit from above"/><span class="photo-edge">SOMEWHERE BETWEEN WILD & WELL</span></div>
            <div class="flower-engraving" aria-hidden="true">
              <svg viewBox="0 0 500 500">
                <g class="bloom-outer">
                  <ellipse v-for="n in 12" :key="n" cx="250" cy="130" rx="37" ry="104" :transform="'rotate('+(n*30)+' 250 250)'"/>
                </g>
                <g class="bloom-inner">
                  <ellipse v-for="n in 8" :key="n" cx="250" cy="172" rx="24" ry="78" :transform="'rotate('+(n*45)+' 250 250)'"/>
                </g>
                <circle cx="250" cy="250" r="34"/><circle cx="250" cy="250" r="9"/>
              </svg>
            </div>
            <div class="hero-specimen"><span>PLATE 001</span><b>THE ART OF<br/>DOING LESS</b><i>fig. 01 — a soft return</i></div>
            <div class="hero-side-index">SŌMA / 33°55' S — 18°25' E</div>
          </div>
          <div class="opening-sticker"><span>GROW<br/>SLOW</span><Flower2 :size="24"/></div>
        </div>
        <div class="opening-bottomline"><span>SCROLL A LITTLE. STAY A WHILE.</span><span>01 — 04</span><span>EST. IN STILLNESS, NEVER IN A HURRY</span></div>
      </section>

      <section id="manifesto" class="manifesto">
        <div class="manifesto-index reveal"><span>FIELD NOTE 001</span><span class="index-mark">✳</span><span>ON THE SUBJECT OF SLOWING DOWN</span></div>
        <div class="manifesto-body reveal">
          <p class="scribble">A small theory</p>
          <h2>YOU WERE<br/>NOT BUILT TO<br/><em>FLOWER</em> ON<br/>DEMAND<span class="period">.</span></h2>
          <div class="manifesto-aside"><span class="aside-line"></span><p>There is a particular kind of quiet that only happens when you stop performing the day. We made a place for that.</p><button class="underlined-action" @click="jumpTo('atlas')">WANDER AROUND <ArrowDown :size="14"/></button></div>
        </div>
        <div class="manifesto-botanical"><svg viewBox="0 0 340 510" aria-hidden="true"><path d="M170 505 C140 370 205 250 160 12" fill="none" stroke="currentColor" stroke-width="2"/><path v-for="n in 9" :key="n" :d="'M'+(170+(n%2?1:-1)*((n*13)%36))+' '+(440-n*45)+' C '+(70+(n%2?0:65))+' '+(390-n*45)+' '+(55+(n%2?25:0))+' '+(330-n*42)+' '+(110+(n%2?0:25))+' '+(300-n*39)" fill="none" stroke="currentColor" stroke-width="1.4"/></svg><span>NOTES FROM A LIVING THING / 001</span></div>
      </section>

      <section id="atlas" class="atlas-section">
        <div class="section-kicker"><span>02 / THE GROUNDS</span><span>AN INTERACTIVE FIELD MAP</span></div>
        <div class="atlas-heading reveal"><h2>EVERY PATH<br/>LEADS <em>INWARD.</em></h2><p>Four little worlds, stitched together by green. Pick a pin. See where you end up.</p></div>
        <div class="atlas-board reveal">
          <div class="atlas-art">
            <div class="atlas-top-label"><span>SŌMA / GARDEN PLAN</span><span>NOT TO SCALE — VERY MUCH TO FEEL</span></div>
            <svg viewBox="0 0 900 580" preserveAspectRatio="xMidYMid slice" class="garden-drawing" aria-label="Illustrated map of the garden">
              <defs><pattern id="dots" width="22" height="22" patternUnits="userSpaceOnUse"><circle cx="2" cy="2" r="1" fill="#354d35" opacity=".38"/></pattern></defs>
              <rect width="900" height="580" fill="url(#dots)"/>
              <path class="map-river" d="M-20 430 C120 390 130 300 260 310 S390 450 490 355 S610 190 735 235 S815 390 940 270"/>
              <path class="map-walk" d="M-20 430 C120 390 130 300 260 310 S390 450 490 355 S610 190 735 235 S815 390 940 270"/>
              <path class="map-walk secondary" d="M100 40 C180 150 360 120 400 240 S410 390 520 470 S720 510 870 550"/>
              <g class="garden-orbs"><circle cx="170" cy="135" r="80"/><circle cx="170" cy="135" r="56"/><circle cx="690" cy="430" r="102"/><circle cx="690" cy="430" r="72"/><circle cx="550" cy="100" r="52"/><circle cx="550" cy="100" r="29"/></g>
              <g class="tree-mark" v-for="n in 25" :key="n" :transform="'translate('+((n*83)%860+15)+' '+((n*137)%530+25)+')'"><circle r="15" :class="'tree-'+(n%3)"/><circle r="4"/></g>
              <g class="map-compass" transform="translate(800 95)"><circle r="35"/><path d="M0 -26 L7 0 L0 26 L-7 0 Z"/><text y="53" text-anchor="middle">N / ↑</text></g>
            </svg>
            <button v-for="(place,i) in gardenPlaces" :key="place.id" class="atlas-pin" :class="{active:selectedPlace===i}" :style="{left:place.x+'%',top:place.y+'%'}" @click="selectedPlace=i"><span>{{place.id}}</span><i></i></button>
            <div class="atlas-footnote">✳ FOLLOW THE SOFTER ROUTE / TAKE YOUR TIME</div>
          </div>
          <div class="atlas-note">
            <div class="atlas-note-head"><span>YOU ARE WANDERING</span><span>0{{selectedPlace+1}} / 04</span></div>
            <span class="place-id">{{gardenPlaces[selectedPlace].id}}</span>
            <p class="place-type">{{gardenPlaces[selectedPlace].type}}</p>
            <h3>{{gardenPlaces[selectedPlace].name}}</h3>
            <p class="place-description">{{gardenPlaces[selectedPlace].text}}</p>
            <div class="atlas-tabs"><button v-for="(place,i) in gardenPlaces" :key="place.id" :class="{active:selectedPlace===i}" @click="selectedPlace=i"><span>{{place.id}}</span>{{place.name}}<ArrowUpRight :size="13"/></button></div>
          </div>
        </div>
      </section>

      <section id="rituals" class="ritual-index">
        <div class="ritual-index-header">
          <div class="ritual-index-kicker"><span>03 / THE RITUAL INDEX</span><span>LESS MENU, MORE MOOD</span></div>
          <div class="ritual-title-row reveal"><h2>GOOD THINGS<br/>GROW <em>SLOWLY.</em></h2><p>Pick the feeling first.<br/>We'll take care of the rest.</p></div>
        </div>
        <div class="ritual-browser">
          <aside class="ritual-categories"><span>FILE UNDER</span><button v-for="filter in filters" :key="filter" :class="{active:activeFilter===filter}" @click="activeFilter=filter">{{filter}}<i>{{filter==='ALL'?'05':String(rituals.filter(r=>r.kind===filter).length).padStart(2,'0')}}</i></button><div class="category-foot">A LITTLE NOTE:<br/>YOU CAN'T RUSH<br/>A GOOD THING.</div></aside>
          <div class="ritual-showcase">
            <div class="ritual-image-wrap"><img :key="chosenRitual.id" :src="chosenRitual.image" :alt="chosenRitual.name"/><span class="image-file">SŌMA / {{chosenRitual.id.toUpperCase()}}.JPG</span><span class="image-stamp">TAKE<br/>YOUR<br/>TIME</span></div>
            <div class="ritual-information">
              <div class="ritual-overline"><span>{{chosenRitual.kind}} / {{chosenRitual.duration}}</span><span>RITUAL NO. 0{{rituals.findIndex(r=>r.id===chosenRitual.id)+1}}</span></div>
              <h3>{{chosenRitual.name}}</h3>
              <p class="ritual-line">{{chosenRitual.line}}</p>
              <p class="ritual-detail">{{chosenRitual.detail}}</p>
              <div class="ritual-price-row"><div><small>THE EXCHANGE</small><b>R{{chosenRitual.price}}</b></div><button class="button-ink" @click="openBooking(chosenRitual.id)">MAKE THIS YOURS <ArrowUpRight :size="15"/></button></div>
            </div>
          </div>
          <div class="ritual-rail"><span>SWITCH YOUR SCENE</span><button v-for="item in filteredRituals" :key="item.id" :class="{active:selectedRitualId===item.id}" @click="chooseRitual(item.id)"><span class="rail-number">0{{rituals.findIndex(r=>r.id===item.id)+1}}</span><span class="rail-copy"><b>{{item.name}}</b><small>{{item.kind}} · {{item.duration}}</small></span><ChevronRight :size="17"/></button><div class="rail-footer">CURRENTLY VIEWING<br/><b>{{chosenRitual.tag}}</b></div></div>
        </div>
        <div class="ritual-bottomline"><span>NO TWO DAYS FEEL THE SAME. NEITHER SHOULD YOUR RITUAL.</span><button @click="finderOpen=true">HELP ME CHOOSE <Sparkles :size="14"/></button></div>
      </section>

      <section id="herbarium" class="herbarium">
        <div class="herbarium-intro reveal"><div><p class="section-kicker-light">04 / THE HERBARIUM</p><h2>SMALL THINGS.<br/><em>BIG FEELINGS.</em></h2></div><p>Our garden is full of characters. Meet a few of the plants that make their way into our rituals, our stories and the air we breathe.</p></div>
        <div class="specimen-desk reveal">
          <div class="specimen-image"><img :key="specimens[selectedSpecimen].number" :src="specimens[selectedSpecimen].image" :alt="specimens[selectedSpecimen].name"/><div class="specimen-image-overlay"></div><span class="specimen-number">{{specimens[selectedSpecimen].number}}</span><span class="specimen-scribble">collected<br/>with care ✳</span></div>
          <div class="specimen-paper">
            <div class="specimen-paper-top"><span>THE SŌMA HERBARIUM</span><span>VOL. 01 / 2026</span></div>
            <div class="specimen-copy"><span class="specimen-file">SPECIMEN {{specimens[selectedSpecimen].number}}</span><h3>{{specimens[selectedSpecimen].name}}</h3><i>{{specimens[selectedSpecimen].latin}}</i><p>{{specimens[selectedSpecimen].note}}</p><span class="specimen-ritual">{{specimens[selectedSpecimen].ritual}}</span></div>
            <div class="specimen-tabs"><button v-for="(item,i) in specimens" :key="item.number" :class="{active:selectedSpecimen===i}" @click="selectedSpecimen=i"><span>{{item.number}}</span>{{item.name}}<ArrowUpRight :size="13"/></button></div>
            <div class="specimen-pagination"><button @click="selectedSpecimen=(selectedSpecimen+specimens.length-1)%specimens.length"><Minus :size="13"/></button><span>TURN THE PAGE / 0{{selectedSpecimen+1}}</span><button @click="selectedSpecimen=(selectedSpecimen+1)%specimens.length"><Plus :size="13"/></button></div>
          </div>
          <div class="specimen-side-label">BOTANICAL OBSERVATIONS / NOT FOR PICKING</div>
        </div>
      </section>

      <section id="pause" class="pause-section">
        <div class="pause-backdrop"></div>
        <div class="pause-top"><span>05 / THE LITTLE PAUSE</span><span>YOU CAN TAKE THIS WITH YOU</span></div>
        <div class="pause-content reveal">
          <span class="pause-asterisk">✳</span>
          <p class="micro-label">A PRACTICE FOR THE IN-BETWEEN</p>
          <h2>BE HERE.<br/><em>JUST HERE.</em></h2>
          <p class="pause-copy">Three little rounds. Breathe in, stay a moment, let go. No performance. No perfect way to do it.</p>
          <div class="breath-device" :class="{active:breathing}" @click="startBreathing" role="button" tabindex="0" @keydown.enter="startBreathing" @keydown.space.prevent="startBreathing">
            <div class="breath-ring ring-one"></div><div class="breath-ring ring-two"></div><div class="breath-orb" :class="{growing:breathing&&breathPhase==='INHALE',shrinking:breathing&&breathPhase==='EXHALE'}"><span>{{breathing?breathPhase:'BEGIN'}}</span><b>{{breathing?breathSeconds:'✳'}}</b><small>{{breathing?'SECONDS':'BREATHE'}}</small></div>
          </div>
          <span class="breath-hint">{{breathing?'FOLLOW THE CIRCLE':'PRESS THE CIRCLE TO BEGIN'}}</span>
          <div class="breath-progress"><i v-for="n in 3" :key="n" :class="{done:breathCount>=n}" /></div>
          <button class="breath-reset" v-if="breathing" @click="stopBreathing">PAUSE THIS PRACTICE <X :size="12"/></button>
        </div>
        <div class="pause-bottom"><span>INHALE THE GARDEN / EXHALE THE REST</span><span>✳</span></div>
      </section>

      <section class="last-page">
        <div class="last-flower" aria-hidden="true">✳</div>
        <p class="micro-label">A FINAL LITTLE NOTE</p>
        <h2>LEAVE A LITTLE<br/><em>ROOM TO BLOOM.</em></h2>
        <p>Come as you are. We’ll leave the gate open.</p>
        <button class="last-cta" @click="openBooking()">SAVE ME A LITTLE SPACE <ArrowUpRight :size="16"/></button>
        <span class="last-vertical">SŌMA / BOTANICAL GARDEN SPA / CAPE TOWN</span>
      </section>
    </main>

    <footer class="colophon"><a class="colophon-mark" href="#top" @click.prevent="jumpTo('top')">SŌMA <span>✳</span></a><span>MADE OF LEAVES, LIGHT & A LITTLE TIME.</span><span>© 2026 / CAPE TOWN, SOUTH AFRICA</span><button @click="jumpTo('top')">BACK TO THE BEGINNING ↑</button></footer>

    <Transition name="modal">
      <div v-if="finderOpen" class="modal-shade" @click.self="finderOpen=false">
        <div class="finder-card"><button class="close-modal" @click="finderOpen=false"><X/></button><span class="micro-label">A VERY SMALL QUESTIONNAIRE</span><h2>WHAT KIND OF<br/><em>DAY IS IT?</em></h2><p>Don't overthink it. Pick the answer your shoulders would choose.</p><div class="feeling-list"><button v-for="choice in [{id:'unravel',title:'A lot is tangled up in me.',sub:'I want to feel grounded.'},{id:'bright',title:'I feel a little grey.',sub:'I want to feel fresh again.'},{id:'shed',title:'I need to leave something behind.',sub:'I want a proper reset.'},{id:'disappear',title:'I want to be nowhere for a while.',sub:'I need a pocket of quiet.'},{id:'held',title:'I want the whole lovely thing.',sub:'Please take care of everything.'}]" :key="choice.id" :class="{active:finderFeeling===choice.id}" @click="finderFeeling=choice.id"><span>{{choice.title}}<small>{{choice.sub}}</small></span><Check v-if="finderFeeling===choice.id"/></button></div><button class="button-ink finder-submit" @click="findMyRitual">FIND MY RITUAL <ArrowUpRight :size="15"/></button><div v-if="finderResult" class="finder-result">YOUR FEELING HAS A NAME: <b>{{finderResult}}</b><button @click="finderOpen=false;openBooking(chosenRitual.id)">BOOK THIS ONE ↗</button></div></div>
      </div>
    </Transition>

    <Transition name="drawer">
      <div v-if="bookingOpen" class="booking-shade" @click.self="bookingOpen=false">
        <aside class="booking-panel">
          <div class="booking-panel-top"><span class="micro-label">YOUR LITTLE GARDEN APPOINTMENT</span><button class="close-modal" @click="bookingOpen=false"><X/></button></div>
          <template v-if="!bookingSent">
            <h2>LET'S MAKE<br/><em>ROOM FOR YOU.</em></h2><p class="booking-lead">A few small details. Then we'll get the garden ready.</p>
            <label class="form-caption">CHOOSE A RITUAL</label>
            <div class="booking-options"><button v-for="item in rituals" :key="item.id" :class="{active:selectedRitualId===item.id}" @click="chooseRitual(item.id)"><span><b>{{item.name}}</b><small>{{item.duration}} / R{{item.price}}</small></span><i></i></button></div>
            <div class="form-grid"><label><span class="form-caption">A DATE THAT WORKS</span><input v-model="selectedDate" type="date" :min="new Date().toISOString().slice(0,10)"/></label><label><span class="form-caption">TIME OF DAY</span><select v-model="selectedTime"><option>09:00</option><option>10:30</option><option>12:00</option><option>13:30</option><option>15:00</option><option>16:30</option></select></label></div>
            <div class="form-caption extras-caption">A LITTLE SOMETHING EXTRA</div>
            <label class="extra-option"><input v-model="addTea" type="checkbox"/><span><b>Garden tea service</b><small>Something fragrant after your ritual</small></span><strong>+ R85</strong></label>
            <label class="extra-option"><input v-model="addGardenSoak" type="checkbox"/><span><b>Pre-ritual garden soak</b><small>Twenty quiet minutes in warm botanicals</small></span><strong>+ R220</strong></label>
            <div class="form-grid guest-grid"><label><span class="form-caption">YOUR NAME</span><input v-model="guestName" placeholder="Name"/></label><label><span class="form-caption">YOUR EMAIL</span><input v-model="guestEmail" type="email" placeholder="Email address"/></label></div>
            <label class="form-caption">A NOTE FOR THE GARDEN (OPTIONAL)</label><textarea v-model="guestMessage" rows="2" placeholder="Anything we should know?"></textarea>
            <div class="booking-sum"><span>ESTIMATED TOTAL</span><b>R{{total}}</b></div>
            <button class="button-ink booking-send" @click="submitBooking">SEND A BOOKING REQUEST <ArrowUpRight :size="15"/></button>
            <small class="booking-disclaimer">This is a front-end booking preview. Our team will confirm availability before anything is final.</small>
          </template>
          <div v-else class="booking-confirmation"><span class="confirmation-flower">✳</span><span class="micro-label">A NOTE HAS BEEN LEFT</span><h2>WE'LL KEEP<br/><em>A PLACE FOR YOU.</em></h2><p>Thank you, {{guestName}}. Your request for <b>{{chosenRitual.name}}</b> on {{selectedDate}} at {{selectedTime}} is captured in this preview.</p><div><span>YOUR ESTIMATE</span><b>R{{total}}</b></div><button class="button-ink" @click="bookingOpen=false">BACK TO THE GARDEN <ArrowUpRight :size="15"/></button><small>Live confirmations and payments will be connected before launch.</small></div>
        </aside>
      </div>
    </Transition>
    <Transition name="toast"><div v-if="toast" class="toast-note"><Check :size="15"/>{{toast}}</div></Transition>
  </div>
</template>
