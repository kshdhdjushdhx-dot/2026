<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>راندا ❤️ 2026</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🧸❤️</text></svg>">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Cairo', sans-serif;
}

body {
  background:
    radial-gradient(circle at top, rgba(255, 182, 193, .35), transparent 50%),
    linear-gradient(180deg, #150025, #0a0a15);
  color: white;
  overflow-x: hidden;
  min-height: 100vh;
  position: relative;
}

/* ===== LOCK SCREEN ===== */
#lockScreen {
  position: fixed;
  inset: 0;
  display: flex;
  justify-content: center;
  align-items: center;
  background: linear-gradient(180deg, #1a1a2e, #05050d);
  transition: opacity 1.2s ease;
  z-index: 10;
}

.lock-box {
  background: rgba(255, 255, 255, 0.07);
  padding: 40px;
  border-radius: 25px;
  text-align: center;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 182, 193, 0.15);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
  max-width: 90%;
  margin: 20px;
  position: relative;
  overflow: hidden;
}

.lock-box::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,182,193,0.1) 0%, transparent 70%);
  z-index: -1;
}

.teddy-box {
  position: relative;
  margin-bottom: 20px;
}

.teddy-img {
  width: 180px;
  animation: float 3s ease-in-out infinite;
  filter: drop-shadow(0 8px 20px rgba(255, 105, 180, 0.4));
  transition: transform 0.3s ease;
}

.teddy-img:hover {
  transform: scale(1.05);
}

.chair {
  width: 140px;
  height: 40px;
  background: linear-gradient(to right, #8b4513, #a0522d);
  border-radius: 20px;
  margin: -10px auto 0;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
}

@keyframes float {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  33% { transform: translateY(-10px) rotate(1deg); }
  66% { transform: translateY(-5px) rotate(-1deg); }
}

.lock-box h2 {
  margin: 25px 0;
  color: #ffb6c1;
  font-size: 1.8rem;
  text-shadow: 0 2px 5px rgba(0, 0, 0, 0.3);
}

.lock-box input {
  padding: 12px 20px;
  width: 250px;
  border-radius: 30px;
  border: 2px solid rgba(255, 182, 193, 0.3);
  outline: none;
  text-align: center;
  font-size: 18px;
  background: rgba(255, 255, 255, 0.95);
  transition: all 0.3s;
  color: #333;
}

.lock-box input:focus {
  border-color: #ff6f91;
  box-shadow: 0 0 15px rgba(255, 111, 145, 0.6);
  transform: scale(1.02);
}

.lock-box button {
  margin-top: 20px;
  padding: 12px 45px;
  border: none;
  border-radius: 30px;
  background: linear-gradient(45deg, #ff6f91, #ffb6c1);
  color: white;
  font-size: 16px;
  cursor: pointer;
  transition: all 0.3s;
  font-weight: bold;
  box-shadow: 0 5px 20px rgba(255, 111, 145, 0.5);
  position: relative;
  overflow: hidden;
}

.lock-box button::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(45deg, transparent, rgba(255,255,255,0.2), transparent);
  transform: translateX(-100%);
}

.lock-box button:hover {
  transform: translateY(-3px);
  box-shadow: 0 8px 25px rgba(255, 111, 145, 0.7);
}

.lock-box button:hover::after {
  animation: shine 1s;
}

@keyframes shine {
  100% { transform: translateX(100%); }
}

.lock-box button:active {
  transform: translateY(0);
}

/* ===== MAIN ===== */
#main {
  position: fixed;
  inset: 0;
  display: none;
  overflow-y: auto;
  padding-bottom: 120px;
  animation: fadeIn 1.5s ease forwards;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

/* decorations */
.decor {
  position: fixed;
  width: 100px;
  animation: floatSlow 8s ease-in-out infinite;
  opacity: .8;
  filter: drop-shadow(0 8px 20px rgba(255, 105, 180, 0.5));
  z-index: 0;
}

.decor.left { 
  left: 30px; 
  bottom: 150px; 
  animation-delay: 0.5s;
}

.decor.right { 
  right: 30px; 
  top: 150px; 
  animation-delay: 1s;
}

@keyframes floatSlow {
  0%, 100% { transform: translateY(0) rotate(0deg); }
  33% { transform: translateY(-20px) rotate(3deg); }
  66% { transform: translateY(-10px) rotate(-3deg); }
}

/* message */
.message {
  max-width: 800px;
  margin: 150px auto;
  background: rgba(255, 255, 255, 0.08);
  padding: 50px;
  border-radius: 35px;
  line-height: 2.2;
  font-size: 19px;
  box-shadow: 
    0 0 50px rgba(255, 182, 193, .25),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
  text-align: center;
  backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 182, 193, 0.15);
  position: relative;
  z-index: 1;
  overflow: hidden;
}

