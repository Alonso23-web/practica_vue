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
    <div class="container">
      <h1>Formulario de contacto</h1>
      <form class="mt-4">
        <div class="mb-3">
          <label for="name" class="form-label">Nombre</label>
          <input
            type="text"
            class="form-control"
            id="name"
            placeholder="Tu nombre"
          />
        </div>
        <div class="mb-3">
          <label for="email" class="form-label">Correo Electrónico</label>
          <input
            type="email"
            class="form-control"
            id="email"
            placeholder="tu@email.com"
          />
        </div>
        <div class="mb-3">
          <label for="message" class="form-label">Mensaje</label>
          <textarea
            class="form-control"
            id="message"
            rows="3"
            placeholder="Tu mensaje"
          ></textarea>
        </div>
        <button type="submit" class="btn btn-primary">Enviar</button>
      </form>
    </div>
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
