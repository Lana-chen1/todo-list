<template>
  <div>
    <h1>My To-Do List</h1>

    <input
      v-model="newTask"
      placeholder="Enter a task"
    >

    <button @click="addTask">Add</button>

    <ul>
      <li v-for="(task, index) in tasks" :key="index">

        <input type="checkbox" v-model="task.completed">

        <span :style="{ textDecoration: task.completed ? 'line-through' : 'none' }">
          {{ task.name }}
        </span>

        <button @click="deleteTask(index)">Delete</button>

      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newTask: '',
      tasks: JSON.parse(localStorage.getItem('tasks') || '[]')
    }
  },

  methods: {
    addTask() {
      if (this.newTask.trim() !== '') {
        this.tasks.push({
          name: this.newTask,
          completed: false
        })

        this.newTask = ''
      }
    },

    deleteTask(index) {
      this.tasks.splice(index, 1)
    }
  },

  watch: {
    tasks: {
      handler() {
        localStorage.setItem('tasks', JSON.stringify(this.tasks))
      },
      deep: true
    }
  }
}
</script>