.message::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background: linear-gradient(90deg, #ff6f91, #ffb6c1, #ff6f91);
  border-radius: 35px 35px 0 0;
}

.message h1 {
  color: #ffb6c1;
  margin-bottom: 35px;
  font-size: 2.8rem;
  text-shadow: 0 3px 15px rgba(255, 182, 193, 0.7);
  position: relative;
  display: inline-block;
}

.message h1::after {
  content: '🧸❤️';
  position: absolute;
  right: -60px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 2rem;
}

.message p {
  margin-bottom: 30px;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.7);
  position: relative;
  padding: 0 10px;
}

.message p::before {
  content: '❤️';
  position: absolute;
  right: -15px;
  top: 0;
  font-size: 1.2rem;
  opacity: 0.7;
}

/* hearts animation */
.hearts-container {
  position: fixed;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 0;
}

.heart {
  position: absolute;
  font-size: 28px;
  opacity: 0;
  animation: heartFloat 10s linear infinite;
  filter: drop-shadow(0 0 5px rgba(255, 182, 193, 0.7));
}

@keyframes heartFloat {
  0% {
    transform: translateY(100vh) rotate(0deg) scale(0.5);
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  90% {
    opacity: 1;
  }
  100% {
    transform: translateY(-100px) rotate(360deg) scale(1.2);
    opacity: 0;
  }
}

/* fireworks */
.firework {
  position: absolute;
  font-size: 26px;
  animation: explode 2.5s ease-out forwards;
  pointer-events: none;
  z-index: 2;
  filter: drop-shadow(0 0 8px currentColor);
}

@keyframes explode {
  0% { transform: scale(0); opacity: 1; }
  100% { transform: scale(2.5); opacity: 0; }
}

/* music player - تحسين التصميم */
.music-player {
  position: fixed;
  bottom: 25px;
  right: 25px;
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(20px);
  border-radius: 50px;
  padding: 15px 30px;
  display: flex;
  align-items: center;
  gap: 15px;
  z-index: 100;
  border: 1px solid rgba(255, 182, 193, 0.3);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  transition: all 0.3s ease;
}

.music-player:hover {
  background: rgba(255, 255, 255, 0.2);
  box-shadow: 0 12px 40px rgba(0, 0, 0, 0.4);
}

.music-btn {
  background: rgba(255, 255, 255, 0.2);
  border: none;
  color: white;
  font-size: 28px;
  cursor: pointer;
  width: 50px;
  height: 50px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  transition: all 0.3s;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.music-btn:hover {
  background: rgba(255, 182, 193, 0.4);
  transform: scale(1.15);
  box-shadow: 0 6px 20px rgba(255, 182, 193, 0.4);
}

.music-btn:active {
  transform: scale(1.05);
}

.volume-slider {
  width: 100px;
  height: 6px;
  -webkit-appearance: none;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 10px;
  outline: none;
  margin: 0 10px;
}

.volume-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #ffb6c1;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.3);
}

.volume-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #ffb6c1;
  cursor: pointer;
  border: none;
}

