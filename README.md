# 🚀 Primeiros Passos com Vue 3 + TypeScript

Este repositório contém os exercícios iniciais desenvolvidos para praticar a sintaxe da **Composition API** e os fundamentos do **TypeScript** no ecossistema Vue.

## 🛠️ Tecnologias
* **Vue 3**
* **TypeScript**
* **Vite**

---

## 📝 Exercícios Realizados

### 1. Contador Controlado 🔢
**Conceitos:** `ref`, `v-on (@click)`, `v-bind (:disabled)` e Condicionais.
* **Descrição:** Um contador interativo com travas de segurança.
* **Regras de Negócio:**
    * Incrementar e decrementar valores.
    * Impedir números negativos (botão desabilitado via binding).
    * Alerta visual ao atingir o limite máximo de 10 unidades.

### 2. Lista de Tarefas (To-Do) 📝
**Conceitos:** `v-model`, `v-for` e Interfaces TypeScript.
* **Descrição:** Gerenciador de tarefas simples com tipagem estruturada.
* **Regras de Negócio:**
    * Uso de `interface` para definir o contrato do objeto `Tarefa` (id e texto).
    * Adição dinâmica de itens e renderização de listas.
    * Remoção de itens específicos da lista.
    * Limpeza automática de campos após a ação do usuário.

### 3. Conversor de Temperatura 🌡️
**Conceitos:** `computed properties` e `v-model` bi-direcional.
* **Descrição:** Utilitário para conversão de escalas térmicas em tempo real.
* **Regras de Negócio:**
    * Entrada de dados em Celsius.
    * Cálculo reativo para Fahrenheit utilizando a fórmula: $F = C \times 1.8 + 32$.
    * Atualização instantânea da interface sem necessidade de botões de disparo.

---

## 🚀 Como Executar

1. **Instalar dependências:**
   ```bash
   npm install
