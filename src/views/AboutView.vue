<script setup lang="ts">
const teamMembers = [
  {
    name: '张可心',
    role: '队长',
    detail: '活动策划与志愿者协调',
  },
  {
    name: '刘星辰',
    role: '内容负责人',
    detail: '实践记录与手册撰写',
  },
  {
    name: '陈梦瑶',
    role: '视觉设计',
    detail: '页面设计与素材制作',
  },
  {
    name: '王启明',
    role: '陪伴支持',
    detail: '机构沟通与现场支持',
  },
]

const missionCards = [
  {
    title: '理解与陪伴',
    content: '以科学陪伴为核心，让特殊儿童在安全与信任中舒展自己。',
  },
  {
    title: '经验共享',
    content: '整理避坑手册与交流树，让每位家长与志愿者少走弯路。',
  },
  {
    title: '温暖延续',
    content: '用简单的陪伴动作与观察方式，让关爱成为可复制的力量。',
  },
]

const practiceItems = [
  {
    title: '陪伴绘本时间',
    detail: '在青岛星光之家，通过手工和绘本让孩子们在颜色与故事里找到安全感。',
  },
  {
    title: '趣味感统游戏',
    detail: '海滨儿童之家开展“阳光雨伞”环节，让亲子与志愿者共同观察情绪。',
  },
  {
    title: '亲子手工角',
    detail: '青岛星梦课堂用手指画与贴纸画记录孩子们的心情与成长。',
  },
]
</script>

<template>
  <main class="page-shell about-page">
    <section class="about-hero">
      <div class="about-copy">
        <span class="about-tag">关于我们</span>
        <h1>摘星伴光小队的初心与愿景</h1>
        <p>
          我们是来自北京科技大学的摘星伴光实践团，暑期走进青岛特殊儿童机构，
          用陪伴、观察与创意活动帮助特殊儿童感受更温暖的世界。
        </p>
      </div>
      <div class="about-visual">
        <div class="visual-star"></div>
        <div class="visual-card">爱心小队</div>
      </div>
    </section>

    <section class="section-block team-block">
      <div class="section-title">
        <h2>团队介绍</h2>
        <p>每位成员都带着温柔与责任，协作完成每一次实践。</p>
      </div>
      <div class="team-grid">
        <article v-for="member in teamMembers" :key="member.name" class="team-card">
          <div class="avatar">{{ member.name.slice(0, 1) }}</div>
          <h3>{{ member.name }}</h3>
          <p class="member-role">{{ member.role }}</p>
          <p>{{ member.detail }}</p>
        </article>
      </div>
    </section>

    <section class="section-block mission-block">
      <div class="section-title">
        <h2>我们的使命</h2>
        <p>我们用关爱与科学陪伴，让特殊儿童的家庭、志愿者与社会更好理解他们的需要。</p>
      </div>
      <div class="mission-grid">
        <article v-for="card in missionCards" :key="card.title" class="mission-card">
          <h3>{{ card.title }}</h3>
          <p>{{ card.content }}</p>
        </article>
      </div>
    </section>

    <section class="section-block practice-block">
      <div class="section-title">
        <h2>我们的实践</h2>
        <p>实践内容更直观，帮助大家了解我们的陪伴方式与温暖瞬间。</p>
      </div>
      <div class="practice-grid">
        <article v-for="item in practiceItems" :key="item.title" class="practice-card">
          <h3>{{ item.title }}</h3>
          <p>{{ item.detail }}</p>
        </article>
      </div>
    </section>
  </main>
</template>

<style scoped>
.about-page {
  width: 100%;
  min-height: 80vh;
  padding: 2rem 1rem 3rem;
}

