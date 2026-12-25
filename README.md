<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>我们的纪念日</title>
<style>
  /* ===== 配色与基础设置：想换颜色改这里 ===== */
  :root {
    --bg: #fdf2f4;
    --card: rgba(255, 255, 255, 0.75);
    --text: #4a3f3d;
    --accent: #d97a6a;
    --soft: #f7d6d2;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
    background: linear-gradient(180deg, var(--bg), #fff5f5);
    color: var(--text);
    line-height: 1.7;
    padding: 24px 18px 60px;
    -webkit-tap-highlight-color: transparent;
  }
  .page { max-width: 480px; margin: 0 auto; }

  /* 顶部大数字 */
  .hero { text-align: center; padding: 28px 0 20px; }
  .hero .label { font-size: 13px; letter-spacing: 3px; color: var(--accent); margin-bottom: 6px; }
  .hero .days {
    font-size: 72px;
    font-weight: 800;
    color: var(--accent);
    line-height: 1;
    letter-spacing: -2px;
  }
  .hero .unit { font-size: 15px; color: #b08a85; margin-top: 4px; }
  .hero .names { font-size: 16px; margin-top: 14px; color: #6b5a57; }

  /* 玻璃卡片通用 */
  .card {
    background: var(--card);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    border: 1px solid rgba(255,255,255,0.9);
    border-radius: 22px;
    padding: 22px 20px;
    margin-top: 18px;
    box-shadow: 0 6px 24px rgba(217, 122, 106, 0.08);
  }
  .card h2 {
    font-size: 15px;
    color: var(--accent);
    letter-spacing: 2px;
    margin-bottom: 16px;
    font-weight: 600;
  }

  /* 时间线 */
  .timeline-item { display: flex; gap: 14px; padding: 10px 0; }
  .timeline-item + .timeline-item { border-top: 1px dashed rgba(217,122,106,0.2); }
  .dot { width: 9px; height: 9px; border-radius: 50%; background: var(--accent); margin-top: 8px; flex-shrink: 0; }
  .timeline-item .date { font-size: 12px; color: #b08a85; }
  .timeline-item .desc { font-size: 14px; margin-top: 2px; }

  /* 情话 */
  .letter { font-size: 15px; line-height: 2; color: #5b4a47; }
  .letter p { margin-bottom: 6px; }

  /* 照片占位：替换说明里的照片名 */
  .photo {
    width: 100%;
    aspect-ratio: 4 / 3;
    border-radius: 16px;
    background: linear-gradient(135deg, #fbe3e1, #f7d6d2);
    display: flex;
    align-items: center;
    justify-content: center;
    color: #c9a8a3;
    font-size: 13px;
    margin-bottom: 12px;
    overflow: hidden;
  }
  .photo img { width: 100%; height: 100%; object-fit: cover; }

  /* 页脚 */
  .footer { text-align: center; margin-top: 32px; font-size: 12px; color: #c4a6a1; letter-spacing: 1px; }

  /* 轻微动画 */
  @keyframes fadeUp { from { opacity: 0; transform: translateY(14px); } to { opacity: 1; transform: translateY(0); } }
  .card { animation: fadeUp 0.5s ease both; }
  .card:nth-child(2) { animation-delay: 0.06s; }
  .card:nth-child(3) { animation-delay: 0.12s; }
  .card:nth-child(4) { animation-delay: 0.18s; }
</style>
</head>
<body>
<div class="page">

  <!-- ===== 1. 在一起的天数：改日期 ===== -->
  <div class="hero">
    <div class="label">我 们 在 一 起</div>
    <div class="days" id="days">—</div>
    <div class="unit">天</div>
    <!-- 改名字 -->
    <div class="names">小余 &amp; 小周</div>
  </div>

  <!-- ===== 2. 时间线：改日期和文字 ===== -->
  <div class="card">
    <h2>我 们 的 故 事</h2>
    <div class="timeline-item">
      <div class="dot"></div>
      <div>
        <div class="date">2021.05.20</div>
        <div class="desc">第一次见面，在图书馆的靠窗位置。</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="dot"></div>
      <div>
        <div class="date">2021.08.14</div>
        <div class="desc">正式在一起。那天下了很大的雨。</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="dot"></div>
      <div>
        <div class="date">2022.01.01</div>
        <div class="desc">第一次一起跨年，在江边看了烟花。</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="dot"></div>
      <div>
        <div class="date">2023.06.10</div>
        <div class="desc">搬进了第一个属于我们的小窝。</div>
      </div>
    </div>
    <div class="timeline-item">
      <div class="dot"></div>
      <div>
        <div class="date">今天</div>
        <div class="desc">还在继续。</div>
      </div>
    </div>
  </div>

  <!-- ===== 3. 照片：替换 img src ===== -->
  <div class="card">
    <h2>几 个 瞬 间</h2>
    <!-- 把照片文件和 index.html 放在同一个文件夹，然后把 src 改成照片文件名，比如 "photo1.jpg" -->
    <div class="photo">
      <img src="photo1.jpg" alt="我们的照片" onerror="this.style.display='none'; this.parentNode.innerText='把 photo1.jpg 换成你的照片文件名'">
    </div>
    <div class="photo">
      <img src="photo2.jpg" alt="我们的照片" onerror="this.style.display='none'; this.parentNode.innerText='把 photo2.jpg 换成你的照片文件名'">
    </div>
  </div>

  <!-- ===== 4. 一段话：改这里 ===== -->
  <div class="card">
    <h2>写 给 你</h2>
    <div class="letter">
      <p>你记得吗，第一次见面的时候，</p>
      <p>你坐在靠窗的位置，阳光刚好落下来。</p>
      <p>后来所有的日子，好像都是从那个下午开始的。</p>
      <p>谢谢你出现在我的生命里。</p>
    </div>
  </div>

  <div class="footer">— 我 们 的 纪 念 日 —</div>
</div>

<script>
  /* ===== 改这一行：把日期换成你们在一起的日子，格式 YYYY-MM-DD ===== */
  var START_DATE = '2021-05-20';

  var start = new Date(START_DATE + 'T00:00:00');
  var now = new Date();
  var diff = Math.floor((now - start) / (1000 * 60 * 60 * 24));
  document.getElementById('days').textContent = diff >= 0 ? diff : 0;
</script>
</body>
</html># Our