# timer.html

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>タイマー</title>
<style>
  :root {
    color-scheme: light dark;
    --bg: #f4f5f7;
    --card: #ffffff;
    --text: #1c1c1e;
    --muted: #6b7280;
    --accent: #4f46e5;
    --accent-2: #059669;
    --danger: #dc2626;
    --ring-bg: #e5e7eb;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0e0f12;
      --card: #1a1b1f;
      --text: #f2f2f7;
      --muted: #9ca3af;
      --ring-bg: #2a2b30;
    }
  }
  * { box-sizing: border-box; }
  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Hiragino Sans", "Yu Gothic", sans-serif;
    padding: 24px;
  }
  .app {
    width: 100%;
    max-width: 420px;
    background: var(--card);
    border-radius: 20px;
    padding: 28px 24px 32px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.12);
  }
  .tabs {
    display: flex;
    gap: 8px;
    margin-bottom: 24px;
    background: var(--ring-bg);
    padding: 4px;
    border-radius: 12px;
  }
  .tab {
    flex: 1;
    text-align: center;
    padding: 10px 0;
    border: none;
    background: transparent;
    border-radius: 9px;
    font-size: 14px;
    font-weight: 600;
    color: var(--muted);
    cursor: pointer;
    transition: all 0.2s;
  }
  .tab.active {
    background: var(--card);
    color: var(--accent);
    box-shadow: 0 1px 4px rgba(0,0,0,0.1);
  }
  .panel { display: none; }
  .panel.active { display: block; }

  /* Countdown ring */
  .ring-wrap {
    position: relative;
    width: 260px;
    height: 260px;
    margin: 0 auto 24px;
  }
  svg { transform: rotate(-90deg); width: 100%; height: 100%; }
  circle { fill: none; stroke-width: 10; }
  .ring-bg { stroke: var(--ring-bg); }
  .ring-fg { stroke: var(--accent); stroke-linecap: round; transition: stroke-dashoffset 0.3s linear; }
  .ring-fg.warning { stroke: var(--danger); }
  .time-display {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 44px;
    font-weight: 700;
    font-variant-numeric: tabular-nums;
  }

  .inputs {
    display: flex;
    gap: 10px;
    justify-content: center;
    margin-bottom: 20px;
  }
  .inputs.hidden { display: none; }
  .input-group {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
  }
  .input-group label { font-size: 11px; color: var(--muted); }
  .input-group input {
    width: 64px;
    text-align: center;
    font-size: 20px;
    padding: 8px 4px;
    border-radius: 10px;
    border: 1px solid var(--ring-bg);
    background: var(--bg);
    color: var(--text);
  }
  .input-group input:focus { outline: 2px solid var(--accent); }

  .presets {
    display: flex;
    gap: 8px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 20px;
  }
  .preset-btn {
    padding: 6px 14px;
    border-radius: 999px;
    border: 1px solid var(--ring-bg);
    background: var(--bg);
    color: var(--text);
    font-size: 13px;
    cursor: pointer;
  }
  .preset-btn:hover { border-color: var(--accent); color: var(--accent); }

  .controls {
    display: flex;
    gap: 10px;
    justify-content: center;
  }
  .btn {
    flex: 1;
    max-width: 130px;
    padding: 14px 0;
    border-radius: 12px;
    border: none;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.1s, opacity 0.2s;
  }
  .btn:active { transform: scale(0.96); }
  .btn:disabled { opacity: 0.4; cursor: not-allowed; }
  .btn-start { background: var(--accent-2); color: white; }
  .btn-pause { background: #d97706; color: white; }
  .btn-reset { background: var(--ring-bg); color: var(--text); }

  .lap-list {
    margin-top: 16px;
    max-height: 160px;
    overflow-y: auto;
  }
  .lap-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 4px;
    font-size: 13px;
    border-bottom: 1px solid var(--ring-bg);
    color: var(--muted);
  }
  .lap-item span:first-child { color: var(--text); font-weight: 600; }

  .pulse { animation: pulse 1s infinite; }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }
</style>
</head>
<body>

