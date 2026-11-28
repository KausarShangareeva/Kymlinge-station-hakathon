# 🚇 Kymlinge Station

**Kymlinge Station** is a first-person browser horror game built during a hackathon (November 2026). You fall asleep on the last night train in Stockholm, the train crashes, and you wake up in Kymlinge, the metro station that never opened. Something long dead walks the platforms, and it only moves when you are not looking at it. Find the emergency exit (nödutgång) before it reaches you.

The live project is available on [Netlify](https://kymlinge-station.netlify.app/)

---

## 🔗 Demo

Play it here: [Kymlinge Station Live Demo](https://kymlinge-station.netlify.app/)

Best on a computer, with keyboard and mouse, and the sound on 🎧

---

## 📸 Screenshot

<p align="center">
  <a href="https://kymlinge-station.netlify.app/"><img src="assets/kymlinge-station-poster.jpg" alt="Kymlinge Station poster: don't blink..." width="600"></a>
</p>

| The night train | Waking up in Kymlinge |
| --- | --- |
| ![The night train before the crash](assets/screenshot-night-train.jpg) | ![The wrecked train and the Kymlinge sign](assets/screenshot-station.jpg) |

---

## 🚀 Features

- 🚆 **Cinematic opening:** An empty night train from Slussen towards T-Centralen, Stockholm at night through the windows, then strange walls outside, shaking, and a crash.
- 👁️ **Don't look away:** The creature freezes while you look at it and moves the moment you look away, blink or read a sign.
- 😣 **Eye strain:** Your eyes get tired while they are open and force you to blink.
- 🗺️ **Maze of tunnels:** Green nödutgång signs show the official way out; secret shortcuts (some marked GENVÄG) are faster but riskier.
- 🗣️ **The hero speaks:** Voice lines, whispers and real breathing that get more frightened the closer it is.
- ❤️ **Heartbeat:** Always beating, and racing when the creature is near.
- 🥐 **Loot:** Kanelbullar (+2), rare kardemummabullar (+5) and a golden Dalahäst (+50 and an extra sprint).
- 🌅 **Two endings:** Escape at sunrise and walk away into Stockholm, or go back in with an axe to destroy it (+100).
- 🎚️ **Easy and Medium modes:** High scores and ranks are saved in the browser.
- 🩸 **Atmosphere:** Horror graffiti, blood pools and footprints, handprints on the walls, puddles that reflect the lights, flickering lamps and a wrecked old Stockholm train.

---

## 🎮 Controls

| Key | Action |
| --- | --- |
| **W A S D** or **arrow keys** | Move and turn |
| Drag the view | Look around |
| **Space** (hold) | Close your eyes (blink) |
| **Shift** | Sprint (3 seconds, once per run) |
| **F** | Full screen |
| **Space** in the intro | Skip the train ride |

Add `?demo` to the address to watch an autopilot play a run.

---

## 🧰 Tech Stack / What We Built With

- **Three.js** for the 3D world, models, lights and post-processing (bloom, film grain)
- **JavaScript (ES5/ES6)** for all game logic, without a framework or build step
- **Web Audio API** for footsteps with echo, heartbeat, train sounds and the music mix
- **HTML Canvas** for signs, graffiti, posters and textures drawn in code
- **GLTF models** for the creature and the train passenger ([Microsoft Rocketbox](https://github.com/microsoft/Microsoft-Rocketbox), MIT)
- **ElevenLabs** for the hero's voice and breathing
- **Netlify** for hosting, **Lovable** for previews

---

## 🧠 How It Works

1. **Opening:** The night train is its own small 3D scene with a timed script: walk in, doors close, look around, jolt, crash, black.
2. **Wake up:** You come to on the floor of Kymlinge next to the wrecked car, and the station maze is built for the run.
3. **Line of sight:** Every frame the game checks whether the creature is in view and not hidden by a wall. If it is not, it moves towards you along the tunnels.
4. **Blinking:** Eye strain rises while your eyes are open. At 100 you are forced to blink, and that is when it gets closer.
5. **Sound as a warning:** Breathing, heartbeat and the hero's lines change with the distance to the creature.
6. **Escape:** Reach the exit to finish the run, get your score, then choose to leave or go back and fight.

---

## 📂 File Structure

```
📂 /
├── README.md
├── netlify.toml               ← Netlify settings (publishes kymlinge-station/)
├── 📂 assets/                 ← poster and screenshots for this README
└── 📂 kymlinge-station/       ← the game
    ├── index.html             ← the whole game: scenes, rules, sound, UI
    ├── game-blood-rules.js    ← blood pools and footprints
    ├── wraith*.glb            ← the creature (idle, walk, run)
    ├── kymlinge-music.mp3
    ├── kymlinge-jumpscare.mp3
    ├── 📂 audio/              ← the hero's voice lines and breaths
    ├── 📂 graffiti/           ← horror graffiti and handprints
    ├── 📂 models/metro/       ← Stockholm backdrop, passenger, credits
    └── 📂 vendor/             ← Three.js and other libraries
```

More about the rules and the opening: [`kymlinge-station/README.md`](kymlinge-station/README.md)

---

## 📝 What We Learned

- Building a full 3D game in the browser with Three.js and no build tools
- Making fear with game rules: line of sight, blinking and eye strain
- Scripting a cinematic intro with camera moves, lights and timed sound
- Designing horror sound with the Web Audio API and generated voice
- Working as a team on one repository: branches, merges and conflicts
- Deploying a static game to Netlify and keeping it in sync with Lovable

---

## 🙏 Credits

- Stockholm night photo by John Samuel, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Passenger model from the Microsoft Rocketbox Avatar Library (MIT)
- Hero voice made with ElevenLabs

Full details in [`kymlinge-station/models/metro/CREDITS.md`](kymlinge-station/models/metro/CREDITS.md).

---

## 📄 License

This project is free to use for educational purposes. Third-party assets keep their own licences (see Credits).
