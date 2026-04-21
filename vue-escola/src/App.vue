<template>
  <div>
    <h1>Loja Virtual VUEX</h1>

    <button @click="adicionarProduto">
      Adicione o produto
    </button>

    <h2>Itens no Carrinho: {{ total }}</h2>
  </div>
</template>

<script>
export default {
  computed: {
    total() {
      return this.$store.getters.cartItemCount
    }
  },

  methods: {
    adicionarProduto() {
      const produto = {
        id: 1,
        nome: "Notebook"
      }

      this.$store.dispatch('addToCart', produto)
    }
  }
}
</script>