<template>
  <div class="app-container">
    <h1>Task Manager</h1>

    <TaskInput @add-task="addTask" />

    <TaskList
      :tasks="tasks"
      @toggle-complete="toggleComplete"
      @delete-task="deleteTask"
      @edit-task="editTask"
    />
  </div>
</template>

<script>
import TaskInput from './components/TaskInput.vue';
import TaskList from './components/TaskList.vue';

export default {
  components: { TaskInput, TaskList },

  data() {
    return {
      tasks: JSON.parse(localStorage.getItem('tasks')) || []
    };
  },

  methods: {
    addTask(text) {
      this.tasks.push({ id: Date.now(), text, completed: false });
      this.save();
    },
    deleteTask(id) {
      this.tasks = this.tasks.filter(t => t.id !== id);
      this.save();
    },
    toggleComplete(id) {
      const task = this.tasks.find(t => t.id === id);
      task.completed = !task.completed;
      this.save();
    },
    editTask(id, newText) {
      const task = this.tasks.find(t => t.id === id);
      task.text = newText;
      this.save();
    },
    save() {
      localStorage.setItem('tasks', JSON.stringify(this.tasks));
    }
  }
};
</script>

<style scoped>
.app-container {
  max-width: 500px;
  margin: 50px auto;
  padding: 30px;
  background: #f7f9fc;
  border-radius: 15px;
  box-shadow: 0 8px 20px rgba(0,0,0,0.1);
  text-align: center;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

h1 {
  color: #333;
  margin-bottom: 20px;
}
</style>