# ANVESHAK

ANVESHAK is a React/Vite command-console frontend for exploring cybercrime and fraud signals. The repository describes itself as the ANVESHAK round-2 frontend and includes a live-feed UI, terminal/map views, SMS scam scoring, QR-based UPI verification, case tracing, provenance indicators, and dossier PDF export.

> **Project status:** This repository contains the frontend only. Its client expects an ANVESHAK backend at `http://localhost:8080` during Vite development, but no backend implementation is included in this repository. When the event stream is unavailable, the UI can fall back to the bundled `public/seed_data.json` offline simulation.

## Features

- Desktop and mobile shells with a preloader, responsive navigation, and theme support.
- Live complaint, anomaly, and SMS-alert feed through Server-Sent Events (`/events`).
- Live crime-map and terminal views backed by Leaflet and terminal/case data in the frontend.
- SMS scam analysis form that calls the backend `/sms-plain` endpoint and displays a verdict, risk score, and matched rules.
- QR camera scanning using the browser `BarcodeDetector` when available, with ZXing fallback; torch and zoom controls are supported when the device exposes them.
- UPI QR verification through `/qr/verify` with a fallback to `/api/verify-qr`.
- Case tracing, AI briefing, ATM lookup, complaint ingestion, and health-check client routes are defined in `src/lib/api.js`.
- Export of a dossier view to PDF with `html2pdf.js`.
- Production-only service-worker registration and a minimal offline navigation fallback.

## Technology

- React 18 and React DOM
- Vite 5 with `@vitejs/plugin-react`
- Tailwind CSS 3, PostCSS, and Autoprefixer
- Leaflet for map rendering
- ZXing browser/library packages and the browser Barcode Detection API for QR scanning
- `html2pdf.js` for dossier export
- JavaScript/JSX; the repository does not include TypeScript

## Prerequisites

- Node.js and npm. The repository does not declare a required Node.js version.
- An optional ANVESHAK backend listening on `http://localhost:8080` if you want live SSE data or backend-backed analysis. The backend is not part of this repository.

## Getting started

```bash
git clone https://github.com/adithya6845/Anveshak-SIH26184.git
cd Anveshak-SIH26184
npm ci
npm run dev
```

Vite serves the development app on port `5173` and proxies the frontend's backend routes to `http://localhost:8080`. Open the URL printed by Vite. Without that backend, the live feed can enter offline simulation mode using the bundled seed data; backend-dependent actions will not produce live backend results.

## Production build and local preview

Create a production build with the script defined in `package.json`:

```bash
npm run build
```

The build output is written to `dist/`. To preview the built app locally:

```bash
npm run preview
```

The preview server uses port `4173` by default and retains the Vite proxy configuration. The production build was verified from the repository with `npm ci` followed by `npm run build`.

## Environment variables and backend configuration

No `.env` file, environment-variable names, or environment template is included in the repository. The frontend uses Vite's built-in `import.meta.env.PROD` and `import.meta.env.BASE_URL`; no application-specific `VITE_*` variable is required by the checked-in source.

For development, the Vite proxy in `vite.config.js` targets `http://localhost:8080`. If your backend is elsewhere, update that local configuration or provide an equivalent same-origin deployment arrangement. Do not commit credentials or private endpoints.

## Testing

`package.json` does not define a test or lint script. No automated test suite is included in the repository. The available package scripts are:

```bash
npm run dev
npm run build
npm run preview
```

## Deployment

No deployment URL is configured in the repository metadata, and no Vercel, Netlify, GitHub Pages, Docker, or CI deployment configuration is included. Deploy the generated `dist/` directory only after deciding how the required backend routes and SSE endpoint will be hosted; the checked-in frontend alone is not a complete backend deployment.

## Security and privacy

The QR scanner requests browser camera access and stops the camera stream when scanning ends. Treat SMS, QR payloads, complaint records, and any backend responses as potentially sensitive. Use test data unless the deployment has an appropriate security and privacy review; the repository does not document authentication, authorization, encryption, or a production data-retention policy.

## License

No `LICENSE` file is present and the GitHub repository metadata does not identify a license. All rights remain with the copyright holder unless the project owner publishes licensing terms. Do not assume that the code is available for reuse, redistribution, or commercial use.

## Repository context

The repository name (`Anveshak-SIH26184`), the package description (“round-2 frontend”), and the cybercrime-console implementation indicate a hackathon-oriented frontend/demo submission rather than a documented production service. This README records the checked-in frontend behavior without claiming that the absent backend or a public deployment exists.

## Source files

- [Repository](https://github.com/adithya6845/Anveshak-SIH26184)
- [`package.json`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/package.json)
- [`vite.config.js`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/vite.config.js)
- [`src/main.jsx`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/src/main.jsx)
- [`src/lib/api.js`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/src/lib/api.js)
- [`src/live/uselivefeed.jsx`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/src/live/uselivefeed.jsx)
- [`src/components/qrcamera.jsx`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/src/components/qrcamera.jsx)
- [`public/seed_data.json`](https://github.com/adithya6845/Anveshak-SIH26184/blob/main/public/seed_data.json)
