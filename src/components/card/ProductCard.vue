<script lang="ts">
import { defineComponent, type PropType } from 'vue'
import { ProductModel } from '../../model/product.model'

export default defineComponent({
  name: 'ProductCard',
  props: {
    product: {
      type: Object as PropType<ProductModel>,
      required: true,
    },
  },
  methods: {
    handleAddToCart() {
      this.$emit('add-to-cart', this.product, 1)
    },
  },
})
</script>

<template>
  <article>
    <h3>{{ product.name }}</h3>
    <p>Category: {{ product.category.title }}</p>
    <p>Description: {{ product.description }}</p>
    <p>Price: $ {{ product.getPriceWithDiscount().toFixed(2) }}</p>
    <button @click="handleAddToCart">Add to Cart</button>
  </article>
</template>

<style scoped>
article {
  border: 1px solid #ccc;
  padding: 16px;
  margin-bottom: 16px;
  border-radius: 8px;
}
</style>
