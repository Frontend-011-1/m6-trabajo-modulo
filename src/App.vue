<script>
export default {
  data() {
    return {
      contador: 0,
    }
  },
  methods: {
    incrementar() {
      this.contador++
    }
  }
}
</script>

<template>
  <h1>{{ contador }}</h1>
  <button @click="incrementar">Incrementar</button>
</template>

<style scoped></style>
