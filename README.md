# Death Note 3D

An interactive 3D Death Note web experience built with React, Vite, Three.js (`@react-three/fiber` & `@react-three/drei`), GSAP, and Lenis.

## Live Demo

**[https://b-dinesh9.github.io/death-note/](https://b-dinesh9.github.io/death-note/)**

## Features

- **Scroll-Driven Intro:** Synchronized video scrubbing and narrative beats powered by GSAP `ScrollTrigger`.
- **3D Death Note Model:** Sticky WebGL scene (`deathnote.glb`) that drops in, rotates, and transitions across sections as you scroll.
- **Smooth Scrolling:** Momentum-based scrolling with `Lenis` synced to GSAP and Three.js animations.
- **Rules Sections:** Animated presentation of the *Rules of Possession* and *Rules of Consequence*.

## Tech Stack

- **React 19** + **Vite**
- **Three.js** (`@react-three/fiber`, `@react-three/drei`)
- **GSAP** (`ScrollTrigger`)
- **Lenis** smooth scrolling

## Local Development

```bash
cd vite-project
npm install
npm run dev
```

## Build

```bash
cd vite-project
npm run build
```