/* Special heart section */
.special-heart {
  position: fixed;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  font-size: 120px;
  opacity: 0.05;
  z-index: -1;
  animation: pulse 8s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: translate(-50%, -50%) scale(1); }
  50% { transform: translate(-50%, -50%) scale(1.2); }
}

/* تحسينات للصوت */
.audio-wave {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 3px;
  height: 30px;
  margin-left: 10px;
}

.wave-bar {
  width: 4px;
  height: 10px;
  background: #ffb6c1;
  border-radius: 2px;
  animation: wave 1.5s ease-in-out infinite;
}

.wave-bar:nth-child(2) { animation-delay: 0.2s; height: 15px; }
.wave-bar:nth-child(3) { animation-delay: 0.4s; height: 20px; }
.wave-bar:nth-child(4) { animation-delay: 0.6s; height: 15px; }
.wave-bar:nth-child(5) { animation-delay: 0.8s; height: 10px; }

@keyframes wave {
  0%, 100% { transform: scaleY(1); }
  50% { transform: scaleY(1.8); }
}

/* تحسينات للعرض على الجوال */
@media (max-width: 600px) {
  .lock-box {
    padding: 30px;
  }
  
  .teddy-img {
    width: 140px;
  }
  
  .chair {
    width: 110px;
    height: 30px;
  }
  
  .lock-box input {
    width: 200px;
    font-size: 16px;
  }
  
  .lock-box button {
    padding: 10px 35px;
    font-size: 15px;
  }
  
  .message {
    padding: 30px;
    font-size: 17px;
    margin: 120px 20px;
    line-height: 2;
  }
  
  .decor {
    width: 80px;
  }
  
  .message h1 {
    font-size: 2.2rem;
  }
  
  .message h1::after {
    right: -50px;
    font-size: 1.5rem;
  }
  
  .music-player {
    bottom: 15px;
    right: 15px;
    padding: 12px 20px;
    flex-wrap: wrap;
    justify-content: center;
    width: 90%;
    max-width: 320px;
    right: 50%;
    transform: translateX(50%);
  }
  
  .special-heart {
    font-size: 80px;
  }
  
  .volume-slider {
    width: 80px;
    order: 3;
    margin-top: 10px;
  }
  
  .audio-wave {
    order: 2;
  }
}

@media (max-width: 400px) {
  .lock-box {
    padding: 25px;
  }
  
  .teddy-img {
    width: 120px;
  }
  
  .message {
    padding: 25px;
    font-size: 16px;
  }
  
  .message h1 {
    font-size: 1.8rem;
  }
  
  .music-player {
    padding: 10px 15px;
  }
  
  .music-btn {
    width: 45px;
    height: 45px;
    font-size: 24px;
  }
}

/* ترويسة الموسيقى */
.music-header {
  position: absolute;
  top: 15px;
  left: 15px;
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border-radius: 20px;
  padding: 10px 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  z-index: 100;
  border: 1px solid rgba(255, 182, 193, 0.2);
}

.music-header span {
  font-size: 14px;
  color: #ffb6c1;
}

/* تأثيرات ناعمة */
.soft-glow {
  position: fixed;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(255,182,193,0.2) 0%, transparent 70%);
  border-radius: 50%;
  filter: blur(40px);
  z-index: -1;
  animation: moveGlow 20s infinite alternate;
}

@keyframes moveGlow {
  0% { transform: translate(0, 0); }
  100% { transform: translate(100px, 100px); }
}

/* إطار اليوتيوب المخفي */
.youtube-frame {
  position: fixed;
  width: 0;
  height: 0;
  border: none;
  opacity: 0;
  pointer-events: none;
}

/* تلميحات للمستخدم */
.tooltip {
  position: relative;
  display: inline-block;
}

