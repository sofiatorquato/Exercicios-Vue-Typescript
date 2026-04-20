<script setup lang="ts">
import { ref,computed } from 'vue';

const altura=ref<number>(0)
const peso = ref<number>(0)

const imc = computed<string>(() =>{
    if (altura.value > 0 && peso.value > 0) {
        const resultado = peso.value / (altura.value ** 2)
    return resultado.toFixed(2)
    }

    return "0.00"
  
})

const color = computed<string>(() => {
    const valorImc=parseFloat(imc.value)
    if (valorImc >= 18.5 && valorImc <= 24.9) return 'green';
    if (valorImc >= 25 && valorImc <= 29.9) return 'yellow';
    if (valorImc >= 30) return 'red';

    return '';
  });


</script>

<template>
    <h2>Exercício 4</h2>
  <form @submit.prevent="">
    <input v-model.number="altura" type="number" placeholder="Informe a altura..." >
    <input v-model.number="peso" type="number" placeholder="Informe o peso...">
    <span>IMC: <span :class="color">{{ imc }}</span></span>
  </form>
  <hr>
</template>

<style scoped>
.yellow{
color: yellow;
}

.green{
    color: green;
}

.red{

color: red;
}

</style>

