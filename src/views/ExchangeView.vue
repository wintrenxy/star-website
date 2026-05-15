<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Reply {
  nickname: string
  content: string
  createdAt: string
}

interface Message {
  _id: string
  nickname: string
  content: string
  createdAt: string
  likes: number
  replies: Reply[]
}

const messages = ref<Message[]>([])
const newNickname = ref('')
const newContent = ref('')
const replyContent = ref('')
const replyNickname = ref('')
const showReplyForm = ref<string | null>(null)

// 获取所有留言
const fetchMessages = async () => {
  try {
    const response = await fetch('http://localhost:3000/messages')
    messages.value = await response.json()
  } catch (error) {
    console.error('获取留言失败:', error)
  }
}

// 发布新留言
const postMessage = async () => {
  if (!newNickname.value.trim() || !newContent.value.trim()) return

  try {
    const response = await fetch('http://localhost:3000/messages', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        nickname: newNickname.value,
        content: newContent.value
      })
    })
    if (response.ok) {
      newNickname.value = ''
      newContent.value = ''
      fetchMessages()
    }
  } catch (error) {
    console.error('发布留言失败:', error)
  }
}

// 点赞留言
const likeMessage = async (id: string) => {
  try {
    await fetch(`http://localhost:3000/messages/${id}/like`, { method: 'POST' })
    fetchMessages()
  } catch (error) {
    console.error('点赞失败:', error)
  }
}

// 回复留言
const replyToMessage = async (id: string) => {
  if (!replyNickname.value.trim() || !replyContent.value.trim()) return

  try {
    const response = await fetch(`http://localhost:3000/messages/${id}/reply`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        nickname: replyNickname.value,
        content: replyContent.value
      })
    })
    if (response.ok) {
      replyNickname.value = ''
      replyContent.value = ''
      showReplyForm.value = null
      fetchMessages()
    }
  } catch (error) {
    console.error('回复失败:', error)
  }
}

onMounted(fetchMessages)
</script>

<template>
  <main class="page-shell">
    <section class="page-header">
      <span class="page-tag">交流树</span>
      <h1>分享与温暖互助</h1>
      <p>这里是志愿者与家长分享经验的交流区，记录每一次真实的陪伴与成长。</p>
    </section>

    <!-- 发布新留言 -->
    <section class="post-form">
      <div class="form-card">
        <input v-model="newNickname" placeholder="您的昵称" class="form-input" />
        <textarea v-model="newContent" placeholder="分享您的经验或感受..." class="form-textarea"></textarea>
        <button @click="postMessage" class="btn btn-primary">发布留言</button>
      </div>
    </section>

    <!-- 留言列表 -->
    <div class="exchange-grid">
      <article v-for="message in messages" :key="message._id" class="exchange-card">
        <div class="exchange-meta">
          <span class="exchange-author">{{ message.nickname }}</span>
          <span class="exchange-time">{{ new Date(message.createdAt).toLocaleString() }}</span>
        </div>
        <p>{{ message.content }}</p>
        <div class="card-actions">
          <button @click="likeMessage(message._id)" class="action-btn">👍 {{ message.likes }}</button>
          <button @click="showReplyForm = showReplyForm === message._id ? null : message._id" class="action-btn">💬 回复</button>
        </div>

        <!-- 回复表单 -->
        <div v-if="showReplyForm === message._id" class="reply-form">
          <input v-model="replyNickname" placeholder="您的昵称" class="form-input" />
          <textarea v-model="replyContent" placeholder="写下您的回复..." class="form-textarea"></textarea>
          <button @click="replyToMessage(message._id)" class="btn btn-secondary">提交回复</button>
        </div>

        <!-- 回复列表 -->
        <div v-if="message.replies.length" class="replies">
          <div v-for="reply in message.replies" :key="reply.createdAt" class="reply-item">
            <div class="reply-meta">
              <span class="reply-author">{{ reply.nickname }}</span>
              <span class="reply-time">{{ new Date(reply.createdAt).toLocaleString() }}</span>
            </div>
            <p>{{ reply.content }}</p>
          </div>
        </div>
      </article>
    </div>
  </main>
