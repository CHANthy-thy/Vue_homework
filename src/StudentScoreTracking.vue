<template>
  <div class="student-score">
    <h1>Student Score</h1>

    <p><strong>studentName:</strong> {{ studentName }}</p>
    <p><strong>Pass Mark:</strong> {{ passMark }}</p>

    <p><strong>Total score:</strong> {{ totalScore }}</p>
    <p><strong>Average score:</strong> {{ average }}</p>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch } from 'vue'

interface Score {
  subject: string
  score: number
}

const studentName = ref('Chan')
const passMark = ref(50)

const scores = ref<Score[]>([
  { subject: 'English', score: 90 },
  { subject: 'PL', score: 100 },
  { subject: 'Vue', score: 100 },
  { subject: 'Laravel', score: 50}
])


const savedScores = localStorage.getItem('studentScores')
if (savedScores) {
  try {
    scores.value = JSON.parse(savedScores)
  } catch (e) {}
} else {
  localStorage.setItem('studentScores', JSON.stringify(scores.value))
}

const savedName = localStorage.getItem('studentName')
if (savedName) {
  studentName.value = savedName
}


const totalScore = computed(() => {
  return scores.value.reduce((sum, item) => sum + item.score, 0)
})

const average = computed(() => {
  if (scores.value.length === 0) return 0
  return Math.round(totalScore.value / scores.value.length)
})


watch(
  scores,
  (newValue) => {
    localStorage.setItem('studentScores', JSON.stringify(newValue))
  },
  { deep: true, immediate: true }
)

watch(
  studentName,
  (newValue) => {
    localStorage.setItem('studentName', newValue)
  },
  { immediate: true }
)
</script>

<style scoped>
.student-score {
  padding: 1rem;
}
</style>