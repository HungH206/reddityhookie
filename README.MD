# Snake-Shaper 🐍🧩

A daily spatial puzzle built for the Reddit Devvit Hackathon. Snake-shaper combines sequential pathfinding with block-fitting mechanics on an 8x8 grid to create a highly retentive, community-driven daily challenge.

## 🎮 The Game
Inspired by the original game of Snake and logic puzzles like *Zip* and *Patches* from LinkedIn, ZipSnake challenges players to navigate a snake through an 8x8 grid. 

**The Rules:**
1. The grid contains numbered nodes (1, 2, 3, etc.).
2. The snake must eat the nodes in exact numerical order.
3. Every time the snake moves between nodes, its body leaves behind a permanent, colored rectangular block (or "patch") on the grid.
4. **Win Condition:** You must connect all nodes in order AND perfectly fill every single cell of the 8x8 grid without the snake crossing its own path or trapping itself.

## 🛠️ Tech Stack
* **Framework:** React / TypeScript
* **Game Engine:** Phaser 3 (via Devvit Web)
* **Backend:** Devvit Redis-like Datastore
* **Deployment:** Reddit Developer Platform (Devvit)


## 🚀 Getting Started

1. Install the Devvit CLI:
   ```bash
   npm install -g @devvit/cli