<script setup>
import { ref, computed } from "vue";

const produtos = ref([]);

const produto = ref({
  nome: "",
  preco: 0,
  quantidade: 0
});

const total = ref(0)

const mensagem = computed(() => {
  const quant = produtos.value.length
  if (quant <= 0)
    return "Insira um novo produto!"
  else if (quant === 1)
    return "Há um produto cadastrado!"
  else
    return `Há ${quant} produtos cadastrados!`
});

const salvar = () => {
  const { nome, preco, quantidade } = produto.value

  produtos.value.push({
    nome,
    preco,
    quantidade
  })

  total.value += preco * quantidade

  // limpa o formulário
  produto.value = {
    nome: "",
    preco: 0,
    quantidade: 0
  }
};
</script>

<template>
  <main>
    <p>{{ mensagem }}</p>

    <input type="text" v-model="produto.nome" placeholder="Nome"/>
    <input type="number" v-model="produto.preco" placeholder="Preço"/>
    <input type="number" v-model="produto.quantidade" placeholder="Quantidade"/>

    <button @click="salvar">Salvar</button>

    <ul>
      <li v-for="(p, i) in produtos" :key="i">
        {{ p.nome }} — {{ p.quantidade }} un — R$ {{ p.preco.toFixed(2) }}
      </li>
    </ul>

    <p>Total: R$ {{ total.toFixed(2) }}</p>
  </main>
</template>


<style scoped>
/* Layout geral */
main {
  max-width: 480px;
  margin: 2rem auto;
  padding: 1.5rem;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.08);
  font-family: system-ui, sans-serif;
}

/* Inputs */
input {
  width: 100%;
  padding: 0.7rem 0.9rem;
  margin-bottom: 1rem;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.2s, background 0.2s;
}

/* Placeholder estilizado */
input::placeholder {
  color: #999;
  opacity: 1; /* garante que apareça em todos os navegadores */
}

/* Foco */
input:focus {
  border-color: #42b883;
  background: #f3fdf8;
  outline: none;
}

/* Inputs numéricos */
input[type="number"] {
  appearance: textfield; /* remove setinhas no Chrome */
}

input[type="number"]::-webkit-outer-spin-button,
input[type="number"]::-webkit-inner-spin-button {
  appearance: none;
}

/* Botão */
button {
  width: 100%;
  padding: 0.8rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.2s;
}

button:hover {
  background: #369f6f;
}

/* Lista */
ul {
  margin-top: 1.5rem;
  padding-left: 1rem;
}

li {
  color: #000;
  margin-bottom: 0.5rem;
  padding: 0.5rem;
  background: #f7f7f7;
  border-radius: 6px;
}

/* Total */
p {
  color: #000;
  margin-top: 1rem;
  font-weight: 600;
  text-align: center;
}
</style>
