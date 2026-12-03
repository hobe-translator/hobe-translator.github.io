---
layout: home
title: Hobe
lang: ar
---

<!--
  营销站 v3 — 2026-12-04 用户裁定：首页 = Saja 原文截图 + App Store 按钮，单语阿语，去掉语言切换。
  Saja（阿拉伯语母语者、Hobe 开发者）亲手写的发布贴文，原封不动上站。截图来源与转录：
  docs/promotion/_source/saja-instagram-2026-12/（hobe 仓）。
  front matter lang: ar → default.html 的 <html lang> 读它；<html dir> 需要 layout 配合，见 ROLLOUT A1b。
  上线前把 saja-post-cropped.jpg 和 app-store-badge.svg 放进站点仓 assets/images/。
  其他段落（功能列表 / FAQ / 旧截图 / Relay）全部撤下。
-->

<div class="letter">
  <img src="/assets/images/saja-post-cropped.jpg" alt="هوب — تطبيق ترجمة بين الصينية والعربية الشامية، متوفر على App Store" class="letter-image">

  <div class="app-store-badge">
    <!-- Apple 官方 badge：https://developer.apple.com/app-store/marketing/guidelines/ → 下载 SVG
         规范：最小高 40px，四周留白 = badge 高的 1/4，不可改色不可自制 -->
    <a href="https://apps.apple.com/app/id6841629685">
      <img src="/assets/images/app-store-badge.svg" alt="Download on the App Store" height="44">
    </a>
  </div>

  <p class="fine-print">التطبيق مجاني · آيفون فقط (iOS 17 أو أحدث)<br>أول مرة بتفتح التطبيق، بتطلب منك مفتاح خدمة ترجمة (API Key) — الإعدادات بتشرحلك الشغلة خطوة بخطوة.</p>
</div>

<style>
.letter {
  max-width: 560px;
  margin: 2rem auto 3rem;
  padding: 0 1rem;
  text-align: center;
}

.letter-image {
  display: block;
  width: 100%;
  max-width: 560px;
  height: auto;
  margin: 0 auto 2rem;
  border-radius: 12px;
}

.app-store-badge {
  margin: 1.5rem 0 0.75rem;
}

.app-store-badge a {
  display: inline-block;
  line-height: 0;
}

.app-store-badge img {
  display: inline-block;
  vertical-align: middle;
}

.fine-print {
  font-size: 0.85rem;
  line-height: 1.6;
  color: var(--text-light, #777);
  margin: 0 auto;
  max-width: 420px;
}

@media (prefers-color-scheme: dark) {
  .letter-image {
    box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.12);
  }
}
</style>