<div class="app">
  <div class="tabs">
    <button class="tab active" data-panel="countdown">カウントダウン</button>
    <button class="tab" data-panel="stopwatch">ストップウォッチ</button>
  </div>

  <!-- Countdown Panel -->
  <div class="panel active" id="countdown">
    <div class="ring-wrap">
      <svg viewBox="0 0 200 200">
        <circle class="ring-bg" cx="100" cy="100" r="90"></circle>
        <circle class="ring-fg" id="cdRing" cx="100" cy="100" r="90"
                stroke-dasharray="565.48" stroke-dashoffset="0"></circle>
      </svg>
      <div class="time-display" id="cdDisplay">00:00</div>
    </div>

    <div class="inputs" id="cdInputs">
      <div class="input-group">
        <label>時</label>
        <input type="number" id="hh" min="0" max="23" value="0">
      </div>
      <div class="input-group">
        <label>分</label>
        <input type="number" id="mm" min="0" max="59" value="5">
      </div>
      <div class="input-group">
        <label>秒</label>
        <input type="number" id="ss" min="0" max="59" value="0">
      </div>
    </div>

    <div class="presets">
      <button class="preset-btn" data-sec="60">1分</button>
      <button class="preset-btn" data-sec="180">3分</button>
      <button class="preset-btn" data-sec="300">5分</button>
      <button class="preset-btn" data-sec="600">10分</button>
      <button class="preset-btn" data-sec="1800">30分</button>
    </div>

    <div class="controls">
      <button class="btn btn-start" id="cdStart">スタート</button>
      <button class="btn btn-pause" id="cdPause" disabled>一時停止</button>
      <button class="btn btn-reset" id="cdReset">リセット</button>
    </div>
  </div>

  <!-- Stopwatch Panel -->
  <div class="panel" id="stopwatch">
    <div class="ring-wrap">
      <div class="time-display" id="swDisplay" style="position:static; font-size:48px;">00:00.00</div>
    </div>

    <div class="controls">
      <button class="btn btn-start" id="swStart">スタート</button>
      <button class="btn btn-pause" id="swLap" disabled>ラップ</button>
      <button class="btn btn-reset" id="swReset">リセット</button>
    </div>

    <div class="lap-list" id="lapList"></div>
  </div>
</div>

<audio id="beep" preload="auto">
  <source src="data:audio/wav;base64,UklGRl9vT19XQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQAAAAA=" type="audio/wav">
</audio>

<script>
// ---------- Tabs ----------
const tabs = document.querySelectorAll('.tab');
const panels = document.querySelectorAll('.panel');
tabs.forEach(tab => {
  tab.addEventListener('click', () => {
    tabs.forEach(t => t.classList.remove('active'));
    panels.forEach(p => p.classList.remove('active'));
    tab.classList.add('active');
    document.getElementById(tab.dataset.panel).classList.add('active');
  });
});

// ---------- Audio (simple WebAudio beep, no external assets) ----------
function playBeep(times = 3) {
  const ctx = new (window.AudioContext || window.webkitAudioContext)();
  let t = ctx.currentTime;
  for (let i = 0; i < times; i++) {
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.type = 'sine';
    osc.frequency.value = 880;
    gain.gain.setValueAtTime(0.0001, t);
    gain.gain.exponentialRampToValueAtTime(0.3, t + 0.02);
    gain.gain.exponentialRampToValueAtTime(0.0001, t + 0.35);
    osc.connect(gain).connect(ctx.destination);
    osc.start(t);
    osc.stop(t + 0.4);
    t += 0.5;
  }
}

// ---------- Countdown ----------
const hh = document.getElementById('hh');
const mm = document.getElementById('mm');
const ss = document.getElementById('ss');
const cdInputs = document.getElementById('cdInputs');
const cdDisplay = document.getElementById('cdDisplay');
const cdRing = document.getElementById('cdRing');
const cdStart = document.getElementById('cdStart');
const cdPause = document.getElementById('cdPause');
const cdReset = document.getElementById('cdReset');
const CIRC = 2 * Math.PI * 90;

let totalSeconds = 0;
let remaining = 0;
let cdTimer = null;
let cdRunning = false;

