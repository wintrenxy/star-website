<script setup lang="ts">
const highlights = [
  {
    title: '专业陪伴',
    description: '温柔观察，设计适合特殊儿童的陪伴活动，让每个孩子感到安心。',
  },
  {
    title: '用心记录',
    description: '实践地点、事件与心得全程记录，形成可分享的温暖档案。',
  },
  {
    title: '持续成长',
    description: '通过实践与总结，让家长、志愿者与孩子共同迈向更好的明天。',
  },
  {
    title: '温暖传递',
    description: '搭建交流树与手册，让爱的经验在社区中持续扩散。',
  },
]

const previewRecords = [
  {
    title: '青岛星光之家',
    tag: '陪伴绘本时间',
    summary: '用手工与故事建立孩子的安全感。',
    link: '/records',
  },
  {
    title: '海滨儿童之家',
    tag: '趣味感统游戏',
    summary: '设计“阳光雨伞”环节，让陪伴更有温度。',
    link: '/records',
  },
  {
    title: '青岛星梦课堂',
    tag: '亲子手工角',
    summary: '通过绘画表达心情，记录温暖瞬间。',
    link: '/records',
  },
]
</script>

<template>
  <main class="page-shell">
    <section class="hero-panel">
      <div class="hero-copy">
        <span class="hero-tag">摘星伴光实践团</span>
        <h1>用爱与陪伴，为特殊儿童点亮夏日星辰</h1>
        <p class="hero-description">
          我们是北京科技大学摘星实践团——摘星伴光小队。暑期走进青岛特殊儿童机构，
          记录感动瞬间，分享实践点滴，携手打造《避坑小手册》和交流树，帮助家长、社会与志愿者更好关爱特殊儿童。
        </p>
        <div class="hero-actions">
          <RouterLink to="/records" class="btn btn-primary">查看实践记录</RouterLink>
          <RouterLink to="/about" class="btn btn-secondary">了解关于我们</RouterLink>
        </div>
      </div>
      <div class="hero-visual">
        <div class="cloud-sheen"></div>
        <div class="hero-card">
          <div class="hero-card-title">温暖童趣</div>
          <p>陪伴、记录、分享与成长，共同构建孩子的星光记忆。</p>
        </div>
      </div>
    </section>

    <section class="section-block">
      <div class="section-title">
        <h2>项目亮点</h2>
        <p>我们用温柔与专业，搭建更友好的陪伴空间。</p>
      </div>
      <div class="feature-grid">
        <article v-for="item in highlights" :key="item.title" class="feature-card">
          <div class="feature-icon">★</div>
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
        </article>
      </div>
    </section>

    <section class="section-block preview-block">
      <div class="section-title">
        <h2>实践记录预览</h2>
        <p>点击卡片展开完整记录，继续了解我们的每一次陪伴。</p>
      </div>
      <div class="preview-grid">
        <RouterLink v-for="card in previewRecords" :key="card.title" :to="card.link" class="preview-card">
          <div>
            <span class="preview-tag">{{ card.title }}</span>
            <h3>{{ card.tag }}</h3>
            <p>{{ card.summary }}</p>
          </div>
          <span class="preview-arrow">→</span>
        </RouterLink>
      </div>
    </section>

    <section class="page-footer">
      <div class="footer-panel">
        <h3>项目名称</h3>
        <p>摘星伴光小队 · 北京科技大学特殊儿童关爱实践</p>
      </div>
      <div class="footer-panel">
        <h3>团队信息</h3>
        <p>成员来自教育、心理、人文与设计背景，共同为特殊儿童创造更温暖的关爱空间。</p>
      </div>
      <div class="footer-panel">
        <h3>联系方式</h3>
        <p>邮箱：star-light@ustb.edu.cn</p>
      </div>
    </section>
  </main>
</template>

<style scoped>
.page-shell {
  width: 100%;
  min-height: 80vh;
  padding: 2rem 1rem 3rem;
}

