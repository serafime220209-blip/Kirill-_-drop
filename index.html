<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Кирилл Дроп</title>
<style>
  :root {
    --bg: #0b0b0c;
    --panel: #141416;
    --panel-2: #1c1c20;
    --border: #2c2c32;
    --gold: #ffd400;
    --gold-dark: #c9a600;
    --text: #f5f5f7;
    --muted: #9a9aa3;
    --danger: #ff4d4f;
    --success: #34c759;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    background: var(--bg);
    color: var(--text);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }
  .btn {
    cursor: pointer;
    border: 1px solid var(--border);
    background: var(--panel-2);
    color: var(--text);
    padding: 8px 14px;
    border-radius: 8px;
    font-weight: 600;
    font-size: 14px;
    transition: 0.15s;
  }
  .btn:hover:not(:disabled) { border-color: var(--gold); }
  .btn:disabled { opacity: 0.45; cursor: not-allowed; }
  .btn-gold {
    background: var(--gold);
    color: #0b0b0c;
    border-color: var(--gold);
  }
  .btn-gold:hover:not(:disabled) { background: var(--gold-dark); border-color: var(--gold-dark); }
  .btn-danger { border-color: var(--danger); color: var(--danger); }
  .field-box {
    background: #0f0f12;
    border: 1px solid var(--border);
    color: var(--text);
    padding: 8px 12px;
    border-radius: 8px;
    font-size: 14px;
    width: 100%;
  }
  .field-box:focus { outline: none; border-color: var(--gold); }

  /* Шапка */
  header {
    background: var(--panel);
    border-bottom: 2px solid var(--gold);
    padding: 12px 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    flex-wrap: wrap;
  }
  .header-left, .header-right {
    display: flex;
    align-items: center;
    gap: 10px;
    flex-wrap: wrap;
  }
  .logo {
    font-size: 20px;
    font-weight: 900;
    color: var(--gold);
    letter-spacing: 0.5px;
    margin-left: 6px;
  }
  .balance-pill {
    background: #1f1b05;
    border: 1px solid var(--gold);
    color: var(--gold);
    padding: 7px 14px;
    border-radius: 8px;
    font-weight: 800;
    font-size: 15px;
  }

  /* Вкладки */
  nav.tabs {
    display: flex;
    gap: 8px;
    padding: 14px 20px;
    background: #101012;
    border-bottom: 1px solid var(--border);
  }
  nav.tabs .btn.active {
    background: var(--gold);
    color: #0b0b0c;
    border-color: var(--gold);
  }

  main {
    flex: 1;
    max-width: 1180px;
    width: 100%;
    margin: 0 auto;
    padding: 20px;
  }

  /* Сетка кейсов */
  .cases-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
  }
  .case-card {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 16px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 12px;
    transition: 0.15s;
  }
  .case-card:hover { border-color: var(--gold); transform: translateY(-2px); }
  .case-icon {
    height: 76px;
    border-radius: 10px;
    background: linear-gradient(135deg, #242009 0%, #161618 100%);
    border: 1px solid #3c340d;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 30px;
    color: var(--gold);
    font-weight: 900;
  }
  .case-title { font-size: 17px; font-weight: 800; }
  .case-price { color: var(--gold); font-weight: 700; font-size: 14px; }

  /* Рулетка открытия */
  .opener-box {
    background: var(--panel);
    border: 1px solid var(--gold);
    border-radius: 14px;
    padding: 18px;
    margin-bottom: 22px;
  }
  .opener-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 14px;
    flex-wrap: wrap;
    gap: 10px;
  }
  .roulette-viewport {
    position: relative;
    overflow: hidden;
    height: 112px;
    background: #0a0a0b;
    border: 2px solid var(--gold);
    border-radius: 10px;
    margin-bottom: 14px;
  }
  .roulette-pointer {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 50%;
    width: 3px;
    background: var(--gold);
    transform: translateX(-50%);
    z-index: 3;
    box-shadow: 0 0 10px var(--gold);
  }
  .roulette-track {
    display: flex;
    height: 100%;
    will-change: transform;
  }
  .roulette-slot {
    width: 140px;
    min-width: 140px;
    height: 100%;
    border-right: 1px solid var(--border);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 8px;
    text-align: center;
    background: #141417;
  }
  .roulette-slot.gold-slot { background: #221d07; }
  .roulette-slot .s-name { font-weight: 700; font-size: 13px; margin-bottom: 4px; }
  .roulette-slot .s-price { color: var(--gold); font-size: 12px; font-weight: 700; }
  .contents-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
  }
  .content-chip {
    background: var(--panel-2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 6px 10px;
    font-size: 12px;
  }
  .content-chip span { color: var(--gold); font-weight: 700; }

  /* Апгрейдер */
  .upgrader-top {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px;
    display: grid;
    grid-template-columns: 1fr auto 1fr;
    align-items: center;
    gap: 20px;
    margin-bottom: 18px;
  }
  @media (max-width: 820px) {
    .upgrader-top { grid-template-columns: 1fr; text-align: center; }
  }
  .upg-slot-box {
    background: var(--panel-2);
    border: 1px dashed var(--border);
    border-radius: 12px;
    padding: 18px;
    min-height: 130px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 6px;
  }
  .wheel-wrap {
    position: relative;
    width: 220px;
    height: 220px;
    margin: 0 auto;
  }
  .wheel-circle {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 4px solid var(--gold);
    background: #0d0d0f;
    position: relative;
    box-shadow: 0 0 24px rgba(255, 212, 0, 0.16);
  }
  .wheel-center-info {
    position: absolute;
    inset: 34px;
    border-radius: 50%;
    background: #121215;
    border: 2px solid var(--border);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    z-index: 2;
  }
  .wheel-arrow-arm {
    position: absolute;
    inset: 0;
    z-index: 4;
    pointer-events: none;
  }
  .wheel-arrow-head {
    position: absolute;
    top: 4px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 10px solid transparent;
    border-right: 10px solid transparent;
    border-top: 22px solid #ffffff;
    filter: drop-shadow(0 0 4px #000);
  }
  .upgrader-columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
    margin-bottom: 22px;
  }
  @media (max-width: 720px) {
    .upgrader-columns { grid-template-columns: 1fr; }
  }
  .col-panel {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 14px;
  }
  .col-panel h3 {
    font-size: 15px;
    color: var(--gold);
    margin-bottom: 10px;
  }
  .item-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(145px, 1fr));
    gap: 8px;
    max-height: 290px;
    overflow-y: auto;
  }
  .mini-item {
    background: var(--panel-2);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px;
    text-align: left;
    display: flex;
    flex-direction: column;
    gap: 4px;
    cursor: pointer;
    color: var(--text);
  }
  .mini-item.selected {
    border-color: var(--gold);
    background: #241f07;
  }
  .dep-box {
    background: linear-gradient(135deg, #1b1706 0%, #121215 100%);
    border: 2px solid var(--gold);
    border-radius: 14px;
    padding: 18px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }

  /* Ракета */
  .rocket-panel {
    background: var(--panel);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px;
    display: grid;
    grid-template-columns: 1.4fr 1fr;
    gap: 20px;
  }
  @media (max-width: 760px) {
    .rocket-panel { grid-template-columns: 1fr; }
  }
  .rocket-screen {
    background: radial-gradient(circle at 50% 85%, #262007 0%, #09090b 72%);
    border: 1px solid var(--gold);
    border-radius: 12px;
    height: 280px;
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }
  .rocket-mult {
    font-size: 48px;
    font-weight: 900;
    color: var(--gold);
    z-index: 2;
  }
  .rocket-mult.crashed { color: var(--danger); }
  .rocket-ship {
    position: absolute;
    bottom: 24px;
    left: 24px;
    font-size: 32px;
    transition: transform 0.08s linear;
  }

  /* Модальные окна */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.78);
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 50;
  }
  .modal-backdrop.open { display: flex; }
  .modal-card {
    background: var(--panel);
    border: 1px solid var(--gold);
    border-radius: 14px;
    width: 100%;
    max-width: 740px;
    max-height: 88vh;
    overflow-y: auto;
    padding: 20px;
  }
  .modal-head {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 16px;
    padding-bottom: 10px;
    border-bottom: 1px solid var(--border);
  }
  .profile-banner {
    border-radius: 12px;
    padding: 16px;
    border: 1px solid var(--border);
    display: flex;
    align-items: center;
    gap: 14px;
    margin-bottom: 16px;
    flex-wrap: wrap;
  }
  .avatar-circle {
    width: 58px;
    height: 58px;
    border-radius: 50%;
    background: #141416;
    border: 2px solid var(--gold);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28px;
    flex-shrink: 0;
  }
  .two-cols {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
  }
  @media (max-width: 640px) {
    .two-cols { grid-template-columns: 1fr; }
  }
  .list-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    padding: 8px 10px;
    background: var(--panel-2);
    border: 1px solid var(--border);
    border-radius: 8px;
    margin-bottom: 6px;
    font-size: 13px;
  }
  .toast {
    position: fixed;
    bottom: 18px;
    right: 18px;
    background: #1c1907;
    border: 1px solid var(--gold);
    color: var(--text);
    padding: 10px 16px;
    border-radius: 10px;
    font-size: 13px;
    font-weight: 600;
    z-index: 99;
    display: none;
  }
