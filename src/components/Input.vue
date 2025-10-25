<script>
export default {
  props: ["value"],
};
</script>

<template>
  <input
    type="text"
    :value="value"
    placeholder="Введите задачу"
    @input="$emit('input', $event)"
  />
</template>

<style scoped>
input {
  width: 100%;
  color: white;
  height: 30px;
  font-size: 20px;
  padding: 20px;
  border: 1px solid white;
  background-color: transparent;
}
</style>
