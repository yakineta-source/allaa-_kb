<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>يقين و آلاء — إهداء خاص</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Amiri:ital,wght@0,400;0,700;1,400&family=Cairo:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-1: #16090e;
      --bg-2: #2d111b;
      --card: rgba(46, 18, 29, 0.72);
      --border: rgba(255, 214, 226, 0.18);
      --text: #fff5f7;
      --muted: #f2cbd5;
      --accent: #ff8fab;
      --gold: #f6c98d;
      --shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      min-height: 100vh;
      font-family: 'Cairo', sans-serif;
      color: var(--text);
      background:
        radial-gradient(circle at 15% 15%, rgba(255, 143, 171, 0.22), transparent 45%),
        radial-gradient(circle at 85% 20%, rgba(246, 201, 141, 0.16), transparent 40%),
        linear-gradient(160deg, var(--bg-1), var(--bg-2) 55%, #12070c);
      overflow-x: hidden;
      padding: 24px 16px 64px;
    }

    .hearts {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .heart {
      position: absolute;
      bottom: -40px;
      color: rgba(255, 165, 190, 0.22);
      animation: floatUp linear infinite;
      user-select: none;
    }

    @keyframes floatUp {
      0% {
        transform: translateY(0) scale(0.8) rotate(0deg);
        opacity: 0;
      }
      15% { opacity: 1; }
      85% { opacity: 0.9; }
      100% {
        transform: translateY(-110vh) scale(1.25) rotate(25deg);
        opacity: 0;
      }
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 820px;
      margin: 0 auto;
    }

    .hero {
      text-align: center;
      padding: 36px 20px 28px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 28px;
      backdrop-filter: blur(16px);
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(255, 143, 171, 0.14);
      border: 1px solid rgba(255, 143, 171, 0.35);
      color: var(--gold);
      font-size: 0.9rem;
      margin-bottom: 16px;
    }

    h1 {
      font-family: 'Amiri', serif;
      font-size: clamp(2.1rem, 6vw, 3.2rem);
      font-weight: 700;
      line-height: 1.25;
      margin-bottom: 10px;
      background: linear-gradient(90deg, #fff5f7, var(--gold), #ffc2d1);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      color: var(--muted);
      font-size: 1.02rem;
      max-width: 560px;
      margin: 0 auto 22px;
      line-height: 1.8;
    }

    .player {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 14px;
      background: rgba(0, 0, 0, 0.28);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 14px 18px;
      max-width: 560px;
      margin: 0 auto;
    }

    .play-btn {
      width: 52px;
      height: 52px;
      border-radius: 50%;
      border: none;
      cursor: pointer;
      background: linear-gradient(135deg, var(--accent), var(--gold));
      color: #1f0911;
      font-size: 1.25rem;
      font-weight: 700;
      display: grid;
      place-items: center;
      box-shadow: 0 10px 25px rgba(255, 143, 171, 0.35);
      transition: transform 0.2s ease;
    }

    .play-btn:active {
      transform: scale(0.94);
    }

    .track-info {
      text-align: right;
      flex: 1;
      min-width: 190px;
    }

    .track-title {
      font-weight: 700;
      font-size: 0.98rem;
    }

    .track-sub {
      color: var(--muted);
      font-size: 0.84rem;
    }

    .progress-wrap {
      width: 100%;
      height: 6px;
      background: rgba(255, 255, 255, 0.14);
      border-radius: 999px;
      overflow: hidden;
      cursor: pointer;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--gold));
      transition: width 0.2s linear;
    }

    .section-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 24px 20px;
      backdrop-filter: blur(16px);
      box-shadow: var(--shadow);
      margin-bottom: 24px;
    }

    .section-title {
      font-family: 'Amiri', serif;
      font-size: 1.65rem;
      color: var(--gold);
      margin-bottom: 14px;
      text-align: center;
    }

    .gallery-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
    }

    .photo-card {
      position: relative;
      border-radius: 20px;
      overflow: hidden;
      aspect-ratio: 4 / 5;
      background: rgba(0, 0, 0, 0.35);
      border: 1px solid rgba(255, 255, 255, 0.12);
      cursor: pointer;
      transition: transform 0.35s ease, box-shadow 0.35s ease;
    }

    .photo-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 18px 36px rgba(0, 0, 0, 0.45);
    }

    .photo-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .caption {
      position: absolute;
      inset-inline: 0;
      bottom: 0;
      padding: 26px 14px 12px;
      background: linear-gradient(to top, rgba(16, 6, 10, 0.88), transparent);
      font-size: 0.9rem;
      color: #fff;
    }

    .letter {
      font-family: 'Amiri', serif;
      font-size: 1.32rem;
      line-height: 2.05;
      color: var(--text);
      text-align: center;
      max-width: 640px;
      margin: 0 auto;
    }

    .signature {
      margin-top: 18px;
      font-weight: 700;
      color: var(--gold);
      font-size: 1.2rem;
    }

    .lightbox {
      position: fixed;
      inset: 0;
      background: rgba(10, 4, 7, 0.92);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 20px;
      z-index: 50;
    }

    .lightbox.open {
      display: flex;
    }

    .lightbox img {
      max-width: 100%;
      max-height: 86vh;
      border-radius: 18px;
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.7);
    }

    .close-btn {
      position: fixed;
      top: 18px;
      left: 18px;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(0, 0, 0, 0.55);
      color: #fff;
      font-size: 1.3rem;
      cursor: pointer;
    }

    @media (max-width: 600px) {
      .gallery-grid {
        grid-template-columns: 1fr;
      }
      .photo-card {
        aspect-ratio: 1 / 1.05;
      }
    }
  </style>