</style>
</head>
<body>

<header>
  <div class="header-left">
    <div role="button" tabindex="0" class="btn" onclick="openModal('leaderboardModal')">Лидерборд</div>
    <span class="logo">КИРИЛЛ ДРОП</span>
  </div>
  <div class="header-right">
    <div class="balance-pill" id="balanceDisplay">10 Ккойнов</div>
    <div role="button" tabindex="0" class="btn" onclick="openModal('accountModal')">Аккаунт</div>
    <div role="button" tabindex="0" class="btn" onclick="openModal('inventoryModal')">Инвентарь (<span id="invCount">0</span>)</div>
  </div>
</header>

<nav class="tabs">
  <div role="button" tabindex="0" id="tabBtn-cases" class="btn active" onclick="switchTab('cases')">Ящики</div>
  <div role="button" tabindex="0" id="tabBtn-upgrader" class="btn" onclick="switchTab('upgrader')">Апгрейдер</div>
  <div role="button" tabindex="0" id="tabBtn-rocket" class="btn" onclick="switchTab('rocket')">Ракета</div>
</nav>

<main>
  <!-- Вкладка Ящики -->
  <section id="tab-cases">
    <div id="caseOpenerContainer"></div>
    <div class="cases-grid" id="casesGrid"></div>
  </section>

  <!-- Вкладка Апгрейдер -->
  <section id="tab-upgrader" style="display:none;">
    <div class="upgrader-top">
      <div class="upg-slot-box" id="upgSourceBox">
        <span style="color:var(--muted);font-size:13px;">Выберите предмет справа из инвентаря</span>
      </div>

      <div>
        <div class="wheel-wrap">
          <div class="wheel-circle" id="upgWheelBg">
            <div class="wheel-center-info">
              <div id="upgChanceLabel" style="font-size:22px;font-weight:900;color:var(--gold);">0%</div>
              <div style="font-size:11px;color:var(--muted);">Шанс апгрейда</div>
            </div>
          </div>
          <div class="wheel-arrow-arm" id="upgArrowArm">
            <div class="wheel-arrow-head"></div>
          </div>
        </div>
        <div style="text-align:center;margin-top:12px;">
          <div role="button" tabindex="0" class="btn btn-gold" id="upgSpinBtn" onclick="runUpgrade()">Улучшить</div>
        </div>
      </div>

      <div class="upg-slot-box" id="upgTargetBox">
        <span style="color:var(--muted);font-size:13px;">Выберите цель слева (дороже вашего)</span>
      </div>
    </div>

    <div class="upgrader-columns">
      <div class="col-panel">
        <h3>Куда улучшить (дороже вашего предмета)</h3>
        <div class="item-grid" id="upgTargetsList"></div>
      </div>
      <div class="col-panel">
        <h3>Ваши предметы из инвентаря</h3>
        <div class="item-grid" id="upgInventoryList"></div>
      </div>
    </div>

    <div class="dep-box">
      <div>
        <div style="font-size:18px;font-weight:900;color:var(--gold);margin-bottom:4px;">Рулетка «Дэпни свою жизнь»</div>
        <div style="font-size:13px;color:var(--muted);">
          Доступно при балансе от 1000 Ккойнов. Шанс 50/50: удвоение всех Ккойнов или сброс баланса до 10 Ккойнов.
        </div>
      </div>
      <div style="display:flex;align-items:center;gap:12px;">
        <span id="depStatusText" style="font-size:13px;font-weight:700;color:var(--gold);"></span>
        <div role="button" tabindex="0" class="btn btn-gold" id="depLifeBtn" onclick="playDepLife()">Дэпнуть жизнь (50/50)</div>
      </div>
    </div>
  </section>

  <!-- Вкладка Ракета -->
  <section id="tab-rocket" style="display:none;">
    <div class="rocket-panel">
      <div class="rocket-screen">
        <div class="rocket-mult" id="rocketMultText">1.00x</div>
        <div id="rocketStateText" style="font-size:13px;color:var(--muted);margin-top:6px;">Ожидание ставки в Ккойнах</div>
        <div class="rocket-ship" id="rocketShip">🚀</div>
      </div>
      <div style="display:flex;flex-direction:column;justify-content:space-between;gap:12px;">
        <div>
          <div style="font-weight:800;font-size:16px;margin-bottom:8px;">Ставка в Ккойнах</div>
          <div id="rocketBetContainer"></div>
          <div style="display:flex;gap:6px;margin-top:8px;flex-wrap:wrap;">
            <div role="button" tabindex="0" class="btn" onclick="setRocketBet(5)">5</div>
            <div role="button" tabindex="0" class="btn" onclick="setRocketBet(10)">10</div>
            <div role="button" tabindex="0" class="btn" onclick="setRocketBet(50)">50</div>
            <div role="button" tabindex="0" class="btn" onclick="setRocketBet(100)">100</div>
            <div role="button" tabindex="0" class="btn" onclick="setRocketBet(Math.floor(currentUser.balance))">Всё</div>
          </div>
        </div>
        <div style="display:flex;flex-direction:column;gap:8px;">
          <div role="button" tabindex="0" class="btn btn-gold" id="rocketStartBtn" onclick="startRocket()">Поставить и запустить</div>
          <div role="button" tabindex="0" class="btn" id="rocketCashoutBtn" onclick="cashoutRocket()">Забрать выигрыш</div>
        </div>
        <div style="font-size:12px;color:var(--muted);" id="rocketHistory">История: —</div>
      </div>
    </div>
  </section>
