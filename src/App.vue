<script setup>
import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <!-- <HelloWorld /> -->
     <nav>
    <router-link to="/">Home</router-link> |
    <router-link to="/institute">Institute</router-link>
  </nav>
   <router-view />
</template>
