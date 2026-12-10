# Letora PWA Frontend

Frontend for **Letora**, a lodge and apartment booking app for guests and hosts. It ships as an installable progressive web app, with an Android build wrapped by Capacitor.

> This repository contains the frontend only; it talks to a separate API.

## Stack

- **React 19** + **Vite**
- **Tailwind CSS**
- **React Router**
- Framer Motion, Swiper, lucide-react
- **Capacitor** (Android app, push notifications, filesystem, haptics, status bar)
- Deployed on Vercel

## Features

- **Guest flows:** browse apartments, view details, book, and manage bookings
- **Host flows:** list and manage apartments, upload documents, bank account setup, host identification
- **Auth:** registration, login, and session handling
- Push notifications, pull-to-refresh, and an offline-friendly PWA shell

## Getting started

Requirements: Node 20+ and pnpm.

```bash
pnpm install
```

Create a `.env` file in the project root with the API base URL:

```bash
VITE_BASE_URL=https://your-api.example.com
```

`src/config/config.js` reads this value.

```bash
pnpm dev      # start the dev server
pnpm lint     # run ESLint
pnpm build    # production build
pnpm preview  # preview the production build
```

## Android app

```bash
pnpm build
npx cap sync android
npx cap open android
```

## Project structure

```
src/
  components/   shared UI (headers, buttons, layouts, pull-to-refresh)
  pages/        auth, guest dashboard, host dashboard, onboarding, static pages
  services/     API clients (auth, apartment, host, user, documents, push)
  contexts/     app-wide state
  hooks/        reusable hooks
  config/       runtime configuration
  utils/        helpers
android/        Capacitor Android project
public/         static assets and PWA icons
```
