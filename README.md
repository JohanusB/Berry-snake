<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover" />
<title>Berry Snake — Playable</title>
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Berry Snake">
<style>
  :root{
    --bg:#071026; --panel:#0e2538; --muted:#9fb0c8; --ui:#eaf5ff;
    --snake:#66ff99; --snake2:#4be182; --berry:#ff4d6d;
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial; background:linear-gradient(180deg,#071122,#021018); color:var(--ui);}
  .center{min-height:100%;display:flex;align-items:center;justify-content:center;padding:18px}
  .app{width:100%;max-width:1100px; display:grid; grid-template-columns: 480px 1fr; gap:18px;}
  canvas{width:100%;max-width:480px;height:auto;background:#071224;border-radius:12px;display:block;}
  .sidebar{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:16px;border-radius:12px;}
  h1{margin:0;font-size:20px}
  .score{font-size:26px;margin-top:8px}
  .controls{margin-top:12px;display:flex;gap:8px;flex-wrap:wrap}
  button{background:var(--panel);border:1px solid rgba(255,255,255,0.04); color:var(--ui); padding:8px 12px;border-radius:8px;cursor:pointer}
  .small{padding:6px 8px;font-size:13px;border-radius:6px}
  .hint{color:var(--muted);font-size:13px;margin-top:10px}
  .panel-section{margin-top:14px}
  .levels {display:flex;flex-direction:column;gap:8px;margin-top:8px}
  .level-row{display:flex;justify-content:space-between;align-items:center;padding:8px;background:rgba(255,255,255,0.02);border-radius:8px}
  .store-coin{background:#ffd966;color:#072120;padding:6px 8px;border-radius:8px;font-weight:600}
  .hud{display:flex;gap:12px;align-items:center;margin-top:10px}
  .touch-controls{position:relative;width:100%;max-width:480px;height:480px;margin-top:10px;pointer-events:none}
  .dpad, .btns{position:absolute;pointer-events:auto}
  .dpad{left:8px;bottom:8px;width:120px;height:120px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(0,0,0,0.1))}
  .btns{right:8px;bottom:8px;width:120px;height:120px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(0,0,0,0.1))}
  .dpad button, .btns button{position:absolute;width:40px;height:40px;border-radius:8px;border:none;background:rgba(255,255,255,0.04); color:var(--ui); font-weight:700}
  .up{left:40px;top:8px} .down{left:40px;bottom:8px} .left{left:8px;top:40px} .right{right:8px;top:40px}
  .btns .a{right:20px;bottom:60px} .btns .b{right:60px;bottom:20px}
  .leaderboard{margin-top:12px}
  .lb-item{display:flex;justify-content:space-between;padding:6px 8px;background:rgba(255,255,255,0.015);border-radius:6px;margin-top:6px}
  .badge{background:rgba(255,255,255,0.03);padding:4px 8px;border-radius:6px;font-weight:600}
  footer{color:var(--muted);font-size:12px;margin-top:12px}
  .overlay{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;pointer-events:none}
  .overlay .label{background:rgba(0,0,0,0.6);padding:10px 16px;border-radius:999px;color:var(--ui);font-weight:700}
  @media (max-width:940px){
    .app{grid-template-columns:1fr; justify-items:center}
    canvas{max-width:360px;height:auto}
    .touch-controls{max-width:360px;height:360px}
  }
</style>
</head>
<body>
<div class="center">
<div class="app" id="appRoot">
  <div style="position:relative">
    <canvas id="board" width="480" height="480" role="img" aria-label="Berry Snake game board"></canvas>

    <div class="touch-controls" id="touchRoot" aria-hidden="false">
      <div class="dpad" id="dpad" style="display:block">
        <button class="up" data-dir="up">▲</button>
        <button class="down" data-dir="down">▼</button>
        <button class="left" data-dir="left">◀</button>
        <button class="right" data-dir="right">▶</button>
      </div>
      <div class="btns" id="btns" style="display:block">
        <button class="a" id="btnA">⏯</button>
        <button class="b" id="btnB">⚡</button>
      </div>
      <div class="overlay" style="pointer-events:none"><div class="label" id="mobileHint">Tap or swipe</div></div>
    </div>
  </div>

  <div class="sidebar">
    <h1>Berry Snake — Playable</h1>
    <div class="score">Score: <span id="score">0</span></div>
    <div class="hud">
      <div class="badge">Lives: <span id="lives">1</span></div>
      <div class="badge">Speed: <span id="speedDisplay">—</span></div>
      <div class="store-coin">Coins: <span id="coins">0</span></div>
    </div>

    <div class="controls">
      <button id="startBtn">Start</button>
      <button id="pauseBtn" class="small">Pause</button>
      <button id="resetBtn" class="small">Reset</button>
      <button id="toggleTouch" class="small">Toggle Touch</button>
    </div>

    <div class="panel-section">
      <strong>Levels</strong>
      <div class="levels" id="levels"></div>
    </div>

    <div class="panel-section">
      <strong>Berry types</strong>
      <div style="margin-top:8px;color:var(--muted);font-size:13px">
        • Normal (red): +1 length, +1 coin<br>
        • Speed (orange): temporary speed boost<br>
        • Slow (blue): temporary slow + bonus points<br>
        • Shrink (purple): shortens snake by 2 segments<br>
        • Double (gold): double points for a bit
      </div>
    </div>

    <div class="panel-section">
      <strong>High scores (this device)</strong>
      <div id="leaderboard" class="leaderboard"></div>
    </div>

    <footer>
      Controls: Arrow keys / WASD / on-screen dpad / swipe. Space = pause.<br>
      To install on iPhone: open in Safari → Share → Add to Home Screen.
    </footer>
  </div>
</div>
</div>

<script>
/* Playable Berry Snake — with WebAudio sounds + mobile polish.
   Save as "berry_snake_playable.html" and host via HTTPS (GitHub Pages / Netlify / Vercel).
*/

// ---------- CONFIG ----------
const GRID = 24;
const CELL_PX = 20;
const CANVAS_PIXELS = GRID * CELL_PX;
const BASE_SPEED = 8;
const MAX_SPEED = 26;
const EFFECT_DURATION_MS = 5000;
const COINS_PER_NORMAL = 1;

// ---------- DOM ----------
const canvas = document.getElementById('board');
const ctx = canvas.getContext('2d');
canvas.width = CANVAS_PIXELS; canvas.height = CANVAS_PIXELS;
const scoreEl = document.getElementById('score');
const speedEl = document.getElementById('speedDisplay');
const livesEl = document.getElementById('lives');
const coinsEl = document.getElementById('coins');
const startBtn = document.getElementById('startBtn');
const pauseBtn = document.getElementById('pauseBtn');
const resetBtn = document.getElementById('resetBtn');
const toggleTouchBtn = document.getElementById('toggleTouch');
const levelsContainer = document.getElementById('levels');
const leaderboardEl = document.getElementById('leaderboard');
const touchRoot = document.getElementById('touchRoot');
const dpad = document.getElementById('dpad');
const btnA = document.getElementById('btnA');
const btnB = document.getElementById('btnB');

// ---------- STORAGE HELPERS ----------
function saveJSON(k,v){ localStorage.setItem(k, JSON.stringify(v)); }
function loadJSON(k){ try{ const v = localStorage.getItem(k); return v ? JSON.parse(v) : null } catch(e){return null} }
function saveInt(k,v){ localStorage.setItem(k, String(v)); }
function loadInt(k,def=0){ const v = localStorage.getItem(k); return v ? parseInt(v,10) : def; }

// ---------- AUDIO (WebAudio) ----------
let audioCtx = null;
function ensureAudioCtx(){
  if(!audioCtx){
    audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  }
}

// simple effect players
function playEat(){
  ensureAudioCtx();
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type = 'sine';
  o.frequency.setValueAtTime(600, t);
  o.frequency.exponentialRampToValueAtTime(900, t+0.08);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(0.12, t+0.02);
  g.gain.exponentialRampToValueAtTime(0.0001, t+0.12);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t+0.14);
}

function playSpeed(){
  ensureAudioCtx();
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type='triangle';
  o.frequency.setValueAtTime(400, t);
  o.frequency.linearRampToValueAtTime(1100, t+0.22);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.linearRampToValueAtTime(0.14, t+0.02);
  g.gain.linearRampToValueAtTime(0.0001, t+0.3);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t+0.32);
}