.tooltip .tooltiptext {
  visibility: hidden;
  width: 200px;
  background-color: rgba(0, 0, 0, 0.8);
  color: #fff;
  text-align: center;
  border-radius: 6px;
  padding: 5px;
  position: absolute;
  z-index: 1;
  bottom: 125%;
  left: 50%;
  margin-left: -100px;
  opacity: 0;
  transition: opacity 0.3s;
  font-size: 12px;
}

.tooltip:hover .tooltiptext {
  visibility: visible;
  opacity: 1;
}
</style>
</head>

<body>

<!-- تأثيرات خلفية ناعمة -->
<div class="soft-glow" style="top: 10%; left: 10%;"></div>
<div class="soft-glow" style="bottom: 10%; right: 10%; animation-delay: 10s;"></div>

<!-- LOCK SCREEN -->
<div id="lockScreen">
  <div class="lock-box">
    <div class="teddy-box">
      <!-- صورة دبدوب مع قلب -->
      <img src="https://cdn-icons-png.flaticon.com/512/547/547413.png" class="teddy-img" alt="دبدوب مع قلب">
      <div class="chair"></div>
    </div>
    <h2>🧸 أدخل كلمة المرور ❤️</h2>
    <input type="password" id="password" placeholder="أدخل 7 أرقام خاصة بنا" maxlength="7">
    <br>
    <button onclick="checkPassword()">دخول إلى قلبك 🧸</button>
  </div>
</div>

<!-- MAIN CONTENT -->
<div id="main">
  <!-- ترويسة الموسيقى -->
  <div class="music-header">
    <span>🎵 تشغيل: أجمل أغنية لراندا ❤️</span>
  </div>
  
  <!-- decorations -->
  <img src="https://cdn-icons-png.flaticon.com/512/547/547413.png" class="decor left" alt="دبدوب مع قلب">
  <img src="https://cdn-icons-png.flaticon.com/512/547/547413.png" class="decor right" alt="دبدوب مع قلب">
  
  <!-- hearts background -->
  <div class="hearts-container" id="heartsContainer"></div>
  
  <!-- Special heart -->
  <div class="special-heart">🧸❤️</div>

  <div class="message">
    <h1>راندا حبيبتي ❤️</h1>

    <p>
    سنة 2026 بتبدأ دلوقتي، وأنا مش متخيل بداية أحلى من إنها تكون وإنتِ معايا.<br>
    سنة جديدة بنفتح صفحتها سوا، وأنا قلبي مليان أمل إنها تكون سنة قريبة من قلوبنا،<br>
    سنة نضحك فيها أكتر ما نزعل، ونفهم بعض قبل ما نختلف، ونختار بعض كل يوم من غير تردد.
    </p>

    <p>
    بحبك… بحبك لأنك مريحة، وقريبة، وبحس معاكي إن الدنيا أبسط وأهدى.<br>
    بحبك في تفاصيلك الصغيرة، في كلامك، في ضحكتك، وفي وجودك اللي بيطمني.
    </p>

    <p>
    وعد مني ليكي إن 2026 تكون سنة دعم، واهتمام، وحب حقيقي،<br>
    ومن غير أي مشاكل أو زعل، ولو الدنيا ضغطت علينا نعدي سوا بإيد بعض.
    </p>

    <p>
    كل سنة وإنتِ معايا، وكل سنة وأنا بحبك أكتر من اللي قبلها 🤍<br>
    سنة جديدة علينا إحنا… وبداية أجمل إن شاء الله ✨
    </p>
    
    <div style="margin-top: 40px; font-size: 24px;">
      🧸 ❤️ 🧸 ❤️ 🧸 ❤️ 🧸
    </div>
  </div>
  
  <!-- Music Player محسن -->
  <div class="music-player">
    <button class="music-btn" id="playBtn" title="تشغيل الموسيقى">▶️</button>
    <button class="music-btn" id="pauseBtn" title="إيقاف مؤقت">⏸️</button>
    <button class="music-btn" id="muteBtn" title="كتم/إلغاء كتم الصوت">🔊</button>
    
    <div class="audio-wave" id="audioWave">
      <div class="wave-bar"></div>
      <div class="wave-bar"></div>
      <div class="wave-bar"></div>
      <div class="wave-bar"></div>
      <div class="wave-bar"></div>
    </div>
    
    <input type="range" min="0" max="100" value="50" class="volume-slider" id="volumeSlider" title="تحكم في مستوى الصوت">
    
    <!-- زر YouTube -->
    <button class="music-btn" id="youtubeBtn" title="فتح الأغنية على YouTube" style="background: rgba(255, 0, 0, 0.2);">
      <span style="font-size: 20px;">▶</span>
    </button>
  </div>
