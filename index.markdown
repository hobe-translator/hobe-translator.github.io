---
layout: home
title: Hobe
lang: ar
---

<!--
  官网 v4 — 2026-12-05 用户裁定（看过设计稿后确认上线）。
  首页 = Saja 的信，排成真文字（可选中、可搜索、可缩放），单语阿语、RTL。
  设计稿与核验记录：hobe 仓 docs/marketing-site-v4/。
  信文依据 hobe 仓 docs/promotion/_source/saja-instagram-2026-12/TRANSCRIPT.md（2026-12-05 第二次订正版），
  本段 HTML 由程序从该转录生成，不手工改字。要改信文，先改转录并重新核对原图。
  原图的行以 <br> 保留；640px 以下取消 <br>，改为自然折行。
-->

<div class="hb-stage">

  <article class="hb-letter" aria-labelledby="hb-letter-title">
    <div class="hb-letter-head">
      <span class="hb-letter-kicker" id="hb-letter-title">رسالة من ساجا</span>
      <span class="hb-letter-date" dir="ltr">12 · 2026</span>
    </div>

    <div class="hb-letter-body">
      <p class="hb-lines">مين منا ما بيعرف الصين والتطور الي هناك كلنا<br>
        شايفينها هي بلد المستقبل<br>
        كل يوم الصين بتبهرنا بإشي جديد بكافة مجالات الحياة<br>
        انا أي حد بقابله بنصحه يتعلم صيني<br>
        لا يقل أهمية عن اللغة الإنجليزية لو انت عنجد بتدور<br>
        فرصة لمستقبلك أهم إستثمار ممكن تعمله بحياتك هو<br>
        اللغة الصينية</p>

      <p class="hb-lines">في عالم تتسارع فِيه التجارة والتكنولوجيا، أصبحت<br>
        اللغة جسراً أساسياً للتواصل والنجاح.</p>

      <p class="hb-lines">ومع تطبيقنا للترجمة بين الصينية والعربية الشامية،<br>
        يمكنك الانتقال بين اللغتين بسهولة، وفهم الرسائل<br>
        والنصوص والتواصل بوضوح</p>

      <p class="hb-beat">وأخيراً</p>

      <p class="hb-announce hb-lines">أعلن لكم عن توفر تطبيقنا <span class="hb-keep">على APP STORE</span><br>
        بشكل رسمي</p>
    </div>
  </article>

  <aside class="hb-get-app" aria-labelledby="hb-get-title">
    <h2 class="hb-get-title" id="hb-get-title">هوب للترجمة بين الصينية والعربية الشامية، بالاتجاهين.</h2>
    <a class="hb-badge-link" href="https://apps.apple.com/app/id6841629685">
      <!-- Apple 官方 badge（未改动）：最小高 40px，四周留白为高度的 1/4，不可改色、不可自制 -->
      <img src="{{ '/assets/images/app-store-badge.svg' | relative_url }}" alt="Download on the App Store" width="132" height="44">
    </a>
    <p class="hb-get-meta">التطبيق مجاني · آيفون فقط (iOS 17 أو أحدث)</p>
    <p class="hb-get-meta">أول مرة بتفتح التطبيق، بتطلب منك مفتاح خدمة ترجمة (API Key) — الإعدادات بتشرحلك الشغلة خطوة بخطوة.</p>
  </aside>

</div>