function playShrink(){
  ensureAudioCtx();
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type='sawtooth';
  o.frequency.setValueAtTime(220, t);
  o.frequency.exponentialRampToValueAtTime(120, t+0.12);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(0.12, t+0.02);
  g.gain.exponentialRampToValueAtTime(0.0001, t+0.18);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t+0.2);
}

function playDie(){
  ensureAudioCtx();
  const t = audioCtx.currentTime;
  const o = audioCtx.createOscillator();
  const g = audioCtx.createGain();
  o.type='square';
  o.frequency.setValueAtTime(120, t);
  o.frequency.exponentialRampToValueAtTime(40, t+0.6);
  g.gain.setValueAtTime(0.0001, t);
  g.gain.exponentialRampToValueAtTime(0.25, t+0.02);
  g.gain.exponentialRampToValueAtTime(0.0001, t+0.7);
  o.connect(g); g.connect(audioCtx.destination);
  o.start(t); o.stop(t+0.75);
}

// vibration helper (if supported)
function vib(ms){ try{ if(navigator.vibrate) navigator.vibrate(ms); } catch(e){} }

// ---------- GAME STATE ----------
let snake = [];
let dir = {x:1,y:0}, nextDir = {x:1,y:0};
let berry = null;
let alive = false, paused=false;
let score=0;
let framesPerSecond=BASE_SPEED, lastFrameTime=0;
let effects = {};
let levelId = 'level0';
let coins = loadInt('bs_coins',0);
let lives = 1;
let highScores = loadJSON('bs_highscores') || {};
let ownedLevels = loadJSON('bs_owned_levels') || { level0:true };