</div>

<!-- إطار يوتيوب مخفي للتحكم في الصوت -->
<iframe 
  id="youtubePlayer"
  class="youtube-frame"
  src="https://www.youtube.com/embed/_uC5MiA0_R4?enablejsapi=1&autoplay=0&controls=0&showinfo=0&rel=0&modestbranding=1"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
  allowfullscreen>
</iframe>

<script>
// عناصر DOM
const lockScreen = document.getElementById('lockScreen');
const main = document.getElementById('main');
const passwordInput = document.getElementById('password');
const heartsContainer = document.getElementById('heartsContainer');
const youtubePlayer = document.getElementById('youtubePlayer');
const youtubeBtn = document.getElementById('youtubeBtn');

// متغيرات التحكم في الصوت
let player;
let isYouTubeReady = false;
let isYouTubePlaying = false;
let currentVolume = 0.5;

// تحميل API يوتيوب
function loadYouTubeAPI() {
  const tag = document.createElement('script');
  tag.src = "https://www.youtube.com/iframe_api";
  const firstScriptTag = document.getElementsByTagName('script')[0];
  firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);
}

// تهيئة مشغل يوتيوب
function onYouTubeIframeAPIReady() {
  player = new YT.Player('youtubePlayer', {
    events: {
      'onReady': onPlayerReady,
      'onStateChange': onPlayerStateChange
    }
  });
}

function onPlayerReady(event) {
  isYouTubeReady = true;
  console.log("مشغل YouTube جاهز");
  event.target.setVolume(currentVolume * 100);
}

function onPlayerStateChange(event) {
  if (event.data === YT.PlayerState.PLAYING) {
    isYouTubePlaying = true;
    startWaveAnimation();
    document.getElementById('playBtn').innerHTML = '⏸️';
    document.getElementById('playBtn').title = 'إيقاف مؤقت';
  } else if (event.data === YT.PlayerState.PAUSED || event.data === YT.PlayerState.ENDED) {
    isYouTubePlaying = false;
    stopWaveAnimation();
    document.getElementById('playBtn').innerHTML = '▶️';
    document.getElementById('playBtn').title = 'تشغيل الموسيقى';
  }
}

// بدء تحميل YouTube API
loadYouTubeAPI();

// تحويل رابط يوتيوب إلى رابط تشغيل مباشر (كبديل)
function getYouTubeAudioURL(videoId) {
  // هذه مجرد محاولة، في الواقع نحتاج إلى استخدام خدمة طرف ثالث لاستخراج الصوت
  // لكن لعدم توفر ذلك، سنستخدم مشغل YouTube المدمج
  return null;
}

// التحكم في موجة الصوت
const audioWave = document.getElementById('audioWave');
let waveAnimation = null;

function startWaveAnimation() {
  // إيقاف أي موجة سابقة
  if (waveAnimation) clearInterval(waveAnimation);
  
  waveAnimation = setInterval(() => {
    const bars = audioWave.querySelectorAll('.wave-bar');
    bars.forEach((bar, index) => {
      if (isYouTubePlaying && currentVolume > 0) {
        // إنشاء تأثير موجة صوتية متحركة
        const baseHeight = [10, 15, 20, 15, 10][index];
        const variation = Math.sin(Date.now() / 200 + index) * 8;
        bar.style.height = `${baseHeight + variation}px`;
        bar.style.background = `hsl(${330 + Math.sin(Date.now() / 500 + index) * 20}, 100%, 75%)`;
      }
    });
  }, 200);
}

