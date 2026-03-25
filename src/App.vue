<script setup>
import Libro from './components/Libro.vue';
import libros from '@/data/libros.json'

</script>

<template>
  <main class="container my-4">
    <div class="row row-cols-md-4 g-2" v-if="libros.length">
      <div class="col" v-for="libro in libros" :key="libro[0].id">
        <Libro />
      </div>
    </div>
    <div v-else>
      <h2>No hay libros disponibles</h2>
      <h3>😞</h3>
    </div>
  </main>
</template>

<style scoped></style>