// ---------- LEVELS ----------
const LEVELS = [
  { id:'level0', name:'Classic', price:0, walls:[] },
  { id:'level1', name:'Boxed In', price:20, walls: generateBoxWalls(6) },
  { id:'level2', name:'Cross', price:40, walls: generateCrossWalls() },
  { id:'level3', name:'Maze', price:80, walls: generateMazeWalls() }
];

// ---------- BERRIES ----------
const BERRY_TYPES = [
  { type:'normal', color:'#ff4d6d', desc:'+1 length, +1 coin', weight:60 },
  { type:'speed', color:'#ff9a3c', desc:'speed boost', weight:12 },
  { type:'slow', color:'#4da6ff', desc:'slow (bonus pts)', weight:10 },
  { type:'shrink', color:'#9b59b6', desc:'shrink', weight:8 },
  { type:'double', color:'#ffd166', desc:'double pts', weight:10 }
];

// ---------- UI INIT ----------
initUI();
initGame();
draw();

function initUI(){
  // populate levels UI
  levelsContainer.innerHTML='';
  LEVELS.forEach(l=>{
    const row=document.createElement('div'); row.className='level-row';
    const left=document.createElement('div'); left.innerHTML=`<strong>${l.name}</strong><div style="font-size:12px;color:var(--muted)">${l.price>0? l.price+' coins' : 'free'}</div>`;
    const right=document.createElement('div');
    const selectBtn=document.createElement('button'); selectBtn.textContent=(l.id===levelId?'Selected':'Play');
    selectBtn.onclick=()=>{ levelId=l.id; updateLevelSelection(); initGame(); draw(); };
    const buyBtn=document.createElement('button'); buyBtn.textContent=ownedLevels[l.id]? 'Owned' : 'Buy';
    buyBtn.onclick=()=>{ attemptBuyLevel(l); };
    right.appendChild(selectBtn); right.appendChild(buyBtn);
    row.appendChild(left); row.appendChild(right);
    levelsContainer.appendChild(row);
    l._selectBtn = selectBtn; l._buyBtn=buyBtn;
  });
  updateLevelSelection();

  // buttons
  startBtn.onclick = ()=>{ if(!alive) initGame(); paused=false; startLoop(); };
  pauseBtn.onclick = togglePause;
  resetBtn.onclick = ()=>{ initGame(); draw(); };
  toggleTouchBtn.onclick = ()=>{ touchRoot.style.display = touchRoot.style.display==='none' ? 'block' : 'none'; };

  // keyboard
  window.addEventListener('keydown', e=>{
    if(!alive && (e.key==='Enter' || e.key===' ')) { initGame(); startLoop(); return; }
    if(e.key===' ') { togglePause(); return; }
    const k=e.key.toLowerCase();
    if(['arrowup','w'].includes(k)) setDirection({x:0,y:-1});
    if(['arrowdown','s'].includes(k)) setDirection({x:0,y:1});
    if(['arrowleft','a'].includes(k)) setDirection({x:-1,y:0});
    if(['arrowright','d'].includes(k)) setDirection({x:1,y:0});
  });

  // touch dpad
  dpad.querySelectorAll('button').forEach(b=>{
    b.addEventListener('touchstart', (ev)=>{ ev.preventDefault(); setDirection(dirMap(b.dataset.dir)); });
    b.addEventListener('mousedown', ()=>{ setDirection(dirMap(b.dataset.dir)); });
  });
  btnA.addEventListener('touchstart', (e)=>{ e.preventDefault(); togglePause(); });
  btnA.addEventListener('mousedown', ()=>{ togglePause(); });
  btnB.addEventListener('touchstart', (e)=>{ e.preventDefault(); activateEffect('speedBoost',2000); });
  btnB.addEventListener('mousedown', ()=>{ activateEffect('speedBoost',2000); });

  addSwipeListener(canvas, (dirStr)=> setDirection(dirMap(dirStr)) );
  renderLocalLeaderboard();
  updateHUD();
}

