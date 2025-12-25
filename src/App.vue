<script setup lang="ts">
import { ref, computed } from 'vue'

const board = ref(Array(9).fill(''))
const currentPlayer = ref('X')
const winner = ref<string | null>(null)

const isDraw = computed(() => board.value.every(cell => cell !== '') && !winner.value)

function makeMove(index: number) {
  if (board.value[index] || winner.value) return
  board.value[index] = currentPlayer.value
  if (checkWinner(currentPlayer.value)) {
    winner.value = currentPlayer.value
  } else {
    currentPlayer.value = currentPlayer.value === 'X' ? 'O' : 'X'
  }
}

function checkWinner(player: string) {
  const winCombos = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6]
  ]
  return winCombos.some(combo => combo.every(i => board.value[i] === player))
}

function resetGame() {
  board.value = Array(9).fill('')
  currentPlayer.value = 'X'
  winner.value = null
}
</script>

<template>
  <div class="tic-tac-toe">
    <div class="board">
      <button
        v-for="(cell, index) in board"
        :key="index"
        @click="makeMove(index)"
        :class="cell"
      >
        {{ cell }}
      </button>
    </div>
    <p>Current player: {{ currentPlayer }}</p>
    <p v-if="winner">{{ winner }} wins!</p>
    <p v-else-if="isDraw">It's a draw!</p>
    <button @click="resetGame">Reset</button>
  </div>
</template>

<style scoped>
.tic-tac-toe {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: repeat(3, 1fr);
  gap: 5px;
  margin-bottom: 10px;
  width: 300px;
  height: 300px;
}
.board button {
  width: 100%;
  height: 100%;
  font-size: 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #000;
  box-sizing: border-box;
  min-width: 0;
  min-height: 0;
}
</style>
