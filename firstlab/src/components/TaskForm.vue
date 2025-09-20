<template>
  <form class="task-form" @submit.prevent="onSubmit">
    <input
      v-model="text"
      type="text"
      placeholder="What do you want to do?"
      required
    />

    <select v-model="category" >
      <option disabled value="">Category</option>
      <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
    </select>

    <select v-model="priority">
      <option value="Low">Low</option>
      <option value="Medium">Medium</option>
      <option value="High">High</option>
    </select>

    <button type="submit">Add</button>
  </form>
</template>

<script>
import { ref, watch } from 'vue'
export default {
  name: 'TaskForm',
  props: {
    categories: { type: Array, default: () => [] }
  },
  setup(props, { emit }) {
    const text = ref('')
    const category = ref(props.categories[0] ?? '')
    const priority = ref('Low')

    // keep category in sync if prop changes
    watch(() => props.categories, (v) => {
      if (!category.value) category.value = v[0] ?? ''
    })

    function onSubmit() {
      if (!text.value.trim()) return
      emit('add-task', { text: text.value.trim(), category: category.value, priority: priority.value })
      text.value = ''
    }

    return { text, category, priority, onSubmit }
  }
}
</script>

<style scoped>
/* minor scoped style - most is in global css */
</style>
