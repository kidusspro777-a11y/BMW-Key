# BMW M5 Digital Key (virtual simulator)
Virtual demo only. Nothing connects to a real vehicle.

## Layout
- `server/` Node + Socket.IO backend (sessions, pairing, roles, auth, rate limits, command acks)
- `web/` React + Vite + Three.js. One codebase, deployed to TWO Netlify sites (both show the same connect screen; role comes from what you pick).

## Run locally
    cd server && cp .env.example .env && npm i && npm start
    cd web && cp .env.example .env && npm i && npm run dev     # http://localhost:5173
Open it in two browsers: Generate key in one, Enter key in the other.

## Deploy
1. Backend: any Node host (Render, Railway, Fly). Start `npm start`. Set `ALLOWED_ORIGINS` to both Netlify URLs. Single instance only (state is in memory).
2. Frontend: create two Netlify sites from `web/` (base dir `web`). Set `VITE_API_URL` to the backend's https URL.

## Acceptance test
Device A: Generate key. Device B (other network): Enter key. A becomes the 3D vehicle, B the controller. Press UNLOCK/START/LOCK on B; B shows "Confirmed" only after A applies it. Close A's tab: B shows VEHICLE OFFLINE and disables controls.

## Replacing the temporary car
`buildCar()` in `web/src/Display.jsx` is a procedural stand-in. Load a licensed glTF with GLTFLoader and map its nodes to wheels/doors/trunk/lights.

## Not yet built
Interior and cluster, idle engine loop, QR camera scanning (QR opens a prefilled link), persistence across server restarts, per-device auth beyond tokens.
