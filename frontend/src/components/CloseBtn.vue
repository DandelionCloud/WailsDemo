<script setup lang="ts">
function handleQuit() {
  window.alert("Are you sure want to quit?");
  console.log("🚨 Are you sure want to quit?");
}
</script>

<template>
  <div class="CloseBtn" @click="handleQuit">Quit</div>
</template>

<style scoped>
.CloseBtn {
  position: absolute;
  right: 10px;
  bottom: 10px;
  width: fit-content;
  height: 32px;
  line-height: 32px;
  padding: 0 8px;
  box-sizing: border-box;
  border: 1px solid #e5e5e5;
  border-radius: 4px;
}
.CloseBtn:hover {
  cursor: pointer;
}
</style>
