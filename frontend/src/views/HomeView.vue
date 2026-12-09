<script setup>
import { onMounted, ref } from 'vue'
import http from '@/api/http'

const serverStatus = ref('확인 중...')

onMounted(async () => {
  try {
    const { data } = await http.get('/health')
    serverStatus.value = data.data
  } catch {
    serverStatus.value = '백엔드 서버에 연결할 수 없습니다.'
  }
})
</script>

<template>
  <main>
    <h1>Housing AI</h1>
    <p>백엔드 상태: {{ serverStatus }}</p>
  </main>
</template>
