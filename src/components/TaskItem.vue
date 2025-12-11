<template>
  <div class="task-item">
    <input type="checkbox" :checked="task.completed" @change="$emit('toggle')" />

    <span
      v-if="!editing"
      :class="{ completed: task.completed }"
      @dblclick="startEdit"
    >
      {{ task.text }}
    </span>

    <input
      v-if="editing"
      v-model="newText"
      @keyup.enter="saveEdit"
      @blur="saveEdit"
    />

    <button @click="$emit('delete')">Delete</button>
  </div>
</template>

<script>
export default {
  props: ['task'],
  data() {
    return { editing: false, newText: this.task.text };
  },
  methods: {
    startEdit() { this.editing = true; },
    saveEdit() { this.$emit('edit', this.newText); this.editing = false; }
  }
};
</script>

<style scoped>
.task-item {
  display: flex;
  align-items: center;
  background: #fff;
  padding: 12px 15px;
  border-radius: 12px;
  margin-bottom: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  transition: 0.3s, transform 0.3s;
}

.task-item:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 6px 15px rgba(0,0,0,0.12);
}

.task-item input[type="checkbox"] {
  margin-right: 15px;
  width: 18px;
  height: 18px;
}

.task-item span {
  flex: 1;
  cursor: pointer;
  font-size: 16px;
  color: #333;
  transition: 0.2s;
}

.task-item span.completed {
  text-decoration: line-through;
  color: #999;
}

.task-item input[type="text"] {
  flex: 1;
  padding: 5px 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
  outline: none;
}

.task-item button {
  margin-left: 10px;
  background-color: #ff6b6b;
  border: none;
  color: #fff;
  padding: 6px 12px;
  border-radius: 8px;
  cursor: pointer;
  transition: 0.3s;
}

.task-item button:hover {
  background-color: #e55a5a;
}
</style>