# ApplevisionWeb

A practice clone of an Apple-style product page — built to explore 3D product viewers, scroll animations, and high-polish landing page UI/UX.

## The Problem

Apple's product pages are a benchmark for web motion design: interactive 3D models, scroll-driven reveals, and tight visual polish. This is a practice/clone project recreating that experience for a MacBook-style product page, as a way to learn `react-three-fiber`, GSAP scroll animations, and component-driven layout for marketing sites. It's not an original product — it's a learning exercise in replicating a high-end animated UI.

## Demo

Live: https://applevision-webvedant.vercel.app

## Tech Stack

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-black?logo=three.js&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?logo=greensock&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white)

- React 19 + Vite
- Three.js + `@react-three/fiber` + `@react-three/drei` + `@react-three/postprocessing` for the 3D MacBook viewer
- GSAP (with `@gsap/react`) for scroll-driven animations
- Framer Motion for additional UI transitions
- Tailwind CSS 4
- EmailJS for the contact form

## Architecture

- `src/App.jsx` — composes the page: `NavBar`, `Hero`, `ProductViewer`, `Showcase`, `Performance`, `Features`, `Highlights`, `Footer`
- `src/components/ProductViewer.jsx` — interactive 3D viewer; uses a Zustand-style store (`useMacbookStore`) to control model color and scale, rendered via `@react-three/fiber`'s `Canvas`
- `src/components/models/` — `Macbook.jsx`, `Macbook-14.jsx`, `Macbook-16.jsx`, loaded from `.glb` files in `public/models/`
- `src/components/three/` — `ModelSwitcher.jsx` and `StudioLights.jsx` for scene setup and lighting
- `src/components/{Hero,Showcase,Performance,Features,Highlights}.jsx` — scroll-animated marketing sections
- `public/models/` — GLB 3D models (transformed/optimized variants included for performance)
- `public/videos/` — feature/performance demo clips used in the showcase sections

## Features

- Interactive 3D product viewer (rotate/inspect a MacBook model, switch between 14" and 16" variants and colors)
- Scroll-triggered GSAP animations across sections
- Studio-style lighting and postprocessing effects on the 3D scene
- Responsive layout via `react-responsive`
- Contact form wired to EmailJS

## Local Setup

```bash
git clone https://github.com/Vedantd2003/ApplevisionWeb.git
cd ApplevisionWeb
npm install
npm run dev
```

For the contact form, set EmailJS credentials in an `.env` file:

```env
[TODO: confirm exact EmailJS env variable names used in the contact form]
```

Other scripts:
- `npm run build` — production build
- `npm run preview` — preview the production build
- `npm run lint` — run ESLint

## What I Learned

- Loading and optimizing `.glb` models for the web (including "transformed" variants) makes a real difference to load time for 3D product viewers.
- Coordinating GSAP scroll timelines with a `react-three-fiber` canvas required thinking about which animations should drive the 3D scene vs. the surrounding DOM.
- Recreating a polished reference design is a fast way to learn animation/3D techniques that are hard to pick up from scratch.
