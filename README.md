# SŌMA — Come a Little Untamed

An immersive botanical garden spa experience built with Vue 3, TypeScript, Vite and Three.js.

## The experience
- A real-time 3D botanical garden built from procedural geometry.
- Pointer-reactive camera movement, swaying leaves, floating pollen, winding pathways, water, garden arches and clickable flowers.
- Loose, flowing page composition designed to feel like one continuous walk through a garden.
- Interactive garden discoveries, ritual selection and a mood-based treatment finder.
- Botanical discovery moments and a guided three-cycle breathing experience.
- Responsive booking request drawer with optional add-ons and live price calculation.

## Development

```sh
npm install
npm run dev
```

## Production build

```sh
npm run typecheck
npm run build
```

The 3D garden uses WebGL through Three.js. Devices without WebGL support receive a photographic fallback. The project respects the user's reduced-motion preference.

## Booking status

Booking is currently a front-end preview. Live availability, email confirmations, a database and payment processing have not been connected.
