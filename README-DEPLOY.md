# Blackers Quiz Black — browser deployment

This is a Node.js web app. `server.js` serves the browser game and hosts realtime room state, so deploy it as a **web service** (not a static site).

## Deploy on Render

1. Put `server.js`, `index.html`, `bg.png`, `package.json`, and `render.yaml` in a GitHub repository.
2. In Render, choose **New → Blueprint**, connect that repository, and deploy the `blackers-quiz-black` service described in `render.yaml`.
3. Open the generated `https://…onrender.com` URL in a browser and share it with players.

Render free instances may sleep when idle. Since game rooms are stored in server memory, rooms are temporary and disappear when the service restarts or sleeps. The four players must use the same live deployment URL and be online together.

## Run locally

Requires Node.js 18 or newer. Run `npm install` then `npm start`, and visit `http://localhost:3000`.
