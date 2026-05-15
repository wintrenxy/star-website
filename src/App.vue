<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
</script>

<template>
  <div class="app-shell">
    <header class="site-header">
      <div class="brand">
        <div class="brand-copy">
          <p class="brand-subtitle">北京科技大学 · 特殊儿童关爱实践团</p>
          <h1>摘星伴光小队<span class="title-decor">★</span></h1>
        </div>
      </div>

      <nav class="page-nav">
        <RouterLink to="/" exact-active-class="active">首页</RouterLink>
        <RouterLink to="/records" active-class="active">实践记录</RouterLink>
        <RouterLink to="/handbook" active-class="active">避坑小手册</RouterLink>
        <RouterLink to="/resources" active-class="active">学习资料</RouterLink>
        <RouterLink to="/exchange" active-class="active">交流树</RouterLink>
        <RouterLink to="/moments" active-class="active">萌事记录</RouterLink>
        <RouterLink to="/about" active-class="active">关于我们</RouterLink>
      </nav>
    </header>

    <main class="content-shell">
      <RouterView />
    </main>

    <footer class="site-footer">
      <p>摘星伴光实践团 · 北京科技大学 · 特殊儿童陪伴与关爱</p>
    </footer>
  </div>
</template>

<style scoped>
.app-shell {
  min-height: 100vh;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem 2rem;
  background: radial-gradient(circle at top left, rgba(255, 228, 246, 0.75), transparent 28%),
    radial-gradient(circle at bottom right, rgba(229, 238, 255, 0.8), transparent 28%),
    linear-gradient(180deg, #fff8f4 0%, #f6f1fe 100%);
  border-radius: 32px;
  box-shadow: 0 40px 90px rgba(138, 95, 188, 0.12);
  position: relative;
}

.app-shell::before {
  content: '';
  position: absolute;
  left: 4%;
  top: 7%;
  width: 130px;
  height: 130px;
  background: radial-gradient(circle, rgba(255, 214, 235, 0.7), transparent 45%);
  border-radius: 50%;
  filter: blur(1px);
  opacity: 0.6;
  pointer-events: none;
}

.app-shell::after {
  content: '';
  position: absolute;
  right: 6%;
  bottom: 10%;
  width: 140px;
  height: 140px;
  background: radial-gradient(circle, rgba(225, 241, 255, 0.75), transparent 50%);
  border-radius: 50%;
  filter: blur(1px);
  opacity: 0.55;
  pointer-events: none;
}

.site-header {
  width: 100%;
  padding: 2rem 0 1.5rem;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  background: rgba(255, 255, 255, 0.88);
  border-radius: 24px;
  border: 1px solid rgba(214, 181, 244, 0.3);
  backdrop-filter: blur(10px);
  max-width: 1200px;
  margin: 0 auto;
}

.brand {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-left: 1rem;
}

.logo-mark {
  font-size: 1rem;
  font-weight: 700;
  color: #7d4cb9;
  background: #f7e5ff;
  border: 1px dashed #d6b4ff;
  padding: 0.85rem 1.05rem;
  border-radius: 1.8rem;
}

.brand-copy h1 {
  margin: 0;
  font-size: 1.8rem;
  color: #4f2d7d;
  position: relative;
}

.brand-copy h1 .title-decor {
  display: inline-flex;
  margin-left: 0.6rem;
  font-size: 1.15rem;
  color: rgba(219, 177, 255, 0.88);
  opacity: 0.9;
  transform: translateY(-0.08rem);
}

.brand-copy h1::after {
  content: '';
  position: absolute;
  right: -1.2rem;
  top: 0.45rem;
  width: 32px;
  height: 32px;
  background: radial-gradient(circle, rgba(255, 234, 210, 0.45), transparent 55%),
    radial-gradient(circle at 30% 30%, rgba(236, 202, 255, 0.45), transparent 35%);
  border-radius: 50%;
  pointer-events: none;
}

.brand-subtitle {
  margin: 0 0 0.35rem;
  color: #7a6b9f;
  font-size: 0.95rem;
}

.page-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

.page-nav a {
  color: #7f5cbf;
  background: transparent;
  padding: 0.75rem 0.95rem;
  border-radius: 999px;
  font-size: 0.95rem;
  text-decoration: none;
  position: relative;
  transition: transform 0.2s ease, color 0.2s ease;
  text-shadow: 0.4px 0.4px 0 rgba(125, 88, 175, 0.25);
}

.page-nav a::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 999px;
  background: rgba(190, 154, 229, 0.14);
  opacity: 0;
  transition: opacity 0.2s ease, transform 0.2s ease;
  transform: rotate(-1deg) scale(0.98);
}

.page-nav a:hover::before {
  opacity: 1;
  transform: rotate(-1deg) scale(1.03);
}

.page-nav a:hover {
  color: #5b318f;
}

.page-nav a.active {
  color: #43296e;
}

.page-nav a.active::before {
  opacity: 1;
  background: rgba(192, 154, 255, 0.28);
}

.content-shell {
  width: 100%;
  padding-bottom: 2rem;
}

.site-footer {
  width: 100%;
  border-top: 1px solid rgba(163, 120, 219, 0.18);
  margin-top: 1rem;
  padding: 1.5rem 0 1rem;
  text-align: center;
  color: #7a5f86;
  font-size: 0.95rem;
}

@media (min-width: 768px) {
  .app-shell {
    padding: 0 1.5rem 2.5rem;
  }
}

@media (min-width: 1024px) {
  .brand-copy h1 {
    font-size: 2.2rem;
  }
}
</style>
