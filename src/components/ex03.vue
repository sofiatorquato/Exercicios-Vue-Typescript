<script setup lang="ts">
import { ref,computed } from 'vue';

const grau = ref<number>(0)

const conversao = computed(() =>  (grau.value * 1.8 + 32).toFixed(1) )

</script>

<template>
<h2>Exercício 3</h2>

<form @submit.prevent>
    <input v-model.number="grau" type="number" placeholder="Digite a temperatura...">
    <span>{{ conversao }}</span>

</form>
    

</template>

<style scoped>

</style>