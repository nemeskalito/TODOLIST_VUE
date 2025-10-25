<script>
import Task from "./Task.vue";

export default {
  data() {
    return {
      isChange: false,
      isChecked: false,
    };
  },
  props: {
    tasks: Array,
  },
  methods: {
    deleteTask(index) {
      this.tasks.splice(index, 1);
    },
    updateTask(index, newText) {
      this.tasks[index] = newText;
    },
  },
  components: { Task },
};
</script>

<template>
  <ul class="taskList">
    <li v-for="(task, index) in tasks" :key="index">
      <Task
        :task="task"
        :index="index"
        @deleteTask="deleteTask(index)"
        @updateTask="updateTask(index, $event)"
      />
    </li>
    <div class="empty__message" v-if="tasks.length === 0">Задач пока нет</div>
  </ul>
</template>

<style scoped>
.taskList {
  margin-top: 20px;
  text-decoration: none;
}
.taskList li {
  list-style: none;
}

.empty-message {
  color: #666;
  font-style: italic;
}
</style>
