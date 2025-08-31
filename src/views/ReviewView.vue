<template>
  <h1>Review</h1>
  <div>
    <input type="text" v-model="newName" /> {{ newName }}
    <input type="number" v-model="newNumber" /> {{ newNumber }}
    <button type="button" @click="addProduct">新增到資料集</button>
  </div>
  {{ data }}
  <table>
    <thead>
      <tr>
        <th>標題</th>
        <th>價格</th>
        <th>調整價格</th>
        <th>刪除</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="item in data" :key="item.id">
        <td>{{ item.name }}</td>
        <td>{{ item.price }}</td>
        <td><input type="number" v-model="item.price" /></td>
        <td><button type="button" @click="delItem(item.id)">刪除品項</button></td>
      </tr>
    </tbody>
  </table>
  <h2>總額：{{ sum }}</h2>
  <button type="button" id="button">這是一個按鈕</button>
</template>

<script setup>
import { onMounted, computed, ref, onUnmounted } from 'vue'

const newName = ref('')
const newNumber = ref(0)
const data = ref([])

const addProduct = () => {
  console.log('addProduce')
  data.value.push({
    id: new Date().getTime(),
    name: newName.value,
    price: newNumber.value,
  })
  newName.value = ''
  newNumber.value = 0
}

const delItem = (id) => {
  console.log('delItem', id)
  const index = data.value.findIndex((item) => item.id === id)
  console.log(index)
  data.value.splice(index, 1)
}

const sum = computed(() => {
  console.log('sum', data.value)
  //方法一
  // let tempSum = 0
  // data.value.forEach((item) => {
  //   tempSum += item.price
  // })
  // console.log(tempSum)
  //方法二
  // const tempSum = data.value.reduce((pre, item) => {
  //   console.log(pre, item)
  //   return pre + item.price //第一次為外部傳入，第二次以後為前一個的retuen值
  // }, 0)

  //方法三，直接return
  const tempSum = data.value.reduce((pre, item) => (pre += item.price), 0)

  return tempSum
})

let intervalID = 0

onMounted(() => {
  //AJAX
  setTimeout(() => {
    data.value = [
      { id: 1, name: '珍珠奶茶', price: 50 },
      { id: 2, name: '冬瓜檸檬', price: 45 },
      { id: 3, name: '翡翠檸檬', price: 55 },
      { id: 4, name: '四季春茶', price: 45 },
      { id: 5, name: '阿薩姆奶茶', price: 50 },
      { id: 6, name: '檸檬冰茶', price: 45 },
      { id: 7, name: '芒果綠茶', price: 55 },
      { id: 8, name: '抹茶拿鐵', price: 60 },
    ]
  }, 1000) //延遲1秒

  //重複觸發
  // intervalID = setInterval(() => {
  //   console.log(1)
  // }, 500)

  // const btn = document.querySelector('#button')
  // console.log('btn', btn)
})

onUnmounted(() => {
  clearInterval(intervalID)
})

//以下這個會抓不到，因為還沒渲染
// const btn = document.querySelector('#button')
// console.log('btn', btn)

//onMounted可以重複使用
onMounted(() => {
  // const btn = document.querySelector('#button')
  // console.log('btn', btn)
})
</script>

<style></style>
