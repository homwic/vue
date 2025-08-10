<template>
  <div class="app">
    <h1>{{ title }}</h1>

    <!-- Input untuk menambah todo -->
    <input 
      v-model="newTask" 
      @keyup.enter="addTask" 
      placeholder="Tambahkan tugas baru..."
    />
    <button @click="addTask">Tambah</button>

    <!-- List todo -->
    <ul>
      <li 
        v-for="(task, index) in tasks" 
        :key="index"
        :class="{ done: task.done }"
      >
        <span @click="toggleTask(index)">{{ task.text }}</span>
        <button @click="removeTask(index)">❌</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      title: "To-Do List Vue",
      newTask: "",
      tasks: [],
    };
  },
  methods: {
    addTask() {
      if (this.newTask.trim() !== "") {
        this.tasks.push({ text: this.newTask, done: false });
        this.newTask = "";
      }
    },
    toggleTask(index) {
      this.tasks[index].done = !this.tasks[index].done;
    },
    removeTask(index) {
      this.tasks.splice(index, 1);
    },
  },
};
</script>

<style>
.app {
  max-width: 400px;
  margin: auto;
  font-family: Arial, sans-serif;
  text-align: center;
}
input {
  padding: 8px;
  width: 200px;
}
button {
  padding: 8px 12px;
  margin: 5px;
}
ul {
  list-style: none;
  padding: 0;
}
li {
  display: flex;
  justify-content: space-between;
  padding: 5px;
  border-bottom: 1px solid #ddd;
}
.done {
  text-decoration: line-through;
  color: gray;
}
</style>