</main>

<!-- Модальное окно: Лидерборд -->
<div class="modal-backdrop" id="leaderboardModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Лидерборд игроков</strong>
      <div role="button" tabindex="0" class="btn" onclick="closeModal('leaderboardModal')">Закрыть</div>
    </div>
    <div class="two-cols">
      <div>
        <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Топ по балансу Ккойнов</div>
        <div id="lbBalanceList"></div>
      </div>
      <div>
        <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Топ по времени в игре</div>
        <div id="lbTimeList"></div>
      </div>
    </div>
  </div>
</div>

<!-- Модальное окно: Инвентарь -->
<div class="modal-backdrop" id="inventoryModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Инвентарь предметов</strong>
      <div style="display:flex;gap:8px;">
        <div role="button" tabindex="0" class="btn btn-gold" onclick="sellAllItems()">Продать всё</div>
        <div role="button" tabindex="0" class="btn" onclick="closeModal('inventoryModal')">Закрыть</div>
      </div>
    </div>
    <div class="item-grid" id="inventoryGrid" style="max-height:55vh;"></div>
  </div>
</div>

<!-- Модальное окно: Аккаунт -->
<div class="modal-backdrop" id="accountModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Аккаунт игрока</strong>
      <div role="button" tabindex="0" class="btn" onclick="closeModal('accountModal')">Закрыть</div>
    </div>

    <div class="profile-banner" id="profileBanner">
      <div class="avatar-circle" id="profAvatar">👤</div>
      <div style="flex:1;min-width:180px;">
        <div style="font-size:18px;font-weight:900;" id="profLogin">Гость</div>
        <div style="font-size:13px;opacity:0.85;" id="profTitle">Без титула</div>
        <div style="font-size:12px;margin-top:4px;" id="profStats">Баланс: 10 Ккойнов • Время: 0 сек</div>
      </div>
    </div>

    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-bottom:16px;">
      <div role="button" tabindex="0" class="btn btn-gold" onclick="openModal('customModal')">Кастомизация</div>
      <div role="button" tabindex="0" class="btn" onclick="openModal('friendsModal')">Друзья</div>
      <div role="button" tabindex="0" class="btn btn-danger" onclick="resetProgress()">Сбросить прогресс до 10 Ккойнов</div>
    </div>

    <div style="border-top:1px solid var(--border);padding-top:14px;">
      <div style="font-weight:700;margin-bottom:8px;color:var(--gold);">Вход / Регистрация (автосохранение в localStorage)</div>
      <div class="two-cols" style="margin-bottom:8px;" id="authFieldsContainer"></div>
      <div style="display:flex;gap:8px;">
        <div role="button" tabindex="0" class="btn btn-gold" onclick="registerAccount()">Регистрация</div>
        <div role="button" tabindex="0" class="btn" onclick="loginAccount()">Войти</div>
      </div>
    </div>
  </div>
</div>

<!-- Модальное окно: Кастомизация -->
<div class="modal-backdrop" id="customModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Кастомизация профиля</strong>
      <div role="button" tabindex="0" class="btn" onclick="closeModal('customModal')">Закрыть</div>
    </div>

    <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Аватарки (базовая бесплатно, остальные по 500 Ккойнов)</div>
    <div class="item-grid" id="customAvatarsGrid" style="margin-bottom:16px;"></div>

    <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Титулы (по 1000 Ккойнов)</div>
    <div class="item-grid" id="customTitlesGrid" style="margin-bottom:16px;"></div>

    <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Цвет темы профиля (Белый бесплатно, остальные по 500 Ккойнов)</div>
    <div class="item-grid" id="customThemesGrid"></div>
  </div>
</div>

<!-- Модальное окно: Друзья -->
<div class="modal-backdrop" id="friendsModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Друзья и игроки из localStorage</strong>
      <div role="button" tabindex="0" class="btn" onclick="closeModal('friendsModal')">Закрыть</div>
    </div>
    <div class="two-cols">
      <div>
        <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Мои друзья</div>
        <div id="myFriendsList"></div>
      </div>
      <div>
        <div style="font-weight:700;color:var(--gold);margin-bottom:8px;">Все зарегистрированные игроки</div>
        <div id="allPlayersList"></div>
      </div>
    </div>
  </div>
</div>

<!-- Модальное окно: Профиль друга -->
<div class="modal-backdrop" id="friendProfileModal">
  <div class="modal-card">
    <div class="modal-head">
      <strong style="font-size:18px;color:var(--gold);">Профиль игрока</strong>
      <div role="button" tabindex="0" class="btn" onclick="closeModal('friendProfileModal')">Закрыть</div>
    </div>
    <div id="friendProfileContent"></div>
  </div>
</div>

<div class="toast" id="toastBox"></div>

<script>
const STORAGE_KEY = 'kirill_drop_accounts_v1';
const SESSION_KEY = 'kirill_drop_active_login_v1';

