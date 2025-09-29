<script setup lang="ts">
import { useRouter } from 'vue-router'
import { ref ,onMounted } from 'vue'

const router = useRouter()
const username = ref('')

onMounted(()=>{
 username.value = localStorage.getItem('username') || ''
  if(username.value){
    router.push('/')
  }
})

const handleEnterBtnClick = () =>{
  const _Username = username.value.trim();
  if(!_Username){
    alert('请输入用户名')
    return;
  }
  if(_Username){
    localStorage.setItem('username',_Username)
    username.value = ''
    router.push('/')
}}
</script>

<template>
<div>
  <input type="text" placeholder="请输入用户名" v-model="username" />
  <button @click="handleEnterBtnClick">进入聊天室</button>
</div>
</template>

<style scoped>

</style>
