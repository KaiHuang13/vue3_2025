<template>
  <table>
    <thead>
      <tr>
        <th>品項</th>
        <th>描述</th>
        <th>價格</th>
        <th>庫存</th>
        <th>編輯</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, key) in menu" :key="key">
        <td>
          <template v-if="isEditing(item.id)">
            <input type="text" v-model="item.product" />
          </template>
          <template v-else>
            {{ item.product }}
          </template>
          <!-- v-if判斷isEditing是否為true，true顯示input、false顯示產品 -->
        </td>
        <td>
          <small>{{ item.description }}</small>
        </td>
        <td>{{ item.price }}</td>
        <td>
          <button @click="decrementInventory(item.id - 1)" v-bind:disabled="item.inventory < 1">
            -
          </button>
          {{ item.inventory }}
          <button @click="incrementInventory(item.id - 1)">+</button>
        </td>
        <td>
          <button @click="toggleEdit(item.id)">
            {{ isEditing(item.id) ? '儲存' : '編輯' }}
          </button>
          <!-- 編輯按鈕，並透過isEditing判斷是否在編輯中，true則顯示儲存、false顯示編輯 -->
        </td>
      </tr>
    </tbody>
  </table>
</template>

<script setup>
import { ref } from 'vue'

const menu = ref([
  { id: 1, product: '珍珠奶茶', description: '香濃奶茶配上Q彈珍珠', price: 50, inventory: 20 },
  { id: 2, product: '冬瓜檸檬', description: '清新冬瓜配上新鮮檸檬', price: 45, inventory: 18 },
  { id: 3, product: '翡翠檸檬', description: '綠茶與檸檬的完美結合', price: 55, inventory: 34 },
  { id: 4, product: '四季春茶', description: '香醇四季春茶，回甘無比', price: 45, inventory: 10 },
  { id: 5, product: '阿薩姆奶茶', description: '阿薩姆紅茶搭配香醇鮮奶', price: 50, inventory: 25 },
  { id: 6, product: '檸檬冰茶', description: '檸檬與冰茶的清新組合', price: 45, inventory: 18 },
  { id: 7, product: '芒果綠茶', description: '芒果與綠茶的獨特風味', price: 55, inventory: 20 },
  { id: 8, product: '抹茶拿鐵', description: '抹茶與鮮奶的絕配', price: 60, inventory: 20 },
])

const editingId = ref()
//記錄正在編輯中的產品id

function isEditing(id) {
  return editingId.value === id
}
//判斷產品是否在編輯中

function toggleEdit(id) {
  if (editingId.value === id) {
    editingId.value = 0
  } else {
    editingId.value = id
  }
}
//切換編輯狀態

function incrementInventory(item) {
  menu.value[item].inventory += 1
}
//增加庫存
function decrementInventory(item) {
  if (menu.value[item].inventory > 0) menu.value[item].inventory -= 1
}
//減少庫存，且最低不會少於0
</script>

<style scoped>
table {
  border-collapse: collapse;
  font-size: 18px;
  /* width: 100%; */
  /* table-layout: fixed; */
}
table th,
td {
  padding: 12px;
  border-top: 1px solid #ccc;
  text-align: left;
}
td input {
  font-size: 18px;
  width: 100%;
}
</style>
