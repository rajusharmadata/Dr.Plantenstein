# Dr.Plantenstein

Plant-focused application with a mobile/web frontend and a Node.js server, including Cloudinary media support and GenAI-based plant analysis experiments.

## 🛠️ Tech Stack

- **Frontend:** TypeScript (Expo/React Native app in `Plantenstein/`)
- **Backend:** Node.js (server in `server/`)
- **Media:** Cloudinary
- **AI:** GenAI/Gemini integration experiments

## 📁 Project Structure

```text
Plantenstein/   # Frontend app
server/         # Node.js server
```

## 🚀 Getting Started

```bash
# Server
cd server && npm install && node index.js

# Frontend (new terminal)
cd Plantenstein && npm install && npx expo start
```

> Copy `server/.env.example` to `server/.env` and fill it in (MongoDB, JWT,
> SMTP for email OTP, Gemini, weather, Cloudinary). Without `MONGO_URI` the
> server still starts so `/api/health` answers, but data/AI routes need the keys.
> The app reads `EXPO_PUBLIC_API_BASE_URL` (see `Plantenstein/.env.example`);
> on a physical phone use your computer's LAN IP or the deployed API URL.

## Deploy
Server: Render via `render.yaml` (Docker, `server/Dockerfile`, health `/api/health`).
App: Expo — `npx expo export --platform web` for a web build, or EAS for native.

## 👤 Author

**Raju Sharma** — B.Tech CSE '27, Delhi, India

- LinkedIn: [linkedin.com/in/rajukumarlinkd](https://www.linkedin.com/in/rajukumarlinkd)
- Portfolio: [devraju.netlify.app](https://devraju.netlify.app)
- GitHub: [@rajusharmadata](https://github.com/rajusharmadata)
