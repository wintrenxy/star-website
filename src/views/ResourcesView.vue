<script setup lang="ts">
const resources = [
  {
    title: '陪伴技巧资料',
    description: '介绍适合特殊儿童的陪伴方式与情绪观察要点。',
  },
  {
    title: '科普手册模板',
    description: '提供趣味科普版式，便于家长和志愿者快速阅读。',
  },
  {
    title: '活动设计指南',
    description: '列出简单、有趣、适宜的活动流程与材料准备。',
  },
  {
    title: '亲子交流建议',
    description: '帮助家长与孩子建立更舒适的沟通氛围。',
  },
]
</script>

<template>
  <main class="page-shell">
    <section class="page-header">
      <span class="page-tag">学习资料</span>
      <h1>让陪伴更有温度</h1>
      <p>集结项目中的知识点与方法，让家长和志愿者更容易找到可执行的推荐方案。</p>
    </section>

    <div class="resource-grid">
      <article v-for="item in resources" :key="item.title" class="resource-card">
        <h2>{{ item.title }}</h2>
        <p>{{ item.description }}</p>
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

.page-header::after {
  content: '';
  position: absolute;
  right: 0;
  top: 1rem;
  width: 18px;
  height: 18px;
  background: rgba(232, 206, 255, 0.5);
  border-radius: 50%;
  pointer-events: none;
}

.page-tag {
  display: inline-flex;
  padding: 0.65rem 1rem;
  border-radius: 999px;
  background: #f3e9ff;
  color: #7d4eae;
  font-weight: 700;
  margin-bottom: 1rem;
}

.page-header h1 {
  margin: 0 0 0.8rem;
  font-size: clamp(2rem, 2.7vw, 2.4rem);
  color: #4c2c75;
}

.page-header p {
  max-width: 700px;
  color: #746381;
  line-height: 1.8;
}

.resource-grid {
  display: grid;
  gap: 1.25rem;
}

.resource-card {
  position: relative;
  padding: 1.5rem;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(206, 180, 239, 0.28);
  box-shadow: 0 18px 36px rgba(138, 95, 199, 0.08);
}

.resource-card::before {
  content: '';
  position: absolute;
  width: 18px;
  height: 18px;
  top: 1.2rem;
  right: 1.2rem;
  border-radius: 50%;
  background: rgba(254, 221, 238, 0.72);
  pointer-events: none;
}

.resource-card::after {
  content: '';
  position: absolute;
  width: 10px;
  height: 10px;
  bottom: 1.2rem;
  left: 1.2rem;
  background: rgba(220, 227, 255, 0.82);
  border-radius: 50%;
  pointer-events: none;
}

.resource-card h2 {
  margin: 0 0 0.85rem;
  color: #4d2d76;
}

.resource-card p {
  margin: 0;
  color: #6f5c8b;
  line-height: 1.75;
}

@media (min-width: 768px) {
  .resource-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
</style>
