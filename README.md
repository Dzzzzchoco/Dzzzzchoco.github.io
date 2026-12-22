<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>Silly 星穹祈愿</title>
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Silly祈愿" />
  <meta name="theme-color" content="#1f2336" />
  <!-- 独立 manifest 引用，确保全屏运行 -->
  <link rel="manifest" href="manifest.json" />
  <style>
    :root {
      --bg: #1e2336;
      --panel: #2b314a;
      --gold: #ffce4b;
      --gold-glow: #ffaa00;
      --purple: #b86cff;
      --blue: #52a5ff;
      --text: #fff8eb;
      --sub: #b4bcd6;
      --btn-cream: #ece5d8;
      --btn-text: #4a453c;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; }
    body {
      margin: 0;
      padding: env(safe-area-inset-top) 12px env(safe-area-inset-bottom);
      font-family: "Comic Sans MS", "PingFang SC", "Hiragino Sans GB", sans-serif;
      background: radial-gradient(circle at top, #313a5c 0%, #1c2033 65%, #131624 100%);
      color: var(--text);
      min-height: 100vh;
      overflow-x: hidden;
      display: flex;
      flex-direction: column;
    }

    /* 顶部原石/纠缠之缘栏 */
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 4px;
      gap: 8px;
      flex-wrap: wrap;
    }
    .app-title {
      font-size: 1.1rem;
      font-weight: 900;
      color: var(--gold);
      text-shadow: 0 2px 8px rgba(255, 206, 75, 0.35);
      letter-spacing: 0.5px;
    }
    .currency-group {
      display: flex;
      gap: 8px;
    }
    .pill {
      display: flex;
      align-items: center;
      gap: 5px;
      background: rgba(0, 0, 0, 0.45);
      border: 1.5px solid rgba(255, 255, 255, 0.22);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
    }
    .pill button {
      background: var(--gold);
      color: #2b2100;
      border: none;
      border-radius: 50%;
      width: 18px;
      height: 18px;
      font-size: 0.8rem;
      font-weight: 900;
      line-height: 18px;
      padding: 0;
      cursor: pointer;
    }

    /* 恶搞海报 Banner */
    .banner-card {
      position: relative;
      flex: 1;
      min-height: 280px;
      max-height: 410px;
      margin: 6px 0 14px;
      border-radius: 18px;
      background: linear-gradient(135deg, #2d3866 0%, #4b316e 55%, #232a47 100%);
      border: 3px solid rgba(255, 255, 255, 0.25);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 18px;
      overflow: hidden;
    }
    .banner-bg-emoji {
      position: absolute;
      right: -10px;
      bottom: 10px;
      font-size: 9rem;
      opacity: 0.2;
      transform: rotate(-12deg);
      pointer-events: none;
    }
    .banner-badge {
      align-self: flex-start;
      background: #e05a47;
      color: #fff;
      font-size: 0.72rem;
      font-weight: 900;
      padding: 4px 10px;
      border-radius: 6px;
      border: 1.5px solid #fff;
      transform: rotate(-2deg);
    }
    .banner-hero {
      position: relative;
      z-index: 2;
      text-align: center;
      margin: auto 0;
    }
    .banner-hero .face {
      font-size: 5rem;
      filter: drop-shadow(0 6px 12px rgba(0,0,0,0.45));
      animation: bob 2.4s ease-in-out infinite;
    }
    @keyframes bob {
      0%, 100% { transform: translateY(0) rotate(-3deg); }
      50% { transform: translateY(-10px) rotate(3deg); }
    }
    .banner-hero h1 {
      margin: 6px 0 4px;
      font-size: 1.55rem;
      font-weight: 900;
      color: #fff;
      text-shadow: 2px 2px 0 #1f1b38;
    }
    .banner-hero p {
      margin: 0;
      font-size: 0.85rem;
      color: #ffe4a1;
      font-weight: 700;
    }
    .pity-row {
      position: relative;
      z-index: 2;
      display: flex;
      justify-content: space-between;
      font-size: 0.76rem;
      background: rgba(0,0,0,0.4);
      padding: 6px 12px;
      border-radius: 10px;
      color: var(--sub);
    }
    .pity-row strong { color: var(--gold); }

    /* 底部按钮栏（Silly Wisher 经典米色按钮） */
    .bottom-controls {
      display: flex;
      flex-direction: column;
      gap: 10px;
      padding-bottom: 12px;
    }
    .wish-btns {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }
    .btn-wish {
      background: var(--btn-cream);
      color: var(--btn-text);
      border: 2.5px solid #c9bea7;
      border-radius: 999px;
      padding: 12px 10px;
      font-size: 0.96rem;
      font-weight: 900;
      cursor: pointer;
      box-shadow: 0 4px 0 #9e9481;
      display: flex;
      flex-direction: column;
      align-items: center;
      transition: transform 0.1s;
    }
    .btn-wish:active {
      transform: translateY(3px);
      box-shadow: 0 1px 0 #9e9481;
    }
    .btn-wish .cost {
      font-size: 0.74rem;
      color: #a8546d;
      margin-top: 2px;
    }
    .nav-btns {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
    }
    .btn-nav {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 10px;
      padding: 8px 4px;
      font-size: 0.75rem;
      font-weight: 700;
      cursor: pointer;
    }

    /* 通用弹窗面板（图鉴 / 历史 / 卡池 / 白嫖原石） */
    .modal {
      position: fixed;
      inset: 0;
      background: rgba(16, 19, 32, 0.96);
      z-index: 500;
      display: none;
      flex-direction: column;
      padding: calc(env(safe-area-inset-top) + 14px) 16px calc(env(safe-area-inset-bottom) + 16px);
    }
    .modal.show { display: flex; }
    .modal-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 12px;
      border-bottom: 1px solid rgba(255,255,255,0.12);
      margin-bottom: 12px;
    }
    .modal-header h2 { margin: 0; font-size: 1.15rem; color: var(--gold); }
    .modal-close {
      background: #e05a47;
      color: #fff;
      border: none;
      border-radius: 999px;
      padding: 5px 14px;
      font-weight: 800;
      cursor: pointer;
    }
    .modal-body { flex: 1; overflow-y: auto; }

    /* 流星全屏动画 */
    .wish-anim {
      position: fixed;
      inset: 0;
      background: #070914;
      z-index: 900;
      display: none;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }
    .wish-anim.show { display: flex; }
    .skip-btn {
      position: absolute;
      top: calc(env(safe-area-inset-top) + 16px);
      right: 18px;
      color: #fff;
      background: rgba(255,255,255,0.16);
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 999px;
      padding: 6px 14px;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      z-index: 10;
    }
    .comet {
      position: absolute;
      top: -20%;
      right: -20%;
      width: 14px;
      height: 260px;
      border-radius: 999px;
      transform: rotate(48deg);
      animation: shoot 1.3s cubic-bezier(0.3, 0, 0.2, 1) forwards;
    }
    .comet::after {
      content: "✦";
      position: absolute;
      bottom: -18px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 2.8rem;
      color: #fff;
    }
    @keyframes shoot {
      0% { top: -25%; right: -15%; opacity: 1; transform: rotate(48deg) scale(0.7); }
      75% { top: 48%; right: 48%; opacity: 1; transform: rotate(48deg) scale(1.2); }
      100% { top: 60%; right: 60%; opacity: 0; transform: rotate(48deg) scale(2.5); }
    }
    .flash {
      position: fixed;
      inset: 0;
      background: #fff;
      opacity: 0;
      pointer-events: none;
      animation: flashBang 0.45s ease-out 0.95s forwards;
    }
    @keyframes flashBang {
      0% { opacity: 0; }
      35% { opacity: 0.95; }
      100% { opacity: 0; }
    }

    /* 十连竖条结算界面（Silly Wisher 灵魂复刻） */
    .result-screen {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #2e3859 0%, #101424 100%);
      z-index: 950;
      display: none;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 18px 12px;
    }
    .result-screen.show { display: flex; }
    .result-strips {
      display: flex;
      gap: 6px;
      justify-content: center;
      align-items: stretch;
      width: 100%;
      max-width: 720px;
      height: 56vh;
      max-height: 360px;
      overflow-x: auto;
      padding: 10px 4px;
    }
    .strip {
      flex: 1;
      min-width: 58px;
      max-width: 110px;
      border-radius: 10px;
      background: linear-gradient(180deg, rgba(255,255,255,0.12), rgba(0,0,0,0.65));
      border: 2px solid rgba(255,255,255,0.2);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 10px 4px;
      text-align: center;
      transform: translateY(40px) scale(0.8);
      opacity: 0;
      animation: popUp 0.35s ease-out forwards;
    }
    @keyframes popUp {
      to { transform: translateY(0) scale(1); opacity: 1; }
    }
    .strip.s5 { border-color: var(--gold); box-shadow: 0 0 18px var(--gold-glow); background: linear-gradient(180deg, #5e440a, #1d1507); }
    .strip.s4 { border-color: var(--purple); box-shadow: 0 0 14px rgba(184, 108, 255, 0.7); background: linear-gradient(180deg, #3c1f5e, #161124); }
    .strip.s3 { border-color: var(--blue); }
    .strip .icon {
      font-size: 2.2rem;
      margin: auto 0;
      width: 48px;
      height: 48px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      overflow: hidden;
    }
    .strip .icon img { width: 100%; height: 100%; object-fit: cover; }
    .strip .sname { font-size: 0.7rem; font-weight: 800; line-height: 1.2; word-break: break-all; }
    .strip .stars { font-size: 0.65rem; color: var(--gold); letter-spacing: -1px; }

    /* 单抽大图卡片 */
    .single-reveal {
      text-align: center;
      padding: 24px;
    }
    .single-reveal .icon {
      font-size: 6rem;
      width: 120px;
      height: 120px;
      margin: 0 auto 14px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(255,255,255,0.08);
      overflow: hidden;
      border: 3px solid var(--gold);
      box-shadow: 0 0 32px rgba(255, 206, 75, 0.5);
    }
    .single-reveal .icon img { width: 100%; height: 100%; object-fit: cover; }
    .single-reveal h2 { margin: 4px 0; font-size: 1.6rem; }
    .single-reveal .quote { color: #ffe4a1; font-size: 0.9rem; margin-top: 8px; font-style: italic; }

    /* 图鉴与列表 */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(96px, 1fr));
      gap: 10px;
    }
    .album-item {
      background: var(--panel);
      border-radius: 12px;
      padding: 10px 6px;
      text-align: center;
      border: 1.5px solid rgba(255,255,255,0.1);
    }
    .album-item.locked { opacity: 0.35; filter: grayscale(1); }
    .album-item .avatar { font-size: 2rem; height: 48px; width: 48px; margin: 0 auto 6px; display: flex; align-items: center; justify-content: center; border-radius: 50%; overflow: hidden; }
    .album-item .avatar img { width: 100%; height: 100%; object-fit: cover; }
    .list-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--panel);
      padding: 9px 12px;
      border-radius: 10px;
      margin-bottom: 8px;
      font-size: 0.85rem;
    }
    input, select {
      width: 100%;
      padding: 9px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.2);
      background: #141826;
      color: #fff;
      font-size: 0.85rem;
    }
  </style>
</head>
<body>

  <!-- 顶部栏 -->
  <div class="top-bar">
    <div class="app-title">🤪 Silly 星穹祈愿</div>
    <div class="currency-group">
      <div class="pill">💎 <span id="gemsText">1600</span> <button onclick="addGems(1600)">+</button></div>
      <div class="pill">🎟️ <span id="fatesText">20</span> <button onclick="addFates(10)">+</button></div>
    </div>
  </div>

  <!-- 主卡池海报 -->
  <div class="banner-card">
    <div class="banner-bg-emoji">🤣</div>
    <div class="banner-badge">UP! 灵魂画风限定池</div>
    <div class="banner-hero">
      <div class="face">🤡</div>
      <h1>非酋退散 · 祈愿池</h1>
      <p>80抽大保底必出金，10抽必出紫！</p>
    </div>
    <div class="pity-row">
      <span>距离五星金光：<strong id="pity5">80</strong> 抽</span>
      <span>四星保底：<strong id="pity4">10</strong> 抽</span>
    </div>
  </div>

  <!-- 底部操作 -->
  <div class="bottom-controls">
    <div class="wish-btns">
      <button class="btn-wish" onclick="startWish(1)">
        <span>祈愿 1 次</span>
        <span class="cost">🎟️ × 1</span>
      </button>
      <button class="btn-wish" onclick="startWish(10)">
        <span>祈愿 10 次</span>
        <span class="cost">🎟️ × 10</span>
      </button>
    </div>
    <div class="nav-btns">
      <button class="btn-nav" onclick="openModal('albumModal')">图鉴</button>
      <button class="btn-nav" onclick="openModal('historyModal')">历史</button>
      <button class="btn-nav" onclick="openModal('manageModal')">加新卡</button>
      <button class="btn-nav" onclick="claimFree()">领原石</button>
    </div>
  </div>

  <!-- 流星动画层 -->
  <div class="wish-anim" id="wishAnim" onclick="skipAnim()">
    <button class="skip-btn" onclick="skipAnim()">跳过 ›</button>
    <div id="cometBox"></div>
  </div>

  <!-- 结算层 -->
  <div class="result-screen" id="resultScreen">
    <div id="resultContent" style="width:100%;display:flex;justify-content:center;"></div>
    <button class="btn-wish" style="margin-top:22px;padding:10px 44px;" onclick="closeResult()">开心收下</button>
  </div>

  <!-- 图鉴弹窗 -->
  <div class="modal" id="albumModal">
    <div class="modal-header">
      <h2>搞怪图鉴 (<span id="ownedCount">0</span>/<span id="totalCount">0</span>)</h2>
      <button class="modal-close" onclick="closeModal('albumModal')">关闭</button>
    </div>
    <div class="modal-body"><div class="grid" id="albumGrid"></div></div>
  </div>

  <!-- 历史记录弹窗 -->
  <div class="modal" id="historyModal">
    <div class="modal-header">
      <h2>抽卡历史 (共 <span id="totalPulls">0</span> 抽)</h2>
      <button class="modal-close" onclick="closeModal('historyModal')">关闭</button>
    </div>
    <div class="modal-body">
      <div style="margin-bottom:10px;text-align:right;">
        <button class="btn-nav" style="color:#ff8f8f;border-color:#ff8f8f;" onclick="resetSave()">清空全部存档</button>
      </div>
      <div id="historyList"></div>
    </div>
  </div>

  <!-- 卡池管理弹窗 -->
  <div class="modal" id="manageModal">
    <div class="modal-header">
      <h2>自定义恶搞卡池</h2>
      <button class="modal-close" onclick="closeModal('manageModal')">关闭</button>
    </div>
    <div class="modal-body">
      <div style="background:var(--panel);padding:12px;border-radius:12px;margin-bottom:14px;">
        <div style="display:flex;gap:8px;margin-bottom:8px;">
          <input id="cName" placeholder="角色名（如：抽象剑神）" />
          <select id="cStar" style="width:85px;">
            <option value="5">5★ 金</option>
            <option value="4">4★ 紫</option>
            <option value="3">3★ 蓝</option>
          </select>
        </div>
        <div style="display:flex;gap:8px;margin-bottom:8px;">
          <input id="cIcon" placeholder="Emoji（如 🐸）或图片链接" />
        </div>
        <div style="display:flex;gap:8px;">
          <input id="cQuote" placeholder="抽到时的恶搞台词（可选）" />
          <button class="btn-nav" style="background:var(--gold);color:#241c00;padding:0 16px;white-space:nowrap;" onclick="addCard()">添加</button>
        </div>
      </div>
      <div id="manageList"></div>
    </div>
  </div>

  <script>
    const KEY = 'silly_wisher_pwa_v1';
    const DEFAULT_POOL = [
      { id: 's1', name: '秃头旅行者', stars: 5, icon: '🧑‍🦲', quote: '为了变强，我失去了头发。' },
      { id: 's2', name: '草神·纳西妲(大头)', stars: 5, icon: '🥦', quote: '大家都说我像一颗西蓝花。' },
      { id: 's3', name: '钟离·没钱帝君', stars: 5, icon: '💸', quote: '这顿饭…记在往生堂账上。' },
      { id: 's4', name: '雷电将军(煮饭版)', stars: 5, icon: '🍳', quote: '我只会劈闪电，不会开火。' },
      { id: 's5', name: '派蒙(应急食品)', stars: 4, icon: '🍔', quote: '再喊我应急食品就生气了！' },
      { id: 's6', name: '班尼特·真倒霉', stars: 4, icon: '🤕', quote: '刚出门又被石头砸到了。' },
      { id: 's7', name: '芭芭拉(破音版)', stars: 4, icon: '🎤', quote: '闪耀吧——咳咳咳！' },
      { id: 's8', name: '七七·忘吃药', stars: 4, icon: '🧟', quote: '那个…我是谁来着？' },
      { id: 's9', name: '生锈的大葱', stars: 3, icon: '🧅', quote: '物理伤害 +1，味道 +99。' },
      { id: 's10', name: '无敌平底锅', stars: 3, icon: '🍳', quote: '居家旅行必备神器。' },
      { id: 's11', name: '史莱姆凝液', stars: 3, icon: '💧', quote: '黏糊糊的，不好吃。' },
      { id: 's12', name: '神秘蓝砖头', stars: 3, icon: '🧱', quote: '又是一发蓝天白云！' }
    ];

    let state = load();
    let animTimer = null;
    let pendingResults = [];
    let pendingBest = 3;

    function load() {
      try {
        const s = localStorage.getItem(KEY);
        if (s) return JSON.parse(s);
      } catch (e) {}
      return {
        gems: 1600,
        fates: 20,
        pity5: 0,
        pity4: 0,
        totalPulls: 0,
        pool: DEFAULT_POOL,
        owned: {},
        history: []
      };
    }

    function save() {
      localStorage.setItem(KEY, JSON.stringify(state));
      renderUI();
    }

    function addGems(n) { state.gems += n; save(); }
    function addFates(n) { state.fates += n; save(); }
    function claimFree() {
      state.fates += 10;
      state.gems += 1600;
      save();
      alert('🎉 领取成功！白嫖 1600 原石 + 10 颗粉球！');
    }

    function rollStar() {
      state.pity5++;
      state.pity4++;
      state.totalPulls++;

      let rate5 = 0.016;
      if (state.pity5 >= 65) rate5 += (state.pity5 - 64) * 0.06;
      if (state.pity5 >= 80) {
        state.pity5 = 0; state.pity4 = 0;
        return 5;
      }
      const r = Math.random();
      if (r < rate5) {
        state.pity5 = 0; state.pity4 = 0;
        return 5;
      }
      if (state.pity4 >= 10 || r < rate5 + 0.13) {
        state.pity4 = 0;
        return 4;
      }
      return 3;
    }

    function pickCard(stars) {
      let arr = state.pool.filter(c => c.stars === stars);
      if (!arr.length) arr = state.pool;
      return arr[Math.floor(Math.random() * arr.length)];
    }

    function renderIcon(icon) {
      if (icon && (icon.startsWith('http://') || icon.startsWith('https://'))) {
        return `<img src="${icon}" alt="card" />`;
      }
      return icon || '🤡';
    }

    function startWish(count) {
      if (state.fates < count) {
        if (state.gems >= count * 160) {
          state.gems -= count * 160;
          state.fates += count;
        } else {
          alert('粉球和原石不够啦！点右下角「领原石」白嫖一波吧！');
          return;
        }
      }
      state.fates -= count;

      const results = [];
      let best = 3;
      const now = new Date().toLocaleTimeString('zh-CN', { hour12: false });

      for (let i = 0; i < count; i++) {
        const star = rollStar();
        const card = pickCard(star);
        results.push(card);
        state.owned[card.id] = (state.owned[card.id] || 0) + 1;
        state.history.unshift({ name: card.name, stars: card.stars, time: now });
        if (star > best) best = star;
      }
      state.history = state.history.slice(0, 100);
      save();

      pendingResults = results;
      pendingBest = best;

      // 播放流星动画
      const color = best === 5 ? '#ffce4b' : best === 4 ? '#b86cff' : '#52a5ff';
      const box = document.getElementById('cometBox');
      box.innerHTML = `<div class="comet" style="background:linear-gradient(to bottom,transparent,${color},#fff);box-shadow:0 0 36px ${color};"></div><div class="flash"></div>`;
      document.getElementById('wishAnim').classList.add('show');

      if (navigator.vibrate) {
        if (best === 5) navigator.vibrate([80, 40, 150]);
        else if (best === 4) navigator.vibrate(60);
      }

      clearTimeout(animTimer);
      animTimer = setTimeout(showResult, 1350);
    }

    function skipAnim() {
      clearTimeout(animTimer);
      showResult();
    }

    function showResult() {
      document.getElementById('wishAnim').classList.remove('show');
      const box = document.getElementById('resultContent');

      if (pendingResults.length === 1) {
        const c = pendingResults[0];
        box.innerHTML = `
          <div class="single-reveal">
            <div class="icon" style="border-color:${c.stars === 5 ? 'var(--gold)' : c.stars === 4 ? 'var(--purple)' : 'var(--blue)'}">${renderIcon(c.icon)}</div>
            <div style="color:var(--gold);font-size:1.2rem;">${'★'.repeat(c.stars)}</div>
            <h2>${c.name}</h2>
            <div class="quote">${c.quote || '恭喜抽中！'}</div>
          </div>
        `;
      } else {
        box.innerHTML = `<div class="result-strips">` + pendingResults.map((c, i) => `
          <div class="strip s${c.stars}" style="animation-delay:${i * 0.05}s">
            <div class="stars">${'★'.repeat(c.stars)}</div>
            <div class="icon">${renderIcon(c.icon)}</div>
            <div class="sname">${c.name}</div>
          </div>
        `).join('') + `</div>`;
      }
      document.getElementById('resultScreen').classList.add('show');
    }

    function closeResult() {
      document.getElementById('resultScreen').classList.remove('show');
    }

    function openModal(id) { document.getElementById(id).classList.add('show'); }
    function closeModal(id) { document.getElementById(id).classList.remove('show'); }

    function addCard() {
      const name = document.getElementById('cName').value.trim();
      const stars = Number(document.getElementById('cStar').value);
      const icon = document.getElementById('cIcon').value.trim() || '🤡';
      const quote = document.getElementById('cQuote').value.trim() || '今天手气不错！';
      if (!name) return alert('先写个角色名字呀！');
      state.pool.unshift({ id: 'u_' + Date.now(), name, stars, icon, quote });
      document.getElementById('cName').value = '';
      document.getElementById('cIcon').value = '';
      document.getElementById('cQuote').value = '';
      save();
    }

    function delCard(id) {
      if (state.pool.length <= 1) return alert('至少保留一张卡！');
      state.pool = state.pool.filter(c => c.id !== id);
      save();
    }

    function resetSave() {
      if (!confirm('确定清空所有抽卡记录和图鉴吗？')) return;
      localStorage.removeItem(KEY);
      state = load();
      save();
    }

    function renderUI() {
      document.getElementById('gemsText').textContent = state.gems;
      document.getElementById('fatesText').textContent = state.fates;
      document.getElementById('pity5').textContent = Math.max(0, 80 - state.pity5);
      document.getElementById('pity4').textContent = Math.max(0, 10 - state.pity4);
      document.getElementById('totalPulls').textContent = state.totalPulls;
      document.getElementById('totalCount').textContent = state.pool.length;
      document.getElementById('ownedCount').textContent = state.pool.filter(c => state.owned[c.id] > 0).length;

      document.getElementById('albumGrid').innerHTML = state.pool.map(c => {
        const cnt = state.owned[c.id] || 0;
        return `
          <div class="album-item ${cnt === 0 ? 'locked' : ''}">
            <div style="font-size:0.65rem;color:var(--gold);">${'★'.repeat(c.stars)}</div>
            <div class="avatar">${renderIcon(c.icon)}</div>
            <div style="font-size:0.74rem;font-weight:700;">${c.name}</div>
            <div style="font-size:0.66rem;color:var(--sub);">${cnt > 0 ? '×' + cnt : '未拥有'}</div>
          </div>
        `;
      }).join('');

      document.getElementById('historyList').innerHTML = state.history.length === 0
        ? '<div style="text-align:center;color:var(--sub);padding:20px;">还没有抽卡记录</div>'
        : state.history.map(h => `
          <div class="list-row" style="border-left:4px solid ${h.stars===5?'var(--gold)':h.stars===4?'var(--purple)':'var(--blue)'}">
            <span>${'★'.repeat(h.stars)} ${h.name}</span>
            <span style="color:var(--sub);font-size:0.75rem;">${h.time}</span>
          </div>
        `).join('');

      document.getElementById('manageList').innerHTML = state.pool.map(c => `
        <div class="list-row">
          <span>${'★'.repeat(c.stars)} ${c.name}</span>
          <button class="btn-nav" style="color:#ff8f8f;" onclick="delCard('${c.id}')">删除</button>
        </div>
      `).join('');
    }

    renderUI();
  </script>
</body>
</html>
