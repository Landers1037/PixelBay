<template>
  <main class="container">
    <h1 class="title">随机像素头像生成器</h1>
    <p class="subtitle">Vue3 + Vite 纯前端实现</p>

    <section class="preview-wrap">
      <AvatarGenerator />
    </section>

    <footer class="footer">参考像素风格的对称填充算法，支持 PNG / SVG 导出</footer>
  </main>
</template>

<script setup>
import AvatarGenerator from './components/AvatarGenerator.vue'
</script>

<style scoped>
.container {
  width: min(960px, 92vw);
  margin: 0 auto;
  padding: 32px 16px 24px;
  text-align: center;
}
.title {
  margin: 0 0 6px;
  font-size: 28px;
}
.subtitle {
  margin: 0 0 18px;
  color: #606770;
}
.preview-wrap {
  display: grid;
  place-items: center;
}
.footer {
  margin-top: 24px;
  color: #88909a;
  font-size: 13px;
}
</style>