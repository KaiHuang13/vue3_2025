<template>
  <h1>Todo API</h1>
  <div>
    <h2>註冊</h2>
    <input type="email" placeholder="Email" v-model="signupData.email" />
    <input type="password" placeholder="Password" v-model="signupData.password" />
    <input type="text" placeholder="nickname" v-model="signupData.nickname" />
    {{ signupData }}
    <button type="button" @click="signup">註冊</button>
    UID：{{ signupRes }}
  </div>
  <div>
    <h2>登入</h2>
    <input type="email" placeholder="Email" v-model="signinData.email" />
    <input type="password" placeholder="Password" v-model="signinData.password" />
    {{ signinData }}
    <button type="button" @click="signin">登入</button>
    token：{{ signinRes }}
  </div>
  <div>
    <h2>驗證登入：</h2>
    <div v-if="loginUser.uid">
      <p>UID：{{ loginUser.uid }}</p>
      <p>nickname：{{ loginUser.nickname }}</p>
    </div>
    <div v-else>尚未登入</div>
  </div>
</template>

<script setup>
import axios from 'axios'
import { onMounted, ref } from 'vue'
const api = 'https://todolist-api.hexschool.io'

//註冊
const signupData = ref({
  email: '',
  password: '',
  nickname: '',
})
const signupRes = ref('')

// async function signup(params) {}
// 上面寫法也可以
const signup = async () => {
  // function == 箭頭函式arrow function 是語法糖嗎？ Ans：no
  console.log(`${api}/users/sign_up`)

  try {
    const res = await axios.post(`${api}/users/sign_up`, signupData.value)
    console.log(res)
    signupRes.value = res.data.uid
  } catch (error) {
    console.log(error.response.data.message)
  }
}

//登入
const signinData = ref({
  email: '',
  password: '',
})
const signinRes = ref('')

const signin = async () => {
  try {
    const res = await axios.post(`${api}/users/sign_in`, signinData.value)
    console.log(res)

    //token應該要存放在cookie
    signinRes.value = res.data.token

    // document.cookie = `customTodoToken=${res.data.token}; expires=${new Date(res.data.exp)}; path=/`  //expire的部分有誤
    document.cookie = `customTodoToken=${res.data.token};`
  } catch (error) {
    console.log(error.response.data.message)
  }
}

//驗證登入： 1.用戶手動？ 2.自動觸發？ 2
const loginUser = ref({
  nickname: '',
  uid: '',
})
onMounted(async () => {
  const token = document.cookie.replace(
    /(?:(?:^|.*;\s*)customTodoToken\s*\=\s*([^;]*).*$)|^.*$/,
    '$1',
  )
  const res = await axios.get(`${api}/users/checkout`, {
    headers: {
      Authorization: token,
    },
  })
  console.log(res)
  loginUser.value = res.data
})
</script>
