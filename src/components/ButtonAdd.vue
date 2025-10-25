<script>
export default {
  emits: ["click"],
};
</script>

<template><button @click="$emit('click')">Добавить</button></template>

<style scoped>
button {
  width: 100%;
  height: 30px;
  font-size: 20px;
  border-radius: 10px;
  border: 1px solid white;
  background-color: rgb(252, 151, 0);
  color: white;
	transition: .2s ease-in-out;
	cursor: pointer;
}
button:hover {
  background-color: rgb(235, 142, 5);
}
</style>
