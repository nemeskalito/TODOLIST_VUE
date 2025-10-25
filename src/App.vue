<script>
import ButtonAdd from "./components/ButtonAdd.vue";
import Header from "./components/Header.vue";
import Input from "./components/Input.vue";
import TaskList from "./components/TaskList.vue";
export default {
  data() {
    return {
      inputText: "",
      tasks: [],
    };
  },
  components: {
    Header,
    Input,
    ButtonAdd,
    TaskList,
  },
  methods: {
    addTask() {
      if (this.inputText.trim() !== "") {
        this.tasks.push(this.inputText);
        this.inputText = "";
      }
    },
  },
};
</script>

<template>
  <div class="container">
    <Header />
    <div class="input__area">
      <Input :value="inputText" @input="inputText = $event.target.value" />
      <ButtonAdd @click="addTask" />
    </div>
    <TaskList :tasks="tasks" />
  </div>
</template>

<style scoped>
.container {
  width: 600px;
  height: 100vh;
  margin: 0 auto;
  text-align: center;
}
.input__area {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-top: 80px;
}
</style>
