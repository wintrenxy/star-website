<script setup lang="ts">
const moments = [
  {
    title: '绘本故事时间',
    description: '孩子们围成小圈，在温暖的灯光下倾听故事。',
  },
  {
    title: '小手印成长墙',
    description: '每一张手印都记录了孩子们这一周的勇敢与温柔。',
  },
  {
    title: '彩绘草莓午后',
    description: '大家一起画出童话中的草莓和小云朵。',
  },
  {
    title: '阳光下的微笑',
    description: '孩子们用简单的游戏传递了最真挚的快乐。',
  },
]
</script>

<template>
  <main class="page-shell">
    <section class="page-header">
      <span class="page-tag">萌事记录</span>
      <h1>温暖瞬间的图文档案</h1>
      <p>这里记录队员们的可爱瞬间与小触动，让每一个故事都留下温馨印记。</p>
    </section>

    <div class="moments-grid">
      <article v-for="item in moments" :key="item.title" class="moment-card">
        <div class="moment-image"></div>
        <div class="moment-copy">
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
  background: #f8e6ff;
  color: #7c4da6;
  font-weight: 700;
  margin-bottom: 1rem;
}

.page-header h1 {
  margin: 0 0 0.85rem;
  font-size: clamp(2rem, 2.7vw, 2.4rem);
  color: #4c2c75;
}

.page-header p {
  max-width: 720px;
  color: #746381;
  line-height: 1.8;
}

.moments-grid {
  display: grid;
  gap: 1.2rem;
}

.moment-card {
  display: grid;
  gap: 1rem;
  padding: 1.4rem;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(196, 160, 232, 0.28);
  box-shadow: 0 18px 38px rgba(148, 95, 206, 0.08);
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.moment-card::before {
  content: '';
  position: absolute;
  top: 1rem;
  left: 1rem;
  width: 12px;
  height: 12px;
  background: rgba(252, 221, 245, 0.75);
  border-radius: 50%;
  pointer-events: none;
}

.moment-card:hover {
  transform: translateY(-2px);
  border-color: rgba(172, 132, 211, 0.35);
}

.moment-card:hover {
  transform: translateY(-2px);
}

.moment-image {
  min-height: 190px;
  border-radius: 1.4rem;
  background: linear-gradient(135deg, #f8d7f3 0%, #e5f8ff 100%);
  position: relative;
  overflow: hidden;
}

.moment-image::before {
  content: '';
  position: absolute;
  width: 48px;
  height: 24px;
  top: 1.2rem;
  left: 1.2rem;
  border-radius: 999px;
  background: rgba(255, 244, 228, 0.75);
}

.moment-image::after {
  content: '';
  position: absolute;
  width: 28px;
  height: 28px;
  bottom: 1.35rem;
  right: 1.4rem;
  border-radius: 50%;
  background: rgba(226, 243, 255, 0.7);
}

.moment-image::before {
  content: '可爱瞬间';
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  color: rgba(90, 39, 113, 0.22);
  font-size: 1rem;
  letter-spacing: 0.14em;
}

.moment-copy h2 {
  margin: 0;
  color: #4b2b70;
}

.moment-copy p {
  margin: 0;
  color: #6f5c8b;
  line-height: 1.8;
}

@media (min-width: 768px) {
  .moments-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (min-width: 1024px) {
  .moments-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
</style>
