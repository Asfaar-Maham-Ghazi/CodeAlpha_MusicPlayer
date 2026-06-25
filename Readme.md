# 🎵 Modern Glassmorphic Music Player

A sleek, state-driven front-end web music player application combining deep glassmorphic visuals, fluid state-based micro-interactions, responsive CSS variables, and native keyboard hotkey integration.

---

## 🚀 Key Features

* 🎛️ **Dual-Theme Design Language:** Uses native CSS variable mapping tokens (`[data-theme="light/dark"]`) to cleanly swap structural and surface colors dynamically.
* 🔮 **Glassmorphism UI Materiality:** Features layered ambient drop-shadow filters, alpha-channel translucencies (`rgba`), and heavy hardware-accelerated background blurs (`backdrop-filter: blur(32px)`).
* 🧮 **Decoupled JavaScript State Machine:** Monitors playback indices, volume arrays, loops, and shuffling rules without the performance cost of large libraries.
* 📊 **Live Equalizer Visualizer Subsystem:** Native CSS `@keyframes` logic dynamically scales inline audio-wave blocks when playback variables toggle to true.
* ⌨️ **Asynchronous Keyboard Interface:** Features document-wide listeners to fully control playback using natural media shortcuts.

---

## ⌨️ Media Keyboard Bindings

Control the music player instantly from your keyboard using the following operational mappings:

| Action Command | Target Input | Functional Result |
| :--- | :---: | :--- |
| `Spacebar` | **Play / Pause** | Toggles tracking loop clocks and animations |
| `Arrow Right` | **Next Track** | Computes forward index transitions (handles wrap-around) |
| `Arrow Left` | **Previous Track** | Backtracks to previous record or restarts track index |
| `Arrow Up` | **Volume +5%** | Increments volume layout matrices and slider bars |
| `Arrow Down` | **Volume -5%** | Decrements volume layout matrices and slider bars |
| `M` Key | **Mute Trigger**| Flushes output volume registers without wiping back-end memory |

---

## 🛠️ Technology Architecture

* **Markup Layer:** Structural HTML5 container hierarchies built around semantic accessibility tags.
* **Presentational Rules:** CSS3 implementing Flexbox alignment, CSS Grid configurations, and active interactive pseudo-classes.
* **Logic Controller:** Pure Vanilla JavaScript (ES6) state matrices managing tracking sequences, text-buffer injections, and real-time element modifications.

---

## 📦 Rapid Implementation Guide

1. Save the code bundle into a text document named exactly `index.html`.
2. Save this markdown file into a text document named `README.md` within the same folder.
3. Open `index.html` inside any standard web browser (Chrome, Safari, Edge, Firefox) to verify and interact with the application instantly.