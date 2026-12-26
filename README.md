# Wind Tunnel Simulator (Hackathon Project)

A hackathon prototype of an interactive wind tunnel dashboard. Pick a 3D shape, change the wind speed, particle count and pitch angle, and see the drag and lift chart respond.

> The drag and lift values are sample data scaled by the controls, not a real fluid simulation.

## Tech stack

- **Frontend:** React 19, Vite, Tailwind CSS 4, React Three Fiber, Recharts, Framer Motion
- **Backend:** Node.js, Express 5 (status and logging endpoints)

## Getting started

```bash
# Backend, on http://localhost:5000
cd backend
npm install
node server.js

# Frontend, in a second terminal
cd frontend
npm install
npm run dev
```
