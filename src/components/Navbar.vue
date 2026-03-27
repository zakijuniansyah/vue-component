<script setup>
defineProps({
  title: String,
});
</script>

<template>
  <div class="navbar">
    <h2>{{ title }}</h2>
  </div>
</template>

<style>
.navbar {
  background: #42b883;
  color: white;
  padding: 15px;
}
</style>
