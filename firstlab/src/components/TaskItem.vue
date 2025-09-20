<template>
  <li class="task-item">
    <div class="left">
      <input type="checkbox" :checked="task.completed" @change="$emit('toggle-complete', task.id)" />
      <div class="meta">
        <div :class="{ 'completed': task.completed }" class="text">{{ task.text }}</div>
        <small class="sub">{{ task.category }} • {{ task.priority }}
          <span :class="['badge', priorityClass]">{{ task.priority }}</span>
        </small>
      </div>
    </div>

    <div class="actions">
      <button @click="$emit('delete-task', task.id)" aria-label="Delete task">Delete</button>
    </div>
  </li>
</template>

<script>
export default {
  name: 'TaskItem',
  props: {
    task: { type: Object, required: true }
  },
  computed: {
    priorityClass() {
      const p = (this.task.priority || '').toLowerCase()
      if (p === 'high') return 'high'
      if (p === 'medium') return 'medium'
      return 'low'
    }
  }
}
</script>

<style scoped>
/* Scoped rules only for minor overrides are fine here */
.badge { margin-left: .6rem; }
</style>