.hero-panel {
  display: grid;
  gap: 2rem;
  position: relative;
  overflow: hidden;
  background: linear-gradient(135deg, rgba(248, 231, 255, 0.95), rgba(255, 247, 239, 0.95));
  border: 1px solid rgba(207, 166, 244, 0.28);
  border-radius: 2rem;
  padding: 2.5rem;
  box-shadow: 0 24px 60px rgba(133, 86, 173, 0.1);
}

.hero-panel::before {
  content: '';
  position: absolute;
  width: 90px;
  height: 90px;
  top: 1.5rem;
  right: 1.5rem;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 236, 197, 0.9), transparent 55%);
  box-shadow: 0 0 0 6px rgba(255, 210, 180, 0.16);
  pointer-events: none;
}

.hero-panel::after {
  content: '';
  position: absolute;
  width: 80px;
  height: 80px;
  bottom: 1.5rem;
  left: 1.5rem;
  background: radial-gradient(circle, rgba(217, 210, 255, 0.5), transparent 52%);
  border-radius: 50% 40% 55% 45%;
  transform: rotate(-14deg);
  pointer-events: none;
}

.hero-tag {
  display: inline-flex;
  padding: 0.65rem 1rem;
  border-radius: 999px;
  background: #f7e5ff;
  color: #724ea9;
  font-weight: 700;
  letter-spacing: 0.08em;
}

.hero-panel h1 {
  margin: 1rem 0 1rem;
  font-size: clamp(2.2rem, 3vw, 3rem);
  line-height: 1.05;
  color: #4d2e70;
}

.hero-description {
  max-width: 720px;
  color: #6a5983;
  font-size: 1.05rem;
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 1.5rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 170px;
  padding: 0.95rem 1.2rem;
  border-radius: 999px;
  font-weight: 700;
  text-decoration: none;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: #7d4cb9;
  color: #ffffff;
  box-shadow: 0 14px 30px rgba(125, 76, 185, 0.18);
}

.btn-secondary {
  background: rgba(255, 255, 255, 0.95);
  color: #5a3d85;
  border: 1px solid rgba(124, 73, 170, 0.24);
}

.hero-visual {
  position: relative;
  min-height: 260px;
  border-radius: 1.8rem;
  background: linear-gradient(180deg, #fff8f4 0%, #f2effc 100%);
  border: 1px dashed rgba(151, 108, 202, 0.24);
  display: grid;
  place-items: center;
}

.cloud-sheen {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at top left, rgba(255, 223, 235, 0.8), transparent 35%),
    radial-gradient(circle at bottom right, rgba(225, 215, 255, 0.8), transparent 30%);
}

.hero-card {
  position: relative;
  width: min(100%, 420px);
  padding: 2rem;
  border-radius: 1.8rem;
  background: rgba(255, 255, 255, 0.88);
  border: 1px solid rgba(230, 210, 255, 0.6);
  box-shadow: 0 18px 36px rgba(142, 89, 185, 0.08);
}

.hero-card::after {
  content: '';
  position: absolute;
  width: 12px;
  height: 12px;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 180, 204, 0.55);
  border-radius: 50%;
  box-shadow: 12px 12px 0 rgba(224, 203, 255, 0.5);
  pointer-events: none;
}

.hero-card-title {
  display: inline-flex;
  padding: 0.6rem 0.95rem;
  border-radius: 999px;
  background: #f8e9ff;
  color: #7a4fa3;
  font-weight: 700;
  margin-bottom: 1rem;
}

.hero-card p {
  margin: 0;
  color: #705183;
  line-height: 1.8;
}

.section-block {
  margin-top: 2.5rem;
}

.section-title {
  margin-bottom: 1.25rem;
}

.section-title h2 {
  margin: 0 0 0.75rem;
  font-size: 1.85rem;
  color: #4b2d75;
}

.section-title p {
  margin: 0;
  color: #76658d;
  line-height: 1.75;
}

.feature-grid {
  display: grid;
  gap: 1rem;
}

.feature-card {
  position: relative;
  padding: 1.6rem;
  border-radius: 1.8rem;
  background: #ffffff;
  border: 1px solid rgba(212, 189, 241, 0.35);
  box-shadow: 0 18px 34px rgba(132, 88, 184, 0.08);
}

