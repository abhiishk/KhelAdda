# KhelAdda 🎮 — India's Best Gaming Platform

**Play with the World.** KhelAdda is India's gaming adda — cute, family-friendly games you play with friends on your own phone, no app install needed. More games coming soon!

Software design and build by **Abhishek Sharma** ([gmtworld.space](https://gmtworld.space))

## 🎭 Game 1: Undercover Chit Game — Kaun Hai Mr White?

A cute Indian party word game for friends and family. Everyone picks a secret chit on their own phone — Civilians share one word, the Undercover gets a similar word, and Mr White gets nothing and has to bluff. Give clues, discuss, vote the impostors out!

**Play now:** https://undercover-chit-game.pages.dev
**Backup link:** https://undercover-chit-game.netlify.app

Software design and build by **Abhishek Sharma** ([gmtworld.space](https://gmtworld.space))

## How to play

1. **Host** taps **Create Room**, enters their name, chooses settings and gets a 6-letter room code.
2. **Friends** open the same link, tap **Join Room**, enter their name and the room code.
3. Chits shuffle with animation and players pick one by one (or all together, host's choice). Each player privately sees their secret word.
4. Everyone gives one clue without saying the word. Mr White bluffs from others' clues.
5. Discuss and vote secretly on mobile — lock your vote or skip. If Mr White is caught, he gets one last guess at the Civilians' word.
6. Civilians win when all impostors are out. Points are awarded every round.

## Features

- 📱 Mobile-first, no app install, no login — just open the link
- 🏠 Online rooms with 6-letter code + WhatsApp invite link (code pre-filled)
- 🔄 Refresh-safe sessions — rejoin your room after a browser refresh; host transfers automatically if the host leaves
- 🎲 Shuffle ceremony, one-by-one or simultaneous chit picking
- 🇮🇳 154 Indian word pairs across 7 categories (food, Bollywood & cricket, daily life, places, animals, school & college, festivals)
- ❓ First-time Hinglish guide — "Kaise Khelein?"
- 🔊 Soft sounds for every action, with mute toggle
- 👑 Host controls — rounds, timers, pick mode, Mr White on/off, host transfer
- 🗳️ Secret locked voting with skip option and pending-voter list
- 🏆 Multi-round scoreboard
- 📴 Pass & Play mode on one phone as a fallback

## Tech

Single static `index.html` (no build step). Online rooms use PeerJS/WebRTC with a host-authoritative model — the host's phone runs the room, so the host should keep the page open during play. Hosted free on Cloudflare Pages (primary) and Netlify (backup). Vercel can be connected to this repository later for automatic deploys on every push.

## Files

- `index.html` — the complete game
- `banner.png` — social sharing banner (Open Graph image)

## Deploy

Upload `index.html` and `banner.png` to any static host (Cloudflare Pages, Netlify Drop, Vercel, GitHub Pages). No server or database needed.

---

Made with ❤️ in India by Abhishek Sharma — [gmtworld.space](https://gmtworld.space)
