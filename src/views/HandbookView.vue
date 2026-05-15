<script setup lang="ts">
const handbookTopics = [
  {
    category: '沟通技巧',
    items: ['先观察再介入，给孩子留出适应时间。', '用简单、正向的语言传递关爱。', '避免过度提问，让孩子有表达自由。'],
  },
  {
    category: '活动注意事项',
    items: ['选择柔和色彩与简单规则的游戏。', '提前介绍流程，减少孩子的紧张感。', '准备备用材料，让活动更顺畅。'],
  },
  {
    category: '应急处理',
    items: ['保持冷静，先陪伴再沟通。', '用温柔语气描述当前情境。', '及时与家长或老师协商下一步方案。'],
  },
]
</script>

<template>
  <main class="page-shell">
    <section class="page-header">
      <span class="page-tag">避坑小手册</span>
      <h1>陪伴中的温暖指南</h1>
      <p>我们把实践中总结出的关键经验整理成手册，帮助家长和志愿者更从容地陪伴孩子。</p>
    </section>

    <div class="handbook-grid">
      <article v-for="topic in handbookTopics" :key="topic.category" class="handbook-card">
        <h2>{{ topic.category }}</h2>
        <ul>
          <li v-for="item in topic.items" :key="item">{{ item }}</li>
        </ul>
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
  left: -12px;
  top: 0.8rem;
  width: 28px;
  height: 28px;
  border-radius: 0.45rem 0.55rem 0.35rem 0.55rem;
  background: rgba(216, 202, 255, 0.35);
  transform: rotate(-12deg);
  pointer-events: none;
}

.page-tag {
  display: inline-flex;
  padding: 0.65rem 1rem;
  border-radius: 999px;
  background: #f8e6ff;
  color: #7f4a9a;
  font-weight: 700;
  margin-bottom: 1rem;
}

.page-header h1 {
  margin: 0 0 0.9rem;
  font-size: clamp(2rem, 2.7vw, 2.4rem);
  color: #4d2d7e;
}

.page-header p {
  max-width: 720px;
  color: #736281;
  line-height: 1.85;
}

.handbook-grid {
  display: grid;
  gap: 1.2rem;
}

.handbook-card {
  position: relative;
  padding: 1.6rem;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(199, 165, 233, 0.28);
  box-shadow: 0 18px 36px rgba(142, 92, 188, 0.08);
}

.handbook-card::before {
  content: '?';
  position: absolute;
  top: 1rem;
  right: 1rem;
  color: rgba(132, 88, 184, 0.7);
  font-weight: 700;
  font-size: 1.25rem;
  opacity: 0.68;
}

.handbook-card::after {
  content: '';
  position: absolute;
  width: 12px;
  height: 16px;
  bottom: 1rem;
  left: 1rem;
  border-radius: 0.35rem 0.35rem 0 0;
  background: rgba(235, 219, 255, 0.85);
  box-shadow: inset 4px 2px 0 rgba(196, 162, 230, 0.55);
}

.handbook-card h2 {
  margin: 0 0 1rem;
  color: #4c2f74;
}

.handbook-card ul {
  margin: 0;
  padding-left: 1.1rem;
  color: #695b82;
  line-height: 1.85;
}

.handbook-card li {
  margin-bottom: 0.9rem;
}

@media (min-width: 768px) {
  .handbook-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
