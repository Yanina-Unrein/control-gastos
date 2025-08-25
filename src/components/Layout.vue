<template>
  <div class="header">
    <slot name="header"></slot>
  </div>
    <div class="resume">
        <slot name="resume"></slot> 
    </div>
    <div class="movements">
        <div class="head" @click="showMovements = !showMovements">
            <div class="grip"></div>
        </div>
    <div class="body" v-show="showMovements">
            <slot name="movements"></slot>
        </div>
    </div>
</template>

<script setup>
    import { ref } from "vue";
    const showMovements = ref(false);
</script>

<style scoped>
.header,
.resume,
.movements {
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 14px 0;
  box-sizing: border-box;
  overflow: hidden;
  
}

.header {
  position: fixed;
  width: 100%;
}

.resume {
  min-height: 100vh;
  width: 100%;
}

.movements {
z-index: 10; /* para que quede sobre todo */
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  flex-direction: column;
  width: 100%;
  background-color: white;
  box-shadow: 0 -8px 16px #e5e5e5;
  border-radius: 24px 24px 0 0;;
  overflow: hidden;
}

.movements .head {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 24px;
  width: 100%;
  box-sizing: border-box;
}

.movements .body {
  height: 75vh;
  width: 100%;
  overflow-y: auto;
}

.movements .head .grip {
  width: 120px;
  height: 8px;
  background-color: #e5e5e5;
  border-radius: 4px;
}
</style>