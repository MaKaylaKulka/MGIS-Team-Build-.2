# The Aurelia Resort — Interactive Skill-Building Game Hub

**The Aurelia Resort** is a browser-based, teach-a-skill mini-game collection built as a college final project. Designed for anyone who wants to jump in and play, the app invites players into a twilight resort courtyard where each wing teaches a different hospitality and operations skill through hands-on mini-games.

---

## Resort Wings & Mini-Games

Players explore an illustrated resort courtyard and select one of four active departments to start their shift:

* **Reception (`Receptionist/reception.html`)** — Front Desk & Guest Check-In
* **Pavilion (`Kitchen/kitchen.html`)** — Culinary & Bar Service
* **Suites (`Housekeeping/housekeeping.html`)** — Luxury Room Turn-Down & Styling
* **Lagoon Pool (`Pool/pool.html`)** — Lagoon Maintenance & Lifeguard Duty

---

## Features

* **Interactive Courtyard Hub (`index.html`):** Full-screen SVG twilight resort scene with glowing building hotspots and floating architectural plaques.
* **Seamless Mini-Game Launcher:** Opens any department directly inside an in-page modal window (`iframe`) with quick **Reload** and **Return to Courtyard** controls (plus `Escape` key support).
* **Built-In Sound Effects:** Synthesized hover and click chimes powered by the browser's Web Audio API, complete with a top-right mute toggle.
* **Zero Dependencies:** Built with plain HTML, CSS, and JavaScript—no frameworks, build tools, or API keys required.

---

## Project Structure

```text
├── index.html                        # Main resort courtyard hub & modal game launcher
├── Receptionist/
│   └── reception.html                # Reception mini-game
├── Kitchen/
│   └── kitchen.html                  # Culinary & bar mini-game
├── Housekeeping/
│   └── housekeeping.html             # Guest suites mini-game
├── Pool/
│   └── pool.html                     # Pool care & lifeguard mini-game
├── README.md                         # Project overview and documentation
└── HANDOFF.md                        # Current project status and development notes
```

---

## How to Run Locally

1. Clone or download this repository to your computer.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, or Firefox), or serve the folder using a local server such as VS Code Live Server.
3. Click any resort building or plaque to launch its mini-game.

---

## Credits

Created as a college final project to turn real-world hospitality skills into approachable, interactive mini-games.