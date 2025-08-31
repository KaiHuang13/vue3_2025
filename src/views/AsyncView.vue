<template>
  <h1>Async</h1>
</template>

<script setup>
//Async Await使用前提，必須搭配 Promise
// 1. setTimeout -> callback
// 2. jquery AJAX -> callback
// 3. fetch API -> Promise
// 4. axios -> Promise

import axios from 'axios'

console.log(axios)
//方法： get, post, put, delete, patch

// 1.Promise 2.當依序運行時
// axios
//   .get('https://randomuser.me/api/')
//   .then((response) => {
//     console.log(1, response)
//     return axios.get('https://randomuser.me/api/') //第二次發出的請求
//   })
//   .then((response) => {
//     console.log(2, response)
//   })
//   .catch((error) => {
//     console.log(error.message)
//   })

// async、await練習
async function getData() {
  //async 與 awwit 要一起搭配使用
  console.log('getData')
  //定義要取得什麼資料、執行什麼方法
  // console.log(1)
  const response = await axios.get('https://randomuser.me/api/') //Promise，非同步事件
  // console.log(2)

  console.log(response) //await會逐行執行

  try {
    //這個結構是必要的
    //正確的執行流程
    const response2 = await axios.get('https://randomuser.me/api/')
    console.log(response2)
  } catch (error) {
    //錯誤的執行流程
    console.log(error)
  }
}
getData()
</script>
