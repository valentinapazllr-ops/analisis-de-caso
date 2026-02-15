<script setup>
import { ref } from 'vue';
import TarjetaUsuario from './components/TarjetaUsuario.vue';

const usuario = ref('Estudiante FrontTech');
const contador = ref(0);

const incrementar = () => {
  contador.value++;
};

const reiniciarContador = () => {
  contador.value = 0;
};
</script>

<template>
  <div class="container">
    <h1>Prototipo FrontTech - Lección 1</h1>
    
    <div class="card shadow">
      <div class="input-group">
        <label for="name">Editar Nombre de Usuario (Binding Bidireccional):</label>
        <input 
          id="name"
          v-model="usuario" 
          type="text" 
          placeholder="Escribe tu nombre"
        />
      </div>

      <div class="info-section">
        <p><strong>Usuario Actual:</strong> {{ usuario }} (Binding Unidireccional)</p>
        <p><strong>Contador:</strong> {{ contador }}</p>
        <button @click="incrementar" class="counter-btn">Incrementar Contador</button>
      </div>
    </div>

    <!-- Segundo Componente Reutilizable -->
    <TarjetaUsuario 
      :nombre="usuario" 
      :contador="contador" 
      @reset="reiniciarContador"
    />
  </div>
</template>

<style>
:root {
  font-family: Inter, system-ui, Avenir, Helvetica, Arial, sans-serif;
  line-height: 1.5;
  font-weight: 400;
  color: #2c3e50;
  background-color: #f4f7f6;
}

body {
  margin: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}

.container {
  max-width: 800px;
  width: 100%;
  padding: 2rem;
  text-align: center;
}

.shadow {
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  margin-bottom: 2rem;
  text-align: left;
}

.input-group {
  margin-bottom: 1.5rem;
}

.input-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

input[type="text"] {
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
}

.info-section {
  border-top: 1px solid #eee;
  padding-top: 1.5rem;
}

.counter-btn {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  font-size: 1rem;
  cursor: pointer;
  transition: transform 0.1s, background-color 0.2s;
}

.counter-btn:hover {
  background-color: #3aa876;
}

.counter-btn:active {
  transform: scale(0.95);
}

h1 {
  color: #42b983;
  margin-bottom: 2rem;
}
</style>
