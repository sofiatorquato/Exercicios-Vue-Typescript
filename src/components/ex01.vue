<script setup lang="ts">
import { ref } from 'vue';

const count = ref<number>(0)

function aumentar() {
    if (count.value >= 0 && count.value < 10) {
        count.value++

    }
}
function diminuir() {
    if (count.value <= 10 && count.value > 0) {
        count.value--

    }
    }
 
</script>

<template>

    <h2>Exercicio 1</h2>
    <span>Contador: {{ count }} </span>
    <br>
    <button @click="diminuir" :disabled="count===0">Diminuir</button>
    <button @click="aumentar" :disabled="count===10">Aumentar</button>
    <span v-if="count===10">Limite máximo atingido</span>
    <hr>

</template>