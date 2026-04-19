<script setup lang="ts">
import { ref } from 'vue';

interface Tarefa {
    id: number
    text:string
} 

const id=ref<number>(0)
const input = ref<string>("")
const lista = ref<Tarefa[]>([])



function adicionarTarefa() {
    if(input.value.trim()!=="")
    lista.value.push({
        id: id.value++,
        text:input.value
    })
    input.value=""
}

function removerTarefa(id:number) {
     lista.value=lista.value.filter((f)=>f.id!==id)

    
}

</script>

<template>
    <h2>Exercício 2</h2>
    <form @submit.prevent>
        <input v-model="input" type="text" placeholder="Digite aqui..." required>
        <button @click="adicionarTarefa">Adicionar</button>
    </form>

  <ul>
        <li v-for="tarefa in lista" :key="tarefa.id">{{tarefa.text }} <button @click="removerTarefa(tarefa.id)">X</button></li>
    </ul>
    <hr>
   
</template>

<style scoped>

</style>