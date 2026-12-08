# ✈️ SKY FIGHTER

<div align="center">

![Phaser](https://img.shields.io/badge/Phaser-3-8A2BE2?style=for-the-badge&logo=phaser&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Procedural](https://img.shields.io/badge/Graphics-Procedural-22C55E?style=for-the-badge)
![Single File](https://img.shields.io/badge/Single_File-HTML-4CAF50?style=for-the-badge)
![Arcade](https://img.shields.io/badge/Genre-Vertical_Shooter-FF6B6B?style=for-the-badge)
![Mobile Ready](https://img.shields.io/badge/Mobile-Touch_Controls-8B5CF6?style=for-the-badge)
![Save](https://img.shields.io/badge/Save-LocalStorage-FFA500?style=for-the-badge)

**A 2D vertical arcade jet shooter.**

*Fly · Fire · Bomb · Survive the waves*

[🚀 Run](#-run) • [🎮 Controls](#-controls) • [✨ What's Included](#-included) • [🗺️ Roadmap](#-next)

</div>

---

## 📖 Overview

**SKY FIGHTER** is a **2D vertical arcade jet shooter** built with **Phaser 3** *(loaded from cdnjs)* and **procedural graphics**.

### Core Idea

> **Classic arcade shooting. Modern browser.**
>
> **Enemy types, formations, waves, power-ups, and bombs** — **all in one HTML file with procedurally generated graphics.**

### The Arcade Loop

```mermaid
flowchart LR
    Menu["🏠 Menu"] --> Fly["✈️ Fly<br/>WASD / drag"]
    Fly --> Fire["🔥 Auto-fire"]
    Fire --> Enemy["👾 Enemies<br/>3 types"]
    Enemy --> Waves["🌊 Formations<br/>and waves"]
    Waves --> Power["⚡ Power-ups"]
    Power --> Bomb["💥 Bombs"]
    Bomb --> HUD["📊 HUD<br/>high score · coins"]
    HUD --> Over["☠️ Game Over"]
    Over --> Save["💾 Save<br/>high score · coins"]
    Save --> Menu

    style Menu fill:#61DAFB,color:#000
    style Fly fill:#8B5CF6,color:#fff
    style Fire fill:#FF6B6B,color:#fff
    style Enemy fill:#FFB454,color:#000
    style Waves fill:#22C55E,color:#fff
    style Power fill:#FFD700,color:#000
    style Bomb fill:#8B0000,color:#fff
    style HUD fill:#0EA5E9,color:#fff
    style Over fill:#0f3460,color:#fff
    style Save fill:#FFA500,color:#000
```

---

## 🚀 Run

### Option 1 — Just Open It

**Open `index.html`** in a browser.

> ⚠️ **Internet needed once for the Phaser CDN script.**

### Option 2 — Serve Locally

```bash
python3 -m http.server 8000
```

Then visit **http://localhost:8000**.

---

## 🎮 Controls

### 🖥️ Desktop

<div align="center">

| Key | Action |
|:---:|--------|
| **W A S D** / **Arrows** | Move |
| **Space** | Fire *(auto-fire is on)* |
| **Shift** | Bomb |
| **Esc** | Pause |

</div>

### 📱 Mobile

<div align="center">

| Control | Action |
|:-------:|--------|
| **Drag the left side** | Fly |
| **Tap BOMB** *(right side)* | Bomb |

</div>

---

## ✨ Included

<div align="center">

| 🏠 Menu | 👾 3 Enemy Types |
|:---:|:---:|
| **Game start screen** | **Distinct enemy behaviors** |
| **🌊 Formations and Waves** | **⚡ Power-ups** |
| **Enemies attack in formation** — **waves scale** | **Collectible upgrades** |
| **💥 Bombs** | **📊 HUD** |
| **Screen-clearing weapon** | **Live score, lives, and coins** |
| **☠️ Game Over** | **💾 Persistent Save** |
| **End-of-run screen** | **High score and coins saved in `localStorage`** |

</div>

### 🎨 Procedural Graphics

> **All visuals are generated in code** — **no image assets needed.**

---

## 🏗️ Architecture

### System Overview

```mermaid
flowchart TB
    subgraph FILE["📄 index.html — The Entire Game"]
        direction TB

        subgraph PHASER["🎮 Phaser 3"]
            CDN["<em>Loaded from cdnjs</em>"]
            Scenes["Scenes<br/>Menu · Game · Game Over"]
            Physics["Arcade physics"]
            Input["Keyboard + touch input"]
        end

        subgraph GAME["⚙️ Game Logic"]
            Player["Player aircraft"]
            Enemies["3 enemy types"]
            Waves["Formations<br/>and waves"]
            Powerups["Power-ups"]
            Bombs["Bombs"]
            HUD["HUD"]
        end

        subgraph GRAPHICS["🎨 Procedural"]
            Sprites["Generated sprites<br/><em>player · enemies · effects</em>"]
            Background["Scrolling background"]
        end

        subgraph PERSIST["💾 Save"]
            LS[("localStorage<br/>high score · coins")]
        end
    end

    PHASER --> GAME
    GAME --> GRAPHICS
    GAME --> PERSIST

    style FILE fill:#1e293b,color:#fff
    style PHASER fill:#8A2BE2,color:#fff
    style GAME fill:#61DAFB,color:#000
    style GRAPHICS fill:#22C55E,color:#fff
    style PERSIST fill:#FFA500,color:#000
```

### Design Principles

<div align="center">

| Principle | Implementation |
|:---------:|---------------|
| **📄 One file, zero build** | **The whole game is `index.html`** — **no build step, no bundler** |
| **🌐 One CDN dependency** | **Phaser 3 from cdnjs** — **nothing else to install** |
| **🎨 Procedural graphics** | **Every visual is generated in code** — **no image assets** |
| **📱 Desktop and mobile parity** | **Keyboard on desktop** · **drag + tap on mobile** |
| **💾 Persistent progress** | **High score and coins saved in `localStorage`** |
| **🎮 Arcade-first** | **Menu → gameplay → game over** — **the classic loop, done well** |

</div>

---

## 🗺️ Roadmap

### ✅ Current — Core Gameplay Build

- [x] Phaser 3 loaded from cdnjs
- [x] Single HTML file — no build step
- [x] Procedurally generated graphics
- [x] Menu screen
- [x] 3 enemy types
- [x] Enemy formations
- [x] Wave progression
- [x] Power-ups
- [x] Bombs
- [x] HUD
- [x] Game Over screen
- [x] High score saved in `localStorage`
- [x] Coins saved in `localStorage`
- [x] Keyboard controls — WASD / arrows, auto-fire, Shift bomb, Esc pause
- [x] Mobile controls — drag to fly, tap to bomb
- [x] Runs from `file://` or any static server

### 🔜 Next

- [ ] **Bosses** — boss fights at wave milestones
- [ ] **Aircraft roster** — multiple playable jets with different stats
- [ ] **Extra weapons** — beyond the current auto-fire
- [ ] **Campaign missions** — structured objectives beyond endless waves
- [ ] **Shop** — spend coins on upgrades and unlocks
- [ ] **Achievements** — milestone tracking
- [ ] **Settings** — audio, difficulty, controls
- [ ] **Audio** — sound effects and music

---

## 🤝 Contributing

Contributions are welcome. Please:

1. Fork the repository
2. **Keep it single-file** — no external build step, no bundler
3. **Keep the CDN-first approach** — Phaser loads from cdnjs
4. **Keep graphics procedural** — no image assets
5. **Preserve desktop and mobile parity** — every action needs both
6. **Keep saves in `localStorage`** — no backend
7. **Preserve the arcade loop** — menu → play → game over → restart
8. **Test in Chrome, Edge, Firefox, and Safari** before submitting
9. Submit a Pull Request

### Guidelines

- **Never add a required backend** — the game must work from `index.html`
- **Never ship image assets** — graphics are generated in code
- **Never break the mobile controls** — touch is first-class
- **Never lose the save data** — high score and coins must persist
- **Never present a stub as a feature**

---

## 📜 License

MIT — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

- **Phaser 3** — for an arcade framework that just works
- **Every arcade shooter that ever ate your quarters** — this one's for you

---

<div align="center">

### ✈️ FLY. FIRE. BOMB. SURVIVE.

**A 2D vertical arcade jet shooter.**

**Procedural graphics. One file. Zero image assets.**

<br>

> 🌐 **Phaser 3 loads from cdnjs on first load.**

<br>

⭐ If SKY FIGHTER shot down your boredom, consider giving it a star.

<br>

[⬆ Back to Top](#️-sky-fighter)

</div>
