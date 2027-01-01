# OfficeOS frontend

Next.js 14 App Router client for the Prozync OfficeOS internal operations platform. The frontend provides domain pages under [`app/`](app/), common shell/navigation components under [`components/`](components/), and the backend API client in [`lib/api.ts`](lib/api.ts).

## Run locally

From this directory:

```bash
npm ci
cp .env.local.example .env.local
npm run dev
```

Set `NEXT_PUBLIC_API_URL` to your own running development backend API base, including the `/api` prefix. The frontend defaults to port 3000. Follow the [root setup guide](../README.md#local-development) to configure the database, backend and test account first.

The API client uses a bearer access token, session storage and the refresh endpoint. Server-side authorization remains the responsibility of the backend.

## Build

```bash
npm run build
npm start
```

The manifest currently defines build, development and start commands but no automated frontend test script. See the [root README](../README.md#build-and-verification) for acceptance priorities and known limitations.
