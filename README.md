<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Batman — Arkham Escape (Prototype)</title>
<style>
  :root{ --bg:#07070a; --panel:#0f141a; --muted:#9aa0a6; --accent:#1abc9c; --danger:#ff6b6b; --crit:#ffd24d; --text:#e6eef0; }
  body{ margin:0; font-family:Inter, system-ui, Arial; background:linear-gradient(180deg,#020204,#0b0f12); color:var(--text); display:flex; justify-content:center; padding:18px; }
  .wrap{ width:980px; max-width:98%; }
  header{ text-align:center; margin-bottom:10px; }
  h1{ margin:6px 0; font-size:26px; }
  .panel{ background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.05)); border-radius:12px; padding:14px; border:1px solid rgba(255,255,255,0.03); box-shadow: 0 8px 40px rgba(0,0,0,0.6); }
  .row{ display:flex; gap:12px; align-items:flex-start; }
  .col{ flex:1; min-width:220px; }
  .choice-grid{ display:flex; gap:8px; flex-wrap:wrap; margin-top:8px; }
  button{ background:#111417; color:var(--text); border:1px solid rgba(255,255,255,0.04); padding:10px 12px; border-radius:8px; cursor:pointer; font-weight:700; }
  button:hover{ transform:translateY(-2px); border-color:var(--accent); color:var(--accent); }
  .muted{ color:var(--muted); font-size:13px; }
  .avatar{ font-size:44px; display:block; text-align:center; }
  .stats{ margin-top:8px; }
  .hpbar{ height:14px; background:#1e2226; border-radius:8px; overflow:hidden; border:1px solid rgba(255,255,255,0.02); }
  .hpfill{ height:100%; transition:width .35s linear; background:linear-gradient(90deg,#2ecc71,#1abc9c); }
  .enemyfill{ background:linear-gradient(90deg,#ff6b6b,#ff4d4d); }
  #choices{ margin-top:12px; }
  #log{ margin-top:12px; padding:8px; background:rgba(255,255,255,0.02); border-radius:8px; height:220px; overflow:auto; font-size:14px; color:var(--muted); }
  .floating { position:absolute; pointer-events:none; font-weight:900; text-shadow:0 6px 18px rgba(0,0,0,.6); }
  .center-row{ display:flex; justify-content:space-between; gap:12px; align-items:center; }
  .small{ font-size:13px; color:var(--muted); }
  .hidden{ display:none; }
  .bigbtn{ padding:12px 18px; font-size:16px; }
  .inventory{ display:flex; gap:8px; flex-wrap:wrap; margin-top:8px; }
  .item{ background:#0b0f12; padding:6px 8px; border-radius:8px; border:1px solid rgba(255,255,255,0.03); font-weight:700; }
  .title{ font-weight:900; font-size:16px; margin-bottom:6px; }
  footer{ margin-top:12px; text-align:center; color:var(--muted); font-size:13px; }
</style>
</head>
<body>
<div class="wrap">
  <header><h1>Batman — Arkham Escape</h1><div class="muted">Échappe-toi de l'asile : choisis une sortie, fais face à des épreuves et survive pour atteindre le toit.</div></header>

  <section class="panel" id="setupPanel">
    <div class="row">
      <div class="col">
        <div class="title">Choisis l'approche</div>
        <div class="muted">Batman se trouve au centre d'un couloir. Quelle sortie prends-tu ?</div>
        <div class="choice-grid" id="startChoices">
          <button onclick="enterDoor('left')">🚪 Porte gauche</button>
          <button onclick="enterDoor('right')">🚪 Porte droite</button>
          <button onclick="enterDoor('lift')">⬆️ Ascenseur</button>
        </div>
        <div class="small" style="margin-top:10px;">Objectif : gagner 2 épreuves pour atteindre le toit et t'évader.</div>
      </div>

      <div class="col">
        <div class="title">État</div>
        <div class="avatar" id="batmanAvatar">🦇</div>
        <div id="playerName" class="muted">Batman</div>
        <div class="stats">
          <div class="small">PV</div>
          <div class="hpbar"><div id="playerHP" class="hpfill" style="width:100%"></div></div>
          <div class="small" id="playerPVTxt">PV: 40 / 40</div>
        </div>

        <div class="title" style="margin-top:10px">Inventaire</div>
        <div id="inventory" class="inventory"><div class="small muted">Aucun objet</div></div>
      </div>
    </div>
    <div id="introLog" class="muted" style="margin-top:12px;">Batman s'éveille. Les gardes sont distraits mais Arkham est piégé. Choisis vite.</div>
  </section>

  <section class="panel hidden" id="encounterPanel">
    <div class="center-row">
      <div style="flex:1">
        <div class="title" id="encTitle">Salle</div>
        <div id="encDesc" class="muted">Description</div>
        <div style="margin-top:8px">
          <div class="avatar" id="enemyAvatar">👤</div>
          <div id="enemyName" class="muted">Ennemi</div>
          <div class="stats" style="margin-top:6px">
            <div class="small">PV</div>
            <div class="hpbar"><div id="enemyHP" class="hpfill enemyfill" style="width:100%"></div></div>
            <div class="small" id="enemyPVTxt">PV: 30 / 30</div>
          </div>
        </div>
      </div>

      <div style="width:360px">
        <div class="title">Actions (Tour par tour)</div>
        <div id="choices" class="muted">
          <!-- boutons d'action insérés ici -->
        </div>

        <div style="margin-top:8px">
          <div class="small">Objets utilisables</div>
          <div id="useItems" class="inventory"></div>
        </div>

        <div style="margin-top:10px">
          <button id="continueBtn" class="bigbtn hidden" onclick="proceedAfterAction()">Continuer</button>
          <button id="fleeBtn" class="bigbtn" onclick="flee()" title="Tenter de fuir (échec possible)">Tenter de fuir</button>
        </div>
      </div>
    </div>

    <div id="log" style="margin-top:12px; color:var(--muted); min-height:140px;"></div>
  </section>

  <section class="panel hidden" id="riddlePanel">
    <div class="title">Énigme — L'Homme-Mystère</div>
    <div id="riddleText" class="muted"></div>
    <div style="margin-top:8px">
      <input id="riddleAnswer" placeholder="Tape ta réponse ici" style="width:70%; padding:8px; border-radius:8px; border:1px solid #222; background:#071018; color:var(--text)" />
      <button onclick="submitRiddle()">Soumettre</button>
    </div>
    <div id="riddleFeedback" class="muted" style="margin-top:8px"></div>
    <div style="margin-top:10px"><button onclick="skipRiddle()">Abandonner (perd 20 PV)</button></div>
  </section>

  <section class="panel hidden" id="endPanel">
    <h2 id="endTitle">Fin</h2>
    <div id="endMsg" class="muted"></div>
    <div style="margin-top:12px"><button onclick="restart()">Rejouer</button></div>
  </section>

  <footer class="muted">Prototype — interactions simples. Développé pour test.</footer>
</div>

<script>
/* ---------- État du joueur ---------- */
const player = {
  name: "Batman",
  maxHp: 40,
  hp: 40,
  items: [], // strings: "Fumigene","Batarang","Trousse"
  hasEvade: false, // esquive active (esquive action)
  batarangActive:false // next attack bonus
};

let wins = 0; // gagner 2 épreuves pour s'évader

/* ---------- Ennemis / rencontres ---------- */
const ENCOUNTERS = {
  left: { id:"joker", name:"Le Joker", avatar:"🤡", type:"combat", hp:30, dmgRange:[3,9], notes:"Imprévisible — dégâts variables, chance d'attaque surprise." },
  right:{ id:"bane", name:"Bane", avatar:"🦾", type:"combat", hp:40, dmgRange:[6,10], notes:"Puissant — attaque forte mais un peu prévisible." },
  lift: { id:"riddler", name:"L'Homme-Mystère", avatar:"🧩", type:"riddle", hp:1, dmgRange:[0,0], notes:"Énigme : réponds ou subis des dégâts." }
};

/* riddles: array of {q,a} a=lowercase expected */
const RIDDLES = [
  {q:"Je peux être brisé sans être touché. Qui suis-je ?", a:"le silence"},
  {q:"Plus tu en prends, plus tu en laisses. Que suis-je ?", a:"des pas"},
  {q:"Je suis pris avant d'être donné. Que suis-je ?", a:"une photo"},
  {q:"Je commence la nuit et termine le matin, j'annonce la fin du jour. Qui suis-je ?", a:"l'aube"},
  {q:"Je voyage autour du monde mais reste dans un coin. Qui suis-je ?", a:"un timbre"}
];

/* runtime enemy state */
let currentEncounter = null;
let enemyState = null;
let playerTurn = true;
let riddleAttempts = 0;

/* DOM refs */
const setupPanel = document.getElementById('setupPanel');
const encounterPanel = document.getElementById('encounterPanel');
const riddlePanel = document.getElementById('riddlePanel');
const endPanel = document.getElementById('endPanel');
const logDiv = document.getElementById('log');
const inventoryDiv = document.getElementById('inventory');
const useItemsDiv = document.getElementById('useItems');
const choicesDiv = document.getElementById('choices');

/* util */
function rand(min,max){ return Math.floor(Math.random()*(max-min+1))+min; }
function updatePlayerUI(){
  document.getElementById('playerHP').style.width = Math.max(0, player.hp / player.maxHp * 100) + '%';
  document.getElementById('playerPVTxt')?.textContent = `PV: ${player.hp} / ${player.maxHp}`;
  // inventory
  inventoryDiv.innerHTML = '';
  if(player.items.length===0) inventoryDiv.innerHTML = '<div class="small muted">Aucun objet</div>';
  else player.items.forEach((it,i)=>{
    const d = document.createElement('div'); d.className='item'; d.textContent = it; inventoryDiv.appendChild(d);
  });
  // use items in encounter
  renderUseItems();
}

function pushLog(txt){
  const p = document.createElement('div');
  p.textContent = txt;
  logDiv.appendChild(p);
  logDiv.scrollTop = logDiv.scrollHeight;
}

/* start encounter from door */
function enterDoor(choice){
  // choose encounter
  currentEncounter = ENCOUNTERS[choice];
  // initialize enemyState copy
  if(currentEncounter.type === 'combat'){
    enemyState = {
      id: currentEncounter.id,
      name: currentEncounter.name,
      avatar: currentEncounter.avatar,
      maxHp: currentEncounter.hp,
      hp: currentEncounter.hp,
      dmgRange: currentEncounter.dmgRange
    };
    // apply small randomness for Joker unpredictability
    if(enemyState.id === 'joker'){
      enemyState.hp = Math.max(15, enemyState.hp + rand(-6,8));
    }
    if(enemyState.id === 'bane'){
      enemyState.hp = Math.max(25, enemyState.hp + rand(-2,8));
    }
    showEncounter();
  } else if(currentEncounter.type === 'riddle'){
    // pick a riddle
    enemyState = {
      id: 'riddler',
      name: currentEncounter.name,
      avatar: currentEncounter.avatar
    };
    showRiddle();
  }
}

/* show combat UI */
function showEncounter(){
  setupPanel.classList.add('hidden');
  riddlePanel.classList.add('hidden');
  encounterPanel.classList.remove('hidden');
  document.getElementById('encTitle').textContent = currentEncounter.name;
  document.getElementById('encDesc').textContent = currentEncounter.notes;
  document.getElementById('enemyAvatar').textContent = enemyState.avatar;
  document.getElementById('enemyName').textContent = enemyState.name;
  updateEnemyUI();
  logDiv.innerHTML = '';
  pushLog(`Tu entres. Face à toi : ${enemyState.name}. Prépare-toi.`);
  playerTurn = true;
  renderChoices();
  updatePlayerUI();
}

/* show riddle UI */
function showRiddle(){
  setupPanel.classList.add('hidden');
  encounterPanel.classList.add('hidden');
  riddlePanel.classList.remove('hidden');
  logDiv.innerHTML = '';
  // pick riddle random
  const r = RIDDLES[rand(0,RIDDLES.length-1)];
  riddlePanel.dataset.answer = r.a;
  document.getElementById('riddleText').textContent = r.q;
  document.getElementById('riddleFeedback').textContent = `Tu as 2 essais. Réponds avec précision (articles autorisés).`;
  riddleAttempts = 0;
  pushLog(`Énigme : ${r.q}`);
}

/* riddle submit */
function submitRiddle(){
  const ans = document.getElementById('riddleAnswer').value.trim().toLowerCase();
  const expected = riddlePanel.dataset.answer.toLowerCase();
  riddleAttempts++;
  if(ans === expected){
    pushLog('✅ Bonne réponse ! Tu neutralises le piège de L\'Homme-Mystère.');
    // reward item
    grantRandomItem();
    afterSuccess();
  } else {
    if(riddleAttempts >= 2){
      // fail: take damage (gas)
      const dmg = 18;
      player.hp = Math.max(0, player.hp - dmg);
      updatePlayerUI();
      pushLog(`❌ Mauvaise réponse. Une décharge toxique te blesse (-${dmg} PV).`);
      document.getElementById('riddleFeedback').textContent = `Échec. Tu subis ${dmg} PV de dégâts.`;
      setTimeout(()=>{
        if(checkPlayerDead()) return;
        afterFailure();
      },600);
    } else {
      pushLog('⚠️ Mauvaise réponse — essaie encore.');
      document.getElementById('riddleFeedback').textContent = `Mauvaise réponse. Il te reste 1 essai.`;
    }
  }
}

/* skip riddle */
function skipRiddle(){
  const dmg = 20;
  player.hp = Math.max(0, player.hp - dmg);
  updatePlayerUI();
  pushLog(`⚠️ Tu abandonnes — piège : -${dmg} PV.`);
  if(checkPlayerDead()) return;
  afterFailure();
}

/* after success on riddle or combat */
function afterSuccess(){
  // reward and increment wins
  grantRandomItem();
  wins++;
  pushLog(`Tu remporte l'épreuve ! Victoires : ${wins}/2`);
  setTimeout(()=>{ checkProgressOrReturn(); }, 700);
}

/* after failure (lost encounter) */
function afterFailure(){
  pushLog('Tu n\'as pas réussi cette épreuve.');
  endGame(false);
}

/* grant random item */
function grantRandomItem(){
  const pool = ["Fumigene","Batarang","Trousse"];
  const pick = pool[rand(0,pool.length-1)];
  player.items.push(pick);
  pushLog(`🎁 Tu trouves un objet : ${pick} (usage unique).`);
  updatePlayerUI();
}

/* render choices (player actions) */
function renderChoices(){
  choicesDiv.innerHTML = '';
  // Attack buttons only if combat enemy present
  if(enemyState && enemyState.hp > 0){
    const rap = document.createElement('button'); rap.textContent = '⚡ Attaque rapide (2-4)'; rap.onclick = ()=>playerAction('fast');
    const lour = document.createElement('button'); lour.textContent = '💥 Attaque lourde (6-10, 25% échec)'; lour.onclick = ()=>playerAction('heavy');
    const evade = document.createElement('button'); evade.textContent = '🌀 Esquive (réduit prochaine attaque)'; evade.onclick = ()=>playerAction('evade');
    choicesDiv.appendChild(rap); choicesDiv.appendChild(lour); choicesDiv.appendChild(evade);
  }
  // items usage area
  renderUseItems();
}

/* render use item buttons */
function renderUseItems(){
  useItemsDiv.innerHTML = '';
  if(player.items.length===0){ useItemsDiv.innerHTML = '<div class="small muted">Aucun objet</div>'; return; }
  player.items.forEach((it, idx) => {
    const b = document.createElement('button'); b.textContent = it; b.onclick = ()=>useItem(idx);
    useItemsDiv.appendChild(b);
  });
}

/* using an item */
function useItem(index){
  const it = player.items[index];
  if(!it) return;
  if(it === 'Fumigene'){
    player.hasEvade = true; // will block next enemy attack
    pushLog('🌀 Fumigène utilisé — la prochaine attaque ennemie sera bloquée.');
  } else if(it === 'Batarang'){
    player.batarangActive = true;
    pushLog('🛠️ Batarang prêt — ta prochaine attaque infligera +50% dégâts.');
  } else if(it === 'Trousse'){
    const heal = 12;
    player.hp = Math.min(player.maxHp, player.hp + heal);
    pushLog(`💊 Trousse utilisée — tu récupères ${heal} PV.`);
  }
  // remove used item
  player.items.splice(index,1);
  updatePlayerUI();
  // using an item uses your turn — enemy will attack after
  disableChoices();
  setTimeout(()=>enemyResponse(), 500);
}

/* player action handler */
function playerAction(act){
  disableChoices();
  if(act === 'fast'){
    let dmg = rand(2,4);
    if(player.batarangActive){ dmg = Math.round(dmg * 1.5); player.batarangActive=false; pushLog('🛠️ Batarang : dégâts augmentés.'); }
    enemyState.hp = Math.max(0, enemyState.hp - dmg);
    updateEnemyUI();
    spawnFloating('enemyAvatar', `-${dmg}`, (dmg>6? 'var(--crit)':'#ffcc66'));
    pushLog(`✅ Attaque rapide : -${dmg} PV à ${enemyState.name}.`);
    afterPlayerAttack();
  } else if(act === 'heavy'){
    if(Math.random() < 0.25){
      pushLog('❌ Attaque lourde ratée !');
      setTimeout(()=>enemyResponse(), 450);
      return;
    }
    let dmg = rand(6,10);
    if(player.batarangActive){ dmg = Math.round(dmg * 1.5); player.batarangActive=false; pushLog('🛠️ Batarang : dégâts augmentés.'); }
    enemyState.hp = Math.max(0, enemyState.hp - dmg);
    updateEnemyUI();
    spawnFloating('enemyAvatar', `-${dmg}`, '#ffd24d');
    pushLog(`💥 Attaque lourde : -${dmg} PV à ${enemyState.name}.`);
    afterPlayerAttack();
  } else if(act === 'evade'){
    player.hasEvade = true;
    pushLog('🌀 Tu te prépares à esquiver la prochaine attaque.');
    setTimeout(()=>enemyResponse(), 450);
  }
}

/* after player's attack check */
function afterPlayerAttack(){
  if(enemyState.hp <= 0){
    pushLog(`🎉 ${enemyState.name} neutralisé !`);
    // award item and increment wins
    grantRandomItem();
    wins++;
    setTimeout(()=>{ checkProgressOrReturn(); }, 800);
  } else {
    // enemy responds
    setTimeout(()=>enemyResponse(), 500);
  }
}

/* enemy response (turn) */
function enemyResponse(){
  if(!enemyState || enemyState.hp <= 0) return;
  // if player used fumigene explicit or hasEvade and we treat
  if(player.hasEvade){
    pushLog('🛡️ Ton fumigène / esquive bloque l\'attaque ennemie !');
    player.hasEvade = false;
    enableChoices();
    return;
  }
  // enemy attack logic
  let dmg = rand(enemyState.dmgRange[0], enemyState.dmgRange[1]);

  // special Joker surprises
  if(enemyState.id === 'joker'){
    // 20% chance of surprise high attack or trick (extra damage)
    const r = Math.random();
    if(r < 0.18){
      const ambush = rand(6,12);
      dmg = ambush;
      pushLog('🤡 Coup de folie du Joker ! Attaque surprise.');
    } else if(r < 0.30){
      // Joker may taunt and skip attack (no dmg)
      pushLog('🤡 Joker se moque et lâche une diversion — pas d\'attaque cette fois.');
      enableChoices();
      return;
    }
  }

  // Bane heavy attack chance
  if(enemyState.id === 'bane' && Math.random() < 0.18){
    const heavy = rand(10,16);
    dmg = heavy;
    pushLog('🦾 Bane exécute une attaque puissante !');
  }

  // if player chose evade action (not item fumigene)
  if(player.hasEvade){
    dmg = Math.max(0, Math.floor(dmg / 3)); // reduced
    player.hasEvade = false;
  }

  // player has fumes item flag also handled above (hasEvade true)
  player.hp = Math.max(0, player.hp - dmg);
  updatePlayerUI();
  spawnFloating('playerAvatar', `-${dmg}`, '#ff6666');
  pushLog(`⚔️ ${enemyState.name} inflige ${dmg} PV à Batman.`);

  if(checkPlayerDead()) return;

  enableChoices();
}

/* helper: disable/enable choice buttons */
function disableChoices(){ choicesDiv.querySelectorAll('button').forEach(b=>b.disabled=true); useItemsDiv.querySelectorAll('button').forEach(b=>b.disabled=true); }
function enableChoices(){ choicesDiv.querySelectorAll('button').forEach(b=>b.disabled=false); useItemsDiv.querySelectorAll('button').forEach(b=>b.disabled=false); }

/* update enemy UI */
function updateEnemyUI(){
  document.getElementById('enemyHP').style.width = (enemyState.hp / enemyState.maxHp * 100) + '%';
  document.getElementById('enemyPVTxt').textContent = `PV: ${enemyState.hp} / ${enemyState.maxHp}`;
}

/* spawn floating damage near avatar id */
function spawnFloating(avatarId, txt, color){
  const target = document.getElementById(avatarId);
  if(!target) return;
  const f = document.createElement('div'); f.className='floating';
  f.style.color = color || '#ffcc66';
  f.style.left = (target.getBoundingClientRect().left + (target.offsetWidth/2)) + 'px';
  f.style.top = (target.getBoundingClientRect().top - 18) + 'px';
  f.textContent = txt;
  document.body.appendChild(f);
  setTimeout(()=>f.remove(),900);
}

/* check player death */
function checkPlayerDead(){
  if(player.hp <= 0){
    pushLog('💀 Batman est vaincu... Arkham gagne.');
    endGame(false);
    return true;
  }
  return false;
}

/* check progress and return to corridor or end */
function checkProgressOrReturn(){
  if(wins >= 2){
    // success
    endGame(true);
    return;
  }
  // return to corridor (setup)
  pushLog('➡️ Batman retourne dans le couloir pour continuer son échappée.');
  setTimeout(()=>{ setupPanel.classList.remove('hidden'); encounterPanel.classList.add('hidden'); riddlePanel.classList.add('hidden'); updatePlayerUI(); }, 700);
}

/* proceed after pressing Continue (when buttons hidden) */
function proceedAfterAction(){
  document.getElementById('continueBtn').classList.add('hidden');
  currentEncounter = null;
  // after pressing continue, if enemy alive continue choices else return handled earlier
  enableChoices();
}

/* flee attempt */
function flee(){
  const chance = Math.random();
  if(chance < 0.35){
    // failed flee -> suffer damage
    const dmg = rand(8,16);
    player.hp = Math.max(0, player.hp - dmg);
    updatePlayerUI();
    pushLog(`⚠️ Tentative de fuite ratée ! Tu subis ${dmg} PV.`);
    if(checkPlayerDead()) return;
    // enemy attacks next
    setTimeout(()=>enemyResponse(), 500);
  } else {
    pushLog('🏃 Fuite réussie — tu retournes au couloir sans blessure.');
    // back to corridor
    setupPanel.classList.remove('hidden');
    encounterPanel.classList.add('hidden');
    riddlePanel.classList.add('hidden');
    updatePlayerUI();
  }
}

/* end game success/fail */
function endGame(won){
  encounterPanel.classList.add('hidden');
  riddlePanel.classList.add('hidden');
  setupPanel.classList.add('hidden');
  endPanel.classList.remove('hidden');
  document.getElementById('endTitle').textContent = won ? '🚨 Succès !' : '☠️ Défaite';
  document.getElementById('endMsg').textContent = won ? 'Batman atteint le toit et s\'échappe en Batmobile. Bravo !' : 'Batman est capturé. Réessaie pour t\'évader.';
}

/* after success of riddle or skip we should increment wins and proceed */
function afterRiddleResult(success){
  if(success){
    wins++;
    pushLog(`Victoire sur l'énigme ! Victoires : ${wins}/2`);
    grantRandomItem();
    setTimeout(()=>checkProgressOrReturn(),600);
  } else {
    // already processed damage
    endGame(false);
  }
}

/* helper: after riddle success (used earlier) */
function afterSuccess(){ afterRiddleResult(true); }
function afterFailure(){ endGame(false); }

/* restart */
function restart(){
  // reset
  player.hp = player.maxHp;
  player.items = [];
  player.hasEvade = false;
  player.batarangActive = false;
  wins = 0;
  currentEncounter = null;
  enemyState = null;
  setupPanel.classList.remove('hidden');
  encounterPanel.classList.add('hidden');
  riddlePanel.classList.add('hidden');
  endPanel.classList.add('hidden');
  logDiv.innerHTML = '';
  updatePlayerUI();
  document.getElementById('introLog').textContent = 'Batman s\'éveille. Les gardes sont distraits mais Arkham est piégé. Choisis vite.';
}

/* tie riddle submit to afterResult properly */
// note: earlier submitRiddle used afterSuccess/afterFailure, those map to above behavior

/* initial UI */
updatePlayerUI();
pushLog('Prêt. Choisis une porte et commence l\'échappée.');
</script>
</body>
</html>
