<template>
  <div class="min-h-screen bg-gray-50">
    <div class="max-w-4xl mx-auto p-6">
      <h1 class="text-4xl font-bold text-gray-800 mb-8">Exercise Tracker</h1>
      
      <div class="mb-6 flex gap-3">
        <button 
          @click="view = 'add'" 
          :class="view === 'add' ? 'bg-blue-600 text-white' : 'bg-white text-gray-700 hover:bg-gray-100'"
          class="px-6 py-2 rounded-lg font-medium transition-colors border border-gray-300">
          Add Exercise
        </button>
        <button 
          @click="view = 'history'" 
          :class="view === 'history' || view === 'edit' ? 'bg-blue-600 text-white' : 'bg-white text-gray-700 hover:bg-gray-100'"
          class="px-6 py-2 rounded-lg font-medium transition-colors border border-gray-300">
          History
        </button>
      </div>

      <div class="bg-white rounded-lg shadow-md p-6">
        <div v-if="view === 'add'">
          <AddExercise @add-exercise="addExercise" />
        </div>
        
        <div v-else-if="view === 'history'">
          <History :exercises="exercises" @edit-exercise="startEdit" @delete-exercise="deleteExercise" />
        </div>
        
        <div v-else-if="view === 'edit'">
          <EditExercise :exercise="exerciseToEdit" @update-exercise="updateExercise" @cancel="view = 'history'" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import AddExercise from './components/AddExercise.vue'
import History from './components/History.vue'
import EditExercise from './components/EditExercise.vue'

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

const view = ref<'add' | 'history' | 'edit'>('add')
const exercises = ref<Exercise[]>([])
const exerciseToEdit = ref<Exercise | null>(null)
let nextId = 1

const addExercise = (exercise: Omit<Exercise, 'id'>) => {
  exercises.value.push({ ...exercise, id: nextId++ })
  view.value = 'history'
}

const deleteExercise = (id: number) => {
  exercises.value = exercises.value.filter(ex => ex.id !== id)
}

const startEdit = (exercise: Exercise) => {
  exerciseToEdit.value = { ...exercise }
  view.value = 'edit'
}

const updateExercise = (updatedExercise: Exercise) => {
  const index = exercises.value.findIndex(ex => ex.id === updatedExercise.id)
  if (index !== -1) {
    exercises.value[index] = updatedExercise
  }
  view.value = 'history'
}
</script>
