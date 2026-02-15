<template>
  <div class="tarjeta-usuario">
    <h3>Detalles del Usuario</h3>
    <p><strong>Nombre:</strong> {{ nombre }}</p>
    <p><strong>Clicks:</strong> {{ contador }}</p>
    <button @click="$emit('reset')" class="reset-btn">Reiniciar Contador</button>
  </div>
</template>

<script setup>
defineProps({
  nombre: {
    type: String,
    required: true
  },
  contador: {
    type: Number,
    required: true
  }
});

defineEmits(['reset']);
</script>

<style scoped>
.tarjeta-usuario {
  border: 1px solid #42b983;
  padding: 1rem;
  margin-top: 2rem;
  border-radius: 8px;
  background-color: #f9f9f9;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  max-width: 300px;
}

h3 {
  margin-top: 0;
  color: #2c3e50;
}

.reset-btn {
  background-color: #e74c3c;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.reset-btn:hover {
  background-color: #c0392b;
}
</style>
