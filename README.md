# 🎲 RandomLab — Advanced All-in-One Random Generator

A modern, beautiful, fully responsive random generator web app built as a **single HTML file** (HTML + CSS + JavaScript, zero dependencies, works offline).

🔗 **Live demo:** _(GitHub Pages link added after publishing)_

## ✨ Modules

| # | Module | Highlights |
|---|--------|-----------|
| 1 | **Name Picker** | Add/edit/delete, paste, import CSV/TXT, weighted mode, remove winner, history |
| 2 | **Number Generator** | Min/max range, multiple, unique mode, decimals, rolling animation |
| 3 | **Team Generator** | Split by team count or team size, equal distribution, custom team names |
| 4 | **Decision Maker** | Animated random pick from your options |
| 5 | **Lucky Wheel** | Dynamic canvas wheel, custom colors, spin animation, Web-Audio sound effects |
| 6 | **Cards & Dice** | D4–D100 dice, playing cards, coin flip |
| 7 | **Password Generator** | Length, upper/lower/numbers/symbols, exclude-similar, strength meter (uses `crypto`) |
| 8 | **Color Generator** | HEX / RGB / HSL, click-to-copy, palette generation |
| 9 | **Date & Time** | Random date in a range, random time |
| 10 | **Text & Emoji** | Random quotes, custom text pick, emoji generator |

## 🧠 Advanced & smart features

- 🌙 Dark / ☀️ Light mode with glassmorphism UI
- 💾 LocalStorage save system + JSON import/export
- 📊 Statistics dashboard, usage charts & activity feed
- 🕘 Usage history with search/filter, ⭐ favorites list
- ⌨️ Keyboard shortcuts (`/` search · `G` generate · `D` theme · `1–9` jump)
- 🌐 Multi-language support (English · Tiếng Việt · Español)
- 🎯 Weighted "AI-inspired" random, no-repeat mode, probability control
- 📱 Responsive dashboard layout with sidebar navigation

## 🚀 Usage

Just open `index.html` in any modern browser. No build step, no install.

## 🛠️ Tech

Vanilla HTML5 / CSS3 / JavaScript. Randomness uses the Web Crypto API (`crypto.getRandomValues`) when available. Wheel rendered with `<canvas>`; sound via the Web Audio API.

---
Made with ❤️ — RandomLab v1.0
