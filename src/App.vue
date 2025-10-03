<template>
  <div id="app">
    <CatalogoProductos />
  </div>
</template>

<script>
import CatalogoProductos from './components/CatalogoProductos.vue'

export default {
  name: 'App',
  components: {
    CatalogoProductos
  }
}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  margin: 0;
  padding: 20px;
  min-height: 100vh;
  background-color: #f5f5f5;
}
</style>
