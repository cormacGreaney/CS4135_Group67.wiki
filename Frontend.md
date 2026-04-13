# Frontend

Single-page application built with **React 18** and **Vite 7**, module type **ESM**. Source lives in **`frontend/`**; package name `frontend` (private). Routing via **react-router-dom** **7.14**.

## Dev server

- **Port:** **5173** (`vite.config.js`), host **`0.0.0.0`** inside containers; file watch uses polling (Docker-friendly). HMR host `localhost:5173`.

## API integration

- All REST calls go through **`src/api/api.js`**.
- Base URL: `import.meta.env.VITE_API_BASE_URL` or fallback **`http://localhost:8080`** (the gateway).
- Requests send `Content-Type: application/json` and attach `Authorization: Bearer <token>` from `localStorage` when present.
- On **401**, token is cleared and the app redirects to **`/login`** (except on auth endpoints or when already on login/register).

## Application structure (high level)

- **`src/main.jsx`** — React root.
- **`src/App.jsx`** — layout and routes.
- **`src/context/AuthContext.jsx`** — authentication state.
- **`src/context/CartContext.jsx`** — cart state.
- **`src/pages/`** — `Home`, `Login`, `Register`, `Cart`, `Checkout`, `Dashboard`, `AdminDashboard`, `About`.
- **`src/components/`** — `Navbar`, `ProductCard`, `LogoutButton`.
- **`src/styles/theme.js`** — shared styling tokens.

## Scripts

- `npm run dev` — Vite dev server.
- `npm run build` — production build.
- `npm run lint` — ESLint.
- `npm run preview` — preview production build.

## Docker

- **`frontend`** service builds from `./frontend`, sets `VITE_API_BASE_URL=http://localhost:8080` (browser calls host gateway from the user’s machine), publishes **5173:5173**, bind-mounts source with a named anonymous volume for `node_modules`, depends on **`api-gateway`**.

## Relationship to backend

The UI never targets `8081`–`8085` directly for normal flows; it only talks to the **gateway** on **8080**, which maps to the routes documented on the **API Gateway** wiki page.