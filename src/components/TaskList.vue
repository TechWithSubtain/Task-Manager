<template>
  <transition-group name="task" tag="div">
    <TaskItem
      v-for="task in tasks"
      :key="task.id"
      :task="task"
      @toggle="() => $emit('toggle-complete', task.id)"
      @delete="() => $emit('delete-task', task.id)"
      @edit="newText => $emit('edit-task', task.id, newText)"
    />
  </transition-group>
</template>

<script>
import TaskItem from './TaskItem.vue';
export default { props: ['tasks'], components: { TaskItem } };
</script>

<style scoped>
/* Animation for adding/removing tasks */
.task-enter-active, .task-leave-active {
  transition: all 0.4s ease;
}

.task-enter-from {
  opacity: 0;
  transform: translateY(-20px);
}

.task-enter-to {
  opacity: 1;
  transform: translateY(0);
}

.task-leave-from {
  opacity: 1;
  transform: translateY(0);
}

.task-leave-to {
  opacity: 0;
  transform: translateY(20px);
}
</style>