</template>

<style scoped>
.page-shell {
  width: 100%;
  min-height: 80vh;
  padding: 2rem 1rem 3rem;
}

.page-header {
  margin-bottom: 2rem;
  position: relative;
}

.page-header::before {
  content: '';
  position: absolute;
  left: 0;
  top: 1rem;
  width: 22px;
  height: 16px;
  border-radius: 0.35rem 0.35rem 0.45rem 0.35rem;
  background: rgba(236, 213, 255, 0.45);
  pointer-events: none;
}

.page-tag {
  display: inline-flex;
  padding: 0.65rem 1rem;
  border-radius: 999px;
  background: #f7e9ff;
  color: #7a4fa3;
  font-weight: 700;
  margin-bottom: 1rem;
}

.page-header h1 {
  margin: 0 0 0.9rem;
  font-size: clamp(2rem, 2.7vw, 2.4rem);
  color: #4c2c75;
}

.page-header p {
  max-width: 720px;
  color: #736281;
  line-height: 1.85;
}

.post-form {
  margin-bottom: 2rem;
}

.form-card {
  padding: 1.5rem;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(197, 163, 231, 0.28);
  box-shadow: 0 18px 36px rgba(150, 100, 205, 0.08);
}

.form-input,
.form-textarea {
  width: 100%;
  padding: 0.75rem;
  border: 1px solid rgba(197, 163, 231, 0.28);
  border-radius: 0.5rem;
  margin-bottom: 1rem;
  font-family: inherit;
}

.form-textarea {
  min-height: 100px;
  resize: vertical;
}

.btn {
  padding: 0.75rem 1.5rem;
  border-radius: 999px;
  border: none;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: #7d4cb9;
  color: #fff;
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.95);
  color: #5a3d85;
  border: 1px solid rgba(124, 73, 170, 0.24);
}

.exchange-grid {
  display: grid;
  gap: 1.2rem;
}

.exchange-card {
  padding: 1.5rem;
  position: relative;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(197, 163, 231, 0.28);
  box-shadow: 0 18px 36px rgba(150, 100, 205, 0.08);
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.exchange-card:hover {
  border-color: rgba(170, 136, 214, 0.4);
}

.exchange-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  color: #8f78aa;
  font-size: 0.95rem;
}

.exchange-author {
  font-weight: 700;
}

.card-actions {
  display: flex;
  gap: 1rem;
  margin-top: 1rem;
}

.action-btn {
  background: none;
  border: none;
  color: #7a4fa3;
  cursor: pointer;
  font-size: 0.9rem;
  padding: 0.5rem;
  border-radius: 0.5rem;
  transition: background 0.2s ease;
}

.action-btn:hover {
  background: rgba(197, 163, 231, 0.1);
}

.reply-form {
  margin-top: 1rem;
  padding: 1rem;
  background: rgba(247, 231, 255, 0.5);
  border-radius: 1rem;
}

.replies {
  margin-top: 1rem;
  border-left: 2px solid rgba(197, 163, 231, 0.3);
  padding-left: 1rem;
}

.reply-item {
  margin-bottom: 1rem;
  padding: 0.75rem;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 0.5rem;
}

.reply-meta {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  margin-bottom: 0.5rem;
  color: #8f78aa;
  font-size: 0.85rem;
}

.reply-author {
  font-weight: 700;
}

  .exchange-card::before {
    content: '';
    position: absolute;
    top: 1.2rem;
    right: 1.4rem;
    width: 16px;
    height: 12px;
    border-radius: 0.25rem 0.25rem 0.4rem 0.25rem;
    background: rgba(237, 212, 255, 0.6);
    pointer-events: none;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
  color: #8f78aa;
  font-size: 0.95rem;
}

.exchange-author {
  font-weight: 700;
}

.exchange-card p {
  margin: 0;
  color: #655180;
  line-height: 1.85;
}
</style>
