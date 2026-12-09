<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>テイルズウィーバー風 クォータービューゲーム</title>
<style>
  body {
    margin: 0;
    background-color: #1a1e24;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    color: #fff;
    font-family: sans-serif;
    overflow: hidden;
  }
  canvas {
    border: 3px solid #4a5568;
    border-radius: 8px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.6);
    cursor: pointer;
    background: #2d3748;
  }
  .info {
    margin-top: 12px;
    font-size: 14px;
    color: #cbd5e0;
  }
</style>
</head>
<body>

<canvas id="gameCanvas" width="800" height="600"></canvas>
<div class="info">地面をクリック、または矢印キー / WASD で8方向に移動</div>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');

const TILE_W = 64;
const TILE_H = 32;
const MAP_SIZE = 14;
const ORIGIN_X = canvas.width / 2;
const ORIGIN_Y = 120;

function worldToScreen(wx, wy) {
  return {
    x: ORIGIN_X + (wx - wy) * (TILE_W / 2),
    y: ORIGIN_Y + (wx + wy) * (TILE_H / 2)
  };
}

function screenToWorld(sx, sy) {
  const dx = sx - ORIGIN_X;
  const dy = sy - ORIGIN_Y;
  return {
    x: (dx / (TILE_W / 2) + dy / (TILE_H / 2)) / 2,
    y: (dy / (TILE_H / 2) - dx / (TILE_W / 2)) / 2
  };
}

const player = {
  x: 6,
  y: 6,
  targetX: 6,
  targetY: 6,
  speed: 0.06,
  dir: 0,
  walkFrame: 0
};

const monsters = [
  { type: 'slime', x: 3, y: 4, startX: 3, startY: 4, dir: 0, timer: 0, color: '#48bb78' },
  { type: 'slime', x: 10, y: 3, startX: 10, startY: 3, dir: 2, timer: 50, color: '#4299e1' },
  { type: 'goblin', x: 4, y: 10, startX: 4, startY: 10, dir: 6, timer: 20, color: '#68d391' },
  { type: 'dragon', x: 10, y: 9, startX: 10, startY: 9, dir: 1, timer: 0, color: '#f56565' }
];

let clickMarker = null;
const keys = {};
window.addEventListener('keydown', e => keys[e.key.toLowerCase()] = true);
window.addEventListener('keyup', e => keys[e.key.toLowerCase()] = false);

canvas.addEventListener('mousedown', e => {
  const rect = canvas.getBoundingClientRect();
  const sx = e.clientX - rect.left;
  const sy = e.clientY - rect.top;
  const wPos = screenToWorld(sx, sy);

  if (wPos.x >= 0 && wPos.x <= MAP_SIZE - 1 && wPos.y >= 0 && wPos.y <= MAP_SIZE - 1) {
    player.targetX = wPos.x;
    player.targetY = wPos.y;
    clickMarker = { x: wPos.x, y: wPos.y, alpha: 1.0 };
  }
});

function getDirection8(dx, dy) {
  const sdx = (dx - dy);
  const sdy = (dx + dy) * 0.5;
  const angle = Math.atan2(sdy, sdx) * 180 / Math.PI;

  if (angle >= -22.5 && angle < 22.5) return 6;
  if (angle >= 22.5 && angle < 67.5) return 7;
  if (angle >= 67.5 && angle < 112.5) return 0;
  if (angle >= 112.5 && angle < 157.5) return 1;
  if (angle >= 157.5 || angle < -157.5) return 2;
  if (angle >= -157.5 && angle < -112.5) return 3;
  if (angle >= -112.5 && angle < -67.5) return 4;
  return 5;
}
function update() {
  let kx = 0, ky = 0;
  if (keys['arrowup'] || keys['w']) { kx -= 1; ky -= 1; }
  if (keys['arrowdown'] || keys['s']) { kx += 1; ky += 1; }
  if (keys['arrowleft'] || keys['a']) { kx -= 1; ky += 1; }
  if (keys['arrowright'] || keys['d']) { kx += 1; ky -= 1; }

  if (kx !== 0 || ky !== 0) {
    const len = Math.hypot(kx, ky);
    player.targetX = Math.max(0, Math.min(MAP_SIZE - 1, player.x + (kx / len) * 0.5));
    player.targetY = Math.max(0, Math.min(MAP_SIZE - 1, player.y + (ky / len) * 0.5));
    clickMarker = null;
  }

  const dx = player.targetX - player.x;
  const dy = player.targetY - player.y;
  const dist = Math.hypot(dx, dy);

  if (dist > 0.05) {
    player.x += (dx / dist) * player.speed;
    player.y += (dy / dist) * player.speed;
    player.dir = getDirection8(dx, dy);
    player.walkFrame += 0.25;
  } else {
    player.walkFrame = 0;
  }

  if (clickMarker) {
    clickMarker.alpha -= 0.03;
    if (clickMarker.alpha <= 0) clickMarker = null;
  }

  monsters.forEach(m => {
    m.timer += 0.03;
    const range = m.type === 'dragon' ? 1.8 : 1.2;
    const nextX = m.startX + Math.cos(m.timer) * range;
    const nextY = m.startY + Math.sin(m.timer * 0.8) * range;
    m.dir = getDirection8(nextX - m.x, nextY - m.y);
    m.x = nextX;
    m.y = nextY;
  });
}

