# starSwipe

A tiny Tinder-style UI clone in vanilla **HTML/CSS/JS**. Drag cards left or right to mark **NOPE** or **LIKE**, with smooth animations and badges.

## ✨ Features

- **Horizontal swipe** with mouse and touch (mobile-friendly).
- **Decision threshold** (default `75px`) for accept/reject.
- **LIKE / NOPE badges** with progressive opacity.
- **Stacked cards**: only the **top** card is draggable.
- **CSS animations** (`go-left`, `go-right`, `reset`) with rotation while dragging.
- Uses **native CSS Nesting** for cleaner rules.

> The footer shows illustrative buttons (undo, remove, star, fav, zap). In this base version the interaction is drag-only. You can wire those buttons later.

---

## 🚀 Getting Started

1. Clone the repo or download the files.
2. Open `index.html` in your browser.

> Tip: use a local server in dev (e.g., VS Code **Live Server**) to avoid asset path issues.

---

## 🔧 Customization

- **Add more cards**: duplicate an `<article>` block inside `.cards`, including the two badges:
  ```html
  <article>
    <img src="./assets/your-image.png" alt="...">
    <h2>Name <span>Age</span></h2>
    <div class="choice nope">NOPE</div>
    <div class="choice like">LIKE</div>
  </article>


## Overview

**Star Swipe** is a tiny Tinder-style UI built with plain **HTML, CSS, and JavaScript**. It showcases a stacked deck of cards you can **drag left (NOPE)** or **right (LIKE)** with smooth animations and badges.

### What it does
- Displays a **stack of character cards** (image, name, age).
- Drag the **top card** horizontally; once it passes a **75px threshold**, it’s accepted/rejected and the next card becomes active.
- **LIKE/NOPE** badges fade in proportion to the drag distance.
- Works with **mouse and touch**; only the **top** card is interactive.

### Why it exists (learning goals)
- Practice **event delegation** (one set of listeners for all cards).
- Use **CSS transforms** (translate + rotate) and **transitions** for motion.
- Manage **minimal JS state** (start position, delta, decision).
- Try **native CSS Nesting** for cleaner styles.

### How it works (high-level)
1. On drag start, capture the top `<article>` and `startX`.
2. On move, compute `pullDeltaX = currentX - startX`, apply  
   `transform: translateX(pullDeltaX) rotate(pullDeltaX/10)`  
   and update the correct badge’s opacity.
3. On end:
   - If `|pullDeltaX| >= 75`, add `go-right` or `go-left` and remove the card after the transition.
   - Otherwise, add `reset` to snap back and clear inline styles.

### Tech
- **HTML** (semantic cards as `<article>`).
- **CSS** (nesting, stacked layout, transitions).
- **JavaScript** (vanilla drag logic, threshold, class toggles).

### Future ideas
- Wire footer buttons (like/nope/undo/superlike).
- **Undo** the last discarded card.
- **Superlike** via vertical swipe (↑).
- Keyboard shortcuts (← / → / ↑).
- Load cards from a **JSON/API**.
- Sounds, vibration, and micro-interactions.