const CASES = [
  {
    "id": 1,
    "name": "Дома",
    "price": 5,
    "items": [
      {
        "name": "Пещера",
        "price": 3,
        "chance": 30
      },
      {
        "name": "Шалаш",
        "price": 5,
        "chance": 30
      },
      {
        "name": "Дом",
        "price": 8,
        "chance": 20
      },
      {
        "name": "Квартира",
        "price": 10,
        "chance": 10
      },
      {
        "name": "Упал метеорит",
        "price": 0,
        "chance": 10
      }
    ]
  },
  {
    "id": 2,
    "name": "Передвижение",
    "price": 10,
    "items": [
      {
        "name": "Осёл",
        "price": 5,
        "chance": 30
      },
      {
        "name": "Лошадь",
        "price": 8,
        "chance": 25
      },
      {
        "name": "Колесница",
        "price": 10,
        "chance": 20
      },
      {
        "name": "Машина",
        "price": 12,
        "chance": 15
      },
      {
        "name": "Поезд",
        "price": 15,
        "chance": 5
      },
      {
        "name": "Самолёт",
        "price": 18,
        "chance": 5
      }
    ]
  },
  {
    "id": 3,
    "name": "Эволюция",
    "price": 25,
    "items": [
      {
        "name": "Австралопитек",
        "price": 5,
        "chance": 60
      },
      {
        "name": "Хомосапиенс",
        "price": 35,
        "chance": 40
      }
    ]
  },
  {
    "id": 4,
    "name": "Древность",
    "price": 10,
    "items": [
      {
        "name": "Шалаш",
        "price": 5,
        "chance": 40
      },
      {
        "name": "Колесница",
        "price": 10,
        "chance": 40
      },
      {
        "name": "Египет",
        "price": 15,
        "chance": 20
      }
    ]
  },
  {
    "id": 5,
    "name": "Средние века",
    "price": 25,
    "items": [
      {
        "name": "Колесница",
        "price": 10,
        "chance": 40
      },
      {
        "name": "Спарта",
        "price": 20,
        "chance": 40
      },
      {
        "name": "Открытие Америки",
        "price": 30,
        "chance": 20
      }
    ]
  },
  {
    "id": 6,
    "name": "Новое время",
    "price": 45,
    "items": [
      {
        "name": "Квартира",
        "price": 10,
        "chance": 40
      },
      {
        "name": "Интернет",
        "price": 40,
        "chance": 40
      },
      {
        "name": "Суперкомпьютер",
        "price": 60,
        "chance": 20
      }
    ]
  },
  {
    "id": 7,
    "name": "Всё или ничего",
    "price": 50,
    "items": [
      {
        "name": "Упал метеорит",
        "price": 0,
        "chance": 50
      },
      {
        "name": "Началось процветание",
        "price": 75,
        "chance": 50
      }
    ]
  },
  {
    "id": 8,
    "name": "Будущее",
    "price": 120,
    "items": [
      {
        "name": "Летающая машина",
        "price": 90,
        "chance": 30
      },
      {
        "name": "Робот",
        "price": 100,
        "chance": 20
      },
      {
        "name": "Сверхскоростная ракета",
        "price": 115,
        "chance": 20
      },
      {
        "name": "Колонизация Марса",
        "price": 130,
        "chance": 20
      },
      {
        "name": "Машина времени",
        "price": 175,
        "chance": 10
      }
    ]
  },
  {
    "id": 9,
    "name": "Машина времени",
    "price": 100,
    "items": [
      {
        "name": "Шалаш",
        "price": 5,
        "chance": 5
      },
      {
        "name": "Открытие Америки",
        "price": 30,
        "chance": 10
      },
      {
        "name": "Суперкомпьютер",
        "price": 60,
        "chance": 30
      },
      {
        "name": "Робот",
        "price": 100,
        "chance": 30
      },
      {
        "name": "Колонизация Марса",
        "price": 130,
        "chance": 15
      },
      {
        "name": "Другая вселенная",
        "price": 150,
        "chance": 10
      }
    ]
  },
  {
    "id": 10,
    "name": "Разработчики",
    "price": 1000,
    "items": [
      {
        "name": "Серафим",
        "price": 1500,
        "chance": 15
      },
      {
        "name": "Сэм",
        "price": 1200,
        "chance": 20
      },
      {
        "name": "Семён",
        "price": 1000,
        "chance": 20
      },
      {
        "name": "Егор",
        "price": 800,
        "chance": 15
      },
      {
        "name": "Мухтар",
        "price": 200,
        "chance": 15
      },
      {
        "name": "Кирилл",
        "price": 0,
        "chance": 15
      }
    ]
  }
];

const AVATARS = [
  { id: 'base', name: 'Базовая', icon: '👤', price: 0 },
  { id: 'cat', name: 'Котик', icon: '🐱', price: 500 },
  { id: 'case', name: 'Кейс', icon: '💼', price: 500 },
  { id: 'karambit', name: 'Керамбит', icon: '🗡️', price: 500 },
  { id: 'galaxy', name: 'Галактика', icon: '🌌', price: 500 },
  { id: 'phone', name: 'Телефон', icon: '📱', price: 500 },
  { id: 'hourglass', name: 'Песочные часы', icon: '⏳', price: 500 }
];

const TITLES = [
  'Солнечный',
  'Сила света',
  'Ты мне обидно сказал',
  'Готовь попку',
  'А ты головку',
  'Шпала',
  'Домой иди',
  'Пончик',
  'Манго'
];

const THEMES = [
  { id: 'white', name: 'Белый', bg: '#ffffff', fg: '#111111', price: 0 },
  { id: 'turquoise', name: 'Бирюзовый', bg: '#14b8a6', fg: '#042f2e', price: 500 },
  { id: 'blue', name: 'Синий', bg: '#2563eb', fg: '#ffffff', price: 500 },
  { id: 'red', name: 'Красный', bg: '#dc2626', fg: '#ffffff', price: 500 },
  { id: 'green', name: 'Зелёный', bg: '#16a34a', fg: '#ffffff', price: 500 },
  { id: 'orange', name: 'Оранжевый', bg: '#ea580c', fg: '#ffffff', price: 500 },
  { id: 'lime', name: 'Салатовый', bg: '#84cc16', fg: '#1a2e05', price: 500 },
  { id: 'black', name: 'Чёрный', bg: '#09090b', fg: '#ffd400', price: 500 },
  { id: 'yellow', name: 'Жёлтый', bg: '#ffd400', fg: '#0b0b0c', price: 500 }
];

function initDynamicInputs() {
  const betEl = document.createElement('input');
  betEl.id = 'rocketBetInput';
  betEl.type = 'number';
  betEl.min = '1';
  betEl.step = '1';
  betEl.value = '10';
  betEl.className = 'field-box';
  betEl.placeholder = 'Введите ставку в Ккойнах';
  document.getElementById('rocketBetContainer').appendChild(betEl);

  const loginEl = document.createElement('input');
  loginEl.id = 'authLogin';
  loginEl.className = 'field-box';
  loginEl.placeholder = 'Логин';

  const passEl = document.createElement('input');
  passEl.id = 'authPass';
  passEl.type = 'password';
  passEl.className = 'field-box';
  passEl.placeholder = 'Пароль';

  const authBox = document.getElementById('authFieldsContainer');
  authBox.appendChild(loginEl);
  authBox.appendChild(passEl);
}

const ALL_UNIQUE_ITEMS = (() => {
  const map = new Map();
  CASES.forEach(c => c.items.forEach(it => {
    if (!map.has(it.name) || map.get(it.name).price < it.price) {
      map.set(it.name, { name: it.name, price: it.price });
    }
  }));
  return Array.from(map.values()).sort((a, b) => a.price - b.price);
})();

function defaultAccount(login, password) {
  return {
    login,
    password,
    balance: 10,
    playSeconds: 0,
    inventory: [],
    ownedAvatars: ['base'],
    selectedAvatar: 'base',
    ownedTitles: [],
    selectedTitle: '',
    ownedThemes: ['white'],
    selectedTheme: 'white',
    friends: []
  };
}

function loadAccounts() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY) || '{}');
  } catch (e) {
    return {};
  }
}

function saveAccounts(accs) {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(accs));
}

let accounts = loadAccounts();
let activeLogin = localStorage.getItem(SESSION_KEY) || '';
let currentUser = activeLogin && accounts[activeLogin]
  ? accounts[activeLogin]
  : defaultAccount('Гость', '');

