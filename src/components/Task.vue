<template>
  <div class="task">
    <input class="checkBox" type="checkbox" v-model="isChecked" />
    <span class="taskValue" v-if="!isChange">
      <span>{{ index + 1 }}</span>
      <span :style="isChecked ? 'text-decoration: line-through' : ''">
        {{ task }}
      </span>
    </span>
    <input
      v-else
      v-model="changeInput"
      @keyup.enter="saveTask"
      class="changeInput"
      type="text"
      @blur="saveTask"
    />
    <div class="buttons">
      <button class="changeTask" @click="changeTask">...</button>
      <button class="deleteTask" @click="$emit('deleteTask')">X</button>
    </div>
  </div>
</template>
<script>
export default {
  data() {
    return {
      isChecked: false,
      isChange: false,
      changeInput: this.task,
    };
  },
  props: {
    task: String,
    index: Number,
  },
  methods: {
    changeTask() {
      this.isChange = !this.isChange;
      this.changeInput = this.task;
    },
    saveTask() {
      if (this.changeInput.trim() !== "") {
        this.$emit("updateTask", this.changeInput);
      }
      this.isChange = false;
    },
  },
  emits: ["deleteTask", "updateTask"],
};
</script>
<style scoped>
.checkBox {
  padding: 0;
  min-height: 20px;
  min-width: 20px;
}
.task {
  display: flex;
  justify-content: space-between;
  border: 1px solid white;
  margin: 5px auto;
  padding: 10px;
  border-radius: 4px;
  width: 100%;
  font-size: 20px;
  align-items: center;
}
.taskValue {
  text-align: left;
  white-space: normal;
  word-break: break-word;
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px;
}

.changeInput {
  background: transparent;
  border: 1px solid white;
  color: white;
  font-size: 20px;
}
.buttons {
  display: flex;
  gap: 10px;
}

.changeTask {
  width: 30px;
  height: 30px;
  background-color: rgb(252, 151, 0);
  border-radius: 5px;
  border: 1px solid white;
  color: white;
  cursor: pointer;
}

.deleteTask {
  width: 30px;
  height: 30px;
  background-color: rgb(252, 151, 0);
  border-radius: 5px;
  border: 1px solid white;
  color: white;
  cursor: pointer;
}
</style>
