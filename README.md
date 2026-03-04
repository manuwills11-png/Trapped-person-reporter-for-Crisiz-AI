# 🆘 Crisiz AI — Trapped Person Reporter

A lightweight mobile-friendly React app for civilians to ping their live GPS location to the **[Crisiz AI](https://github.com/YOUR_USERNAME/crisis-agent)** crisis operations center during a disaster.

---

## How It Works

1. Civilian opens the app on their phone
2. Taps **Send Location** — app captures their GPS coordinates
3. Location is written to **Firebase Realtime Database**
4. The Crisiz AI dashboard instantly shows a pulsing SOS marker at that exact location on the live map
5. Operators dispatch a rescue unit directly to the pin

---

## Part of Crisiz AI

This is the civilian companion app to **Crisiz AI** — a real-time disaster response and coordination platform for Tamil Nadu, India that handles AI dispatch, live zone monitoring, and operational strategy.

→ Main platform: [Crisiz AI](https://github.com/YOUR_USERNAME/crisis-agent)

---

## Tech Stack

| | |
|--|--|
| Framework | React 18 + Vite |
| Database | Firebase Realtime Database |
| Location | Browser Geolocation API |

---

## Getting Started

```bash
npm install
npm run dev
```

Create `.env.local`:

```env
VITE_FIREBASE_API_KEY=your_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_DATABASE_URL=https://your_project-default-rtdb.firebaseio.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_APP_ID=your_app_id
```

Use the **same Firebase project** as the main Crisiz AI dashboard so pings appear on the ops map instantly.

---

## License

MIT