// ---------- GAME CORE ----------
function initGame(){
  const mid = Math.floor(GRID/2);
  snake=[ {x:mid,y:mid}, {x:mid-1,y:mid}, {x:mid-2,y:mid} ];
  dir={x:1,y:0}; nextDir={...dir};
  score=0; alive=true; paused=false;
  framesPerSecond=BASE_SPEED; effects={}; lives=1;
  spawnBerry(); lastFrameTime = performance.now();
  updateHUD();
}

function startLoop(){ lastFrameTime=performance.now(); requestAnimationFrame(loop); }
function togglePause(){ paused=!paused; pauseBtn.textContent = paused ? 'Resume' : 'Pause'; if(!paused && alive){ lastFrameTime=performance.now(); requestAnimationFrame(loop); } }

function loop(ts){
  if(paused || !alive) return;
  const msPerFrame = 1000 / framesPerSecond;
  if(ts - lastFrameTime >= msPerFrame){
    update(); draw(); lastFrameTime = ts;
  }
  requestAnimationFrame(loop);
}

function update(){
  // effect timeouts
  const now = Date.now();
  for(const k of Object.keys(effects)) if(effects[k] <= now) delete effects[k];

  framesPerSecond = BASE_SPEED;
  if(effects.speedBoost) framesPerSecond = Math.min(MAX_SPEED, framesPerSecond + 6);
  if(effects.slow) framesPerSecond = Math.max(2, framesPerSecond - 4);
  speedEl.textContent = Math.round(framesPerSecond);

  dir = {...nextDir};
  const head = {x: snake[0].x + dir.x, y: snake[0].y + dir.y};
  const lvl = getLevelById(levelId);

  // collisions
  if(head.x < 0 || head.x >= GRID || head.y < 0 || head.y >= GRID || lvl.walls.some(w=>w.x===head.x&&w.y===head.y)){
    // die
    playDie(); vib(200);
    die(); return;
  }
  if(snake.some(seg => seg.x===head.x && seg.y===head.y)){ playDie(); vib(200); die(); return; }

  snake.unshift(head);

  if(berry && head.x===berry.x && head.y===berry.y){
    // eaten
    handleBerry(berry.type);
    spawnBerry();
  } else {
    snake.pop();
  }
}