function stopWaveAnimation() {
  if (waveAnimation) {
    clearInterval(waveAnimation);
    waveAnimation = null;
    const bars = audioWave.querySelectorAll('.wave-bar');
    bars.forEach((bar, index) => {
      bar.style.height = ['10px', '15px', '20px', '15px', '10px'][index];
      bar.style.background = '#ffb6c1';
    });
  }
}

// إنشاء قلوب عائمة
function createHearts() {
  const heartIcons = ['🧸', '❤️', '💖', '💕', '💗', '💓', '💞', '🥰'];
  
  for (let i = 0; i < 25; i++) {
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.innerHTML = heartIcons[Math.floor(Math.random() * heartIcons.length)];
    
    // مواضع عشوائية
    heart.style.left = Math.random() * 100 + '%';
    heart.style.fontSize = (Math.random() * 25 + 20) + 'px';
    heart.style.animationDelay = Math.random() * 10 + 's';
    heart.style.animationDuration = (Math.random() * 6 + 10) + 's';
    
    // ألوان عشوائية للقلوب
    const colors = ['#ffb6c1', '#ff6f91', '#ffccd5', '#ff8fab', '#ffccff'];
    heart.style.color = colors[Math.floor(Math.random() * colors.length)];
    
    heartsContainer.appendChild(heart);
  }
}

// التحقق من كلمة المرور
function checkPassword() {
  if (passwordInput.value === "8122011") {
    // تأثيرات عند إدخال كلمة المرور الصحيحة
    lockScreen.style.opacity = 0;
    
    setTimeout(() => {
      lockScreen.style.display = "none";
      main.style.display = "block";
      createHearts();
      fireworks();
      setupMusicControls();
      
      // إضافة تأثيرات إضافية
      document.title = "🧸 راندا ❤️ 2026 🧸 | أغنية خاصة";
      
      // عرض رسالة ترحيب
      setTimeout(() => {
        showWelcomeMessage();
      }, 1000);
      
      // عرض تلميحات للصوت
      setTimeout(() => {
        showMusicInstructions();
      }, 3000);
    }, 1200);
  } else {
    // تأثيرات عند إدخال كلمة مرور خاطئة
    passwordInput.style.borderColor = "#ff4757";
    passwordInput.style.boxShadow = "0 0 15px rgba(255, 71, 87, 0.7)";
    passwordInput.style.animation = "shake 0.5s";
    
    setTimeout(() => {
      passwordInput.style.animation = "";
      passwordInput.style.borderColor = "rgba(255, 182, 193, 0.3)";
      passwordInput.style.boxShadow = "0 0 15px rgba(255, 111, 145, 0.6)";
    }, 500);
    
    passwordInput.value = '';
    passwordInput.focus();
  }
}

// تلميحات الموسيقى
function showMusicInstructions() {
  const instructions = document.createElement('div');
  instructions.innerHTML = `
    <div style="
      position: fixed;
      bottom: 100px;
      right: 50%;
      transform: translateX(50%);
      background: rgba(255, 182, 193, 0.9);
      color: white;
      padding: 15px 25px;
      border-radius: 20px;
      font-weight: bold;
      box-shadow: 0 5px 20px rgba(0,0,0,0.3);
      z-index: 1000;
      text-align: center;
      max-width: 300px;
      animation: fadeInUp 0.5s ease;
    ">
      <div style="margin-bottom: 10px;">🎵 اضغط على زر التشغيل الأحمر</div>
      <div style="font-size: 12px; opacity: 0.9;">لسماع الأغنية الخاصة على YouTube</div>
      <button onclick="this.parentElement.parentElement.remove()" style="
        background: white;
        color: #ff6f91;
        border: none;
        padding: 8px 15px;
        border-radius: 15px;
        font-weight: bold;
        cursor: pointer;
        margin-top: 10px;
        font-size: 12px;
      ">حسناً</button>
    </div>
  `;
  
  document.body.appendChild(instructions);
  
  // إزالة الرسالة بعد 8 ثوان
  setTimeout(() => {
    if (instructions.parentElement) {
      instructions.style.opacity = '0';
      instructions.style.transition = 'opacity 1s';
      setTimeout(() => instructions.remove(), 1000);
    }
  }, 8000);
}

