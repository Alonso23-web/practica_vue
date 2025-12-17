<template>
  <div class="home">
    <div class="portada">
      <div class="container">
        <h1 class="display-4">Bienvenido a Nuestra Empresa</h1>
        <p class="lead">
          Descubre nuestras soluciones innovadoras y nuestro compromiso con la
          excelencia.
        </p>
      </div>
    </div>
    <productoVue />
    <footer class="bg-dark text-white text-center py-3 mt-5">
      <p>&copy; 2025 Nuestra Empresa. Todos los derechos reservados.</p>
      <div class="social-links mt-2">
        <a href="https://facebook.com" target="_blank" class="text-white me-3"
          >Facebook</a
        >
        <a href="https://twitter.com" target="_blank" class="text-white me-3"
          >Twitter</a
        >
        <a href="https://instagram.com" target="_blank" class="text-white me-3"
          >Instagram</a
        >
        <a href="https://linkedin.com" target="_blank" class="text-white"
          >LinkedIn</a
        >
      </div>
    </footer>
  </div>
</template>

<script>
// @ is an alias to /src
import Producto from "@/components/Producto.vue";

export default {
  name: "ProductoView",
  components: {
    productoVue: Producto,
  },
};
</script>

<style scoped>
.portada {
  background-image: url("https://www.shutterstock.com/image-vector/game-gadgets-line-concept-art-600nw-1446603509.jpg");
  background-size: cover;
  background-position: center;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
}
</style>
