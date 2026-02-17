---
title: "我的作品集"
date: 2026-02-15
layout: page
aside: false
comments : false
---

<style>
  .portfolio-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 25px;
    padding: 20px 0;
  }
  .portfolio-card {
    background: var(--board-bg-color, #ffffff); 
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
    transition: all 0.3s ease;
    text-decoration: none !important;
    border: 1px solid rgba(128,128,128,0.2);
  }

  .portfolio-card:hover {
    transform: translateY(-10px);
    box-shadow: 0 15px 30px rgba(254, 150, 0, 0.3);
    border-color: #fe9600; /* 參考 _config.yml 的品牌橘色  */
  }

  .portfolio-img {
    width: 100%;
    height: 200px;
    object-fit: cover;
  }

  .portfolio-content {
    padding: 20px;
  }

  /* --- 終極修正：增加外框與陰影 --- */
  .portfolio-title {
    font-size: 22px;
    font-weight: 900;
    display: block;
    border-left: 5px solid #fe9600; /* 使用品牌色裝飾條  */
    padding-left: 12px;
    margin-bottom: 10px;
    
    /* 核心解決方案：使用外框與陰影確保在任何背景都清晰 */
    color: #222222 !important; /* 預設深色，解決淺色模式看不到的問題 */
    text-shadow: 
      -1px -1px 0 #fff,  
       1px -1px 0 #fff,
      -1px  1px 0 #fff,
       1px  1px 0 #fff; /* 使用白色外框包圍深色字體 */
  }

  /* 深色模式下的強制翻轉 */
  @media (prefers-color-scheme: dark) {
    .portfolio-title { 
      color: #ffffff !important; 
      text-shadow: 
        -1px -1px 0 #000,  
         1px -1px 0 #000,
        -1px  1px 0 #000,
         1px  1px 0 #000; /* 深色模式改用黑色外框包圍白色字體 */
    }
    .portfolio-desc { color: #bbbbbb !important; }
    .portfolio-card { background: #222222 !important; }
  }

  /* 針對某些主題可能強制覆蓋的情況，再次定義淺色模式 */
  @media (prefers-color-scheme: light) {
    .portfolio-title { 
      color: #222222 !important; 
      text-shadow: 1px 1px 2px rgba(0,0,0,0.1); /* 淺色模式下增加輕微陰影 */
    }
    .portfolio-desc { color: #444444 !important; }
    .portfolio-card { background: #ffffff !important; }
  }

  .portfolio-desc {
    font-size: 14px;
    line-height: 1.6;
  }
</style>

<div class="portfolio-grid">
  <a href="/403" class="portfolio-card" target="_blank" rel="noopener noreferrer">
    <img src="../images/portfolio/dpvote.png" class="portfolio-img" alt="即時投票系統">
    <div class="portfolio-content">
      <span class="portfolio-title">即時投票系統</span>
      <div class="portfolio-desc">
        即時投開票系統及管理工具。
        託管於FireBase。
      </div>
    </div>
  </a>
  <a href="https://casperlin100w.github.io/final-score/" class="portfolio-card" target="_blank" rel="noopener noreferrer">
    <img src="../images/portfolio/final-score.png" class="portfolio-img" alt="學期總成績速算">
    <div class="portfolio-content">
      <span class="portfolio-title">學期總成績速算</span>
      <div class="portfolio-desc">
        學期末幫助學生計算期末考需要考多少分才可以及格或是補考。
        託管於GitHub。
      </div>
    </div>
  </a>

  <a href="/403" class="portfolio-card" target="_blank" rel="noopener noreferrer">
    <img src="../images/portfolio/examscoretracker.png" class="portfolio-img" alt="學生考試成績填寫">
    <div class="portfolio-content">
      <span class="portfolio-title">學生考試成績填寫</span>
      <div class="portfolio-desc">
        幫助班級統計、計算每次段考所有數據。
        託管於FireBase。
      </div>
    </div>
  </a>

  <a href="/" class="portfolio-card" target="_blank" rel="noopener noreferrer">
    <img src="../images/portfolio/blog.png" class="portfolio-img" alt="FanFan Blog">
    <div class="portfolio-content">
      <span class="portfolio-title">FanFan Blog</span>
      <div class="portfolio-desc">
        也就是這個網站。
        託管於GitHub。
      </div>
    </div>
  </a>

  <a href="https://youtu.be/SRarzxHogNY" class="portfolio-card" target="_blank" rel="noopener noreferrer">
    <img src="../images/portfolio/TheFirstBananaCupEsportsCompetition.jpg" class="portfolio-img" alt="The First Banana Cup Esports Competition">
    <div class="portfolio-content">
      <span class="portfolio-title">第一屆香蕉盃</span>
      <div class="portfolio-desc">
        第一屆香蕉盃The First Banana Cup Esports Competition，是我第一次自辦電競比賽，希望有下一次。
      </div>
    </div>
  </a>
</div>