function die(){
  alive=false;
  const earned = Math.floor(score/2);
  coins = loadInt('bs_coins',0) + earned;
  saveInt('bs_coins', coins);
  updateHUD();
  saveHighScore(levelId, score);
  renderLocalLeaderboard();
}

function handleBerry(type){
  // base: +1 score and coin for normal
  if(type==='normal'){
    score += 1; coins += COINS_PER_NORMAL; saveInt('bs_coins', coins); playEat(); vib(40);
  } else if(type==='speed'){
    activateEffect('speedBoost', EFFECT_DURATION_MS); score += 1; playSpeed(); vib(60);
  } else if(type==='slow'){
    activateEffect('slow', EFFECT_DURATION_MS); score += 2; playEat(); vib(30);
  } else if(type==='shrink'){
    for(let i=0;i<2;i++) if(snake.length>1) snake.pop();
    score += 1; playShrink(); vib(80);
  } else if(type==='double'){
    activateEffect('doublePoints', EFFECT_DURATION_MS*1.2); score += 1; playEat(); vib(50);
  }
  // small speedup over time
  framesPerSecond = Math.min(MAX_SPEED, framesPerSecond + 0.25);
  updateHUD();
}

function activateEffect(key, durationMs){
  effects[key] = Date.now() + durationMs;
  flashLabel(key);
}

// ---------- DRAW ----------
function draw(){
  ctx.fillStyle = '#071224'; ctx.fillRect(0,0,canvas.width,canvas.height);
  ctx.strokeStyle = '#0c2030'; ctx.lineWidth=1;
  for(let i=0;i<=GRID;i++){ const pos=i*CELL_PX+0.5; ctx.beginPath(); ctx.moveTo(pos,0); ctx.lineTo(pos,canvas.height); ctx.stroke(); ctx.beginPath(); ctx.moveTo(0,pos); ctx.lineTo(canvas.width,pos); ctx.stroke(); }

  // draw walls
  const lvl = getLevelById(levelId);
  ctx.fillStyle = '#163241'; lvl.walls.forEach(w=> drawCell(w.x,w.y,'#163241',6));

  // berry
  if(berry) drawCell(berry.x,berry.y, berry.color, 6, true);

  // snake
  for(let i=snake.length-1;i>=0;i--){
    const s = snake[i]; const isHead = i===0;
    drawCell(s.x,s.y, isHead? '#66ff99' : '#4be182', isHead?6:4, isHead);
  }

  if(!alive){
    ctx.fillStyle='rgba(0,0,0,0.55)'; ctx.fillRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle='#fff'; ctx.font='28px system-ui, Arial'; ctx.textAlign='center';
    ctx.fillText('Game Over', canvas.width/2, canvas.height/2 - 8);
    ctx.font='14px system-ui, Arial';
    ctx.fillText(`Score: ${score} — Coins: ${Math.floor(score/2)}`, canvas.width/2, canvas.height/2 + 18);
    ctx.fillText('Press Start to play again', canvas.width/2, canvas.height/2 + 40);
  }
}

