<template>
  <div>
    <h2 class="text-2xl font-semibold text-gray-800 mb-6">Add Exercise</h2>
    
    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Exercise Name</label>
        <input 
          type="text" 
          v-model="name" 
          placeholder="e.g., Running, Bench Press" 
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Date</label>
        <input 
          type="date" 
          v-model="date" 
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
      </div>

      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Type</label>
        <select 
          v-model="type" 
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500">
          <option value="time">Time-based</option>
          <option value="sets">Sets-based</option>
        </select>
      </div>

      <div v-if="type === 'time'" class="bg-gray-50 p-4 rounded-md">
        <label class="block text-sm font-medium text-gray-700 mb-3">Timer</label>
        <div class="text-center mb-4">
          <div class="text-4xl font-bold text-gray-800">{{ formattedTime }}</div>
        </div>
        <div class="flex gap-2">
          <button 
            @click="startTimer" 
            :disabled="isRunning"
            :class="isRunning ? 'opacity-50 cursor-not-allowed' : 'hover:bg-blue-700'"
            class="flex-1 bg-blue-600 text-white px-4 py-2 rounded-md font-medium transition-colors">
            Start
          </button>
          <button 
            @click="pauseTimer" 
            :disabled="!isRunning"
            :class="!isRunning ? 'opacity-50 cursor-not-allowed' : 'hover:bg-gray-300'"
            class="flex-1 bg-gray-200 text-gray-700 px-4 py-2 rounded-md font-medium transition-colors">
            Pause
          </button>
          <button 
            @click="resetTimer"
            class="flex-1 bg-gray-200 text-gray-700 px-4 py-2 rounded-md font-medium hover:bg-gray-300 transition-colors">
            Reset
          </button>
        </div>
      </div>

      <div v-if="type === 'sets'" class="bg-gray-50 p-4 rounded-md space-y-3">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Sets</label>
          <input 
            type="number" 
            v-model.number="sets" 
            min="0" 
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Reps</label>
          <input 
            type="number" 
            v-model.number="reps" 
            min="0" 
            class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
        </div>
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Weight</label>
          <div class="flex gap-2">
            <input 
              type="number" 
              v-model.number="weight" 
              min="0" 
              class="flex-1 px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
            <select 
              v-model="weightUnit" 
              class="px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500">
              <option value="lbs">lbs</option>
              <option value="kg">kg</option>
            </select>
          </div>
        </div>
      </div>

      <button 
        @click="addExercise" 
        class="w-full bg-blue-600 text-white px-6 py-3 rounded-md font-medium hover:bg-blue-700 transition-colors mt-6">
        Add Exercise
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'

const emit = defineEmits<{
  addExercise: [exercise: {
    name: string
    type: 'time' | 'sets'
    date: string
    timeInSeconds?: number
    sets?: number
    reps?: number
    weight?: number
    weightUnit?: 'lbs' | 'kg'
  }]
}>()

const name = ref('')
const date = ref(new Date().toISOString().split('T')[0])
const type = ref<'time' | 'sets'>('time')
const timeInSeconds = ref(0)
const sets = ref(0)
const reps = ref(0)
const weight = ref(0)
const weightUnit = ref<'lbs' | 'kg'>('lbs')

// Timer functionality
const isRunning = ref(false)
let intervalId: number | undefined

const formattedTime = computed(() => {
  const hours = Math.floor(timeInSeconds.value / 3600)
  const minutes = Math.floor((timeInSeconds.value % 3600) / 60)
  const seconds = timeInSeconds.value % 60
  const pad = (num: number) => num.toString().padStart(2, '0')
  return `${pad(hours)}:${pad(minutes)}:${pad(seconds)}`
})

const startTimer = () => {
  if (isRunning.value) return
    pauseTimer() // Stop timer when adding
  isRunning.value = true
  intervalId = setInterval(() => {
    timeInSeconds.value++
  }, 1000)
}

const pauseTimer = () => {
  clearInterval(intervalId)
  isRunning.value = false
}

const resetTimer = () => {
  pauseTimer()
  timeInSeconds.value = 0
}

onUnmounted(() => {
  clearInterval(intervalId)
})

const addExercise = () => {
  if (!name.value) {
    alert('Please enter an exercise name')
    return
  }

  const exercise: any = {
    name: name.value,
    type: type.value,
    date: date.value
  }

  if (type.value === 'time') {
    exercise.timeInSeconds = timeInSeconds.value
  } else {
    exercise.sets = sets.value
    exercise.reps = reps.value
    exercise.weight = weight.value
    exercise.weightUnit = weightUnit.value
  }

  emit('addExercise', exercise)

  // Reset form
  name.value = ''
  timeInSeconds.value = 0
  sets.value = 0
  reps.value = 0
  weight.value = 0
}
</script>