function fmt(sec) {
  const h = Math.floor(sec / 3600);
  const m = Math.floor((sec % 3600) / 60);
  const s = Math.floor(sec % 60);
  if (h > 0) {
    return `${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
  }
  return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
}

function updateRing() {
  const ratio = totalSeconds > 0 ? remaining / totalSeconds : 0;
  const offset = CIRC * (1 - ratio);
  cdRing.style.strokeDashoffset = offset;
  cdRing.classList.toggle('warning', ratio < 0.15);
}

function renderCountdown() {
  cdDisplay.textContent = fmt(remaining);
  updateRing();
}

function getInputSeconds() {
  const h = parseInt(hh.value) || 0;
  const m = parseInt(mm.value) || 0;
  const s = parseInt(ss.value) || 0;
  return h * 3600 + m * 60 + s;
}

function setPreset(sec) {
  hh.value = Math.floor(sec / 3600);
  mm.value = Math.floor((sec % 3600) / 60);
  ss.value = sec % 60;
  if (!cdRunning) {
    totalSeconds = sec;
    remaining = sec;
    renderCountdown();
  }
}

document.querySelectorAll('.preset-btn').forEach(btn => {
  btn.addEventListener('click', () => setPreset(parseInt(btn.dataset.sec)));
});

function startCountdown() {
  if (remaining <= 0) {
    totalSeconds = getInputSeconds();
    remaining = totalSeconds;
  }
  if (totalSeconds <= 0) return;

  cdRunning = true;
  cdInputs.classList.add('hidden');
  cdStart.disabled = true;
  cdPause.disabled = false;
  document.querySelector('#countdown .presets').style.display = 'none';

  let last = Date.now();
  cdTimer = setInterval(() => {
    const now = Date.now();
    const delta = (now - last) / 1000;
    last = now;
    remaining -= delta;
    if (remaining <= 0) {
      remaining = 0;
      renderCountdown();
      clearInterval(cdTimer);
      cdRunning = false;
      cdStart.disabled = false;
      cdPause.disabled = true;
      cdDisplay.classList.add('pulse');
      playBeep(4);
      return;
    }
    renderCountdown();
  }, 100);
}

function pauseCountdown() {
  clearInterval(cdTimer);
  cdRunning = false;
  cdStart.disabled = false;
  cdPause.disabled = true;
}

function resetCountdown() {
  clearInterval(cdTimer);
  cdRunning = false;
  totalSeconds = getInputSeconds();
  remaining = totalSeconds;
  cdInputs.classList.remove('hidden');
  document.querySelector('#countdown .presets').style.display = 'flex';
  cdStart.disabled = false;
  cdPause.disabled = true;
  cdDisplay.classList.remove('pulse');
  renderCountdown();
}

cdStart.addEventListener('click', startCountdown);
cdPause.addEventListener('click', pauseCountdown);
cdReset.addEventListener('click', resetCountdown);
[hh, mm, ss].forEach(el => el.addEventListener('input', () => {
  if (!cdRunning) {
    totalSeconds = getInputSeconds();
    remaining = totalSeconds;
    renderCountdown();
  }
}));

resetCountdown();

// ---------- Stopwatch ----------
const swDisplay = document.getElementById('swDisplay');
const swStart = document.getElementById('swStart');
const swLap = document.getElementById('swLap');
const swReset = document.getElementById('swReset');
const lapList = document.getElementById('lapList');

let swElapsed = 0;
let swTimer = null;
let swRunning = false;
let swLastTick = 0;
let lapCount = 0;
let lastLapTime = 0;

function fmtSW(ms) {
  const totalMs = Math.floor(ms);
  const m = Math.floor(totalMs / 60000);
  const s = Math.floor((totalMs % 60000) / 1000);
  const cs = Math.floor((totalMs % 1000) / 10);
  return `${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}.${String(cs).padStart(2,'0')}`;
}

function renderSW() {
  swDisplay.textContent = fmtSW(swElapsed);
}

function startSW() {
  swRunning = true;
  swLastTick = Date.now();
  swStart.textContent = '一時停止';
  swLap.disabled = false;
  swTimer = setInterval(() => {
    const now = Date.now();
    swElapsed += now - swLastTick;
    swLastTick = now;
    renderSW();
  }, 10);
}

function pauseSW() {
  swRunning = false;
  clearInterval(swTimer);
  swStart.textContent = 'スタート';
  swLap.disabled = true;
}

swStart.addEventListener('click', () => {
  if (swRunning) pauseSW();
  else startSW();
});

swLap.addEventListener('click', () => {
  lapCount++;
  const lapTime = swElapsed - lastLapTime;
  lastLapTime = swElapsed;
  const item = document.createElement('div');
  item.className = 'lap-item';
  item.innerHTML = `<span>ラップ ${lapCount}</span><span>${fmtSW(lapTime)}</span><span>${fmtSW(swElapsed)}</span>`;
  lapList.prepend(item);
});

swReset.addEventListener('click', () => {
  pauseSW();
  swElapsed = 0;
  lapCount = 0;
  lastLapTime = 0;
  lapList.innerHTML = '';
  renderSW();
});

renderSW();
</script>

</body>
</html>

```
