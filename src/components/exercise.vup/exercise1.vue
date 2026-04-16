<template>
  <div class="container">
    <h1>Task Buddy</h1>

    <p>Welcome to my task buddy</p>

    <input type="text" placeholder="Enter task" v-model="task" />

    <br><br>

    <button @click="addTask">Add</button>

    <div v-for="(item, index) in tasks" :key="index" class="task-row">
      <span>{{ item }}</span>
      <button @click="removeTask(index)">Delete</button>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      task: '',
      tasks: []
    }
  },
  methods: {
    addTask() {
      if (this.task !== '') {
        this.tasks.push(this.task)
        this.task = ''
      }
    },
    removeTask(index) {
      this.tasks.splice(index, 1)
    }
  }
}
</script>

<style scoped>
.container {
  font-family: Arial;
  padding: 20px;
}

.task-row {
  border: 1px solid black;
  margin-top: 5px;
  padding: 5px;
  display: flex;
  justify-content: space-between;
}
</style>

