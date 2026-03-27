<script setup>
import { defineEmits, defineProps } from "vue";

defineProps({
  text: String,
});

const emit = defineEmits(["deleteTodo"]);

function handleDelete() {
  emit("deleteTodo");
}
</script>

<template>
  <div class="todo-item">
    <p>{{ text }}</p>
    <button @click="handleDelete">Hapus</button>
  </div>
</template>

<style>
.todo-item {
  background: #f3f3f3;
  padding: 10px;
  margin: 5px 0;
  border-radius: 8px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

button {
  background: #ff4d4f;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}
</style>
