<template>
  <div class="task-input">
    <input
      v-model="text"
      @keyup.enter="submit"
      placeholder="Add a new task..."
    />
    <button @click="submit">Add</button>
  </div>
</template>

<script>
export default {
  data() {
    return { text: '' };
  },
  methods: {
    submit() {
      if (!this.text.trim()) return;
      this.$emit('add-task', this.text);
      this.text = '';
    }
  }
};
</script>

<style scoped>
.task-input {
  display: flex;
  margin-bottom: 20px;
}

.task-input input {
  flex: 1;
  padding: 10px 15px;
  border-radius: 50px;
  border: 1px solid #ccc;
  outline: none;
  transition: 0.3s;
}

.task-input input:focus {
  border-color: #6c63ff;
  box-shadow: 0 0 8px rgba(108, 99, 255, 0.2);
}

.task-input button {
  margin-left: 10px;
  padding: 10px 20px;
  border: none;
  background-color: #6c63ff;
  color: #fff;
  border-radius: 50px;
  cursor: pointer;
  transition: 0.3s;
}

.task-input button:hover {
  background-color: #574fd6;
}
</style>