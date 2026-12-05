# Game 4: Tortoise Lake — Priority Queue (Min-Heap) with Swap

An interactive browser game built with **React**, **Vite**, **SVG**, and **CSS3** that visualizes a **Min-Heap Priority Queue** using Euclidean distances from a hunter to tortoises in a lake.

## Features

- **Min-Heap Priority Queue (`src/logic/PriorityQueue.js`)**: Implements `insert()`, `extractMin()`, `heapifyUp()`, `heapifyDown()`, `peek()`, `size()`, and `isEmpty()` from scratch.
- **Nearest-First Swap Logic (`src/logic/gameLogic.js`)**: Computes Euclidean distance (`calculateDistance()`), rebuilds the heap after each move (`rebuildPriorityQueue()`), identifies the nearest tortoise (`getNearestTortoise()`), and validates swaps via `extractMin()` (`validateSwap()`).
- **Cartoon Interactive Scene**: Grass meadow, trees, clouds, concentric blue lake with lilypads, animated hunter with hunting stick & net, swimming tortoises, yellow nearest highlight (`NEAREST!`), red dashed distance line, `Help me!` speech bubble, `SWAP!` button, and 3 status hearts.
- **Full Game Flow**:
  - Start screen with validated tortoise count (`3–20`) and animated preview
  - Main gameplay with live Min-Heap inspector and Help Modal (`SHOW NEAREST HINT`)
  - Wrong-swap overshoot animation + automatic round restart
  - Completion screen with final statistics (`PLAY AGAIN` and `HOME`)

## Run Locally

```bash
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Run Tests

```bash
npm test
```
