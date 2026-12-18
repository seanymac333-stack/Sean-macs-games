# Sean-macs-games
Seans games
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Sean Mac's Jingle Drop</title>
  <meta name="description" content="A festive Christmas Tetris & Match-3 Jewel Quest hybrid game! Play Sean Mac's Jingle Drop and share your high score on Facebook." />
  <style>
    :root {
      --bg-top: #0b1e2d;
      --bg-bot: #163242;
      --panel-bg: rgba(10, 28, 40, 0.78);
      --border-gold: rgba(244, 197, 83, 0.45);
      --text-main: #fff8e7;
      --text-muted: #b7d2df;
      --accent-red: #e03c31;
      --accent-green: #2ecc71;
      --accent-gold: #f4c553;
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
      -webkit-tap-highlight-color: transparent;
      touch-action: manipulation;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100dvh;
      overflow: hidden;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: linear-gradient(180deg, var(--bg-top) 0%, var(--bg-bot) 60%, #1c3f3a 100%);
      color: var(--text-main);
    }

    /* Falling Snow Canvas */
    #snowCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 0;
    }

    /* Twinkling String Lights */
    .lights {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 18px;
      display: flex;
      justify-content: space-around;
      align-items: flex-start;
      pointer-events: none;
      z-index: 2;
      padding: 0 4px;
    }

    .bulb {
      width: 8px;
      height: 11px;
      border-radius: 50% 50% 50% 50% / 40% 40% 60% 60%;
      animation: twinkle 1.8s infinite alternate ease-in-out;
    }
    .bulb:nth-child(4n+1) { background: #ff4d4d; box-shadow: 0 0 8px #ff4d4d; animation-delay: 0s; }
    .bulb:nth-child(4n+2) { background: #ffd166; box-shadow: 0 0 8px #ffd166; animation-delay: 0.45s; }
    .bulb:nth-child(4n+3) { background: #06d6a0; box-shadow: 0 0 8px #06d6a0; animation-delay: 0.9s; }
    .bulb:nth-child(4n+4) { background: #4cc9f0; box-shadow: 0 0 8px #4cc9f0; animation-delay: 1.35s; }

    @keyframes twinkle {
      0% { opacity: 0.45; transform: scale(0.9); }
      100% { opacity: 1; transform: scale(1.1); }
    }

    /* App Container fits 100dvh */
    .app {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 440px;
      height: 100dvh;
      margin: 0 auto;
      padding: 16px 10px max(10px, env(safe-area-inset-bottom));
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
    }

    /* Header & Title */
    .header {
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .title-wrap {
      display: flex;
      flex-direction: column;
      line-height: 1.05;
    }

    .title {
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: 0.3px;
      color: var(--accent-gold);
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.55);
      margin: 0;
    }

    .subtitle {
      font-size: 0.68rem;
      color: var(--text-muted);
      font-weight: 600;
    }

    .top-actions {
      display: flex;
      gap: 6px;
    }

    .icon-btn {
      background: var(--panel-bg);
      border: 1px solid var(--border-gold);
      color: var(--text-main);
      border-radius: 10px;
      padding: 6px 9px;
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }
    .icon-btn:active {
      transform: scale(0.95);
    }

    /* HUD Bar */
    .hud {
      width: 100%;
      display: grid;
      grid-template-columns: 1fr 1fr 1fr 68px;
      gap: 6px;
      align-items: stretch;
    }

    .stat-box {
      background: var(--panel-bg);
      border: 1px solid var(--border-gold);
      border-radius: 10px;
      padding: 4px 6px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }

    .stat-label {
      font-size: 0.6rem;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--text-muted);
      font-weight: 700;
    }

    .stat-val {
      font-size: 0.95rem;
      font-weight: 800;
      color: var(--text-main);
      line-height: 1.15;
    }

    .next-box {
      background: var(--panel-bg);
      border: 1px solid var(--border-gold);
      border-radius: 10px;
      padding: 2px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      backdrop-filter: blur(4px);
    }

    #nextCanvas {
      width: 56px;
      height: 36px;
      display: block;
    }

    /* Game Board Area */
    .board-wrap {
      position: relative;
      flex: 1 1 auto;
      min-height: 0;
      width: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    #gameCanvas {
      height: 100%;
      max-height: 100%;
      max-width: 100%;
      aspect-ratio: 10 / 16;
      background: rgba(6, 17, 26, 0.88);
      border: 2px solid var(--accent-gold);
      border-radius: 14px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.55), inset 0 0 24px rgba(255, 255, 255, 0.04);
      display: block;
    }

    /* Floating combo banner */
    .combo-toast {
      position: absolute;
      top: 14%;
      left: 50%;
      transform: translate(-50%, 0) scale(0.8);
      background: linear-gradient(135deg, #c0392b, #e74c3c);
      border: 2px solid var(--accent-gold);
      color: #fff;
      font-weight: 900;
      font-size: 0.95rem;
      padding: 4px 12px;
      border-radius: 999px;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s ease, transform 0.25s ease;
      white-space: nowrap;
      z-index: 4;
    }
    .combo-toast.show {
      opacity: 1;
      transform: translate(-50%, -10px) scale(1);
    }

    /* Overlays (Start / Game Over / Pause) */
    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(5, 14, 22, 0.84);
      backdrop-filter: blur(5px);
      border-radius: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 20px;
      gap: 12px;
      z-index: 5;
    }
    .overlay.hidden {
      display: none;
    }

    .overlay h2 {
      margin: 0;
      font-size: 1.5rem;
      color: var(--accent-gold);
      text-shadow: 0 2px 10px rgba(244, 197, 83, 0.35);
    }

    .overlay p {
      margin: 0;
      font-size: 0.86rem;
      color: var(--text-muted);
      line-height: 1.4;
      max-width: 260px;
    }

    .btn-primary {
      background: linear-gradient(180deg, #e74c3c 0%, #b8291d 100%);
      color: #fff;
      border: 2px solid var(--accent-gold);
      border-radius: 12px;
      padding: 11px 22px;
      font-size: 0.98rem;
      font-weight: 800;
      cursor: pointer;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.4);
      width: 100%;
      max-width: 210px;
    }
    .btn-primary:active {
      transform: scale(0.96);
    }

    .btn-secondary {
      background: linear-gradient(180deg, #1f7a4c 0%, #145333 100%);
      color: #fff;
      border: 1.5px solid rgba(255, 255, 255, 0.35);
      border-radius: 12px;
      padding: 9px 18px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      width: 100%;
      max-width: 210px;
    }
    .btn-secondary:active {
      transform: scale(0.96);
    }

    /* Mobile Touch Controls */
    .controls {
      width: 100%;
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
      padding-top: 2px;
    }

    .ctrl-btn {
      background: var(--panel-bg);
      border: 1.5px solid var(--border-gold);
      color: var(--text-main);
      border-radius: 12px;
      height: 48px;
      font-size: 1.15rem;
      font-weight: 800;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.35);
      backdrop-filter: blur(4px);
    }
    .ctrl-btn span {
      font-size: 0.56rem;
      font-weight: 700;
      color: var(--text-muted);
      letter-spacing: 0.3px;
      margin-top: 1px;
    }
    .ctrl-btn:active {
      background: rgba(244, 197, 83, 0.25);
      transform: translateY(1px) scale(0.96);
    }
    .ctrl-btn.drop-btn {
      background: rgba(224, 60, 49, 0.35);
      border-color: rgba(244, 197, 83, 0.7);
    }

    .toast {
      position: fixed;
      bottom: 72px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(15, 35, 50, 0.96);
      border: 1px solid var(--accent-gold);
      color: #fff;
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      z-index: 20;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }
    .toast.show {
      opacity: 1;
    }
  </style>
</head>
<body>
  <canvas id="snowCanvas"></canvas>

  <div class="lights" aria-hidden="true">
    <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
    <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
    <div class="bulb"></div><div class="bulb"></div><div class="bulb"></div><div class="bulb"></div>
  </div>

  <div class="app">
    <header class="header">
      <div class="title-wrap">
        <h1 class="title">Sean Mac's Jingle Drop</h1>
        <span class="subtitle">Christmas Tetris &amp; Match-3</span>
      </div>
      <div class="top-actions">
        <button class="icon-btn" id="soundBtn" title="Toggle Sound">🔊</button>
        <button class="icon-btn" id="pauseBtn" title="Pause">⏸</button>
        <button class="icon-btn" id="shareTopBtn" title="Share Score">Share</button>
      </div>
    </header>

    <section class="hud">
      <div class="stat-box">
        <span class="stat-label">Score</span>
        <span class="stat-val" id="scoreVal">0</span>
      </div>
      <div class="stat-box">
        <span class="stat-label">Best</span>
        <span class="stat-val" id="bestVal">0</span>
      </div>
      <div class="stat-box">
        <span class="stat-label">Level</span>
        <span class="stat-val" id="levelVal">1</span>
      </div>
      <div class="next-box">
        <span class="stat-label">Next</span>
        <canvas id="nextCanvas" width="80" height="52"></canvas>
      </div>
    </section>

    <main class="board-wrap">
      <canvas id="gameCanvas" width="300" height="480"></canvas>
      <div class="combo-toast" id="comboToast">x2 COMBO!</div>

      <div class="overlay" id="startOverlay">
        <h2>🎄 Jingle Drop 🎄</h2>
        <p>Drop festive ornament pieces. Complete a full <strong>row</strong> or match <strong>3+ same ornaments</strong> in a line to trigger chain cascades!</p>
        <button class="btn-primary" id="startBtn">Play Game</button>
      </div>

      <div class="overlay hidden" id="pauseOverlay">
        <h2>Paused</h2>
        <p>Take a sip of hot cocoa.</p>
        <button class="btn-primary" id="resumeBtn">Resume</button>
        <button class="btn-secondary" id="restartPauseBtn">Restart</button>
      </div>

      <div class="overlay hidden" id="gameOverOverlay">
        <h2>Game Over!</h2>
        <p id="finalScoreText">Final Score: 0</p>
        <button class="btn-primary" id="playAgainBtn">Play Again</button>
        <button class="btn-secondary" id="shareGameOverBtn">Share on Facebook</button>
      </div>
    </main>

    <nav class="controls" aria-label="Touch Controls">
      <button class="ctrl-btn" id="btnLeft">⬅️<span>Left</span></button>
      <button class="ctrl-btn" id="btnRotate">🔄<span>Rotate</span></button>
      <button class="ctrl-btn" id="btnDown">⬇️<span>Soft</span></button>
      <button class="ctrl-btn drop-btn" id="btnDrop">⏬<span>Drop</span></button>
      <button class="ctrl-btn" id="btnRight">➡️<span>Right</span></button>
    </nav>
  </div>

  <div class="toast" id="toast">Copied to clipboard!</div>

  <script>
    (() => {
      // --- Snow background ---
      const snowCanvas = document.getElementById('snowCanvas');
      const sCtx = snowCanvas.getContext('2d');
      let flakes = [];
      function resizeSnow() {
        snowCanvas.width = window.innerWidth;
        snowCanvas.height = window.innerHeight;
        const count = Math.min(70, Math.floor(window.innerWidth / 6));
        flakes = Array.from({ length: count }, () => ({
          x: Math.random() * snowCanvas.width,
          y: Math.random() * snowCanvas.height,
          r: Math.random() * 2.2 + 0.8,
          s: Math.random() * 0.8 + 0.35,
          d: Math.random() * 0.6 - 0.3
        }));
      }
      resizeSnow();
      window.addEventListener('resize', resizeSnow);

      function drawSnow() {
        sCtx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
        sCtx.fillStyle = 'rgba(255,255,255,0.75)';
        for (const f of flakes) {
          sCtx.beginPath();
          sCtx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
          sCtx.fill();
          f.y += f.s;
          f.x += f.d;
          if (f.y > snowCanvas.height) { f.y = -4; f.x = Math.random() * snowCanvas.width; }
          if (f.x > snowCanvas.width) f.x = 0;
          if (f.x < 0) f.x = snowCanvas.width;
        }
        requestAnimationFrame(drawSnow);
      }
      requestAnimationFrame(drawSnow);

      // --- Web Audio SFX ---
      let audioCtx = null;
      let soundEnabled = true;
      function playTone(freq, dur = 0.08, type = 'sine', vol = 0.08) {
        if (!soundEnabled) return;
        try {
          if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
          if (audioCtx.state === 'suspended') audioCtx.resume();
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();
          osc.type = type;
          osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
          gain.gain.setValueAtTime(vol, audioCtx.currentTime);
          gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start();
          osc.stop(audioCtx.currentTime + dur);
        } catch (e) {}
      }
      function playMatchSound(combo) {
        const base = 440 + Math.min(combo, 6) * 70;
        playTone(base, 0.1, 'triangle', 0.1);
        setTimeout(() => playTone(base * 1.25, 0.14, 'triangle', 0.1), 65);
      }

      // --- Game Constants ---
      const COLS = 10;
      const ROWS = 16;
      const TILE = 30;
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const nextCanvas = document.getElementById('nextCanvas');
      const nCtx = nextCanvas.getContext('2d');

      const ORNAMENTS = [
        null,
        { name: 'red',   main: '#e63946', light: '#ff9ea6', dark: '#8d1320', icon: '★' },
        { name: 'green', main: '#2a9d5c', light: '#8ef0b5', dark: '#11542f', icon: '❄' },
        { name: 'gold',  main: '#f4c553', light: '#fff2a8', dark: '#9e7012', icon: '♦' },
        { name: 'blue',  main: '#3a86ff', light: '#a6c8ff', dark: '#16428a', icon: '●' },
        { name: 'purple',main: '#9b5de5', light: '#dcb8ff', dark: '#4f1e8a', icon: '✦' },
        { name: 'cyan',  main: '#00bbf9', light: '#99e9ff', dark: '#005d7d', icon: '♥' }
      ];

      const SHAPES = [
        [[1, 1, 1, 1]],
        [[1, 1], [1, 1]],
        [[0, 1, 0], [1, 1, 1]],
        [[1, 0, 0], [1, 1, 1]],
        [[0, 0, 1], [1, 1, 1]],
        [[0, 1, 1], [1, 1, 0]],
        [[1, 1, 0], [0, 1, 1]]
      ];

      // --- Game State ---
      let board = [];
      let current = null;
      let nextPiece = null;
      let particles = [];
      let score = 0;
      let best = Number(localStorage.getItem('seanmac_jingle_best') || 0);
      let level = 1;
      let clearedTotal = 0;
      let gameState = 'start'; // start | playing | resolving | paused | gameover
      let dropTimer = 0;
      let lastTime = 0;
      let comboCount = 0;

      const scoreEl = document.getElementById('scoreVal');
      const bestEl = document.getElementById('bestVal');
      const levelEl = document.getElementById('levelVal');
      const comboToast = document.getElementById('comboToast');
      const toastEl = document.getElementById('toast');

      bestEl.textContent = best;

      function createBoard() {
        board = Array.from({ length: ROWS }, () => Array(COLS).fill(0));
      }

      function randomColor() {
        return Math.floor(Math.random() * 5) + 1;
      }

      function createPiece() {
        const template = SHAPES[Math.floor(Math.random() * SHAPES.length)];
        const cells = template.map(row => row.map(v => (v ? randomColor() : 0)));
        return {
          matrix: cells,
          x: Math.floor((COLS - cells[0].length) / 2),
          y: 0
        };
      }

      function rotateMatrix(matrix) {
        const rows = matrix.length;
        const cols = matrix[0].length;
        const res = Array.from({ length: cols }, () => Array(rows).fill(0));
        for (let r = 0; r < rows; r++) {
          for (let c = 0; c < cols; c++) {
            res[c][rows - 1 - r] = matrix[r][c];
          }
        }
        return res;
      }

      function collides(px, py, mat) {
        for (let r = 0; r < mat.length; r++) {
          for (let c = 0; c < mat[r].length; c++) {
            if (!mat[r][c]) continue;
            const nx = px + c;
            const ny = py + r;
            if (nx < 0 || nx >= COLS || ny >= ROWS) return true;
            if (ny >= 0 && board[ny][nx]) return true;
          }
        }
        return false;
      }

      function spawnSparkles(col, row, colorHex, count = 8) {
        const cx = col * TILE + TILE / 2;
        const cy = row * TILE + TILE / 2;
        for (let i = 0; i < count; i++) {
          const ang = Math.random() * Math.PI * 2;
          const spd = Math.random() * 2.6 + 0.8;
          particles.push({
            x: cx, y: cy,
            vx: Math.cos(ang) * spd,
            vy: Math.sin(ang) * spd - 0.8,
            life: 1,
            color: i % 2 === 0 ? '#fff' : colorHex,
            size: Math.random() * 3 + 2
          });
        }
      }

      function showCombo(text) {
        comboToast.textContent = text;
        comboToast.classList.add('show');
        clearTimeout(showCombo._t);
        showCombo._t = setTimeout(() => comboToast.classList.remove('show'), 950);
      }

      function showToast(msg) {
        toastEl.textContent = msg;
        toastEl.classList.add('show');
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => toastEl.classList.remove('show'), 1900);
      }

      function updateHUD() {
        scoreEl.textContent = score;
        if (score > best) {
          best = score;
          localStorage.setItem('seanmac_jingle_best', best);
        }
        bestEl.textContent = best;
        level = Math.floor(clearedTotal / 12) + 1;
        levelEl.textContent = level;
      }

      function drawOrnament(context, x, y, size, colorId, alpha = 1) {
        const orn = ORNAMENTS[colorId];
        if (!orn) return;
        const cx = x + size / 2;
        const cy = y + size / 2;
        const rad = size * 0.43;

        context.save();
        context.globalAlpha = alpha;

        // Gold ornament cap
        context.fillStyle = '#f4c553';
        context.fillRect(cx - rad * 0.28, cy - rad - 1.5, rad * 0.56, 3.2);

        // Glossy bulb
        const grad = context.createRadialGradient(cx - rad * 0.3, cy - rad * 0.3, rad * 0.1, cx, cy, rad);
        grad.addColorStop(0, orn.light);
        grad.addColorStop(0.55, orn.main);
        grad.addColorStop(1, orn.dark);

        context.beginPath();
        context.arc(cx, cy + 1, rad, 0, Math.PI * 2);
        context.fillStyle = grad;
        context.fill();

        // Subtle rim
        context.strokeStyle = 'rgba(255,255,255,0.28)';
        context.lineWidth = 1;
        context.stroke();

        // Center motif
        context.fillStyle = 'rgba(255,255,255,0.82)';
        context.font = `bold ${Math.max(9, Math.floor(size * 0.38))}px sans-serif`;
        context.textAlign = 'center';
        context.textBaseline = 'middle';
        context.fillText(orn.icon, cx, cy + 1.5);

        context.restore();
      }

      function drawNext() {
        nCtx.clearRect(0, 0, nextCanvas.width, nextCanvas.height);
        if (!nextPiece) return;
        const m = nextPiece.matrix;
        const cell = 14;
        const ox = (nextCanvas.width - m[0].length * cell) / 2;
        const oy = (nextCanvas.height - m.length * cell) / 2;
        for (let r = 0; r < m.length; r++) {
          for (let c = 0; c < m[r].length; c++) {
            if (m[r][c]) drawOrnament(nCtx, ox + c * cell, oy + r * cell, cell, m[r][c]);
          }
        }
      }

      function getGhostY() {
        let gy = current.y;
        while (!collides(current.x, gy + 1, current.matrix)) gy++;
        return gy;
      }

      function render() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Subtle grid
        ctx.strokeStyle = 'rgba(255,255,255,0.05)';
        ctx.lineWidth = 1;
        for (let r = 0; r <= ROWS; r++) {
          ctx.beginPath(); ctx.moveTo(0, r * TILE); ctx.lineTo(COLS * TILE, r * TILE); ctx.stroke();
        }
        for (let c = 0; c <= COLS; c++) {
          ctx.beginPath(); ctx.moveTo(c * TILE, 0); ctx.lineTo(c * TILE, ROWS * TILE); ctx.stroke();
        }

        // Placed board
        for (let r = 0; r < ROWS; r++) {
          for (let c = 0; c < COLS; c++) {
            if (board[r][c]) drawOrnament(ctx, c * TILE, r * TILE, TILE, board[r][c]);
          }
        }

        // Ghost + active piece
        if (current && (gameState === 'playing' || gameState === 'paused')) {
          const gy = getGhostY();
          for (let r = 0; r < current.matrix.length; r++) {
            for (let c = 0; c < current.matrix[r].length; c++) {
              const val = current.matrix[r][c];
              if (!val) continue;
              drawOrnament(ctx, (current.x + c) * TILE, (gy + r) * TILE, TILE, val, 0.22);
            }
          }
          for (let r = 0; r < current.matrix.length; r++) {
            for (let c = 0; c < current.matrix[r].length; c++) {
              const val = current.matrix[r][c];
              if (!val) continue;
              drawOrnament(ctx, (current.x + c) * TILE, (current.y + r) * TILE, TILE, val, 1);
            }
          }
        }

        // Sparkle particles
        for (let i = particles.length - 1; i >= 0; i--) {
          const p = particles[i];
          ctx.save();
          ctx.globalAlpha = Math.max(0, p.life);
          ctx.fillStyle = p.color;
          ctx.beginPath();
          ctx.arc(p.x, p.y, p.size * p.life, 0, Math.PI * 2);
          ctx.fill();
          ctx.restore();
          p.x += p.vx;
          p.y += p.vy;
          p.vy += 0.08;
          p.life -= 0.035;
          if (p.life <= 0) particles.splice(i, 1);
        }
      }

      function applyGravity() {
        let moved = false;
        for (let c = 0; c < COLS; c++) {
          let write = ROWS - 1;
          for (let r = ROWS - 1; r >= 0; r--) {
            if (board[r][c]) {
              if (write !== r) {
                board[write][c] = board[r][c];
                board[r][c] = 0;
                moved = true;
              }
              write--;
            }
          }
        }
        return moved;
      }

      function findMatches() {
        const toClear = new Set();

        // 1. Full Tetris rows
        let fullRows = 0;
        for (let r = 0; r < ROWS; r++) {
          if (board[r].every(cell => cell !== 0)) {
            fullRows++;
            for (let c = 0; c < COLS; c++) toClear.add(`${r},${c}`);
          }
        }

        // 2. Match-3+ horizontal
        for (let r = 0; r < ROWS; r++) {
          let run = 1;
          for (let c = 1; c <= COLS; c++) {
            if (c < COLS && board[r][c] && board[r][c] === board[r][c - 1]) {
              run++;
            } else {
              if (run >= 3) {
                for (let k = c - run; k < c; k++) toClear.add(`${r},${k}`);
              }
              run = 1;
            }
          }
        }

        // 3. Match-3+ vertical
        for (let c = 0; c < COLS; c++) {
          let run = 1;
          for (let r = 1; r <= ROWS; r++) {
            if (r < ROWS && board[r][c] && board[r][c] === board[r - 1][c]) {
              run++;
            } else {
              if (run >= 3) {
                for (let k = r - run; k < r; k++) toClear.add(`${k},${c}`);
              }
              run = 1;
            }
          }
        }

        return { toClear, fullRows };
      }

      function resolveMatches() {
        const { toClear, fullRows } = findMatches();
        if (toClear.size === 0) {
          comboCount = 0;
          spawnNextPiece();
          return;
        }

        gameState = 'resolving';
        comboCount++;
        playMatchSound(comboCount);

        for (const key of toClear) {
          const [r, c] = key.split(',').map(Number);
          const colorId = board[r][c];
          if (colorId) {
            spawnSparkles(c, r, ORNAMENTS[colorId].main, 7);
            board[r][c] = 0;
          }
        }

        const gained = (toClear.size * 30 + fullRows * 120) * comboCount;
        score += gained;
        clearedTotal += toClear.size;
        updateHUD();

        if (fullRows > 0) showCombo(`LINE CLEAR! +${gained}`);
        else if (comboCount > 1) showCombo(`x${comboCount} CASCADE! +${gained}`);
        else showCombo(`MATCH! +${gained}`);

        setTimeout(() => {
          applyGravity();
          resolveMatches();
        }, 210);
      }

      function lockPiece() {
        for (let r = 0; r < current.matrix.length; r++) {
          for (let c = 0; c < current.matrix[r].length; c++) {
            if (current.matrix[r][c]) {
              const br = current.y + r;
              const bc = current.x + c;
              if (br >= 0 && br < ROWS && bc >= 0 && bc < COLS) {
                board[br][bc] = current.matrix[r][c];
              }
            }
          }
        }
        playTone(180, 0.06, 'square', 0.05);
        current = null;
        comboCount = 0;
        resolveMatches();
      }

      function spawnNextPiece() {
        current = nextPiece || createPiece();
        nextPiece = createPiece();
        drawNext();
        if (collides(current.x, current.y, current.matrix)) {
          endGame();
        } else {
          gameState = 'playing';
        }
      }

      function startGame() {
        createBoard();
        score = 0;
        clearedTotal = 0;
        level = 1;
        comboCount = 0;
        dropTimer = 0;
        updateHUD();
        nextPiece = createPiece();
        spawnNextPiece();
        document.getElementById('startOverlay').classList.add('hidden');
        document.getElementById('pauseOverlay').classList.add('hidden');
        document.getElementById('gameOverOverlay').classList.add('hidden');
      }

      function endGame() {
        gameState = 'gameover';
        playTone(150, 0.35, 'sawtooth', 0.09);
        document.getElementById('finalScoreText').textContent = `Final Score: ${score}  •  Best: ${best}`;
        document.getElementById('gameOverOverlay').classList.remove('hidden');
      }

      function togglePause() {
        if (gameState === 'playing') {
          gameState = 'paused';
          document.getElementById('pauseOverlay').classList.remove('hidden');
        } else if (gameState === 'paused') {
          gameState = 'playing';
          document.getElementById('pauseOverlay').classList.add('hidden');
        }
      }

      // --- Controls ---
      function move(dx) {
        if (gameState !== 'playing' || !current) return;
        if (!collides(current.x + dx, current.y, current.matrix)) {
          current.x += dx;
          playTone(260, 0.03, 'sine', 0.03);
        }
      }

      function rotate() {
        if (gameState !== 'playing' || !current) return;
        const rot = rotateMatrix(current.matrix);
        const kicks = [0, -1, 1, -2, 2];
        for (const k of kicks) {
          if (!collides(current.x + k, current.y, rot)) {
            current.x += k;
            current.matrix = rot;
            playTone(340, 0.04, 'triangle', 0.04);
            return;
          }
        }
      }

      function softDrop() {
        if (gameState !== 'playing' || !current) return;
        if (!collides(current.x, current.y + 1, current.matrix)) {
          current.y++;
          score += 1;
          updateHUD();
        } else {
          lockPiece();
        }
      }

      function hardDrop() {
        if (gameState !== 'playing' || !current) return;
        let dist = 0;
        while (!collides(current.x, current.y + 1, current.matrix)) {
          current.y++;
          dist++;
        }
        score += dist * 2;
        updateHUD();
        lockPiece();
      }

      // Share Score
      async function shareScore() {
        const text = `🎄 I just scored ${score} points on Sean Mac's Jingle Drop! Can you beat my score? 🎅✨`;
        try {
          if (navigator.clipboard && navigator.clipboard.writeText) {
            await navigator.clipboard.writeText(text);
            showToast('Score copied for Facebook!');
          } else {
            prompt('Copy and paste to Facebook:', text);
          }
        } catch (e) {
          prompt('Copy and paste to Facebook:', text);
        }
      }

      // Button bindings
      document.getElementById('startBtn').addEventListener('click', startGame);
      document.getElementById('playAgainBtn').addEventListener('click', startGame);
      document.getElementById('restartPauseBtn').addEventListener('click', startGame);
      document.getElementById('pauseBtn').addEventListener('click', togglePause);
      document.getElementById('resumeBtn').addEventListener('click', togglePause);
      document.getElementById('shareTopBtn').addEventListener('click', shareScore);
      document.getElementById('shareGameOverBtn').addEventListener('click', shareScore);

      document.getElementById('soundBtn').addEventListener('click', (e) => {
        soundEnabled = !soundEnabled;
        e.currentTarget.textContent = soundEnabled ? '🔊' : '🔇';
      });

      document.getElementById('btnLeft').addEventListener('click', () => move(-1));
      document.getElementById('btnRight').addEventListener('click', () => move(1));
      document.getElementById('btnRotate').addEventListener('click', rotate);
      document.getElementById('btnDown').addEventListener('click', softDrop);
      document.getElementById('btnDrop').addEventListener('click', hardDrop);

      window.addEventListener('keydown', (e) => {
        if (gameState !== 'playing') {
          if (e.key === 'p' || e.key === 'P') togglePause();
          return;
        }
        if (e.key === 'ArrowLeft') move(-1);
        else if (e.key === 'ArrowRight') move(1);
        else if (e.key === 'ArrowUp') rotate();
        else if (e.key === 'ArrowDown') softDrop();
        else if (e.key === ' ') { e.preventDefault(); hardDrop(); }
        else if (e.key === 'p' || e.key === 'P') togglePause();
      });

      // Main Loop
      function loop(time) {
        const dt = time - lastTime;
        lastTime = time;
        if (gameState === 'playing') {
          const interval = Math.max(170, 760 - (level - 1) * 55);
          dropTimer += dt;
          if (dropTimer >= interval) {
            dropTimer = 0;
            if (!collides(current.x, current.y + 1, current.matrix)) {
              current.y++;
            } else {
              lockPiece();
            }
          }
        }
        render();
        requestAnimationFrame(loop);
      }

      createBoard();
      requestAnimationFrame(loop);
    })();
  </script>
</body>
</html>
