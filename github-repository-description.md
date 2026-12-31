# 🏏 Hand Cricket: 12th A Bio — New Year 2027 Special

A nostalgic, classroom-chalkboard-themed **Hand Cricket** web game built as a New Year 2027 surprise for **12th A Bio**! Play solo against friend bots, pass & play on one phone, or challenge a friend live on **two different phones** using a 4-digit room code.

## Short GitHub Description (Copy-paste for the "About" box)

> Nostalgic classroom-chalkboard Hand Cricket game (0–10 rules) with solo bot, Pass & Play, Online 2-phone multiplayer, and live Tamil teacher alerts — New Year 2027 Special for 12th A Bio!

## Features

* **Classroom Chalkboard UI:** Wooden-framed green chalkboard theme with live **Date & Day** and classic attendance box (`Total: 30 | Studying: 0 | Enjoy: 30`).
* **Official 0–10 Rules:** Same number = **OUT**! Includes **Closed Hand (0)** exclusively for the batting side.
* **3 Game Modes:**
  * **Quick Match (vs Friend Bot):** Pick from 12th A Bio friends with Chill, Pro, and Mind Reader difficulties.
  * **Pass & Play (2 Players):** Secret picks on a single phone with simultaneous reveal.
  * **Online (2 Phones):** Serverless real-time multiplayer via **PeerJS** using a 4-digit room code.
* **Tamil/Tanglish Voice & School Alerts:** Built-in Web Audio API classroom ambience, wicket/win shoutouts (auto-detects `ta-IN` Tamil voices), and surprise full-screen *"Principal / Ma'am varanga!"* panic overlays.
* **Stats & Milestones:** High Score & Total Wins saved in `localStorage`, plus confetti & fireworks for 10s, 50s, 100s, and thriller wins.

## Deployment

Single-file static app (`index.html`) — deploy directly to **Vercel**, **Netlify Drop**, or **GitHub Pages** with zero build steps.