function persistUser() {
  if (currentUser.login && currentUser.login !== 'Гость') {
    accounts[currentUser.login] = currentUser;
    saveAccounts(accounts);
  }
  updateHeaderUI();
}

function showToast(msg) {
  const el = document.getElementById('toastBox');
  el.textContent = msg;
  el.style.display = 'block';
  clearTimeout(window._toastTimer);
  window._toastTimer = setTimeout(() => { el.style.display = 'none'; }, 2600);
}

function formatTime(sec) {
  const m = Math.floor(sec / 60);
  const s = sec % 60;
  return m > 0 ? m + ' мин ' + s + ' сек' : s + ' сек';
}

setInterval(() => {
  currentUser.playSeconds = (currentUser.playSeconds || 0) + 1;
  persistUser();
}, 1000);

function updateHeaderUI() {
  document.getElementById('balanceDisplay').textContent = Math.floor(currentUser.balance) + ' Ккойнов';
  document.getElementById('invCount').textContent = currentUser.inventory.length;
  renderDepStatus();
}

function switchTab(tab) {
  ['cases', 'upgrader', 'rocket'].forEach(t => {
    document.getElementById('tab-' + t).style.display = t === tab ? 'block' : 'none';
    document.getElementById('tabBtn-' + t).classList.toggle('active', t === tab);
  });
  if (tab === 'upgrader') renderUpgrader();
}

function openModal(id) {
  document.getElementById(id).classList.add('open');
  if (id === 'leaderboardModal') renderLeaderboard();
  if (id === 'inventoryModal') renderInventory();
  if (id === 'accountModal') renderAccountProfile();
  if (id === 'customModal') renderCustomization();
  if (id === 'friendsModal') renderFriends();
}

function closeModal(id) {
  document.getElementById(id).classList.remove('open');
}

/* ================= ЯЩИКИ ================= */
let selectedCaseId = CASES[0].id;
let isSpinningCase = false;

function renderCasesGrid() {
  const grid = document.getElementById('casesGrid');
  grid.innerHTML = CASES.map(c => `
    <div class="case-card">
      <div class="case-icon">#${c.id}</div>
      <div>
        <div class="case-title">${c.name}</div>
        <div class="case-price">${c.price} Ккойнов</div>
      </div>
      <div role="button" tabindex="0" class="btn btn-gold" onclick="selectCase(${c.id})">Выбрать ящик</div>
    </div>
  `).join('');
  renderCaseOpener();
}

