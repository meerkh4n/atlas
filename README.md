# Last Letter

**Play it live:** https://last-letter-ebon.vercel.app

Made by Meer Khan.

A real-time multiplayer word-chain game (Atlas, plus Hollywood and Bollywood movie modes). Each answer must start with the last letter of the previous one, before the timer runs out.

## Features
- Online rooms with 4-letter codes, 2 to 5 players
- 2 players on one device
- Synced turns and countdown, elimination, "Did you mean?" spelling suggestions
- Music generated with the Web Audio API that intensifies as time runs out

## Stack
HTML, CSS, JavaScript, Firebase Realtime Database, hosted on Vercel.

## Setup
1. Create a Firebase project, a Realtime Database and a web app.
2. Paste the web config into `CONFIG` in `index.html`.
3. Publish `database.rules.json` in the database Rules tab.
4. Import this repo into Vercel (framework preset: Other, no build command).

## Limitations
Game logic runs in the browser and the database rules are open, so players could tamper with rooms. Planned: authentication and server-side validation.

## Data
Places come from GeoNames (CC BY 4.0) via `all-the-cities`, plus `iso-3166-2`. Films are checked live with the Wikipedia API.
