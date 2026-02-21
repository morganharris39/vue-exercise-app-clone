<template>
  <div>
    <h2 class="text-2xl font-semibold text-gray-800 mb-6">Exercise History</h2>
    
    <div v-if="exercises.length === 0" class="text-center py-12">
      <p class="text-gray-500 text-lg">No exercises yet. Add your first exercise!</p>
    </div>

    <div class="space-y-4">
      <div 
        v-for="exercise in sortedExercises" 
        :key="exercise.id" 
        class="border border-gray-200 rounded-lg p-4 hover:shadow-md transition-shadow">
        <div class="flex justify-between items-start mb-3">
          <div>
            <h3 class="text-xl font-semibold text-gray-800">{{ exercise.name }}</h3>
            <p class="text-sm text-gray-500 mt-1">{{ formatDate(exercise.date) }}</p>
          </div>
        </div>
        
        <div class="mb-4">
          <div v-if="exercise.type === 'time'" class="bg-blue-50 px-3 py-2 rounded-md inline-block">
            <span class="text-sm font-medium text-blue-900">Duration: {{ formatTime(exercise.timeInSeconds || 0) }}</span>
          </div>
          
          <div v-else-if="exercise.type === 'sets'" class="flex gap-4 flex-wrap">
            <div class="bg-gray-100 px-3 py-2 rounded-md">
              <span class="text-sm font-medium text-gray-700">Sets: {{ exercise.sets }}</span>
            </div>
            <div class="bg-gray-100 px-3 py-2 rounded-md">
              <span class="text-sm font-medium text-gray-700">Reps: {{ exercise.reps }}</span>
            </div>
            <div class="bg-gray-100 px-3 py-2 rounded-md">
              <span class="text-sm font-medium text-gray-700">Weight: {{ exercise.weight }} {{ exercise.weightUnit }}</span>
            </div>
          </div>
        </div>

        <div class="flex gap-2">
          <button 
            @click="emit('editExercise', exercise)" 
            class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition-colors text-sm font-medium">
            Edit
          </button>
          <button 
            @click="emit('deleteExercise', exercise.id)" 
            class="px-4 py-2 bg-gray-200 text-gray-700 rounded-md hover:bg-gray-300 transition-colors text-sm font-medium">
            Delete
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Exercise {
  id: number
  name: string
  type: 'time' | 'sets'
  date: string
  timeInSeconds?: number
  sets?: number
  reps?: number
  weight?: number
  weightUnit?: 'lbs' | 'kg'
}

const props = defineProps<{
  exercises: Exercise[]
}>()

const emit = defineEmits<{
  editExercise: [exercise: Exercise]
  deleteExercise: [id: number]
}>()

const sortedExercises = computed(() => {
  return [...props.exercises].sort((a, b) => {
    return new Date(b.date).getTime() - new Date(a.date).getTime()
  })
})

const formatTime = (seconds: number) => {
  const hours = Math.floor(seconds / 3600)
  const minutes = Math.floor((seconds % 3600) / 60)
  const secs = seconds % 60
  const pad = (num: number) => num.toString().padStart(2, '0')
  return `${pad(hours)}:${pad(minutes)}:${pad(secs)}`
}

const formatDate = (dateString: string) => {
  const date = new Date(dateString)
  return date.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' })
}
</script>