<template>
  <div v-if="exercise">
    <h2 class="text-2xl font-semibold text-gray-800 mb-6">Edit Exercise</h2>
    
    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium text-gray-700 mb-1">Exercise Name</label>
        <input 
          type="text" 
          v-model="name" 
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
        <div class="px-3 py-2 bg-gray-100 rounded-md text-gray-700">
          {{ exercise.type === 'time' ? 'Time-based' : 'Sets-based' }}
        </div>
      </div>

      <div v-if="exercise.type === 'time'" class="bg-gray-50 p-4 rounded-md">
        <label class="block text-sm font-medium text-gray-700 mb-1">Time (seconds)</label>
        <input 
          type="number" 
          v-model.number="timeInSeconds" 
          min="0" 
          class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500" />
      </div>

      <div v-if="exercise.type === 'sets'" class="bg-gray-50 p-4 rounded-md space-y-3">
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

      <div class="flex gap-3 mt-6">
        <button 
          @click="save" 
          class="flex-1 bg-blue-600 text-white px-6 py-3 rounded-md font-medium hover:bg-blue-700 transition-colors">
          Save Changes
        </button>
        <button 
          @click="emit('cancel')" 
          class="flex-1 bg-gray-200 text-gray-700 px-6 py-3 rounded-md font-medium hover:bg-gray-300 transition-colors">
          Cancel
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue'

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
  exercise: Exercise | null
}>()

const emit = defineEmits<{
  updateExercise: [exercise: Exercise]
  cancel: []
}>()

const name = ref('')
const date = ref('')
const timeInSeconds = ref(0)
const sets = ref(0)
const reps = ref(0)
const weight = ref(0)
const weightUnit = ref<'lbs' | 'kg'>('lbs')

// Load exercise data when prop changes
watch(() => props.exercise, (newExercise) => {
  if (newExercise) {
    name.value = newExercise.name
    date.value = newExercise.date
    timeInSeconds.value = newExercise.timeInSeconds || 0
    sets.value = newExercise.sets || 0
    reps.value = newExercise.reps || 0
    weight.value = newExercise.weight || 0
    weightUnit.value = newExercise.weightUnit || 'lbs'
  }
}, { immediate: true })

const save = () => {
  if (!props.exercise) return

  const updatedExercise: Exercise = {
    id: props.exercise.id,
    name: name.value,
    type: props.exercise.type,
    date: date.value
  }

  if (props.exercise.type === 'time') {
    updatedExercise.timeInSeconds = timeInSeconds.value
  } else {
    updatedExercise.sets = sets.value
    updatedExercise.reps = reps.value
    updatedExercise.weight = weight.value
    updatedExercise.weightUnit = weightUnit.value
  }

  emit('updateExercise', updatedExercise)
}
</script>