.about-hero {
  display: grid;
  gap: 2rem;
  position: relative;
  overflow: hidden;
  padding: 2rem;
  border-radius: 2rem;
  background: linear-gradient(135deg, #fff7f3 0%, #f6f2ff 100%);
  border: 1px solid rgba(192, 153, 229, 0.24);
  box-shadow: 0 24px 60px rgba(136, 96, 213, 0.1);
}

.about-hero::after {
  content: '';
  position: absolute;
  right: 1.5rem;
  top: 1.3rem;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: rgba(255, 214, 230, 0.82);
  box-shadow: 0 0 0 5px rgba(255, 218, 232, 0.55);
  pointer-events: none;
}

.about-hero::before {
  content: '';
  position: absolute;
  left: -20px;
  bottom: 0;
  width: 260px;
  height: 260px;
  background: radial-gradient(circle, rgba(220, 205, 255, 0.2), transparent 60%);
  border-radius: 50%;
  pointer-events: none;
}

.about-tag {
  display: inline-flex;
  padding: 0.7rem 1rem;
  border-radius: 999px;
  background: #f7e6ff;
  color: #7a4fa3;
  font-weight: 700;
  margin-bottom: 1rem;
}

.about-hero h1 {
  margin: 0 0 1rem;
  font-size: clamp(2rem, 2.8vw, 2.8rem);
  color: #4d2d7e;
}

.about-hero p {
  margin: 0;
  color: #6d5d83;
  line-height: 1.8;
  max-width: 720px;
}

.about-visual {
  position: relative;
  min-height: 220px;
  border-radius: 2rem;
  background: linear-gradient(180deg, #fdf6ff 0%, #f7eefc 100%);
  border: 1px dashed rgba(133, 95, 182, 0.25);
  display: grid;
  place-items: center;
}

.visual-star {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 40% 30%, rgba(255, 235, 184, 0.85), transparent 35%),
    radial-gradient(circle at 70% 60%, rgba(194, 164, 255, 0.35), transparent 25%);
}

.visual-card {
  position: relative;
  padding: 1.4rem 1.8rem;
  border-radius: 2rem;
  background: rgba(255, 255, 255, 0.92);
  color: #5d3e94;
  font-weight: 700;
  letter-spacing: 0.04em;
  box-shadow: 0 18px 40px rgba(136, 96, 213, 0.14);
}

.section-block {
  margin-top: 2.5rem;
}

.section-title {
  margin-bottom: 1.25rem;
  position: relative;
}

.section-title::after {
  content: '';
  position: absolute;
  top: 0.2rem;
  right: -0.5rem;
  width: 16px;
  height: 16px;
  background: rgba(255, 215, 226, 0.7);
  border-radius: 50%;
  box-shadow: 20px 8px 0 rgba(231, 221, 255, 0.5);
  pointer-events: none;
}

.section-title h2 {
  margin: 0 0 0.75rem;
  font-size: 1.9rem;
  color: #4b2d75;
}

.section-title p {
  margin: 0;
  color: #6f5e88;
  line-height: 1.75;
}

.team-grid,
.mission-grid,
.practice-grid {
  display: grid;
  gap: 1rem;
}

.team-card,
.mission-card,
.practice-card {
  position: relative;
  padding: 1.55rem;
  border-radius: 1.8rem;
  background: #fff;
  border: 1px solid rgba(203, 154, 236, 0.22);
  box-shadow: 0 18px 40px rgba(150, 99, 205, 0.06);
}

.team-card::after {
  content: '';
  position: absolute;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(255, 213, 235, 0.75);
  bottom: 1rem;
  right: 1rem;
  pointer-events: none;
}

.team-card::before {
  content: '';
  position: absolute;
  width: 22px;
  height: 22px;
  top: 1rem;
  left: 1rem;
  border-radius: 50%;
  background: rgba(215, 217, 255, 0.7);
  pointer-events: none;
}

.avatar {
  width: 3.2rem;
  height: 3.2rem;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #f7e6ff;
  color: #7c4da6;
  font-weight: 700;
  margin-bottom: 1rem;
}

.member-role {
  margin: 0.25rem 0 0.9rem;
  color: #7e5c96;
  font-weight: 600;
}

.team-card h3,
.mission-card h3,
.practice-card h3 {
  margin: 0 0 0.75rem;
  color: #4a2f70;
}

.team-card p,
.mission-card p,
.practice-card p {
  margin: 0;
  color: #6e5d86;
  line-height: 1.75;
}

@media (min-width: 768px) {
  .about-hero {
    grid-template-columns: 1.3fr 1fr;
    align-items: center;
  }

  .team-grid,
  .mission-grid,
  .practice-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (min-width: 1024px) {
  .team-grid,
  .mission-grid,
  .practice-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
</style>
