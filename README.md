# Letora frontend

I built Letora as an apartment-booking app for guests and hosts. This repository contains the React frontend for the installable web app and the Android app packaged with Capacitor. It connects to a separate API.

[Frontend demo](https://letora-pwa-frontend.vercel.app/)

## Guest and host flows

- Guests can browse apartments, view details, and manage bookings.
- Hosts can create and manage listings and complete onboarding.
- React, Vite, React Router, and Tailwind CSS power the web interface. Capacitor wraps it for Android.

## Run locally

Install dependencies with `pnpm install`. Set `VITE_BASE_URL` in a local `.env` file to the base URL of your API. The frontend reads it in `src/config/config.js`.

```sh
pnpm dev
pnpm build
pnpm preview
```

For Android development, build the web app, then run `pnpm exec cap sync android` and `pnpm exec cap open android` with Android Studio installed.

## Repository structure

- `src/pages/` contains onboarding, authentication, guest, and host screens.
- `src/components/` contains shared UI and `src/services/` contains API clients.
- `android/` contains the Capacitor Android project.