function drawCell(gx,gy,color='#fff',pad=4,head=false){
  const x=gx*CELL_PX, y=gy*CELL_PX; const w=CELL_PX-pad*2, h=CELL_PX-pad*2; const r=Math.min(8,Math.floor(w/2));
  ctx.fillStyle=color; roundRect(ctx, x+pad, y+pad, w, h, r, true, false);
  if(head){
    ctx.fillStyle='#072510'; ctx.beginPath(); ctx.arc(x+CELL_PX/2 + dir.x*4, y+CELL_PX/2 + dir.y*4, 3, 0, Math.PI*2); ctx.fill();
  }
}
function roundRect(ctx,x,y,width,height,r,fill,stroke){ if(typeof r === 'number') r={tl:r,tr:r,br:r,bl:r}; ctx.beginPath(); ctx.moveTo(x+r.tl,y); ctx.lineTo(x+width-r.tr,y); ctx.quadraticCurveTo(x+width,y,x+width,y+r.tr); ctx.lineTo(x+width,y+height-r.br); ctx.quadraticCurveTo(x+width,y+height,x+width-r.br,y+height); ctx.lineTo(x+r.bl,y+height); ctx.quadraticCurveTo(x,y+height,x,y+height-r.bl); ctx.lineTo(x,y+r.tl); ctx.quadraticCurveTo(x,y,x+r.tl,y); ctx.closePath(); if(fill) ctx.fill(); if(stroke) ctx.stroke(); }

// ---------- LEVEL HELPERS ----------
function getLevelById(id){ return LEVELS.find(l=>l.id===id) || LEVELS[0]; }
function updateLevelSelection(){ LEVELS.forEach(l=>{ if(l._selectBtn) l._selectBtn.textContent = (l.id===levelId ? 'Selected':'Play'); if(l._buyBtn){ l._buyBtn.textContent = ownedLevels[l.id]? 'Owned' : `Buy ${l.price}`; l._buyBtn.disabled = ownedLevels[l.id] || coins < l.price; } }); }
function attemptBuyLevel(l){ if(ownedLevels[l.id]) return alert('Already owned'); if(coins < l.price) return alert('Not enough coins'); if(!confirm(`Buy "${l.name}" for ${l.price} coins?`)) return; coins -= l.price; saveInt('bs_coins', coins); ownedLevels[l.id]=true; saveJSON('bs_owned_levels', ownedLevels); updateHUD(); updateLevelSelection(); }

// ---------- BERRY SPAWN ----------
function spawnBerry(){
  const t = pickWeighted(BERRY_TYPES);
  const pos = randomFreeCell();
  berry = {x: pos.x, y: pos.y, type: t.type, color: t.color};
}
function randomFreeCell(){
  for(let i=0;i<3000;i++){
    const x=Math.floor(Math.random()*GRID), y=Math.floor(Math.random()*GRID);
    const collideSnake = snake.some(s=>s.x===x && s.y===y);
    const collideWall = getLevelById(levelId).walls.some(w=>w.x===x&&w.y===y);
    if(!collideSnake && !collideWall) return {x,y};
  }
  return {x:0,y:0};
}

// ---------- SCORES & HUD ----------
function saveHighScore(levelId, scoreVal){
  const now = new Date().toISOString();
  highScores[levelId] = highScores[levelId] || [];
  highScores[levelId].push({score: scoreVal, date: now});
  highScores[levelId].sort((a,b)=>b.score - a.score);
  highScores[levelId] = highScores[levelId].slice(0,10);
  saveJSON('bs_highscores', highScores);
}
function renderLocalLeaderboard(){
  leaderboardEl.innerHTML = '';
  const list = highScores[levelId] || [];
  if(list.length===0){ leaderboardEl.innerHTML = '<div style="color:var(--muted)">No scores yet — play to make the leaderboard!</div>'; return; }
  list.forEach((it,idx)=>{ const d=document.createElement('div'); d.className='lb-item'; d.innerHTML = `<div>#${idx+1} — ${new Date(it.date).toLocaleString()}</div><div>${it.score}</div>`; leaderboardEl.appendChild(d); });
}
function updateHUD(){ scoreEl.textContent = score; coinsEl.textContent = coins; livesEl.textContent = lives; speedEl.textContent = Math.round(framesPerSecond); LEVELS.forEach(l=>{ if(l._selectBtn) l._selectBtn.textContent = (l.id===levelId?'Selected':'Play'); if(l._buyBtn){ l._buyBtn.textContent = ownedLevels[l.id] ? 'Owned' : `Buy ${l.price}`; l._buyBtn.disabled = ownedLevels[l.id] || coins < l.price; } }); }