function drawTile(wx, wy) {
  const pos = worldToScreen(wx, wy);
  ctx.beginPath();
  ctx.moveTo(pos.x, pos.y);
  ctx.lineTo(pos.x + TILE_W / 2, pos.y + TILE_H / 2);
  ctx.lineTo(pos.x, pos.y + TILE_H);
  ctx.lineTo(pos.x - TILE_W / 2, pos.y + TILE_H / 2);
  ctx.closePath();

  ctx.fillStyle = (wx + wy) % 2 === 0 ? '#48bb78' : '#38a169';
  ctx.fill();
  ctx.strokeStyle = 'rgba(255,255,255,0.15)';
  ctx.stroke();
}

function drawPlayer(p) {
  const pos = worldToScreen(p.x, p.y);
  const bob = Math.abs(Math.sin(p.walkFrame)) * 5;

  ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
  ctx.beginPath();
  ctx.ellipse(pos.x, pos.y + 12, 14, 7, 0, 0, Math.PI * 2);
  ctx.fill();

  const cy = pos.y - 10 - bob;
  const isFacingBack = [3, 4, 5].includes(p.dir);
  if (!isFacingBack) drawCape(pos.x, cy, p.dir);

  const bodyGrad = ctx.createRadialGradient(pos.x - 4, cy - 4, 2, pos.x, cy, 16);
  bodyGrad.addColorStop(0, '#63b3ed');
  bodyGrad.addColorStop(1, '#2b6cb0');
  ctx.fillStyle = bodyGrad;
  ctx.beginPath();
  ctx.arc(pos.x, cy + 4, 11, 0, Math.PI * 2);
  ctx.fill();

  const headY = cy - 12;
  const headGrad = ctx.createRadialGradient(pos.x - 3, headY - 3, 2, pos.x, headY, 13);
  headGrad.addColorStop(0, '#fbd38d');
  headGrad.addColorStop(1, '#dd6b20');
  ctx.fillStyle = headGrad;
  ctx.beginPath();
  ctx.arc(pos.x, headY, 10, 0, Math.PI * 2);
  ctx.fill();

  drawFaceByDirection(pos.x, headY, p.dir);
  if (isFacingBack) drawCape(pos.x, cy, p.dir);
}

function drawCape(x, y, dir) {
  ctx.fillStyle = '#e53e3e';
  ctx.beginPath();
  ctx.moveTo(x, y - 4);
  ctx.lineTo(x - 12, y + 14);
  ctx.lineTo(x + 12, y + 14);
  ctx.closePath();
  ctx.fill();
}

function drawFaceByDirection(x, y, dir) {
  const offsets = [
    { x: 0, y: 2, show: true },
    { x: -4, y: 2, show: true },
    { x: -6, y: 0, show: true },
    { x: -4, y: -2, show: false },
    { x: 0, y: -3, show: false },
    { x: 4, y: -2, show: false },
    { x: 6, y: 0, show: true },
    { x: 4, y: 2, show: true }
  ];
  const off = offsets[dir];

  if (off.show) {
    ctx.fillStyle = '#1a202c';
    ctx.beginPath();
    ctx.arc(x + off.x - 2.5, y + off.y, 1.5, 0, Math.PI * 2);
    ctx.arc(x + off.x + 2.5, y + off.y, 1.5, 0, Math.PI * 2);
    ctx.fill();
  } else {
    ctx.fillStyle = '#744210';
    ctx.beginPath();
    ctx.arc(x, y - 1, 10.2, 0, Math.PI * 2);
    ctx.fill();
  }
}