.feature-card::before {
  content: '';
  position: absolute;
  width: 12px;
  height: 12px;
  top: 1rem;
  left: 1rem;
  background: rgba(255, 222, 233, 0.75);
  border-radius: 50%;
  box-shadow: 18px 18px 0 rgba(223, 207, 255, 0.55);
  pointer-events: none;
}

.feature-card::after {
  content: '';
  position: absolute;
  width: 18px;
  height: 18px;
  bottom: 1rem;
  right: 1rem;
  background: rgba(221, 232, 255, 0.7);
  border-radius: 50%;
  pointer-events: none;
}

.feature-icon {
  width: 2.4rem;
  height: 2.4rem;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #f8e0ff;
  color: #7d4cb9;
  font-size: 1.2rem;
  margin-bottom: 1rem;
}

.feature-card h3 {
  margin: 0 0 0.75rem;
  color: #4c2d71;
}

.feature-card p {
  margin: 0;
  color: #6d5b84;
  line-height: 1.8;
}

.preview-grid {
  display: grid;
  gap: 1rem;
}

.preview-card {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 1rem;
  align-items: center;
  padding: 1.4rem 1.5rem;
  border-radius: 1.7rem;
  background: #fff;
  border: 1px solid rgba(188, 160, 227, 0.24);
  color: inherit;
  text-decoration: none;
  box-shadow: 0 22px 48px rgba(146, 99, 193, 0.08);
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
  position: relative;
}

.preview-card::before {
  content: '';
  position: absolute;
  width: 56px;
  height: 8px;
  top: 1rem;
  left: 1.2rem;
  background: rgba(221, 184, 255, 0.35);
  border-radius: 999px;
  transform: rotate(-12deg);
  opacity: 0.55;
}

.preview-card:hover {
  transform: translateY(-2px);
  border-color: rgba(152, 104, 216, 0.4);
  box-shadow: 0 24px 54px rgba(148, 99, 193, 0.12);
}

.preview-tag {
  display: inline-flex;
  margin-bottom: 0.6rem;
  font-size: 0.9rem;
  font-weight: 700;
  color: #7d4cb9;
}

.preview-card h3 {
  margin: 0;
  font-size: 1.15rem;
  color: #47286b;
}

.preview-card p {
  margin: 0.65rem 0 0;
  color: #6b5780;
  line-height: 1.75;
}

.preview-arrow {
  color: #9a73d9;
  font-size: 1.5rem;
}

.page-footer {
  display: grid;
  gap: 1rem;
  margin-top: 3rem;
  position: relative;
}

.page-footer::before {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  bottom: -0.6rem;
  height: 14px;
  background: radial-gradient(circle at 10% 50%, rgba(210, 180, 255, 0.32), transparent 24%),
    radial-gradient(circle at 30% 45%, rgba(255, 215, 218, 0.25), transparent 24%),
    radial-gradient(circle at 60% 55%, rgba(215, 235, 255, 0.28), transparent 24%),
    radial-gradient(circle at 85% 50%, rgba(238, 208, 255, 0.22), transparent 24%);
  pointer-events: none;
}

.footer-panel {
  padding: 1.5rem;
  border-radius: 1.7rem;
  background: #fff;
  border: 1px solid rgba(202, 168, 233, 0.24);
  box-shadow: 0 18px 36px rgba(128, 85, 185, 0.08);
  position: relative;
}

.footer-panel::after {
  content: '';
  position: absolute;
  right: 1rem;
  bottom: 1rem;
  width: 14px;
  height: 14px;
  background: rgba(247, 220, 255, 0.85);
  border-radius: 50%;
  pointer-events: none;
}

.footer-panel h3 {
  margin: 0 0 0.75rem;
  font-size: 1.1rem;
  color: #4b2d71;
}

.footer-panel p {
  margin: 0;
  color: #6b5883;
  line-height: 1.85;
}

@media (min-width: 768px) {
  .hero-panel {
    grid-template-columns: 1.3fr 1fr;
    align-items: center;
  }

  .feature-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .preview-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .page-footer {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
</style>
