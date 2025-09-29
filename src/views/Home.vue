<script setup lang="ts">
import { reactive, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import { useWebSocket } from  '../hooks/'
const router = useRouter()

function handleMessage(e) {
  try {
    // 检查e.data的类型
    if (typeof e.data === 'string') {
      // 如果是字符串，尝试直接解析
      const _msgData = JSON.parse(e.data)
      state.msgList.push(_msgData)
    } else if (e.data instanceof Blob) {
      // 如果是Blob对象，读取其内容
      const reader = new FileReader()
      reader.onload = (event) => {
        if (event.target?.result) {
          const _msgData = JSON.parse(event.target.result.toString())
          state.msgList.push(_msgData)
        }
      }
      reader.readAsText(e.data)
    }
  } catch (error) {
    console.error('解析WebSocket消息失败:', error)
    console.error('接收到的数据:', e.data)
  }
}

const ws =useWebSocket(handleMessage)

let username = ''
const state = reactive({
  msgList: [] as Array<{
    id: number
    user: string
    dateTime: number
    msg: string
  }>,
  msg: ''
})

onMounted(() => {
  username = localStorage.getItem('username') || ''
  if (!username) {
    router.push('/login')
  }
})

const handleSendBtnClick = () => {
  const _msg = state.msg.trim()
  if (!_msg) {
    return
  }
  ws.send(JSON.stringify({
    id: new Date().getTime(),
    user: username,
    dateTime: new Date().getTime(),
    msg: state.msg
  }))
  // 清空输入框
  state.msg = ''
}
</script>

<template>
  <div class="chat-room">
    <ul>
      <li v-for="item of state.msgList" :key="item.id">
        <p>
          <span class="username">{{ item.user }}</span>
          <span class="time">{{ new Date(item.dateTime).toLocaleString() }}</span>
        </p>
        <p class="message">消息：{{ item.msg }}</p>
      </li>
    </ul>
    <div class="input-area">
      <input
          type="text"
          placeholder="请输入消息"
          v-model="state.msg"
      />
      <button @click="handleSendBtnClick">发送</button>
    </div>
  </div>
</template>

<style scoped>
.chat-room {
  max-width: 600px;
  margin: 20px auto;
  padding: 0 10px;
}
ul {
  list-style: none;
  border: 1px solid #eee;
  border-radius: 4px;
  min-height: 300px;
  margin-bottom: 20px;
  padding: 10px;
}
li {
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px dashed #eee;
}
.time {
  color: #999;
  margin-left: 10px;
  font-size: 0.8em;
}
.input-area {
  display: flex;
  gap: 10px;
}
input {
  flex: 1;
  padding: 8px;
}
button {
  padding: 8px 16px;
  cursor: pointer;
}
</style>
