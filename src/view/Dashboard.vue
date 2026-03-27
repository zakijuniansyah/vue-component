<script setup>
import ProductCard from "../components/productCard.vue";
import TodoItem from "../components/TodoItem.vue";
import { reactive } from "vue";

const todos = reactive([
  { id: 1, text: "Belajar Vue Props" },
  { id: 2, text: "Bikin Portfolio" },
  { id: 3, text: "Apply Magang 🔥" },
]);

const products = [
  {
    id: 1,
    title: "Donuts Pink",
    price: 25000,
    image: "https://via.placeholder.com/150",
  },
  {
    id: 2,
    title: "Donuts Coklat",
    price: 30000,
    image: "https://via.placeholder.com/150",
  },
  {
    id: 3,
    title: "Donuts Keju",
    price: 35000,
    image: "https://via.placeholder.com/150",
  },
];

function deleteTodo(index) {
  todos.splice(index, 1);
}
</script>

<template>
  <div>
    <h2>Todo List</h2>
    <TodoItem
      v-for="(todo, index) in todos"
      :key="todo.id"
      :text="todo.text"
      @deleteTodo="deleteTodo(index)"
    />
    <ProductCard
      v-for="product in products"
      :key="product.id"
      :title="product.title"
      :price="product.price"
      :image="product.image"
    />
  </div>
</template>

<style>
.products-grid {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
}
</style>
