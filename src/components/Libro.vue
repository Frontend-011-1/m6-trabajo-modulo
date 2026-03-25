<script setup>
import { computed } from 'vue'

const libro = {
  id: 14136028,
  title: "Harry Potter and the sorcerer's stone",
  image: "https://covers.openlibrary.org/b/id/8345853-M.jpg",
  price: 29.99,
  stock: 12,
  authors: [
    {
      id: 14136020,
      name: "J. K. Rowling"
    }
  ],
  rating: {
    average: 0.8939999938011169
  }
}

const mensajeStock = computed(() => libro.stock ? `Hay ${libro.stock} libros en stock` : 'No hay libros en stock') 
</script>

<template>
  <div class="card">
    <img :src="libro.image" class="card-img-top" :alt="`Imagen del libro ${libro.title}`" v-if="libro.image">
    <div class="card-body">
      <h5 class="card-title">{{ libro.title }}</h5>
      <p class="card-text">{{ libro.price }}</p>
      <p class="small">{{ mensajeStock }}</p>
      <a href="#" class="btn btn-primary">Ver detalle</a>
    </div>
  </div>
</template>

<style scoped></style>