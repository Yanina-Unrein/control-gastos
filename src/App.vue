<template>
  <Suspense>
    <template #default>
        <Home />
    </template>
    <template #fallback>
      <SplashScreen />
    </template>
  </Suspense>
</template>

<script setup>
import SplashScreen from './components/SplashScreen.vue';
import { defineAsyncComponent } from 'vue';

const Home = defineAsyncComponent(() => import('./components/Home.vue'));
</script>


<style scoped>
  .app {
    min-height: 100vh;
    margin: 0;
  }
</style>