// ---------- UTIL ----------
function pickWeighted(items){ const total = items.reduce((s,i)=>s+i.weight,0); let r=Math.random()*total; for(const it of items){ if(r < it.weight) return it; r-=it.weight; } return items[0]; }
function dirMap(name){ if(name==='up') return {x:0,y:-1}; if(name==='down') return {x:0,y:1}; if(name==='left') return {x:-1,y:0}; if(name==='right') return {x:1,y:0}; return {x:0,y:0}; }
function setDirection(newDir){ if(newDir.x === -dir.x && newDir.y === -dir.y) return; nextDir = newDir; }
function addSwipeListener(el, callback){ let startX=0,startY=0,startTime=0; el.addEventListener('touchstart', e=>{ const t=e.changedTouches[0]; startX=t.clientX; startY=t.clientY; startTime=Date.now(); }, {passive:true}); el.addEventListener('touchend', e=>{ const t=e.changedTouches[0]; const dx=t.clientX - startX, dy=t.clientY - startY; const dt=Date.now()-startTime; const dist=Math.hypot(dx,dy); if(dist<30 || dt>600) return; if(Math.abs(dx) > Math.abs(dy)) callback(dx>0?'right':'left'); else callback(dy>0?'down':'up'); }, {passive:true}); }

// ---------- LEVEL GENERATORS ----------
function generateBoxWalls(margin){ const walls=[]; for(let i=0;i<GRID;i++){ for(let j=0;j<GRID;j++){ if(i<margin || i>=GRID-margin || j<margin || j>=GRID-margin) walls.push({x:i,y:j}); } } return walls; }
function generateCrossWalls(){ const walls=[]; const mid=Math.floor(GRID/2); for(let i=0;i<GRID;i++){ walls.push({x:mid,y:i}); walls.push({x:i,y:mid}); } return walls; }
function generateMazeWalls(){ const walls=[]; for(let x=2;x<GRID;x+=4) for(let y=2;y<GRID;y+=4) walls.push({x,y}); for(let y=4;y<GRID-4;y+=6) for(let x=1;x<GRID-1;x++) walls.push({x,y}); return walls; }

// ---------- STARTUP LOADED STATE ----------
function getSavedState(){ coins = loadInt('bs_coins',0); const ol = loadJSON('bs_owned_levels'); if(ol) ownedLevels = ol; const hs = loadJSON('bs_highscores'); if(hs) highScores = hs; }
getSavedState();

// ---------- SMALL UI FEEDBACK ----------
function flashLabel(text){ const label = document.createElement('div'); label.className='overlay'; label.style.pointerEvents='none'; label.innerHTML = `<div class="label">${text.replace(/([A-Z])/g,' $1')}</div>`; document.getElementById('appRoot').appendChild(label); setTimeout(()=>label.remove(),900); }

// ---------- INIT FIRST SPAWN & HUD ----------
spawnBerry();
updateHUD();

// ---------- TIPS: IOS INSTALL ----------
/*
  iPhone instructions:
  1) Host the file on HTTPS (GitHub Pages / Netlify / Vercel) OR open in Safari.
  2) Open the page in Safari. Tap the Share icon → Add to Home Screen → Add.
  3) Launch from Home Screen to run full-screen.
  Notes: iOS does not always support PWAs as fully as Android; for best results host on HTTPS.
*/

// ---------- END OF SCRIPT ----------
</script>
</body>
</html>
