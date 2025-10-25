<script>
export default {};
</script>

<template><header class="header">TODO LIST</header></template>

<style scoped>
.header {
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 70px;
}
.header::before {
  content: "";
  background: white;
  width: 500px;
  height: 5px;
  position: absolute;
  top: 100px;
  left: 50%;
  transform: translateX(-50%);
	border-radius: 50%;
}
</style>
