<script setup lang="ts">
const practiceTimeline = [
  {
    date: '2024.07.05',
    place: '青岛星光之家',
    title: '陪伴绘本时间',
    description: '通过手工和绘本，让孩子们在颜色与故事里找到安全感。',
  },
  {
    date: '2024.07.12',
    place: '海滨儿童之家',
    title: '趣味感统游戏',
    description: '“阳光雨伞”环节帮助家长与志愿者学习观察孩子情绪。',
  },
  {
    date: '2024.07.20',
    place: '青岛星梦课堂',
    title: '亲子手工角',
    description: '手指画与贴纸画让孩子们表达心情，志愿者记录温暖瞬间。',
  },
]
</script>

<template>
  <main class="page-shell">
    <section class="page-header">
      <span class="page-tag">实践记录</span>
      <h1>我们的陪伴时刻</h1>
      <p>按时间线展示我们每次活动的地点、内容和心得，用卡片记录每一次温暖的陪伴。</p>
    </section>

    <div class="timeline-list">
      <article v-for="item in practiceTimeline" :key="item.date" class="timeline-card">
        <div class="timeline-badge">{{ item.date }}</div>
        <div>
          <p class="timeline-place">{{ item.place }}</p>
          <h2>{{ item.title }}</h2>
          <p>{{ item.description }}</p>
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
}

.page-tag {
  display: inline-flex;
  padding: 0.65rem 1rem;
  border-radius: 999px;
  background: #f7e7ff;
  color: #7d4cb9;
  font-weight: 700;
  margin-bottom: 1rem;
}

.page-header h1 {
  margin: 0 0 0.85rem;
  font-size: clamp(2rem, 2.8vw, 2.5rem);
  color: #4c2e76;
}

.page-header p {
  max-width: 700px;
  color: #76658d;
  line-height: 1.8;
}

.timeline-list {
  display: grid;
  gap: 1.2rem;
}

.timeline-card {
  display: grid;
  gap: 1rem;
  position: relative;
  padding: 1.6rem;
  border-radius: 1.8rem;
  background: #ffffff;
  border: 1px solid rgba(183, 146, 219, 0.25);
  box-shadow: 0 18px 40px rgba(125, 75, 184, 0.08);
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.timeline-card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 1.8rem;
  background: linear-gradient(135deg, rgba(251, 236, 255, 0.18), transparent 45%);
  opacity: 0.45;
  pointer-events: none;
}

.timeline-card:hover {
  transform: translateY(-2px);
  border-color: rgba(156, 124, 227, 0.35);
}

.timeline-badge {
  display: inline-flex;
  padding: 0.55rem 0.9rem;
  border-radius: 999px;
  background: #f0e4ff;
  color: #6c4a91;
  font-size: 0.9rem;
  font-weight: 700;
  position: relative;
}

.timeline-badge::before {
  content: '';
  position: absolute;
  width: 10px;
  height: 10px;
  top: -4px;
  right: -6px;
  border-radius: 50%;
  background: rgba(255, 206, 223, 0.8);
}

.timeline-place {
  margin: 0 0 0.5rem;
  color: #9c77b1;
  font-size: 0.95rem;
  position: relative;
  padding-left: 1.45rem;
}

.timeline-place::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.2rem;
  width: 0.9rem;
  height: 0.75rem;
  border: 1px solid rgba(141, 123, 203, 0.75);
  border-radius: 0.2rem 0.2rem 0 0;
  background: rgba(229, 232, 255, 0.85);
}

.timeline-place::after {
  content: '';
  position: absolute;
  left: 0.18rem;
  top: 0.6rem;
  width: 0.28rem;
  height: 0.28rem;
  background: rgba(176, 147, 226, 0.95);
  border-radius: 50%;
}

.timeline-card h2 {
  margin: 0;
  color: #4a2a70;
  font-size: 1.4rem;
}

.timeline-card p {
  margin: 0.85rem 0 0;
  color: #6e5a84;
  line-height: 1.75;
}
</style>