<style>
  /* ---------- 首页专用：信纸 + 下载回执（全站基础样式在 assets/css/style.css） ---------- */
  .hb-stage {
    max-width: var(--hb-max);
    width: 100%;
    margin: 0 auto;
    padding: clamp(1.5rem, 5vw, 4rem) var(--hb-pad) clamp(2.5rem, 7vw, 5rem);
    display: grid;
    grid-template-columns: minmax(0, 1fr) 19rem;
    grid-template-areas: "letter card";
    gap: clamp(1.25rem, 3.5vw, 2.5rem);
    align-items: start;
  }

  .hb-letter {
    grid-area: letter;
    background: var(--hb-paper);
    border: 1px solid var(--hb-hairline);
    border-radius: var(--hb-radius);
    box-shadow: var(--hb-shadow);
    padding: clamp(1.5rem, 4.5vw, 3rem) clamp(1.25rem, 4.5vw, 3.25rem) clamp(1.75rem, 4.5vw, 2.75rem);
    position: relative;
    overflow: hidden;
    font-size: clamp(1.125rem, .35vw + 1.03rem, 1.3125rem);
    line-height: 1.95;
  }

  /* 信纸顶端的装订线 */
  .hb-letter::before {
    content: "";
    position: absolute;
    inset-inline: 0;
    top: 0;
    height: 4px;
    background: linear-gradient(90deg, var(--hb-accent-soft), var(--hb-accent));
  }

  .hb-letter-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding-bottom: 1rem;
    margin-bottom: 1.75rem;
    border-bottom: 1px solid var(--hb-hairline);
  }

  .hb-letter-kicker {
    font-size: .875rem;
    font-weight: 700;
    color: var(--hb-accent);
  }

  .hb-letter-date {
    font-size: .875rem;
    color: var(--hb-ink-faint);
    font-variant-numeric: tabular-nums;
  }

  .hb-letter-body p {
    margin: 0 0 1.15em;
  }

  .hb-letter-body p:last-child { margin-bottom: 0; }

  /* 「وأخيراً」在原图里单独成行，是一处停顿：放大、居中、留白 */
  .hb-letter-body .hb-beat {
    font-size: 1.35em;
    font-weight: 700;
    color: var(--hb-accent);
    text-align: center;
    margin: 1.5em 0 .7em;
  }

  .hb-letter-body .hb-announce {
    font-size: 1.15em;
    font-weight: 700;
    text-align: center;
  }

  /* 介词 على 与 APP STORE 绑定，任何屏宽都不拆开 */
  .hb-letter-body .hb-keep { white-space: nowrap; }

  /* 原图的行：<br> 只在 640px 以上保留 */
  .hb-letter-body .hb-lines br { display: none; }

  @media (min-width: 640px) {
    .hb-letter-body .hb-lines br { display: inline; }
  }

  .hb-get-app {
    grid-area: card;
    background: var(--hb-card);
    border: 1px solid var(--hb-hairline);
    border-radius: var(--hb-radius);
    box-shadow: var(--hb-shadow);
    padding: 1.5rem 1.4rem 1.4rem;
    position: sticky;
    top: 5rem;
  }

  .hb-get-title {
    margin: 0 0 1.1rem;
    font-size: 1.0625rem;
    font-weight: 700;
    line-height: 1.7;
    color: var(--hb-ink);
  }

  .hb-badge-link {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    min-height: 44px;          /* 触屏点击目标 ≥ 44px */
    line-height: 0;
    border-radius: 8px;
    transition: transform .15s ease;
  }

  .hb-badge-link:hover { transform: translateY(-1px); }

  .hb-badge-link img {
    display: block;
    height: 44px;
    width: auto;
  }

  .hb-get-meta {
    margin: 1rem 0 0;
    font-size: .8125rem;
    line-height: 1.9;
    color: var(--hb-ink-soft);
  }

  .hb-get-meta + .hb-get-meta { margin-top: .5rem; }

  @media (max-width: 860px) {
    .hb-stage {
      grid-template-columns: minmax(0, 1fr);
      grid-template-areas: "letter" "card";
      padding-top: 1.25rem;
    }

    .hb-get-app {
      position: static;
      text-align: center;
      padding: 1.5rem 1.25rem 1.4rem;
    }

    .hb-badge-link img { height: 46px; }
  }

  @media (max-width: 420px) {
    .hb-letter { border-radius: 14px; }
  }
</style>
