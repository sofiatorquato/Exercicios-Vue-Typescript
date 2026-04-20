<script setup lang="ts">
import { ref,computed } from 'vue';

const id = ref<number>(0)
const valor = ref<number>(0)

interface ListaCompra{
    id :number
    nomeProduto: string,
    precoProduto:number
}

const produto = ref<string>("")
const lista = ref<ListaCompra[]>([{ id: id.value++, nomeProduto: 'batata', precoProduto: 9.5 }]);

function adicionarLista() {
    if (produto.value.trim() !== "" && valor.value > 0) {
        lista.value.push({ id: id.value++, nomeProduto: produto.value, precoProduto: valor.value });
        produto.value = ""
        valor.value=(0)
    }
}

const totalCompra = computed(() => {
    let soma = 0;
    for (let p of lista.value) {
    soma += p.precoProduto
    }
    return soma;
})

function limparLista() {
    lista.value = []
    id.value = 0;
}
    

</script>

<template>
  <h2>Exercício 5</h2>

    <form @submit.prevent="adicionarLista">
        <input v-model="produto" type="text" placeholder="Informe a compra">
        <input v-model="valor" step="any" type="number" placeholder="Informe o preço">
        <button>Adicionar</button>
    </form>
    <ul>
        <li v-for="compra in lista" :key="compra.id">
            {{ compra.nomeProduto }} - R${{ compra.precoProduto }}
        </li>
    </ul>
    <p>Valor total: {{totalCompra}}</p>
    <button @click="limparLista">Limpar Lista</button>

</template>
