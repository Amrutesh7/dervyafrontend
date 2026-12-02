# DravyaSetu Web

A React + TypeScript application for medicinal plant identification, the supported plant directory, account access, saved identification history, and multilingual text/voice knowledge chat. The browser communicates only with the public Spring Boot API.

## Run locally

1. Install Node.js 20.19+ (Vite 8 requirement).
2. From this directory run `npm install`.
3. Configure `VITE_API_BASE_URL` in `.env` (the supplied local `.env` points to the hosted Spring Boot API; `.env.example` documents the variable).
4. Run `npm run dev` and open the printed local URL.
5. Run `npm run build` for a production build; `npm run preview` serves it locally.

For deployment, set `VITE_API_BASE_URL` to the public Spring Boot API base ending in `/api/v1`. Configure the backend to allow the deployed web origin through CORS.

## Supported routes

Public: `/`, `/about`, `/login`, `/register`, `/verify`, `/forgot-password`.

Signed-in workspace: `/dashboard`, `/identify`, `/results`, `/identifications/:id`, `/history`, `/plants`, `/plants/:id`, `/assistant`, `/profile`.

Registration uses email OTP verification. Login returns a bearer JWT stored in browser local storage; there is no refresh token. Sign-out revokes the current token. The app uses the documented API contract and does not fabricate plant content or identification outcomes.

## API contract notes

Plant details currently expose five identity/name fields only. Saved identification history does not expose alternatives, warnings, or image-quality data. Profile editing and account deletion are not supported. The integration guide documents voice upload and signed audio output in the current local backend implementation; hosted rollout and provider/B2 readiness must be verified separately.