function drawMonster(m) {
  const pos = worldToScreen(m.x, m.y);
  const pulse = Math.sin(m.timer * 4) * 3;

  ctx.fillStyle = 'rgba(0, 0, 0, 0.35)';
  ctx.beginPath();
  const shadowSize = m.type === 'dragon' ? 24 : 13;
  ctx.ellipse(pos.x, pos.y + 12, shadowSize, shadowSize * 0.5, 0, 0, Math.PI * 2);
  ctx.fill();

  if (m.type === 'slime') {
    const grad = ctx.createRadialGradient(pos.x - 4, pos.y - 4, 2, pos.x, pos.y, 16);
    grad.addColorStop(0, '#ffffff');
    grad.addColorStop(0.3, m.color);
    grad.addColorStop(1, '#1a202c');
    ctx.fillStyle = grad;
    ctx.beginPath();
    ctx.ellipse(pos.x, pos.y + 2 - Math.abs(pulse), 14 + pulse * 0.5, 11 - pulse * 0.5, 0, Math.PI, 0);
    ctx.fill();
  } else if (m.type === 'goblin') {
    ctx.fillStyle = '#2f855a';
    ctx.beginPath();
    ctx.arc(pos.x, pos.y - 6 + pulse * 0.5, 11, 0, Math.PI * 2);
    ctx.fill();
    ctx.beginPath();
    ctx.moveTo(pos.x - 10, pos.y - 8);
    ctx.lineTo(pos.x - 18, pos.y - 12);
    ctx.lineTo(pos.x - 9, pos.y - 3);
    ctx.moveTo(pos.x + 10, pos.y - 8);
    ctx.lineTo(pos.x + 18, pos.y - 12);
    ctx.lineTo(pos.x + 9, pos.y - 3);
    ctx.fill();
    ctx.fillStyle = '#feb2b2';
    ctx.fillRect(pos.x - 4, pos.y - 8, 2, 2);
    ctx.fillRect(pos.x + 2, pos.y - 8, 2, 2);
  } else if (m.type === 'dragon') {
    const floatY = pos.y - 22 + pulse * 1.5;
    ctx.fillStyle = '#9b2c2c';
    ctx.beginPath();
    ctx.moveTo(pos.x, floatY);
    ctx.lineTo(pos.x - 32, floatY - 18 - pulse * 2);
    ctx.lineTo(pos.x - 15, floatY + 8);
    ctx.moveTo(pos.x, floatY);
    ctx.lineTo(pos.x + 32, floatY - 18 - pulse * 2);
    ctx.lineTo(pos.x + 15, floatY + 8);
    ctx.fill();
    const dGrad = ctx.createRadialGradient(pos.x - 5, floatY - 5, 3, pos.x, floatY, 22);
    dGrad.addColorStop(0, '#fc8181');
    dGrad.addColorStop(1, '#742a2a');
    ctx.fillStyle = dGrad;
    ctx.beginPath();
    ctx.arc(pos.x, floatY, 18, 0, Math.PI * 2);
    ctx.fill();
    ctx.fillStyle = '#faf089';
    ctx.fillRect(pos.x - 6, floatY - 4, 3, 3);
    ctx.fillRect(pos.x + 3, floatY - 4, 3, 3);
  }
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  for (let wx = 0; wx < MAP_SIZE; wx++) {
    for (let wy = 0; wy < MAP_SIZE; wy++) {
      drawTile(wx, wy);
    }
  }

  if (clickMarker) {
    const mPos = worldToScreen(clickMarker.x, clickMarker.y);
    ctx.strokeStyle = `rgba(255, 255, 100, ${clickMarker.alpha})`;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.ellipse(mPos.x, mPos.y + 12, 16 * (1.2 - clickMarker.alpha * 0.5), 8 * (1.2 - clickMarker.alpha * 0.5), 0, 0, Math.PI * 2);
    ctx.stroke();
  }

  const entities = [
    { type: 'player', depth: player.x + player.y, data: player },
    ...monsters.map(m => ({ type: 'monster', depth: m.x + m.y, data: m }))
  ];
  entities.sort((a, b) => a.depth - b.depth);

  entities.forEach(ent => {
    if (ent.type === 'player') drawPlayer(ent.data);
    else drawMonster(ent.data);
  });
}

function loop() {
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>
</body>
</html>
