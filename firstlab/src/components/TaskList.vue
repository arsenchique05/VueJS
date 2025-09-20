<template>
  <section class="task-list">
    <p v-if="filteredTasks.length === 0">No tasks</p>
    <ul>
      <task-item
        v-for="task in filteredTasks"
        :key="task.id"
        :task="task"
        @delete-task="$emit('delete-task', $event)"
        @toggle-complete="$emit('toggle-complete', $event)"
      />
    </ul>
  </section>
</template>

<script>
import { computed } from 'vue'
import TaskItem from './TaskItem.vue'

export default {
  name: 'TaskList',
  components: { TaskItem },
  props: {
    tasks: { type: Array, required: true },
    selectedCategory: { type: String, default: '' },
    selectedPriority: { type: String, default: '' },
    showOnlyIncomplete: { type: Boolean, default: false }
  },
  setup(props) {
    const filteredTasks = computed(() => {
      return props.tasks.filter(t => {
        if (props.selectedCategory && t.category !== props.selectedCategory) return false
        if (props.selectedPriority && t.priority !== props.selectedPriority) return false
        if (props.showOnlyIncomplete && t.completed) return false
        return true
      })
    })

    return { filteredTasks }
  }
}
</script>

<style scoped>
.task-list ul {
  list-style: none;
  padding: 0;
  margin: 0;
}
</style>
