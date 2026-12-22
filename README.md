<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>星穹祈愿 · 二次元抽卡</title>
  <!-- PWA 独立全屏设置 -->
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="星穹祈愿" />
  <meta name="theme-color" content="#0f1221" />
  <link rel="manifest" href="data:application/manifest+json;charset=utf-8,%7B%22name%22%3A%22%E6%98%9F%E7%A9%B9%E7%A5%88%E6%84%BF%22%2C%22short_name%22%3A%22%E6%98%9F%E7%A9%B9%E7%A5%88%E6%84%BF%22%2C%22display%22%3A%22standalone%22%2C%22background_color%22%3A%22%230f1221%22%2C%22theme_color%22%3A%22%230f1221%22%7D" />
  <style>
    :root {
      --bg-dark: #0f1221;
      --bg-card: #1a1f36;
      --text-main: #f3f5fc;
      --text-sub: #9aa4c4;
      --ssr-color: #ffca4b;
      --ssr-glow: rgba(255, 202, 75, 0.75);
      --sr-color: #b46cff;
      --sr-glow: rgba(180, 108, 255, 0.7);
      --r-color: #5ea3ff;
      --r-glow: rgba(94, 163, 255, 0.45);
      --accent: #6c7bff;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; }
    body {
      margin: 0;
      padding: env(safe-area-inset-top) 16px env(safe-area-inset-bottom);
      font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", sans-serif;
      background: radial-gradient(circle at 20% 0%, #1e2447 0%, #0f1221 55%, #090b14 100%);
      color: var(--text-main);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* 顶部栏 */
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 14px 4px;
    }
    .title {
      font-size: 1.25rem;
      font-weight: 800;
      background: linear-gradient(90deg, #fff, #c9d4ff, #ffdf8a);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      letter-spacing: 0.5px;
    }
    .pity-bar {
      display: flex;
      gap: 8px;
      font-size: 0.75rem;
    }
    .pity-pill {
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.12);
      padding: 5px 10px;
      border-radius: 999px;
      backdrop-filter: blur(8px);
    }
    .pity-pill strong { color: var(--ssr-color); }
    .pity-pill.sr strong { color: var(--sr-color); }

    /* 主卡池横幅 */
    .banner {
      position: relative;
      border-radius: 20px;
      padding: 24px 20px;
      background: linear-gradient(135deg, rgba(66, 78, 175, 0.45), rgba(180, 108, 255, 0.25), rgba(255, 202, 75, 0.18));
      border: 1px solid rgba(255, 255, 255, 0.16);
      box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45);
      overflow: hidden;
      margin-bottom: 18px;
    }
    .banner::after {
      content: "✦";
      position: absolute;
      right: 16px;
      top: -8px;
      font-size: 5rem;
      color: rgba(255, 224, 130, 0.18);
      pointer-events: none;
    }
    .banner-tag {
      display: inline-block;
      font-size: 0.7rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 6px;
      background: linear-gradient(90deg, #ff9f43, #ffca4b);
      color: #1c1608;
      margin-bottom: 8px;
    }
    .banner h2 { margin: 0 0 6px; font-size: 1.35rem; }
    .banner p { margin: 0; font-size: 0.82rem; color: var(--text-sub); line-height: 1.5; }

    /* 抽卡按钮 */
    .actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      margin-bottom: 20px;
    }
    .btn {
      border: none;
      border-radius: 14px;
      padding: 15px 12px;
      font-size: 0.98rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.12s ease, filter 0.15s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
    }
    .btn:active { transform: scale(0.95); }
    .btn span.sub { font-size: 0.72rem; font-weight: 500; opacity: 0.85; }
    .btn-single {
      background: linear-gradient(135deg, #2d3866, #1f274a);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.18);
    }
    .btn-ten {
      background: linear-gradient(135deg, #ffca4b, #ff9a3d);
      color: #261802;
      box-shadow: 0 6px 20px rgba(255, 180, 60, 0.35);
    }

    /* 导航标签 */
    .tabs {
      display: flex;
      background: rgba(255, 255, 255, 0.06);
      padding: 4px;
      border-radius: 12px;
      margin-bottom: 16px;
    }
    .tab {
      flex: 1;
      text-align: center;
      padding: 9px 0;
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text-sub);
      border-radius: 9px;
      cursor: pointer;
      transition: 0.2s;
    }
    .tab.active {
      background: var(--bg-card);
      color: #fff;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
    }

    .panel { display: none; padding-bottom: 40px; }
    .panel.active { display: block; }

    /* 卡牌网格 */
    .card-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
      gap: 10px;
    }
    .mini-card {
      background: var(--bg-card);
      border-radius: 12px;
      padding: 10px 8px;
      text-align: center;
      border: 1px solid rgba(255, 255, 255, 0.08);
      position: relative;
    }
    .mini-card.locked { opacity: 0.38; filter: grayscale(1); }
    .mini-card .rarity-badge {
      position: absolute;
      top: 6px;
      left: 6px;
      font-size: 0.6rem;
      font-weight: 800;
      padding: 1px 5px;
      border-radius: 4px;
    }
    .rarity-SSR { background: var(--ssr-color); color: #241900; }
    .rarity-SR { background: var(--sr-color); color: #fff; }
    .rarity-R { background: var(--r-color); color: #fff; }
    .mini-card .avatar {
      width: 56px;
      height: 56px;
      margin: 12px auto 6px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.6rem;
      background: rgba(255, 255, 255, 0.06);
      overflow: hidden;
    }
    .mini-card .avatar img { width: 100%; height: 100%; object-fit: cover; }
    .mini-card .name { font-size: 0.78rem; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
    .mini-card .count { font-size: 0.68rem; color: var(--text-sub); margin-top: 2px; }

    /* 历史记录 */
    .history-list { display: flex; flex-direction: column; gap: 8px; }
    .history-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(255, 255, 255, 0.04);
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.85rem;
      border-left: 3px solid var(--r-color);
    }
    .history-item.SSR { border-left-color: var(--ssr-color); background: rgba(255, 202, 75, 0.08); }
    .history-item.SR { border-left-color: var(--sr-color); background: rgba(180, 108, 255, 0.07); }
    .history-time { font-size: 0.72rem; color: var(--text-sub); }

    /* 卡池编辑表单 */
    .form-box {
      background: var(--bg-card);
      border-radius: 14px;
      padding: 14px;
      border: 1px solid rgba(255, 255, 255, 0.08);
      margin-bottom: 14px;
    }
    .form-row { display: flex; gap: 8px; margin-bottom: 8px; }
    input, select {
      width: 100%;
      background: rgba(0, 0, 0, 0.3);
      border: 1px solid rgba(255, 255, 255, 0.15);
      color: #fff;
      padding: 9px 10px;
      border-radius: 8px;
      font-size: 0.85rem;
      outline: none;
    }
    .btn-small {
      background: var(--accent);
      color: #fff;
      border: none;
      border-radius: 8px;
      padding: 9px 14px;
      font-weight: 600;
      cursor: pointer;
      white-space: nowrap;
    }
    .btn-danger {
      background: rgba(255, 82, 82, 0.2);
      color: #ff8a8a;
      border: 1px solid rgba(255, 82, 82, 0.35);
      padding: 6px 10px;
      border-radius: 6px;
      font-size: 0.75rem;
      cursor: pointer;
    }

    /* 抽卡动画弹窗 */
    .overlay {
      position: fixed;
      inset: 0;
      background: rgba(7, 9, 18, 0.94);
      backdrop-filter: blur(12px);
      z-index: 999;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      opacity: 0;
      transition: opacity 0.25s ease;
    }
    .overlay.show { display: flex; opacity: 1; }
    .meteor {
      position: fixed;
      top: -100px;
      left: 50%;
      width: 4px;
      height: 160px;
      border-radius: 99px;
      transform: translateX(-50%) rotate(25deg);
      animation: fall 0.65s ease-in forwards;
      pointer-events: none;
    }
    @keyframes fall {
      0% { transform: translate(-50%, -100px) rotate(25deg); opacity: 1; }
      100% { transform: translate(-220px, 110vh) rotate(25deg); opacity: 0; }
    }
    .result-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(88px, 1fr));
      gap: 10px;
      width: 100%;
      max-width: 560px;
      max-height: 70vh;
      overflow-y: auto;
      padding: 10px;
    }
    .result-grid.single {
      grid-template-columns: 160px;
      justify-content: center;
    }
    .pull-card {
      background: var(--bg-card);
      border-radius: 14px;
      padding: 12px 8px;
      text-align: center;
      border: 2px solid transparent;
      transform: scale(0.3) rotateY(180deg);
      opacity: 0;
      animation: flipIn 0.45s cubic-bezier(0.2, 0.85, 0.35, 1.2) forwards;
    }
    @keyframes flipIn {
      to { transform: scale(1) rotateY(0deg); opacity: 1; }
    }
    .pull-card.SSR {
      border-color: var(--ssr-color);
      box-shadow: 0 0 22px var(--ssr-glow);
      background: linear-gradient(160deg, #33270d, #1b1824);
    }
    .pull-card.SR {
      border-color: var(--sr-color);
      box-shadow: 0 0 18px var(--sr-glow);
      background: linear-gradient(160deg, #27173d, #17182b);
    }
    .pull-card.R {
      border-color: rgba(94, 163, 255, 0.5);
    }
    .pull-card .avatar {
      width: 58px;
      height: 58px;
      margin: 6px auto;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.9rem;
      background: rgba(255, 255, 255, 0.08);
      overflow: hidden;
    }
    .pull-card .avatar img { width: 100%; height: 100%; object-fit: cover; }
    .close-btn {
      margin-top: 18px;
      padding: 11px 36px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      font-weight: 700;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <header>
    <div class="title">✦ 星穹祈愿</div>
    <div class="pity-bar">
      <div class="pity-pill">SSR保底 <strong id="pitySSR">80</strong></div>
      <div class="pity-pill sr">SR保底 <strong id="pitySR">10</strong></div>
    </div>
  </header>

  <section class="banner">
    <div class="banner-tag">限定常驻池</div>
    <h2>星海幻想 · 角色祈愿</h2>
    <p>基础概率：SSR 1.5% / SR 12% / R 86.5%<br>65抽起概率递增，80抽必出SSR，10抽必出SR以上。</p>
  </section>

  <section class="actions">
    <button class="btn btn-single" onclick="doPull(1)">
      单次祈愿
      <span class="sub">✦ × 1</span>
    </button>
    <button class="btn btn-ten" onclick="doPull(10)">
      十连祈愿
      <span class="sub">✦ × 10（必出SR+）</span>
    </button>
  </section>

  <div class="tabs">
    <div class="tab active" onclick="switchTab('album', this)">图鉴 (<span id="ownedCount">0</span>/<span id="totalCount">0</span>)</div>
    <div class="tab" onclick="switchTab('history', this)">抽卡记录 (<span id="totalPulls">0</span>)</div>
    <div class="tab" onclick="switchTab('manage', this)">卡池管理</div>
  </div>

  <!-- 图鉴 -->
  <div id="album" class="panel active">
    <div class="card-grid" id="albumGrid"></div>
  </div>

  <!-- 历史记录 -->
  <div id="history" class="panel">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;">
      <span style="font-size:0.8rem;color:var(--text-sub);">仅保留最近 100 条抽卡记录</span>
      <button class="btn-danger" onclick="resetAll()">清空存档</button>
    </div>
    <div class="history-list" id="historyList"></div>
  </div>

  <!-- 卡池管理 -->
  <div id="manage" class="panel">
    <div class="form-box">
      <div style="font-size:0.88rem;font-weight:700;margin-bottom:8px;">添加新卡牌到卡池</div>
      <div class="form-row">
        <input id="newCardName" placeholder="角色名字（如：星月魔女）" />
        <select id="newCardRarity" style="width:90px;">
          <option value="SSR">SSR</option>
          <option value="SR">SR</option>
          <option value="R">R</option>
        </select>
      </div>
      <div class="form-row">
        <input id="newCardImg" placeholder="可选：图片链接URL 或 单个Emoji（如 🦊）" />
        <button class="btn-small" onclick="addCard()">添加</button>
      </div>
    </div>
    <div id="manageList" class="history-list"></div>
  </div>

  <!-- 抽卡动画层 -->
  <div class="overlay" id="overlay">
    <div id="meteorContainer"></div>
    <div class="result-grid" id="resultGrid"></div>
    <button class="close-btn" onclick="closeOverlay()">收下卡牌</button>
  </div>

  <script>
    const STORAGE_KEY = 'anime_gacha_pwa_v1';

    const DEFAULT_POOL = [
      { id: 'c1', name: '苍穹歌姬·莉雅', rarity: 'SSR', icon: '👑' },
      { id: 'c2', name: '绯红剑姬·零', rarity: 'SSR', icon: '⚔️' },
      { id: 'c3', name: '星夜魔女·露娜', rarity: 'SSR', icon: '🌙' },
      { id: 'c4', name: '狐火巫女·铃', rarity: 'SR', icon: '🦊' },
      { id: 'c5', name: '机甲少女·艾薇', rarity: 'SR', icon: '🤖' },
      { id: 'c6', name: '森之精灵·菲尔', rarity: 'SR', icon: '🍃' },
      { id: 'c7', name: '暗影刺客·夜', rarity: 'SR', icon: '🗡️' },
      { id: 'c8', name: '学园魔法师', rarity: 'R', icon: '📘' },
      { id: 'c9', name: '见习弓箭手', rarity: 'R', icon: '🏹' },
      { id: 'c10', name: '元气甜点师', rarity: 'R', icon: '🍰' },
      { id: 'c11', name: '流浪音乐家', rarity: 'R', icon: '🎸' },
      { id: 'c12', name: '星尘小史莱姆', rarity: 'R', icon: '💧' }
    ];

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      return {
        pool: DEFAULT_POOL,
        owned: {},
        history: [],
        pitySSR: 0,
        pitySR: 0,
        totalPulls: 0
      };
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    }

    function rollRarity() {
      state.pitySSR++;
      state.pitySR++;
      state.totalPulls++;

      // SSR 软保底与硬保底
      let ssrRate = 0.015;
      if (state.pitySSR >= 65) ssrRate += (state.pitySSR - 64) * 0.06;
      if (state.pitySSR >= 80) {
        state.pitySSR = 0;
        state.pitySR = 0;
        return 'SSR';
      }

      const r = Math.random();
      if (r < ssrRate) {
        state.pitySSR = 0;
        state.pitySR = 0;
        return 'SSR';
      }

      // SR 10抽硬保底
      if (state.pitySR >= 10 || r < ssrRate + 0.12) {
        state.pitySR = 0;
        return 'SR';
      }
      return 'R';
    }

    function pickCard(rarity) {
      let candidates = state.pool.filter(c => c.rarity === rarity);
      if (candidates.length === 0) candidates = state.pool;
      return candidates[Math.floor(Math.random() * candidates.length)];
    }

    function renderAvatar(icon) {
      if (icon && (icon.startsWith('http://') || icon.startsWith('https://'))) {
        return `<img src="${icon}" alt="card" />`;
      }
      return icon || '✨';
    }

    function doPull(count) {
      if (state.pool.length === 0) {
        alert('卡池是空的，请先在卡池管理里添加卡牌！');
        return;
      }
      const results = [];
      let best = 'R';
      const now = new Date().toLocaleTimeString('zh-CN', { hour12: false });

      for (let i = 0; i < count; i++) {
        const rarity = rollRarity();
        const card = pickCard(rarity);
        results.push(card);
        state.owned[card.id] = (state.owned[card.id] || 0) + 1;
        state.history.unshift({ name: card.name, rarity: card.rarity, time: now });
        if (card.rarity === 'SSR') best = 'SSR';
        else if (card.rarity === 'SR' && best !== 'SSR') best = 'SR';
      }
      state.history = state.history.slice(0, 100);
      saveState();
      renderAll();
      showOverlay(results, best);
    }

    function showOverlay(results, best) {
      const overlay = document.getElementById('overlay');
      const grid = document.getElementById('resultGrid');
      const meteorBox = document.getElementById('meteorContainer');

      // 震动反馈（安卓支持）
      if (navigator.vibrate) {
        if (best === 'SSR') navigator.vibrate([80, 40, 160]);
        else if (best === 'SR') navigator.vibrate(60);
      }

      // 流星光效
      meteorBox.innerHTML = '';
      const color = best === 'SSR' ? '#ffca4b' : best === 'SR' ? '#b46cff' : '#5ea3ff';
      const meteor = document.createElement('div');
      meteor.className = 'meteor';
      meteor.style.background = `linear-gradient(to bottom, transparent, ${color}, #fff)`;
      meteor.style.boxShadow = `0 0 24px ${color}`;
      meteorBox.appendChild(meteor);

      grid.className = results.length === 1 ? 'result-grid single' : 'result-grid';
      grid.innerHTML = results.map((c, idx) => `
        <div class="pull-card ${c.rarity}" style="animation-delay:${idx * 0.08}s">
          <span class="rarity-badge rarity-${c.rarity}">${c.rarity}</span>
          <div class="avatar">${renderAvatar(c.icon)}</div>
          <div class="name">${c.name}</div>
        </div>
      `).join('');

      overlay.classList.add('show');
    }

    function closeOverlay() {
      document.getElementById('overlay').classList.remove('show');
    }

    function switchTab(id, el) {
      document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
      document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
      el.classList.add('active');
      document.getElementById(id).classList.add('active');
    }

    function addCard() {
      const name = document.getElementById('newCardName').value.trim();
      const rarity = document.getElementById('newCardRarity').value;
      const icon = document.getElementById('newCardImg').value.trim() || '✨';
      if (!name) return alert('请输入角色名字');
      state.pool.unshift({ id: 'u_' + Date.now(), name, rarity, icon });
      document.getElementById('newCardName').value = '';
      document.getElementById('newCardImg').value = '';
      saveState();
      renderAll();
    }

    function deleteCard(id) {
      if (state.pool.length <= 1) return alert('至少保留一张卡牌');
      state.pool = state.pool.filter(c => c.id !== id);
      saveState();
      renderAll();
    }

    function resetAll() {
      if (!confirm('确定要清空所有抽卡记录和图鉴吗？')) return;
      localStorage.removeItem(STORAGE_KEY);
      state = loadState();
      renderAll();
    }

    function renderAll() {
      document.getElementById('pitySSR').textContent = Math.max(0, 80 - state.pitySSR);
      document.getElementById('pitySR').textContent = Math.max(0, 10 - state.pitySR);
      document.getElementById('totalPulls').textContent = state.totalPulls;
      document.getElementById('totalCount').textContent = state.pool.length;

      const ownedNum = state.pool.filter(c => state.owned[c.id] > 0).length;
      document.getElementById('ownedCount').textContent = ownedNum;

      // 渲染图鉴
      document.getElementById('albumGrid').innerHTML = state.pool.map(c => {
        const cnt = state.owned[c.id] || 0;
        return `
          <div class="mini-card ${cnt === 0 ? 'locked' : ''}">
            <span class="rarity-badge rarity-${c.rarity}">${c.rarity}</span>
            <div class="avatar">${renderAvatar(c.icon)}</div>
            <div class="name">${c.name}</div>
            <div class="count">${cnt > 0 ? '拥有 ×' + cnt : '未解锁'}</div>
          </div>
        `;
      }).join('');

      // 渲染历史
      document.getElementById('historyList').innerHTML = state.history.length === 0
        ? '<div style="text-align:center;color:var(--text-sub);padding:24px;font-size:0.85rem;">还没有抽卡记录，快去祈愿吧！</div>'
        : state.history.map(h => `
          <div class="history-item ${h.rarity}">
            <div><span class="rarity-badge rarity-${h.rarity}" style="margin-right:8px;">${h.rarity}</span>${h.name}</div>
            <div class="history-time">${h.time}</div>
          </div>
        `).join('');

      // 渲染卡池管理
      document.getElementById('manageList').innerHTML = state.pool.map(c => `
        <div class="history-item ${c.rarity}">
          <div><span class="rarity-badge rarity-${c.rarity}" style="margin-right:8px;">${c.rarity}</span>${c.name}</div>
          <button class="btn-danger" onclick="deleteCard('${c.id}')">删除</button>
        </div>
      `).join('');
    }

    renderAll();
  </script>
</body>
</html>







