<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <nav class="box-border flex justify-center">
    <h1 class="flex-1 mt-2 m-5">Code Sleam</h1>

    <div class="flex-none mt-2">
      <a href="" class="m-2">Buscar Empleo</a>
      <a href="" class="m-2">Publicar Empleo</a>
    </div>

    <div class="flex-none">
      <button class="m-2 rounded-lg bg-sky-600 p-1.5 text-white font-bold" >Iniciar Sesion</button>
      <button class="m-2 rounded-lg bg-sky-200 p-1.5 text-sky-500 font-bold">Registrate</button>
    </div>
  </nav>
</template>

<style scoped>
</style>
