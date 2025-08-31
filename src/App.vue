<script setup>
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="wrapper">
    <nav>
      <RouterLink to="/">Home</RouterLink> | <RouterLink to="/about">About</RouterLink> |
      <RouterLink to="/review">複習</RouterLink> | <RouterLink to="/async">非同步</RouterLink> |
      <RouterLink to="/todo">Todo</RouterLink> |<RouterLink to="/week1">week1</RouterLink> |
      <RouterLink to="/week2">week2</RouterLink>
    </nav>
  </div>

  <RouterView />
</template>
