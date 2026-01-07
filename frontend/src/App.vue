<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'

interface Product {
  id?: number;
  name: string;
  price: number;
  stock: number;
}

const products = ref<Product[]>([])
const form = ref<Product>({ name: '', price: 0, stock: 0 })

const fetchProducts = async () => {
  try {
    const res = await axios.get('http://localhost:8080/api/products')
    products.value = res.data
  } catch (error) {
    console.error("Error conectando con el backend:", error)
  }
}

const saveProduct = async () => {
  try {
    await axios.post('http://localhost:8080/api/products', form.value)
    form.value = { name: '', price: 0, stock: 0 } // Limpiar formulario
    fetchProducts() // Refrescar lista
  } catch (error) {
    alert("No se pudo guardar el producto. ¿Está el backend encendido?")
  }
}

onMounted(fetchProducts)
</script>

<template>
  <div style="padding: 40px; font-family: Arial, sans-serif;">
    <h1>🛒 Gestión de Productos</h1>

    <div style="margin-bottom: 30px; border: 1px solid #ccc; padding: 20px; border-radius: 8px;">
      <h3>Crear Nuevo Producto</h3>
      <form @submit.prevent="saveProduct">
        <input v-model="form.name" placeholder="Nombre" required style="margin-right: 10px;" />
        <input v-model.number="form.price" type="number" placeholder="Precio" required style="margin-right: 10px;" />
        <input v-model.number="form.stock" type="number" placeholder="Stock" required style="margin-right: 10px;" />
        <button type="submit" style="background: #42b983; color: white; border: none; padding: 5px 15px; cursor: pointer;">Guardar</button>
      </form>
    </div>

    <table border="1" style="width: 100%; border-collapse: collapse; text-align: left;">
      <thead>
        <tr style="background: #f4f4f4;">
          <th style="padding: 10px;">Nombre</th>
          <th style="padding: 10px;">Precio</th>
          <th style="padding: 10px;">Stock</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="p in products" :key="p.id">
          <td style="padding: 10px;">{{ p.name }}</td>
          <td style="padding: 10px;">${{ p.price }}</td>
          <td style="padding: 10px;">{{ p.stock }} unidades</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>