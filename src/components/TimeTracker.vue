<template>
  <div>
    <h1>Count-up Timer: {{ formattedTime }}</h1>
    <button @click="startTimer" :disabled="isRunning">Start</button>
    <button @click="pauseTimer" :disabled="!isRunning">Pause</button>
    <button @click="resetTimer">Reset</button>
  </div>
</template>

<script setup lang="ts">
    import { ref, computed, onUnmounted } from 'vue'

    const timeInSeconds = ref(0)
    const isRunning = ref(false)
    let intervalId: number | undefined // Storing the interval ID outside of reactive state is fine

    // Computed property to format seconds into HH:MM:SS
    const formattedTime = computed(() => {
    const hours = Math.floor(timeInSeconds.value / 3600)
    const minutes = Math.floor((timeInSeconds.value % 3600) / 60)
    const seconds = timeInSeconds.value % 60

    // Pad with leading zeros if necessary
    const pad = (num: number) => num.toString().padStart(2, '0')

    return `${pad(hours)}:${pad(minutes)}:${pad(seconds)}`
    })

    const startTimer = () => {
    if (isRunning.value) return // Prevent multiple intervals

    isRunning.value = true
    intervalId = setInterval(() => {
        timeInSeconds.value++
    }, 1000) // Increment every 1000 milliseconds (1 second)
    }

    const pauseTimer = () => {
    clearInterval(intervalId)
    isRunning.value = false
    }

    const resetTimer = () => {
    pauseTimer()
    timeInSeconds.value = 0
    }

    // Crucial for preventing memory leaks when the component is unmounted
    onUnmounted(() => {
    clearInterval(intervalId)
    })
</script>