</head>
<body>
  <div class="hearts" id="hearts"></div>

  <main class="container">
    <section class="hero">
      <div class="badge">✨ إهداء خاص إلى آلاء</div>
      <h1>من يقين إلى آلاء</h1>
      <p class="subtitle">
        صفحة صغيرة جمعت فيها أجمل اللحظات والذكريات، مع نغمة تليق بوجودك في حياتي.
      </p>

      <div class="player">
        <button class="play-btn" id="playBtn" aria-label="تشغيل أو إيقاف الأغنية">▶</button>
        <div class="track-info">
          <div class="track-title">ده اللي بحس بيه</div>
          <div class="track-sub" id="timeText">00:00 / 00:00</div>
        </div>
        <div class="progress-wrap" id="progressWrap">
          <div class="progress-bar" id="progressBar"></div>
        </div>
        <audio id="audio" src="song.mp3" preload="metadata"></audio>
      </div>
    </section>

    <section class="section-card">
      <h2 class="section-title">لحظات لا تُنسى</h2>
      <div class="gallery-grid">
        <figure class="photo-card" data-src="photo1.jpg">
          <img src="photo1.jpg" alt="لحظة دافئة" loading="lazy" />
          <figcaption class="caption">دفء البدايات وراحة القلب</figcaption>
        </figure>
        <figure class="photo-card" data-src="photo2.png">
          <img src="photo2.png" alt="يقين وآلاء" loading="lazy" />
          <figcaption class="caption">ابتسامتك اللي تنوّر أيامي</figcaption>
        </figure>
        <figure class="photo-card" data-src="photo3.png">
          <img src="photo3.png" alt="تشابك الأيدي" loading="lazy" />
          <figcaption class="caption">يد بيد مهما اختلفت الطرق</figcaption>
        </figure>
        <figure class="photo-card" data-src="photo4.png">
          <img src="photo4.png" alt="أمام البحر" loading="lazy" />
          <figcaption class="caption">سكينة البحر ورفقتك</figcaption>
        </figure>
      </div>
    </section>

    <section class="section-card">
      <h2 class="section-title">رسالة صغيرة</h2>
      <div class="letter">
        <p>
          آلاء، وجودك يخلّي التفاصيل البسيطة أجمل، ومع كل صورة وذكرى يبان لي شحال
          قيمة اللحظات اللي نعيشوها. تمنيت يبقى هذا الإهداء ذكرى لطيفة تفتحها وقتما حبيت.
        </p>
        <div class="signature">— يقين</div>
      </div>
    </section>
  </main>

  <div class="lightbox" id="lightbox">
    <button class="close-btn" id="closeBtn" aria-label="إغلاق">✕</button>
    <img id="lightboxImg" src="" alt="معاينة الصورة" />
  </div>

  <script>
    const audio = document.getElementById('audio');
    const playBtn = document.getElementById('playBtn');
    const progressBar = document.getElementById('progressBar');
    const progressWrap = document.getElementById('progressWrap');
    const timeText = document.getElementById('timeText');

    const fmt = (sec) => {
      if (!Number.isFinite(sec)) return '00:00';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    };

    playBtn.addEventListener('click', async () => {
      if (audio.paused) {
        try {
          await audio.play();
          playBtn.textContent = '❚❚';
        } catch {
          alert('تأكد من رفع ملف song.mp3 في نفس مجلد index.html');
        }
      } else {
        audio.pause();
        playBtn.textContent = '▶';
      }
    });

    audio.addEventListener('timeupdate', () => {
      const pct = audio.duration ? (audio.currentTime / audio.duration) * 100 : 0;
      progressBar.style.width = `${pct}%`;
      timeText.textContent = `${fmt(audio.currentTime)} / ${fmt(audio.duration)}`;
    });

    audio.addEventListener('ended', () => {
      playBtn.textContent = '▶';
      progressBar.style.width = '0%';
    });

    progressWrap.addEventListener('click', (e) => {
      if (!audio.duration) return;
      const rect = progressWrap.getBoundingClientRect();
      const ratio = (e.clientX - rect.left) / rect.width;
      audio.currentTime = Math.max(0, Math.min(1, ratio)) * audio.duration;
    });

    const lightbox = document.getElementById('lightbox');
    const lightboxImg = document.getElementById('lightboxImg');
    const closeBtn = document.getElementById('closeBtn');

    document.querySelectorAll('.photo-card').forEach((card) => {
      card.addEventListener('click', () => {
        lightboxImg.src = card.dataset.src;
        lightbox.classList.add('open');
      });
    });

    closeBtn.addEventListener('click', () => lightbox.classList.remove('open'));
    lightbox.addEventListener('click', (e) => {
      if (e.target === lightbox) lightbox.classList.remove('open');
    });

    const heartsWrap = document.getElementById('hearts');
    const glyphs = ['♡', '✦', '❤'];
    for (let i = 0; i < 14; i++) {
      const el = document.createElement('span');
      el.className = 'heart';
      el.textContent = glyphs[i % glyphs.length];
      el.style.left = `${Math.random() * 100}%`;
      el.style.fontSize = `${14 + Math.random() * 18}px`;
      el.style.animationDuration = `${9 + Math.random() * 10}s`;
      el.style.animationDelay = `${Math.random() * 8}s`;
      heartsWrap.appendChild(el);
    }
  </script>
</body>
</html>
photo1.jpg
photo2.png
photo3.png
photo4.png
song.mp3
