<template>
  <div class="app">
    <header>
  <div class="brand">
    <h1>Welcome to my Page!</h1>
    <p class="subtitle">Add tasks with priority & category — filter, mark done, delete</p>
  </div>
  <div style="display:flex; gap:.6rem; align-items:center;">
    <div style="text-align:right; color:var(--muted);">
      <div style="font-size:.85rem;">Incomplete</div>
      <div style="font-weight:700; font-size:1.05rem; color:var(--primary);">{{ incompleteCount }}</div>
    </div>
  </div>
</header>


    <main>
      <task-form
        :categories="categories"
        @add-task="addTask"
      />

      <section class="controls">
        <label>
          Category:
          <select v-model="selectedCategory">
            <option value="">All</option>
            <option v-for="c in categories" :key="c" :value="c">{{ c }}</option>
          </select>
        </label>

        <label>
          Priority:
          <select v-model="selectedPriority">
            <option value="">All</option>
            <option v-for="p in priorities" :key="p" :value="p">{{ p }}</option>
          </select>
        </label>

        <label>
          <input type="checkbox" v-model="showOnlyIncomplete" />
          Show only incomplete
        </label>

        <div class="stats">
          <strong>Incomplete:</strong> {{ incompleteCount }} |
          <strong>Total:</strong> {{ tasks.length }}
        </div>
      </section>

      <task-list
        :tasks="tasks"
        :selected-category="selectedCategory"
        :selected-priority="selectedPriority"
        :show-only-incomplete="showOnlyIncomplete"
        @delete-task="deleteTask"
        @toggle-complete="toggleComplete"
      />
    </main>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

let nextId = 4 // start from 4 because we have sample tasks

export default {
  name: 'App',
  components: { TaskForm, TaskList },
  setup() {
    const categories = ['Work', 'Study', 'Personal']
    const priorities = ['Low', 'Medium', 'High']

    // sample tasks
    const tasks = ref([
      { id: 1, text: 'Finish assignment', category: 'Study', priority: 'High', completed: false },
      { id: 2, text: 'Buy groceries', category: 'Personal', priority: 'Low', completed: false },
      { id: 3, text: 'Team meeting', category: 'Work', priority: 'Medium', completed: true }
    ])

    const selectedCategory = ref('')
    const selectedPriority = ref('')
    const showOnlyIncomplete = ref(false)

    const addTask = (task) => {
      tasks.value.unshift({
        id: nextId++,
        text: task.text,
        category: task.category || 'Personal',
        priority: task.priority || 'Low',
        completed: false
      })
    }

    const deleteTask = (id) => {
      tasks.value = tasks.value.filter(t => t.id !== id)
    }

    const toggleComplete = (id) => {
      const t = tasks.value.find(x => x.id === id)
      if (t) t.completed = !t.completed
    }

    const incompleteCount = computed(() => tasks.value.filter(t => !t.completed).length)

    return {
      categories,
      priorities,
      tasks,
      selectedCategory,
      selectedPriority,
      showOnlyIncomplete,
      addTask,
      deleteTask,
      toggleComplete,
      incompleteCount
    }
  }
}
</script>
