<script lang="ts">
import { defineComponent } from 'vue'
import { ProductModel } from './model/product.model'
import { CategoryModel } from './model/category.model'
import { CartModel } from './model/cart.model'
import ProductCard from './components/card/ProductCard.vue'

export default defineComponent({
  name: 'App',
  components: {
    ProductCard,
  },
  data() {
    const categoryElectronics = new CategoryModel(1, 'Electronics')
    const categoryComputers = new CategoryModel(2, 'Computers')

    return {
      products: [
        new ProductModel(
          1,
          'Xiaomi 13 Pro',
          'High performance smartphone',
          2000,
          categoryElectronics,
          0.02,
        ),
        new ProductModel(
          2,
          'Acer Nitro 5',
          'Gamer notebook, RTX3050, 512GB SSD',
          3500,
          categoryComputers,
          0.1,
        ),
      ] as ProductModel[],
      cart: new CartModel(),
    }
  },
  methods: {
    onAddToCart(product: ProductModel, quantity: number) {
      console.log(`Processing addition of ${quantity} unit(s) of ${product.name} to cart.`)
      this.cart.addItem(product, quantity)
    },
    onRemoveUnit(productId: number) {
      this.cart.removeUnit(productId)
    },
    onRemoveItem(productId: number) {
      this.cart.removeItem(productId)
    },
  },
})
</script>

<template>
  <main>
    <section>
      <h2>Products List</h2>
      <div v-for="product in products" :key="product.id">
        <ProductCard :product="product" @add-to-cart="onAddToCart" />
      </div>
    </section>

    <hr />

    <section>
      <h2>Cart Details</h2>
      <div v-if="cart.items.length === 0">
        <p>Your cart is empty.</p>
      </div>
      <div v-for="cartItem in cart.items" :key="cartItem.product.id">
        <h4>{{ cartItem.product.name }}</h4>
        <p>Quantity: {{ cartItem.quantity }}</p>
        <button @click="onRemoveUnit(cartItem.product.id)">Remove 1 Unit</button>
        <button @click="onRemoveItem(cartItem.product.id)">Remove All</button>
      </div>

      <div v-if="cart.items.length > 0">
        <p><strong>Total Items:</strong> {{ cart.getTotalItems() }}</p>
        <p><strong>Final Price:</strong> $ {{ cart.getFinalPrice().toFixed(2) }}</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
main {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}
</style>