// تأثير اهتزاز
const style = document.createElement('style');
style.textContent = `
@keyframes shake {
  0%, 100% { transform: translateX(0); }
  20%, 60% { transform: translateX(-5px); }
  40%, 80% { transform: translateX(5px); }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateX(50%) translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateX(50%) translateY(0);
  }
}
`;
document.head.appendChild(style);

// السماح بإدخال كلمة المرور بالضغط على Enter
passwordInput.addEventListener('keypress', function(event) {
  if (event.key === 'Enter') {
    checkPassword();
  }
});

// الألعاب النارية
function fireworks() {
  const interval = setInterval(() => {
    let f = document.createElement("div");
    f.className = "firework";
    f.innerHTML = ["🧸", "❤️", "✨", "💖", "🥰", "🌹", "🎵", "🎶"][Math.floor(Math.random() * 8)];
    f.style.left = Math.random() * 100 + "%";
    f.style.top = Math.random() * 70 + "%";
    f.style.color = ["#ffb6c1", "#ff6f91", "#ffccd5", "#ff8fab", "#ffccff"][Math.floor(Math.random() * 5)];
    f.style.fontSize = (Math.random() * 20 + 20) + "px";
    document.body.appendChild(f);
    setTimeout(() => f.remove(), 2500);
  }, 800);
  
  // إيقاف الألعاب النارية بعد 30 ثانية
  setTimeout(() => clearInterval(interval), 30000);
}

// رسالة ترحيب
function showWelcomeMessage() {
  const welcome = document.createElement('div');
  welcome.innerHTML = `
    <div style="
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(255, 182, 193, 0.9);
      color: white;
      padding: 15px 30px;
      border-radius: 50px;
      font-weight: bold;
      box-shadow: 0 5px 20px rgba(0,0,0,0.3);
      z-index: 1000;
      animation: slideDown 1s ease;
      display: flex;
      align-items: center;
      gap: 10px;
    ">
      <span>🎵</span>
      <span>🧸 أهلاً بك في قلب 2026 يا راندا ❤️</span>
      <span>🎶</span>
    </div>
  `;
  
  document.body.appendChild(welcome);
  
  // إزالة الرسالة بعد 5 ثوان
  setTimeout(() => {
    welcome.style.opacity = '0';
    welcome.style.transition = 'opacity 1s';
    setTimeout(() => welcome.remove(), 1000);
  }, 5000);
}

// التحكم في مشغل YouTube
function controlYouTube(action) {
  if (!player || !isYouTubeReady) {
    console.log("مشغل YouTube غير جاهز بعد");
    return false;
  }
  
  try {
    switch(action) {
      case 'play':
        player.playVideo();
        return true;
      case 'pause':
        player.pauseVideo();
        return true;
      case 'stop':
        player.stopVideo();
        return true;
      case 'setVolume':
        player.setVolume(currentVolume * 100);
        return true;
      default:
        return false;
    }
  } catch (e) {
    console.log("خطأ في التحكم بمشغل YouTube:", e);
    return false;
  }
}

// فتح الأغنية في نافذة جديدة
function openYouTubeInNewTab() {
  window.open('https://youtu.be/_uC5MiA0_R4', '_blank');
}

