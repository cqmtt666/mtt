<!DOCTYPE html>
<html lang="zh">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MTT 赛事计时看板</title>
<style>
* { margin: 0; padding: 0; box-sizing: border-box; }
html, body { width: 100%; height: 100%; overflow: hidden; background: #0a0a0f; font-family: system-ui, "Microsoft YaHei", sans-serif; }
#stage { position: absolute; top: 50%; left: 50%; width: 1920px; height: 1080px; transform-origin: center center;
  background: radial-gradient(circle at 50% 30%, #15152a 0%, #0a0a0f 70%); color: #e8e8f0;
  display: flex; flex-direction: column; padding: 40px 60px; }
.topbar { display: flex; justify-content: space-between; align-items: center; font-size: 28px; color: #9aa0b5; letter-spacing: 2px; }
.topbar .event { font-weight: 600; color: #cdd6f4; }
.topbar .clock { font-variant-numeric: tabular-nums; }
.main { flex: 1; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 30px; }
.level-row { display: flex; align-items: center; gap: 22px; }
.level-label { font-size: 46px; color: #89b4fa; letter-spacing: 4px; }
/* 截止买入徽标 */
.late-badge {
  font-size: 24px; font-weight: 700; letter-spacing: 2px;
  color: #11111b; background: #f9e2af;
  padding: 8px 18px; border-radius: 999px;
  box-shadow: 0 0 24px rgba(249,226,175,.45);
  display: none;
}
.late-badge.show { display: inline-block; }
.timer { font-size: 260px; font-weight: 800; font-variant-numeric: tabular-nums; line-height: 1; color: #f5f5ff; text-shadow: 0 0 40px rgba(137,180,250,.35); }
.timer.warning { color: #f9e2af; }
.timer.danger { color: #f38ba8; animation: pulse 1s infinite; }
@keyframes pulse { 50% { opacity: .55; } }
.blinds { display: flex; gap: 80px; align-items: center; font-size: 54px; color: #cdd6f4; }
.blinds .item { display: flex; flex-direction: column; align-items: center; gap: 6px; }
.blinds .label { font-size: 24px; color: #6c7086; letter-spacing: 2px; }
.blinds .value { font-size: 60px; font-weight: 700; color: #a6e3a1; }
.blinds .value.ante { color: #f9e2af; }
.next-level { font-size: 28px; color: #7f849c; background: rgba(255,255,255,.04); padding: 12px 28px; border-radius: 999px; }
.controls { display: flex; gap: 24px; margin-top: 10px; }
.controls button { background: #1e1e2e; color: #cdd6f4; border: 1px solid #45475a; border-radius: 10px; padding: 14px 32px; font-size: 22px; cursor: pointer; }
.controls button:hover { background: #313244; }
#ante-panel { position: absolute; top: 40px; right: 60px; width: 660px; max-height: 900px; overflow: auto;
  background: rgba(17,17,27,.96); border: 1px solid #313244; border-radius: 16px; padding: 24px;
  display: none; box-shadow: 0 20px 60px rgba(0,0,0,.6); z-index: 10; }
#ante-panel.show { display: block; }
#ante-panel h2 { font-size: 28px; color: #89b4fa; margin-bottom: 18px; letter-spacing: 2px; }
#ante-panel table { width: 100%; border-collapse: collapse; font-size: 20px; }
#ante-panel th, #ante-panel td { padding: 10px 8px; text-align: center; border-bottom: 1px solid #26263a; }
#ante-panel th { color: #6c7086; font-weight: 500; position: sticky; top: 0; background: #11111b; }
#ante-panel tr.current td { background: rgba(137,180,250,.12); color: #89b4fa; font-weight: 700; }
#ante-panel td { color: #cdd6f4; }
/* 盲注表里的截止买入行 */
#ante-panel tr.late-reg td { background: rgba(249,226,175,.10); }
#ante-panel tr.late-reg td:first-child { color: #f9e2af; font-weight: 700; }
.late-flag { font-size: 14px; color: #11111b; background: #f9e2af; border-radius: 4px; padding: 1px 6px; margin-left: 4px; }
#toggle-ante-btn { position: fixed; top: 20px; right: 20px; z-index: 2147483647;
  background: #1e1e2e; color: #cdd6f4; border: 1px solid #45475a; border-radius: 10px;
  padding: 12px 22px; font: 16px/1.4 system-ui, "Microsoft YaHei", sans-serif;
  cursor: pointer; box-shadow: 0 4px 14px rgba(0,0,0,.45); user-select: none; }
#toggle-ante-btn:hover { background: #313244; }
</style>
</head>
<body>
<button id="toggle-ante-btn">显示盲注结构表</button>
<div id="stage">
  <div class="topbar">
    <div class="event">LEGEND MTT · 主赛事</div>
    <div class="clock" id="wall-clock">--:--:--</div>
  </div>
  <div class="main">
    <div class="level-row">
      <div class="level-label" id="level-label">LEVEL 1</div>
      <div class="late-badge" id="late-badge">截止买入</div>
    </div>
    <div class="timer" id="timer">20:00</div>
    <div class="blinds">
      <div class="item"><span class="label">小盲 / 大盲</span><span class="value" id="blinds-value">100 / 200</span></div>
      <div class="item"><span class="label">前注 ANTE</span><span class="value ante" id="ante-value">0</span></div>
    </div>
    <div class="next-level" id="next-level">下一级别：100 / 200 · Ante 200 · 20:00</div>
    <div class="controls">
      <button id="btn-toggle">暂停</button>
      <button id="btn-reset">重置本级</button>
      <button id="btn-next">下一级</button>
    </div>
  </div>
  <div id="ante-panel">
    <h2>盲注结构表</h2>
    <table>
      <thead><tr><th>级别</th><th>小盲</th><th>大盲</th><th>前注</th><th>时长</th></tr></thead>
      <tbody id="ante-tbody"></tbody>
    </table>
  </div>
</div>
<script>
(function () {
  'use strict';
  /* ============ 可编辑配置 ============ */
  // 指定在第几级别截止买入；设为 0 则关闭标记
  const LATE_REG_CLOSE_LEVEL = 9;
  const STRUCTURE = [
    { level: 1,  sb: 100,  bb: 200,  ante: 0,   minutes: 20 },
    { level: 2,  sb: 100,  bb: 200,  ante: 200, minutes: 20 },
    { level: 3,  sb: 200,  bb: 300,  ante: 300, minutes: 20 },
    { level: 4,  sb: 200,  bb: 400,  ante: 400, minutes: 20 },
    { level: 5,  sb: 300,  bb: 500,  ante: 500, minutes: 20 },
    { level: 6,  sb: 300,  bb: 600,  ante: 600, minutes: 20 },
    { level: 7,  sb: 400,  bb: 800,  ante: 800, minutes: 20 },
    { level: 8,  sb: 500,  bb: 1000, ante: 1000, minutes: 20 },
    { level: 9,  sb: 600,  bb: 1200, ante: 1200, minutes: 20 },
    { level: 10, sb: 800,  bb: 1600, ante: 1600, minutes: 20 }
  ];
  const DESIGN_WIDTH = 1920;
  const DESIGN_HEIGHT = 1080;
  /* ==================================== */
  const $ = id => document.getElementById(id);
  const stage = $('stage'), timerEl = $('timer'), levelLabel = $('level-label'),
    lateBadge = $('late-badge'), blindsValue = $('blinds-value'), anteValue = $('ante-value'),
    nextLevelEl = $('next-level'), btnToggle = $('btn-toggle'), btnReset = $('btn-reset'),
    btnNext = $('btn-next'), antePanel = $('ante-panel'), anteTbody = $('ante-tbody'),
    toggleAnteBtn = $('toggle-ante-btn'), wallClock = $('wall-clock');
  /* ---------- 等比缩放，横屏完整展示 ---------- */
  function resizeStage() {
    const scale = Math.min(window.innerWidth / DESIGN_WIDTH, window.innerHeight / DESIGN_HEIGHT);
    stage.style.transform = `translate(-50%, -50%) scale(${scale})`;
  }
  window.addEventListener('resize', resizeStage);
  resizeStage();
  let currentIndex = 0;
  let remaining = STRUCTURE[0].minutes * 60;
  let running = true;
  let lastTick = Date.now();
  const isLateRegLevel = (lv) => LATE_REG_CLOSE_LEVEL > 0 && lv === LATE_REG_CLOSE_LEVEL;
  /* ---------- 渲染盲注表 ---------- */
  function renderAnteTable() {
    anteTbody.innerHTML = STRUCTURE.map((s, i) => {
      const isLate = isLateRegLevel(s.level);
      const classes = [
        i === currentIndex ? 'current' : '',
        isLate ? 'late-reg' : ''
      ].filter(Boolean).join(' ');
      return `<tr class="${classes}">
        <td>${s.level}${isLate ? '<span class="late-flag">截止</span>' : ''}</td>
        <td>${s.sb}</td><td>${s.bb}</td><td>${s.ante}</td><td>${s.minutes} 分钟</td>
      </tr>`;
    }).join('');
  }
  /* ---------- 渲染主界面 ---------- */
  function render() {
    const cur = STRUCTURE[currentIndex];
    const next = STRUCTURE[currentIndex + 1];
    levelLabel.textContent = `LEVEL ${cur.level}`;
    blindsValue.textContent = `${cur.sb} / ${cur.bb}`;
    anteValue.textContent = cur.ante;
    // 截止买入徽标
    lateBadge.classList.toggle('show', isLateRegLevel(cur.level));
    const m = Math.floor(remaining / 60);
    const s = remaining % 60;
    timerEl.textContent = `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    timerEl.classList.remove('warning', 'danger');
    if (remaining <= 60) timerEl.classList.add('danger');
    else if (remaining <= 300) timerEl.classList.add('warning');
    if (next) {
      nextLevelEl.textContent = `下一级别：${next.sb} / ${next.bb} · Ante ${next.ante} · ${next.minutes}:00`;
    } else {
      nextLevelEl.textContent = '已是最后级别';
    }
    renderAnteTable();
  }
  /* ---------- 计时 ---------- */
  function tick() {
    if (!running) { lastTick = Date.now(); return; }
    const now = Date.now();
    const delta = Math.floor((now - lastTick) / 1000);
    if (delta > 0) {
      lastTick += delta * 1000;
      remaining -= delta;
      if (remaining <= 0) {
        if (currentIndex < STRUCTURE.length - 1) {
          currentIndex++;
          remaining = STRUCTURE[currentIndex].minutes * 60;
        } else {
          remaining = 0;
          running = false;
          btnToggle.textContent = '已结束';
        }
      }
      render();
    }
  }
  setInterval(tick, 250);
  /* ---------- 控制按钮 ---------- */
  btnToggle.addEventListener('click', () => {
    if (remaining <= 0 && currentIndex >= STRUCTURE.length - 1) return;
    running = !running;
    btnToggle.textContent = running ? '暂停' : '继续';
    lastTick = Date.now();
  });
  btnReset.addEventListener('click', () => {
    remaining = STRUCTURE[currentIndex].minutes * 60;
    running = true;
    btnToggle.textContent = '暂停';
    lastTick = Date.now();
    render();
  });
  btnNext.addEventListener('click', () => {
    if (currentIndex < STRUCTURE.length - 1) {
      currentIndex++;
      remaining = STRUCTURE[currentIndex].minutes * 60;
      running = true;
      btnToggle.textContent = '暂停';
      lastTick = Date.now();
      render();
    }
  });
  /* ---------- 盲注表显隐 ---------- */
  let anteVisible = false;
  toggleAnteBtn.addEventListener('click', () => {
    anteVisible = !anteVisible;
    antePanel.classList.toggle('show', anteVisible);
    toggleAnteBtn.textContent = anteVisible ? '隐藏盲注结构表' : '显示盲注结构表';
  });
  /* ---------- 顶部时钟 ---------- */
  setInterval(() => {
    wallClock.textContent = new Date().toLocaleTimeString('zh-CN', { hour12: false });
  }, 1000);
  wallClock.textContent = new Date().toLocaleTimeString('zh-CN', { hour12: false });
  render();
})();
</script>
</body>
</html>
