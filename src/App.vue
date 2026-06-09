<template>
  <div class="wrap">

    <h1>🧩 History Sliding Puzzle</h1>

    <div class="stats">
      <div>Level: {{ level + 1 }}</div>
      <div>Moves: {{ moves }}</div>
    </div>

    <div class="board">
      <div
        v-for="(tile, i) in tiles"
        :key="tile.key"
        class="tile"
        @click="move(i)"
      >

        <!-- EMPTY TILE -->
        <div v-if="tile.empty" class="empty"></div>

        <!-- IMAGE TILE -->
        <div
          v-else
          class="img"
          :style="{ backgroundImage: `url(${tile.img})`, backgroundPosition: tile.pos }"
        ></div>

      </div>
    </div>

    <div v-if="win" class="win">
      🎉 Level Complete!

      <p class="fact">{{ levels[level].fact }}</p>

      <button @click="nextLevel">Next Level →</button>
    </div>

  </div>
</template>

<script>
import einstein from "./assets/yuhi.png";
import gandhi from "./assets/rukara.png";
import mlk from "./assets/mutara.png";

export default {
  data() {
    return {
      level: 0,
      moves: 0,
      win: false,
      tiles: [],

      levels: [
        {
          img: einstein,
          fact: "Einstein developed the theory of relativity."
        },
        {
          img: gandhi,
          fact: "Gandhi led non-violent independence movement in India."
        },
        {
          img: mlk,
          fact: "Martin Luther King Jr. fought for civil rights in the USA."
        }
      ]
    };
  },

  mounted() {
    this.loadLevel();
  },

  methods: {

    loadLevel() {
      const img = this.levels[this.level].img;

      const pieces = [];

      // 8 image tiles
      for (let i = 0; i < 8; i++) {
        const row = Math.floor(i / 3);
        const col = i % 3;

        pieces.push({
          id: i,
          correct: i,
          img,
          pos: `${col * -100}px ${row * -100}px`,
          key: i
        });
      }

      // empty tile
      pieces.push({
        id: "empty",
        empty: true,
        key: "empty"
      });

      this.tiles = this.shuffle(pieces);
      this.moves = 0;
      this.win = false;
    },

    shuffle(arr) {
      const a = [...arr];
      for (let i = a.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [a[i], a[j]] = [a[j], a[i]];
      }
      return a;
    },

    move(i) {
      if (this.win) return;

      const emptyIndex = this.tiles.findIndex(t => t.empty);

      const validMoves = [1, -1, 3, -3];

      if (!validMoves.includes(i - emptyIndex)) return;

      [this.tiles[i], this.tiles[emptyIndex]] =
      [this.tiles[emptyIndex], this.tiles[i]];

      this.moves++;

      this.checkWin();
    },

    checkWin() {
      const correct = this.tiles
        .slice(0, 8)
        .every((t, i) => t.id === i);

      if (correct && this.tiles[8].empty) {
        this.win = true;
      }
    },

    nextLevel() {
      this.level++;

      if (this.level >= this.levels.length) {
        this.level = 0;
      }

      this.loadLevel();
    }
  }
};
</script>

<style scoped>
.wrap {
  min-height: 100vh;
  background: #0b0b12;
  color: white;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 40px;
  font-family: monospace;
}

.stats {
  display: flex;
  gap: 20px;
  margin-bottom: 10px;
}

.board {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  gap: 5px;
  margin-top: 20px;
}

.tile {
  width: 100px;
  height: 100px;
  background: #111;
  cursor: pointer;
  overflow: hidden;
  border: 1px solid #222;
}

.img {
  width: 100%;
  height: 100%;
  background-size: 300px 300px;
}

.empty {
  width: 100%;
  height: 100%;
  background: #000;
}

.win {
  margin-top: 20px;
  text-align: center;
}

.fact {
  margin-top: 10px;
  color: #00ffcc;
}
</style>