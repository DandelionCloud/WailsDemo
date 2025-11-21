<script setup lang="ts">
const props = defineProps(['open'])
const emit = defineEmits(['update:open'])
</script>

<template>
  <div class="childBox">
    <button @click="emit('update:open', !open)">
      点击我
    </button>
    <div v-if="open">
      我是子组件的内容
    </div>
  </div>
</template>

<style scoped>
</style>