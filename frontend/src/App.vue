<script lang="ts" setup>
import CloseBtn from "./components/CloseBtn.vue";
import HelloWorld from "./components/HelloWorld.vue";
</script>

<template>
  <div class="RootWindow">
    <img id="logo" alt="Wails logo" src="./assets/images/logo-universal.png" />

    <HelloWorld />
    <CloseBtn />
  </div>
</template>

<style>
.RootWindow {
  width: 100%;
  height: 100%;
  position: relative;
}

#logo {
  display: block;
  width: 50%;
  height: 50%;
  margin: auto;
  padding: 10% 0 0;
  background-position: center;
  background-repeat: no-repeat;
  background-size: 100% 100%;
  background-origin: content-box;
}
</style>