// إعداد عناصر التحكم في الموسيقى
function setupMusicControls() {
  const playBtn = document.getElementById('playBtn');
  const pauseBtn = document.getElementById('pauseBtn');
  const muteBtn = document.getElementById('muteBtn');
  const volumeSlider = document.getElementById('volumeSlider');
  
  let isMuted = false;
  
  // تحديث شريط التحكم بالصوت
  volumeSlider.value = currentVolume * 100;
  
  // حدث شريط التحكم بالصوت
  volumeSlider.addEventListener('input', function() {
    currentVolume = this.value / 100;
    if (currentVolume > 0) {
      isMuted = false;
      muteBtn.innerHTML = '🔊';
      muteBtn.title = 'كتم الصوت';
    }
    
    // ضبط مستوى الصوت في YouTube
    controlYouTube('setVolume');
    
    // بدء/إيقاف موجة الصوت بناءً على مستوى الصوت
    if (currentVolume > 0 && isYouTubePlaying) {
      startWaveAnimation();
    } else {
      stopWaveAnimation();
    }
  });
  
  // زر التشغيل
  playBtn.addEventListener('click', () => {
    if (!isYouTubePlaying) {
      const success = controlYouTube('play');
      if (success) {
        playBtn.style.background = 'rgba(255, 182, 193, 0.5)';
        setTimeout(() => playBtn.style.background = '', 500);
      } else {
        // إذا فشل تشغيل YouTube، افتح الرابط في نافذة جديدة
        openYouTubeInNewTab();
      }
    } else {
      controlYouTube('pause');
    }
  });
  
  // زر الإيقاف المؤقت
  pauseBtn.addEventListener('click', () => {
    if (isYouTubePlaying) {
      controlYouTube('pause');
      pauseBtn.style.background = 'rgba(255, 182, 193, 0.5)';
      setTimeout(() => pauseBtn.style.background = '', 500);
    } else {
      controlYouTube('play');
    }
  });
  
  // زر كتم الصوت
  muteBtn.addEventListener('click', () => {
    if (!isMuted) {
      // حفظ مستوى الصوت الحالي ثم كتمه
      controlYouTube('setVolume');
      volumeSlider.value = 0;
      currentVolume = 0;
      muteBtn.innerHTML = '🔇';
      muteBtn.title = 'إلغاء كتم الصوت';
      isMuted = true;
      stopWaveAnimation();
    } else {
      // استعادة مستوى الصوت السابق
      currentVolume = 0.5;
      volumeSlider.value = currentVolume * 100;
      controlYouTube('setVolume');
      muteBtn.innerHTML = '🔊';
      muteBtn.title = 'كتم الصوت';
      isMuted = false;
      if (isYouTubePlaying) {
        startWaveAnimation();
      }
    }
    muteBtn.style.background = 'rgba(255, 182, 193, 0.5)';
    setTimeout(() => muteBtn.style.background = '', 500);
  });
  
  // زر YouTube
  youtubeBtn.addEventListener('click', () => {
    openYouTubeInNewTab();
    youtubeBtn.style.background = 'rgba(255, 0, 0, 0.5)';
    setTimeout(() => youtubeBtn.style.background = 'rgba(255, 0, 0, 0.2)', 500);
  });
  
  // بدء موجة الصوت إذا كانت الموسيقى تعمل
  if (isYouTubePlaying && currentVolume > 0) {
    startWaveAnimation();
  }
}

// التأكد من أن الصفحة جاهزة
window.addEventListener('DOMContentLoaded', () => {
  passwordInput.focus();
  
  // إضافة تأثيرات للصفحة الرئيسية عند التحميل
  document.body.style.background = 
    "radial-gradient(circle at top, rgba(255,182,193,.35), transparent 50%), linear-gradient(180deg, #150025, #0a0a15)";
});

// تعيين الدوال العامة للوصول إليها من HTML
window.onYouTubeIframeAPIReady = onYouTubeIframeAPIReady;
window.openYouTubeInNewTab = openYouTubeInNewTab;
</script>
</body>
</html>
