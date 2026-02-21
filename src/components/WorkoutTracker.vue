<template>
  <div>
    <h1>{{ title }}</h1>
    <input type="number" v-model.number="count" min="0" />
    <button v-if="props.type === 'weight'" @click="toggleUnit">
      Switch to {{ unit === 'lbs' ? 'kg' : 'lbs' }}
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const props = defineProps<{
  type: 'reps' | 'sets' | 'weight'
}>()

const count = ref(0)
const unit = ref<'lbs' | 'kg'>('lbs')

const title = computed(() => {
  if (props.type === 'reps') return 'Reps'
  if (props.type === 'sets') return 'Sets'
  return `Weight (${unit.value})`
})

const toggleUnit = () => {
  if (unit.value === 'lbs') {
    count.value = Math.round(count.value * 0.453592)
    unit.value = 'kg'
  } else {
    count.value = Math.round(count.value * 2.20462)
    unit.value = 'lbs'
  }
}
</script>
