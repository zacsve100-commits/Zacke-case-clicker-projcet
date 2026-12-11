const cases = [
  { id: "starter", name: "Starter Case", price: 60, accent: "#65b4ff", glow: "rgba(53, 140, 255, .8)", items: "neon", icon: "🔹" },
  { id: "hazard", name: "Hazard Case", price: 180, accent: "#ffc84a", glow: "rgba(255, 180, 40, .8)", items: "hazard", icon: "☢️" },
  { id: "quantum", name: "Quantum Case", price: 500, accent: "#b17cff", glow: "rgba(162, 92, 255, .8)", items: "quantum", icon: "🔮" },
  { id: "arctic", name: "Arctic Case", price: 850, accent: "#75e5ea", glow: "rgba(95, 220, 235, .8)", items: "arctic", icon: "❄️" },
  { id: "inferno", name: "Inferno Case", price: 1500, accent: "#ff785e", glow: "rgba(255, 95, 55, .8)", items: "inferno", icon: "🔥" },
  { id: "astral", name: "Astral Case", price: 3000, accent: "#e879ff", glow: "rgba(205, 90, 255, .8)", items: "astral", icon: "🌌" }
];

const itemPools = {
  neon: [
    { name: "Pocket Bot", icon: "🤖", price: 35, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Blue Pulse", icon: "🔷", price: 70, quality: "#35c8ff", glow: "rgba(53,200,255,.22)" },
    { name: "Cyber Mask", icon: "🥽", price: 115, quality: "#5b85ff", glow: "rgba(91,133,255,.25)" },
    { name: "Ghost Blade", icon: "🗡️", price: 260, quality: "#9d67ff", glow: "rgba(157,103,255,.28)" },
    { name: "Neon Crown", icon: "👑", price: 700, quality: "#ffcf4a", glow: "rgba(255,207,74,.32)" }
  ],
  hazard: [
    { name: "Field Radio", icon: "📻", price: 100, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Armor Plate", icon: "🛡️", price: 220, quality: "#35c8ff", glow: "rgba(53,200,255,.22)" },
    { name: "Hazard Core", icon: "☢️", price: 420, quality: "#ffc84a", glow: "rgba(255,200,74,.25)" },
    { name: "Fire Axe", icon: "🪓", price: 850, quality: "#ff7b35", glow: "rgba(255,123,53,.28)" },
    { name: "Golden Reactor", icon: "⚛️", price: 1800, quality: "#ffe66b", glow: "rgba(255,230,107,.32)" }
  ],
  quantum: [
    { name: "Data Chip", icon: "💾", price: 320, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Warp Disc", icon: "🛸", price: 680, quality: "#35c8ff", glow: "rgba(53,200,255,.22)" },
    { name: "Void Prism", icon: "🔮", price: 1300, quality: "#9d67ff", glow: "rgba(157,103,255,.28)" },
    { name: "Dragon Unit", icon: "🐉", price: 2800, quality: "#ff70c8", glow: "rgba(255,112,200,.32)" },
    { name: "Solar Throne", icon: "☀️", price: 6000, quality: "#ffcf4a", glow: "rgba(255,207,74,.35)" }
  ],
  arctic: [
    { name: "Ice Shard", icon: "🧊", price: 500, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Frost Gloves", icon: "🧤", price: 900, quality: "#75e5ea", glow: "rgba(117,229,234,.22)" },
    { name: "Glacier Edge", icon: "❄️", price: 1500, quality: "#35c8ff", glow: "rgba(53,200,255,.25)" },
    { name: "Aurora Bow", icon: "🏹", price: 3200, quality: "#9d67ff", glow: "rgba(157,103,255,.28)" },
    { name: "Polar Star", icon: "🌟", price: 7000, quality: "#ffcf4a", glow: "rgba(255,207,74,.32)" }
  ],
  inferno: [
    { name: "Ember Charm", icon: "🧿", price: 900, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Blaze Boots", icon: "🥾", price: 1600, quality: "#ff785e", glow: "rgba(255,120,94,.22)" },
    { name: "Magma Mace", icon: "🔨", price: 2800, quality: "#ff7b35", glow: "rgba(255,123,53,.25)" },
    { name: "Phoenix Wing", icon: "🪽", price: 5500, quality: "#ff70c8", glow: "rgba(255,112,200,.28)" },
    { name: "Inferno Crown", icon: "👑", price: 12000, quality: "#ffe66b", glow: "rgba(255,230,107,.32)" }
  ],
  astral: [
    { name: "Moonstone", icon: "🌙", price: 1800, quality: "#7d879b", glow: "rgba(125,135,155,.18)" },
    { name: "Star Map", icon: "🗺️", price: 3000, quality: "#e879ff", glow: "rgba(232,121,255,.22)" },
    { name: "Comet Blade", icon: "☄️", price: 5200, quality: "#35c8ff", glow: "rgba(53,200,255,.25)" },
    { name: "Nebula Dragon", icon: "🐲", price: 11000, quality: "#9d67ff", glow: "rgba(157,103,255,.28)" },
    { name: "Cosmic Relic", icon: "💫", price: 24000, quality: "#ffcf4a", glow: "rgba(255,207,74,.32)" }
  ]
};

const savedState = JSON.parse(localStorage.getItem("lootVaultSave") || "null");
const state = {
  coins: 1250,
  inventory: [],
  luckLevel: 0,
  sellLevel: 0,
  tapLevel: 0,
  caseClicks: 0,
  lastCaseDrop: "",
  speedOpen: false,
  ...savedState
};

let opening = false;
let currentCase = null;
let battleInProgress = false;

const format = n => Math.floor(n).toLocaleString("en-US");
const coinsEl = document.getElementById("coins");

function save() {
  localStorage.setItem("lootVaultSave", JSON.stringify(state));
  coinsEl.textContent = format(state.coins);
  document.getElementById("luckValue").textContent = `${(1 + state.luckLevel * .1).toFixed(1)}x`;
  document.getElementById("speedToggle").classList.toggle("enabled", state.speedOpen);
  document.getElementById("speedToggle").setAttribute("aria-pressed", String(state.speedOpen));
  document.getElementById("speedToggle").textContent = state.speedOpen ? "ON" : "OFF";
  document.getElementById("clickerCoins").textContent = format(state.coins);
  document.getElementById("tapRate").textContent = `+${state.tapLevel + 1} LV`;
  document.getElementById("tapUpgrade").textContent = `Upgrade tap · ${format(100 * (state.tapLevel + 1) ** 2)} LV`;
  document.getElementById("tapUpgrade").disabled = state.coins < 100 * (state.tapLevel + 1) ** 2;
  document.getElementById("caseClicks").textContent = `${state.caseClicks} / 20 taps`;
  document.getElementById("caseProgress").style.width = `${state.caseClicks / 20 * 100}%`;
  document.getElementById("caseDropMessage").textContent = state.lastCaseDrop || "Tap the case 20 times to earn a drop.";
  document.querySelectorAll("[data-open]").forEach(button => {
    button.disabled = state.coins < cases.find(c => c.id === button.dataset.open).price;
  });
  document.getElementById("startBattle").disabled = state.coins < battleCost();
}

function renderCases() {
  document.getElementById("caseGrid").innerHTML = cases.map(c => `
    <article class="case-card" style="--accent:${c.accent};--glow:${c.glow}">
      <div class="case-art"><div class="loot-case"><span class="case-icon">${c.icon}</span></div></div>
      <p class="case-name">${c.name}</p>
      <button class="open-button" data-open="${c.id}">${format(c.price)} · ${state.speedOpen ? "QUICK OPEN" : "OPEN"}</button>
    </article>
  `).join("");
  document.getElementById("battleCase").innerHTML = cases.map(c =>
    `<option value="${c.id}">${c.name} · ${format(c.price)} LV</option>`
  ).join("");
}

function getDrop(pool) {
  const luck = 1 + state.luckLevel * .12;
  const roll = Math.random();
  let index;
  if (roll < .55 / luck) index = 0;
  else if (roll < .82 / luck) index = 1;
  else if (roll < .94 / luck) index = 2;
  else if (roll < .992) index = 3;
  else index = 4;
  return pool[Math.min(index, pool.length - 1)];
}

function openModal(c) {
  if (opening) return;
  if (state.coins < c.price) {
    coinsEl.animate([{transform:"scale(1)"},{transform:"scale(1.12)",color:"#ff5e6c"},{transform:"scale(1)",color:"white"}], {duration:400});
    return;
  }
  state.coins -= c.price;
  save();
  currentCase = c;
  opening = true;
  document.getElementById("openingLabel").textContent = state.speedOpen ? "QUICK OPEN" : "OPENING CASE";
  document.getElementById("openingTitle").textContent = c.name;
  document.getElementById("winCard").className = "win-card";
  document.getElementById("openAgain").className = "open-again";

  const pool = itemPools[c.items];
  const won = getDrop(pool);
  const reelItems = [];
  for (let i = 0; i < 38; i++) reelItems.push(pool[Math.floor(Math.random() * pool.length)]);
  reelItems[29] = pool[Math.floor(Math.random() * 3)];
  reelItems[30] = won;
  reelItems[31] = pool[Math.floor(Math.random() * pool.length)];
  const reel = document.getElementById("reel");
  reel.innerHTML = reelItems.map(item => `
    <div class="reel-item" style="--quality:${item.quality};--glow:${item.glow}">
      <span class="item-icon">${item.icon}</span>
      <span class="item-name">${item.name}</span>
      <span class="item-price">${format(item.price)} LV</span>
    </div>
  `).join("");
  reel.style.transition = "none";
  reel.style.transform = "translateX(0)";

  const modal = document.getElementById("caseModal");
  modal.classList.add("open");
  modal.setAttribute("aria-hidden", "false");
  const duration = state.speedOpen ? 650 : 5200;
  requestAnimationFrame(() => requestAnimationFrame(() => {
    reel.style.transition = `transform ${duration}ms cubic-bezier(.12,.65,.12,1)`;
    const targetCenter = 30 * 180 + 85;
    reel.style.transform = `translateX(-${targetCenter - reel.parentElement.clientWidth / 2}px)`;
  }));

  setTimeout(() => {
    state.inventory.unshift({...won, id: Date.now()});
    save();
    renderInventory();
    opening = false;
    const win = document.getElementById("winCard");
    win.style.setProperty("--quality", won.quality);
    win.innerHTML = `<span class="item-icon">${won.icon}</span><div>You won <strong>${won.name}</strong> · ${format(won.price)} LV</div>`;
    win.className = "win-card show";
    document.getElementById("openAgain").className = "open-again show";
  }, duration + 100);
}

function closeModal() {
  if (opening) return;
  document.getElementById("caseModal").classList.remove("open");
  document.getElementById("caseModal").setAttribute("aria-hidden", "true");
}

function renderInventory() {
  const grid = document.getElementById("inventoryGrid");
  if (!state.inventory.length) {
    grid.innerHTML = `<div class="empty-state"><div><strong>No items yet</strong><br><small>Open a case to build your collection.</small></div></div>`;
    return;
  }
  grid.innerHTML = state.inventory.map(item => `
    <article class="inventory-card" style="--quality:${item.quality};--glow:${item.glow}">
      <span class="item-icon">${item.icon}</span>
      <div class="inventory-name">
        <strong>${item.name}</strong>
        <div class="inventory-actions">
          <button class="sell" data-sell="${item.id}">Sell · ${format(item.price * (1 + state.sellLevel * .15))}</button>
        </div>
      </div>
    </article>
  `).join("");
}

function renderUpgrades() {
  const upgrades = [
    { id: "luck", icon: "🎯", name: "Higher Luck", desc: "Improve your chances of rare drops.", level: state.luckLevel, cost: 300 * (state.luckLevel + 1) ** 2 },
    { id: "sell", icon: "💎", name: "Collector Bonus", desc: "Sell every item for 15% more value.", level: state.sellLevel, cost: 450 * (state.sellLevel + 1) ** 2 }
  ];
  document.getElementById("upgradeGrid").innerHTML = upgrades.map(u => `
    <article class="upgrade-card">
      <div class="upgrade-icon">${u.icon}</div>
      <h3>${u.name}</h3>
      <p>${u.desc}<br><strong>Level ${u.level}</strong></p>
      <button data-upgrade="${u.id}" ${state.coins < u.cost ? "disabled" : ""}>Upgrade · ${format(u.cost)} LV</button>
    </article>
  `).join("");
}

function switchView(view) {
  document.querySelectorAll(".view").forEach(el => el.classList.remove("active"));
  document.querySelectorAll(".nav-btn").forEach(el => el.classList.toggle("active", el.dataset.view === view));
  document.getElementById(`${view}View`).classList.add("active");
  if (view === "inventory") renderInventory();
  if (view === "upgrades") renderUpgrades();
  if (view === "clickers") save();
  if (view === "battles") save();
}

function battleCost() {
  const selectedCase = cases.find(c => c.id === document.getElementById("battleCase").value) || cases[0];
  const rounds = Number(document.getElementById("battleRounds").value) || 1;
  return selectedCase.price * rounds;
}

function startBattle() {
  if (battleInProgress) return;
  const selectedCase = cases.find(c => c.id === document.getElementById("battleCase").value);
  const rounds = Number(document.getElementById("battleRounds").value);
  const cost = battleCost();
  if (!selectedCase || state.coins < cost) return;

  state.coins -= cost;
  battleInProgress = true;
  save();
  const result = document.getElementById("battleResult");
  result.innerHTML = `<div class="battle-loading"><span>⚔️</span><strong>Battle in progress</strong><small>Opening ${rounds} ${rounds === 1 ? "case" : "cases"}…</small></div>`;

  setTimeout(() => {
    const pool = itemPools[selectedCase.items];
    const playerDrops = Array.from({length: rounds}, () => getDrop(pool));
    const botDrops = Array.from({length: rounds}, () => getDrop(pool));
    const playerScore = playerDrops.reduce((sum, item) => sum + item.price, 0);
    const botScore = botDrops.reduce((sum, item) => sum + item.price, 0);
    const outcome = playerScore === botScore ? "TIE" : playerScore > botScore ? "YOU WIN" : "BOT WINS";
    if (playerScore >= botScore) {
      state.inventory.unshift(...[...playerDrops, ...botDrops].map(item => ({...item, id: Date.now() + Math.random()})));
    }

    const makeDrops = drops => drops.map(item => `
      <div class="battle-drop" style="--quality:${item.quality};--glow:${item.glow}">
        <span>${item.icon}</span><strong>${item.name}</strong><small>${format(item.price)} LV</small>
      </div>
    `).join("");
    result.innerHTML = `
      <div class="battle-scoreboard">
        <div class="battle-outcome ${playerScore >= botScore ? "winner" : "loser"}">${outcome}</div>
        <div class="battle-players">
          <div class="battle-player ${playerScore >= botScore ? "winner" : ""}"><span>YOU</span><strong>${format(playerScore)}</strong></div>
          <span class="versus">VS</span>
          <div class="battle-player ${botScore > playerScore ? "winner" : ""}"><span>VAULT BOT</span><strong>${format(botScore)}</strong></div>
        </div>
        <div class="battle-rounds">
          <div><h3>Your drops</h3><div class="battle-drop-row">${makeDrops(playerDrops)}</div></div>
          <div><h3>Bot drops</h3><div class="battle-drop-row">${makeDrops(botDrops)}</div></div>
        </div>
        <p class="battle-footnote">${playerScore >= botScore ? "The pot is yours — both sets of drops were added to your inventory." : "The bot takes the pot this time. Try another battle!"}</p>
        <button class="battle-start" id="battleAgain">Battle again</button>
      </div>
    `;
    battleInProgress = false;
    renderInventory();
    save();
    document.getElementById("battleAgain").addEventListener("click", startBattle);
  }, state.speedOpen ? 400 : 1000);
}

document.addEventListener("click", e => {
  const open = e.target.closest("[data-open]");
  if (open) openModal(cases.find(c => c.id === open.dataset.open));

  const sell = e.target.closest("[data-sell]");
  if (sell) {
    const item = state.inventory.find(i => i.id === Number(sell.dataset.sell));
    if (item) {
      state.coins += item.price * (1 + state.sellLevel * .15);
      state.inventory = state.inventory.filter(i => i.id !== item.id);
      save(); renderInventory(); renderUpgrades();
    }
  }

  const upgrade = e.target.closest("[data-upgrade]");
  if (upgrade) {
    const id = upgrade.dataset.upgrade;
    const level = id === "luck" ? state.luckLevel : state.sellLevel;
    const cost = (id === "luck" ? 300 : 450) * (level + 1) ** 2;
    if (state.coins >= cost) {
      state.coins -= cost;
      if (id === "luck") state.luckLevel++; else state.sellLevel++;
      save(); renderUpgrades();
    }
  }
});

document.querySelectorAll(".nav-btn").forEach(btn => btn.addEventListener("click", () => switchView(btn.dataset.view)));
document.getElementById("homeBtn").addEventListener("click", () => switchView("cases"));
document.getElementById("speedToggle").addEventListener("click", () => {
  state.speedOpen = !state.speedOpen;
  renderCases();
  save();
});
document.getElementById("battleCase").addEventListener("change", save);
document.getElementById("battleRounds").addEventListener("change", save);
document.getElementById("startBattle").addEventListener("click", startBattle);
document.getElementById("moneyTap").addEventListener("click", () => {
  state.coins += state.tapLevel + 1;
  save();
  renderUpgrades();
});
document.getElementById("tapUpgrade").addEventListener("click", () => {
  const cost = 100 * (state.tapLevel + 1) ** 2;
  if (state.coins >= cost) {
    state.coins -= cost;
    state.tapLevel++;
    save();
  }
});
document.getElementById("caseTap").addEventListener("click", e => {
  const button = e.currentTarget;
  state.caseClicks++;
  button.classList.add("cracking");
  setTimeout(() => button.classList.remove("cracking"), 120);
  if (state.caseClicks >= 20) {
    const prize = getDrop(itemPools.neon);
    state.inventory.unshift({...prize, id: Date.now()});
    state.caseClicks = 0;
    state.lastCaseDrop = `Drop earned: ${prize.name}`;
    renderInventory();
  }
  save();
});
document.getElementById("closeModal").addEventListener("click", closeModal);
document.querySelector(".modal-backdrop").addEventListener("click", closeModal);
document.getElementById("openAgain").addEventListener("click", () => {
  if (!opening) {
    closeModal();
    setTimeout(() => openModal(currentCase), 120);
  }
});
document.getElementById("freeCoins").addEventListener("click", () => {
  state.coins += 250;
  save(); renderUpgrades();
  const btn = document.getElementById("freeCoins");
  btn.textContent = "✓";
  setTimeout(() => btn.textContent = "+", 800);
});
document.getElementById("sellAll").addEventListener("click", () => {
  state.coins += state.inventory.reduce((sum, item) => sum + item.price * (1 + state.sellLevel * .15), 0);
  state.inventory = [];
  save(); renderInventory(); renderUpgrades();
});

renderCases();
renderInventory();
renderUpgrades();
save();