function selectCase(id) {
  if (isSpinningCase) return;
  selectedCaseId = id;
  renderCaseOpener();
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

function rollWeightedItem(items) {
  const total = items.reduce((s, it) => s + it.chance, 0);
  let r = Math.random() * total;
  for (const it of items) {
    r -= it.chance;
    if (r <= 0) return it;
  }
  return items[items.length - 1];
}

function renderCaseOpener() {
  const c = CASES.find(x => x.id === selectedCaseId) || CASES[0];
  const initialSlots = Array.from({ length: 15 }, (_, i) => {
    const it = c.items[i % c.items.length];
    return `<div class="roulette-slot ${it.price >= c.price ? 'gold-slot' : ''}">
      <div class="s-name">${it.name}</div>
      <div class="s-price">${it.price} Ккойнов</div>
    </div>`;
  }).join('');

  document.getElementById('caseOpenerContainer').innerHTML = `
    <div class="opener-box">
      <div class="opener-head">
        <div>
          <div style="font-size:20px;font-weight:900;color:var(--gold);">Кейс «${c.name}»</div>
          <div style="font-size:13px;color:var(--muted);">Стоимость открытия: ${c.price} Ккойнов</div>
        </div>
        <div role="button" tabindex="0" class="btn btn-gold" id="spinCaseBtn" onclick="spinCase(${c.id})">Открыть за ${c.price} Ккойнов</div>
      </div>
      <div class="roulette-viewport" id="rouletteViewport">
        <div class="roulette-pointer"></div>
        <div class="roulette-track" id="rouletteTrack">${initialSlots}</div>
      </div>
      <div style="font-size:13px;font-weight:700;color:var(--muted);">Содержимое и шансы:</div>
      <div class="contents-list">
        ${c.items.map(it => `<div class="content-chip">${it.name} — <span>${it.price} Кк</span> (${it.chance}%)</div>`).join('')}
      </div>
    </div>
  `;
}

function spinCase(caseId) {
  if (isSpinningCase) return;
  const c = CASES.find(x => x.id === caseId);
  if (!c) return;
  if (currentUser.balance < c.price) {
    showToast('Недостаточно Ккойнов для открытия кейса!');
    return;
  }
  currentUser.balance -= c.price;
  persistUser();

  isSpinningCase = true;
  const btn = document.getElementById('spinCaseBtn');
  if (btn) btn.style.pointerEvents = 'none';

  const winner = rollWeightedItem(c.items);
  const winIndex = 34;
  const slots = [];
  for (let i = 0; i < 42; i++) {
    slots.push(i === winIndex ? winner : rollWeightedItem(c.items));
  }

  const track = document.getElementById('rouletteTrack');
  const viewport = document.getElementById('rouletteViewport');
  track.style.transition = 'none';
  track.style.transform = 'translateX(0px)';
  track.innerHTML = slots.map(it => `
    <div class="roulette-slot ${it.price >= c.price ? 'gold-slot' : ''}">
      <div class="s-name">${it.name}</div>
      <div class="s-price">${it.price} Ккойнов</div>
    </div>
  `).join('');

  const slotW = 140;
  const centerOffset = viewport.clientWidth / 2 - slotW / 2;
  const jitter = (Math.random() - 0.5) * 70;
  const targetX = -(winIndex * slotW - centerOffset + jitter);

  requestAnimationFrame(() => {
    track.style.transition = 'transform 3.4s cubic-bezier(0.12, 0.85, 0.2, 1)';
    track.style.transform = `translateX(${targetX}px)`;
  });

  setTimeout(() => {
    isSpinningCase = false;
    if (btn) btn.style.pointerEvents = 'auto';
    currentUser.inventory.push({
      uid: Date.now() + Math.random(),
      name: winner.name,
      price: winner.price
    });
    persistUser();
    showToast(`Выпало: ${winner.name} (${winner.price} Ккойнов)`);
  }, 3550);
}

/* ================= АПГРЕЙДЕР И ДЭПНИ ЖИЗНЬ ================= */
let upgSourceUid = null;
let upgTargetName = null;
let isUpgrading = false;
let wheelAngle = 0;

function renderUpgrader() {
  const srcItem = currentUser.inventory.find(i => i.uid === upgSourceUid) || null;
  if (!srcItem) upgSourceUid = null;

  const validTargets = srcItem
    ? ALL_UNIQUE_ITEMS.filter(it => it.price > srcItem.price)
    : ALL_UNIQUE_ITEMS.filter(it => it.price > 0);

  let targetItem = validTargets.find(t => t.name === upgTargetName) || null;
  if (!targetItem) upgTargetName = null;

  const chance = (srcItem && targetItem)
    ? Math.min(85, Math.max(5, Math.round((srcItem.price / targetItem.price) * 85)))
    : 0;

  document.getElementById('upgChanceLabel').textContent = chance + '%';
  const deg = (chance / 100) * 360;
  document.getElementById('upgWheelBg').style.background =
    `conic-gradient(#ffd400 0deg ${deg}deg, #0d0d0f ${deg}deg 360deg)`;

  document.getElementById('upgSourceBox').innerHTML = srcItem
    ? `<div style="font-size:17px;font-weight:800;">${srcItem.name}</div><div style="color:var(--gold);font-weight:700;">${srcItem.price} Ккойнов</div>`
    : `<span style="color:var(--muted);font-size:13px;">Выберите предмет справа из инвентаря</span>`;

  document.getElementById('upgTargetBox').innerHTML = targetItem
    ? `<div style="font-size:17px;font-weight:800;">${targetItem.name}</div><div style="color:var(--gold);font-weight:700;">${targetItem.price} Ккойнов</div>`
    : `<span style="color:var(--muted);font-size:13px;">Выберите цель слева (дороже вашего)</span>`;

  const spinBtn = document.getElementById('upgSpinBtn');
  const canSpin = Boolean(srcItem && targetItem) && !isUpgrading;
  spinBtn.style.opacity = canSpin ? '1' : '0.45';
  spinBtn.style.pointerEvents = canSpin ? 'auto' : 'none';

  document.getElementById('upgTargetsList').innerHTML = validTargets.length
    ? validTargets.map(t => `
      <div role="button" tabindex="0" class="mini-item ${upgTargetName === t.name ? 'selected' : ''}" onclick="selectUpgTarget('${t.name.replace(/'/g, "\\'")}')">
        <strong>${t.name}</strong>
        <span style="color:var(--gold);font-size:12px;">${t.price} Ккойнов</span>
      </div>
    `).join('')
    : `<div style="color:var(--muted);font-size:13px;">Нет предметов дороже выбранного</div>`;

  document.getElementById('upgInventoryList').innerHTML = currentUser.inventory.length
    ? currentUser.inventory.map(it => `
      <div role="button" tabindex="0" class="mini-item ${upgSourceUid === it.uid ? 'selected' : ''}" onclick="selectUpgSource(${it.uid})">
        <strong>${it.name}</strong>
        <span style="color:var(--gold);font-size:12px;">${it.price} Ккойнов</span>
      </div>
    `).join('')
    : `<div style="color:var(--muted);font-size:13px;">Инвентарь пуст</div>`;

  renderDepStatus();
}

function selectUpgSource(uid) {
  if (isUpgrading) return;
  upgSourceUid = uid;
  renderUpgrader();
}

function selectUpgTarget(name) {
  if (isUpgrading) return;
  upgTargetName = name;
  renderUpgrader();
}

function runUpgrade() {
  if (isUpgrading) return;
  const srcIndex = currentUser.inventory.findIndex(i => i.uid === upgSourceUid);
  if (srcIndex === -1) return;
  const srcItem = currentUser.inventory[srcIndex];
  const targetItem = ALL_UNIQUE_ITEMS.find(t => t.name === upgTargetName && t.price > srcItem.price);
  if (!targetItem) return;

  const chance = Math.min(85, Math.max(5, Math.round((srcItem.price / targetItem.price) * 85)));
  const winAngleLimit = (chance / 100) * 360;
  const stopDeg = Math.random() * 360;
  const won = stopDeg < winAngleLimit;

  isUpgrading = true;
  document.getElementById('upgSpinBtn').style.pointerEvents = 'none';

  const extraSpins = 5 * 360;
  const currentMod = ((wheelAngle % 360) + 360) % 360;
  const delta = (stopDeg - currentMod + 360) % 360;
  wheelAngle += extraSpins + delta;

  const arm = document.getElementById('upgArrowArm');
  arm.style.transition = 'transform 2.8s cubic-bezier(0.15, 0.85, 0.25, 1)';
  arm.style.transform = `rotate(${wheelAngle}deg)`;

  setTimeout(() => {
    isUpgrading = false;
    currentUser.inventory.splice(srcIndex, 1);
    upgSourceUid = null;
    if (won) {
      currentUser.inventory.push({
        uid: Date.now() + Math.random(),
        name: targetItem.name,
        price: targetItem.price
      });
      showToast(`Успех! Получен предмет: ${targetItem.name}`);
    } else {
      showToast('Неудача! Предмет сгорел в чёрном секторе.');
    }
    persistUser();
    renderUpgrader();
  }, 2900);
}

function renderDepStatus() {
  const btn = document.getElementById('depLifeBtn');
  const txt = document.getElementById('depStatusText');
  if (!btn || !txt) return;
  const ok = currentUser.balance >= 1000;
  btn.style.opacity = ok ? '1' : '0.45';
  txt.textContent = ok
    ? 'На кону: ' + Math.floor(currentUser.balance) + ' Кк'
    : 'Нужно минимум 1000 Кк';
}

function playDepLife() {
  if (currentUser.balance < 1000) {
    showToast('Для игры «Дэпни свою жизнь» нужно минимум 1000 Ккойнов!');
    return;
  }
  const win = Math.random() < 0.5;
  if (win) {
    currentUser.balance = Math.floor(currentUser.balance * 2);
    showToast('ПОБЕДА 50/50! Баланс удвоен: ' + currentUser.balance + ' Ккойнов!');
  } else {
    currentUser.balance = 10;
    showToast('ПРОИГРЫШ 50/50! Баланс сброшен до 10 Ккойнов.');
  }
  persistUser();
}

/* ================= РАКЕТА ================= */
let rocketRunning = false;
let rocketTimer = null;
let rocketMult = 1.0;
let rocketCrashPoint = 1.0;
let rocketBet = 0;
let rocketHistoryArr = [];

function setRocketBet(val) {
  if (rocketRunning) return;
  document.getElementById('rocketBetInput').value = Math.max(1, Math.floor(val));
}

function startRocket() {
  if (rocketRunning) return;
  const bet = Math.floor(Number(document.getElementById('rocketBetInput').value));
  if (!bet || bet < 1) {
    showToast('Введите корректную ставку в Ккойнах!');
    return;
  }
  if (bet > currentUser.balance) {
    showToast('Недостаточно Ккойнов для ставки!');
    return;
  }

  currentUser.balance -= bet;
  persistUser();

  rocketBet = bet;
  rocketMult = 1.0;
  rocketRunning = true;
  rocketCrashPoint = Math.random() < 0.08
    ? 1.0
    : Number((1 + Math.pow(Math.random(), 2.2) * 9).toFixed(2));

  document.getElementById('rocketStartBtn').style.opacity = '0.45';
  document.getElementById('rocketCashoutBtn').style.opacity = '1';
  document.getElementById('rocketMultText').classList.remove('crashed');
  document.getElementById('rocketStateText').textContent = 'Ракета летит! Ставка: ' + bet + ' Кк';

  rocketTimer = setInterval(() => {
    rocketMult = Number((rocketMult + 0.03 + rocketMult * 0.012).toFixed(2));
    document.getElementById('rocketMultText').textContent = rocketMult.toFixed(2) + 'x';
    const progress = Math.min(180, (rocketMult - 1) * 45);
    document.getElementById('rocketShip').style.transform = `translate(${progress * 1.4}px, -${progress}px)`;

    if (rocketMult >= rocketCrashPoint) {
      finishRocket(false);
    }
  }, 80);
}

function cashoutRocket() {
  if (!rocketRunning) return;
  finishRocket(true);
}

function finishRocket(cashedOut) {
  clearInterval(rocketTimer);
  rocketRunning = false;
  document.getElementById('rocketStartBtn').style.opacity = '1';
  document.getElementById('rocketCashoutBtn').style.opacity = '0.45';

  if (cashedOut) {
    const win = Math.floor(rocketBet * rocketMult);
    currentUser.balance += win;
    persistUser();
    document.getElementById('rocketStateText').textContent = `Вы забрали ${win} Ккойнов на ${rocketMult.toFixed(2)}x!`;
    showToast(`Выигрыш в ракете: +${win} Ккойнов!`);
  } else {
    document.getElementById('rocketMultText').classList.add('crashed');
    document.getElementById('rocketStateText').textContent = `Взрыв на ${rocketCrashPoint.toFixed(2)}x! Ставка сгорела.`;
    showToast(`Ракета взорвалась на ${rocketCrashPoint.toFixed(2)}x!`);
  }

  rocketHistoryArr.unshift(rocketMult.toFixed(2) + 'x');
  rocketHistoryArr = rocketHistoryArr.slice(0, 8);
  document.getElementById('rocketHistory').textContent = 'История: ' + rocketHistoryArr.join(', ');
  setTimeout(() => {
    if (!rocketRunning) {
      document.getElementById('rocketShip').style.transform = 'translate(0px, 0px)';
    }
  }, 900);
}

/* ================= ИНВЕНТАРЬ ================= */
function renderInventory() {
  const grid = document.getElementById('inventoryGrid');
  if (!currentUser.inventory.length) {
    grid.innerHTML = '<div style="color:var(--muted);">Инвентарь пуст. Откройте кейсы!</div>';
    return;
  }
  grid.innerHTML = currentUser.inventory.map((it, idx) => `
    <div class="mini-item">
      <strong>${it.name}</strong>
      <span style="color:var(--gold);font-size:12px;">${it.price} Ккойнов</span>
      <div role="button" tabindex="0" class="btn" style="margin-top:6px;padding:5px 8px;font-size:12px;text-align:center;" onclick="sellItem(${idx})">Продать</div>
    </div>
  `).join('');
}

function sellItem(idx) {
  const it = currentUser.inventory[idx];
  if (!it) return;
  currentUser.balance += it.price;
  currentUser.inventory.splice(idx, 1);
  persistUser();
  renderInventory();
  showToast(`Продано: ${it.name} (+${it.price} Ккойнов)`);
}

function sellAllItems() {
  if (!currentUser.inventory.length) return;
  const total = currentUser.inventory.reduce((s, it) => s + it.price, 0);
  currentUser.balance += total;
  currentUser.inventory = [];
  persistUser();
  renderInventory();
  showToast(`Проданы все предметы на ${total} Ккойнов!`);
}

/* ================= АККАУНТ, КАСТОМИЗАЦИЯ, ДРУЗЬЯ, ЛИДЕРБОРД ================= */
function getThemeObj(id) {
  return THEMES.find(t => t.id === id) || THEMES[0];
}
function getAvatarObj(id) {
  return AVATARS.find(a => a.id === id) || AVATARS[0];
}

function renderAccountProfile() {
  const theme = getThemeObj(currentUser.selectedTheme);
  const avatar = getAvatarObj(currentUser.selectedAvatar);
  const banner = document.getElementById('profileBanner');
  banner.style.background = theme.bg;
  banner.style.color = theme.fg;
  document.getElementById('profAvatar').textContent = avatar.icon;
  document.getElementById('profLogin').textContent = currentUser.login;
  document.getElementById('profTitle').textContent = currentUser.selectedTitle || 'Без титула';
  document.getElementById('profStats').textContent =
    `Баланс: ${Math.floor(currentUser.balance)} Ккойнов • Время в игре: ${formatTime(currentUser.playSeconds || 0)}`;
}

function registerAccount() {
  const login = document.getElementById('authLogin').value.trim();
  const pass = document.getElementById('authPass').value.trim();
  if (!login || !pass) {
    showToast('Введите логин и пароль!');
    return;
  }
  accounts = loadAccounts();
  if (accounts[login]) {
    showToast('Такой логин уже зарегистрирован!');
    return;
  }
  const acc = defaultAccount(login, pass);
  accounts[login] = acc;
  saveAccounts(accounts);
  activeLogin = login;
  localStorage.setItem(SESSION_KEY, login);
  currentUser = acc;
  persistUser();
  renderAccountProfile();
  showToast('Аккаунт зарегистрирован! Стартовый баланс: 10 Ккойнов.');
}

function loginAccount() {
  const login = document.getElementById('authLogin').value.trim();
  const pass = document.getElementById('authPass').value.trim();
  accounts = loadAccounts();
  const acc = accounts[login];
  if (!acc || acc.password !== pass) {
    showToast('Неверный логин или пароль!');
    return;
  }
  activeLogin = login;
  localStorage.setItem(SESSION_KEY, login);
  currentUser = acc;
  persistUser();
  renderAccountProfile();
  showToast('Вход выполнен: ' + login);
}

function resetProgress() {
  currentUser.balance = 10;
  currentUser.inventory = [];
  currentUser.ownedAvatars = ['base'];
  currentUser.selectedAvatar = 'base';
  currentUser.ownedTitles = [];
  currentUser.selectedTitle = '';
  currentUser.ownedThemes = ['white'];
  currentUser.selectedTheme = 'white';
  persistUser();
  renderAccountProfile();
  showToast('Прогресс сброшен до 10 Ккойнов!');
}

function renderCustomization() {
  document.getElementById('customAvatarsGrid').innerHTML = AVATARS.map(a => {
    const owned = currentUser.ownedAvatars.includes(a.id);
    const active = currentUser.selectedAvatar === a.id;
    return `<div class="mini-item ${active ? 'selected' : ''}">
      <div style="font-size:22px;">${a.icon}</div>
      <strong>${a.name}</strong>
      <span style="font-size:12px;color:var(--gold);">${owned ? 'Куплено' : a.price + ' Ккойнов'}</span>
      <div role="button" tabindex="0" class="btn" style="margin-top:4px;padding:4px 8px;font-size:12px;text-align:center;" onclick="buyOrSelectAvatar('${a.id}')">
        ${active ? 'Выбрано' : (owned ? 'Выбрать' : 'Купить')}
      </div>
    </div>`;
  }).join('');

  document.getElementById('customTitlesGrid').innerHTML = TITLES.map(t => {
    const owned = currentUser.ownedTitles.includes(t);
    const active = currentUser.selectedTitle === t;
    return `<div class="mini-item ${active ? 'selected' : ''}">
      <strong>${t}</strong>
      <span style="font-size:12px;color:var(--gold);">${owned ? 'Куплено' : '1000 Ккойнов'}</span>
      <div role="button" tabindex="0" class="btn" style="margin-top:4px;padding:4px 8px;font-size:12px;text-align:center;" onclick="buyOrSelectTitle('${t.replace(/'/g, "\\'")}')">
        ${active ? 'Выбрано' : (owned ? 'Выбрать' : 'Купить')}
      </div>
    </div>`;
  }).join('');

  document.getElementById('customThemesGrid').innerHTML = THEMES.map(th => {
    const owned = currentUser.ownedThemes.includes(th.id);
    const active = currentUser.selectedTheme === th.id;
    return `<div class="mini-item ${active ? 'selected' : ''}">
      <div style="height:18px;border-radius:4px;background:${th.bg};border:1px solid #555;"></div>
      <strong>${th.name}</strong>
      <span style="font-size:12px;color:var(--gold);">${owned ? 'Куплено' : th.price + ' Ккойнов'}</span>
      <div role="button" tabindex="0" class="btn" style="margin-top:4px;padding:4px 8px;font-size:12px;text-align:center;" onclick="buyOrSelectTheme('${th.id}')">
        ${active ? 'Выбрано' : (owned ? 'Выбрать' : 'Купить')}
      </div>
    </div>`;
  }).join('');
}

function buyOrSelectAvatar(id) {
  const item = AVATARS.find(a => a.id === id);
  if (!item) return;
  if (!currentUser.ownedAvatars.includes(id)) {
    if (currentUser.balance < item.price) return showToast('Недостаточно Ккойнов!');
    currentUser.balance -= item.price;
    currentUser.ownedAvatars.push(id);
  }
  currentUser.selectedAvatar = id;
  persistUser();
  renderCustomization();
  renderAccountProfile();
}

function buyOrSelectTitle(title) {
  if (!currentUser.ownedTitles.includes(title)) {
    if (currentUser.balance < 1000) return showToast('Недостаточно Ккойнов!');
    currentUser.balance -= 1000;
    currentUser.ownedTitles.push(title);
  }
  currentUser.selectedTitle = title;
  persistUser();
  renderCustomization();
  renderAccountProfile();
}

function buyOrSelectTheme(id) {
  const th = THEMES.find(t => t.id === id);
  if (!th) return;
  if (!currentUser.ownedThemes.includes(id)) {
    if (currentUser.balance < th.price) return showToast('Недостаточно Ккойнов!');
    currentUser.balance -= th.price;
    currentUser.ownedThemes.push(id);
  }
  currentUser.selectedTheme = id;
  persistUser();
  renderCustomization();
  renderAccountProfile();
}

function renderFriends() {
  accounts = loadAccounts();
  const allList = Object.values(accounts).filter(a => a.login !== currentUser.login);
  const myFriends = currentUser.friends || [];

  document.getElementById('myFriendsList').innerHTML = myFriends.length
    ? myFriends.map(fLogin => `
      <div class="list-row">
        <span>${fLogin}</span>
        <div role="button" tabindex="0" class="btn" style="padding:4px 8px;font-size:12px;" onclick="viewFriendProfile('${fLogin.replace(/'/g, "\\'")}')">Профиль</div>
      </div>
    `).join('')
    : '<div style="color:var(--muted);font-size:13px;">Список друзей пуст</div>';

  document.getElementById('allPlayersList').innerHTML = allList.length
    ? allList.map(acc => {
      const isFriend = myFriends.includes(acc.login);
      return `<div class="list-row">
        <span>${acc.login} (${Math.floor(acc.balance)} Кк)</span>
        <div style="display:flex;gap:6px;">
          <div role="button" tabindex="0" class="btn" style="padding:4px 8px;font-size:12px;" onclick="viewFriendProfile('${acc.login.replace(/'/g, "\\'")}')">Профиль</div>
          ${!isFriend ? `<div role="button" tabindex="0" class="btn btn-gold" style="padding:4px 8px;font-size:12px;" onclick="addFriend('${acc.login.replace(/'/g, "\\'")}')">Добавить</div>` : ''}
        </div>
      </div>`;
    }).join('')
    : '<div style="color:var(--muted);font-size:13px;">Нет других зарегистрированных аккаунтов</div>';
}

function addFriend(login) {
  if (!currentUser.friends.includes(login)) {
    currentUser.friends.push(login);
    persistUser();
    renderFriends();
    showToast('Игрок ' + login + ' добавлен в друзья!');
  }
}

function viewFriendProfile(login) {
  accounts = loadAccounts();
  const acc = accounts[login];
  if (!acc) return showToast('Аккаунт не найден');
  const th = getThemeObj(acc.selectedTheme);
  const av = getAvatarObj(acc.selectedAvatar);
  document.getElementById('friendProfileContent').innerHTML = `
    <div class="profile-banner" style="background:${th.bg};color:${th.fg};">
      <div class="avatar-circle">${av.icon}</div>
      <div>
        <div style="font-size:18px;font-weight:900;">${acc.login}</div>
        <div style="font-size:13px;">${acc.selectedTitle || 'Без титула'}</div>
        <div style="font-size:12px;margin-top:4px;">Баланс: ${Math.floor(acc.balance)} Ккойнов • Время: ${formatTime(acc.playSeconds || 0)}</div>
      </div>
    </div>
  `;
  openModal('friendProfileModal');
}

function renderLeaderboard() {
  accounts = loadAccounts();
  const list = Object.values(accounts);
  if (!list.length) {
    document.getElementById('lbBalanceList').innerHTML = '<div style="color:var(--muted);font-size:13px;">Зарегистрируйте аккаунт для попадания в топ</div>';
    document.getElementById('lbTimeList').innerHTML = '<div style="color:var(--muted);font-size:13px;">Нет данных</div>';
    return;
  }
  const byBal = [...list].sort((a, b) => b.balance - a.balance).slice(0, 10);
  const byTime = [...list].sort((a, b) => (b.playSeconds || 0) - (a.playSeconds || 0)).slice(0, 10);

  document.getElementById('lbBalanceList').innerHTML = byBal.map((a, i) => `
    <div class="list-row">
      <span>#${i + 1} ${a.login}</span>
      <strong style="color:var(--gold);">${Math.floor(a.balance)} Кк</strong>
    </div>
  `).join('');

  document.getElementById('lbTimeList').innerHTML = byTime.map((a, i) => `
    <div class="list-row">
      <span>#${i + 1} ${a.login}</span>
      <strong style="color:var(--gold);">${formatTime(a.playSeconds || 0)}</strong>
    </div>
  `).join('');
}

initDynamicInputs();
renderCasesGrid();
updateHeaderUI();
</script>
</body>
</html>
