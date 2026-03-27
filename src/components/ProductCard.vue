<script setup>
defineProps({
  title: String,
  price: Number,
  image: String,
});
</script>

<template>
  <div class="product-card">
    <img :src="image" alt="Product Image" />
    <h3>{{ title }}</h3>
    <p>Rp. {{ price.toLocaleString() }}</p>
    <button>Buy Now</button>
  </div>
</template>

<style>
.product-card {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 15px;
  width: 200px;
  text-align: center;
  transition: box-shadow 0.3s;
}

.product-card:hover {
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
}

.product-card img {
  width: 100%;
  height: 120px;
  object-fit: cover;
  border-radius: 8px;
}

button {
  margin-top: 10px;
  background: #42b883;
  color: white;
  border: none;
  padding: 5px 10px;
  border-radius: 5px;
  cursor: pointer;
}
</style>
