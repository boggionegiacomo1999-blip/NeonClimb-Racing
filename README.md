# NeonClimb-Racing
Climb racing
<!DOCTYPE html>

<html lang="en"><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no,viewport-fit=cover">
<title>NEON CLIMB</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;-webkit-user-select:none;user-select:none;-webkit-touch-callout:none}
html,body{width:100%;height:100%;overflow:hidden;background:#000;font-family:-apple-system,system-ui,sans-serif;color:#fff;touch-action:none}
canvas{position:absolute;inset:0;width:100%;height:100%;display:block;image-rendering:pixelated}
/* === HILL CLIMB STYLE HUD === */
#hud{position:fixed;top:0;left:0;right:0;padding:12px 14px;display:flex;justify-content:space-between;align-items:flex-start;pointer-events:none;z-index:5;font-size:11px;letter-spacing:.12em;text-transform:uppercase}
#hud .stat{display:flex;flex-direction:column;gap:6px}
#hud .row{display:flex;align-items:center;gap:6px}
#hud .icon{width:20px;height:22px;display:inline-flex;align-items:center;justify-content:center;font-size:14px}
#fuelbar{width:100px;height:14px;background:rgba(0,0,0,.5);border:1.5px solid #0ff;border-radius:3px;overflow:hidden;position:relative;box-shadow:0 0 8px rgba(0,255,255,.3)}
#fuelbar i{display:block;height:100%;background:linear-gradient(90deg,#00ff66,#88ff44);box-shadow:inset 0 0 4px rgba(255,255,255,.3);transition:width .2s}
#fuelMeters{position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);font-size:9px;font-weight:800;color:#000;text-shadow:0 0 2px #fff;letter-spacing:0;z-index:1}
#dist{color:#0ff;text-shadow:0 0 12px #0ff;font-size:18px;font-weight:700}
#distLbl{font-size:9px;color:#888;letter-spacing:.2em}
#targetWrap{display:flex;flex-direction:column;align-items:flex-end;gap:3px;font-size:11px}
#targetWrap .flag{display:flex;align-items:center;gap:5px}
.flagIco{width:14px;height:14px;display:inline-block}
#targetTxt{color:#ff8800;text-shadow:0 0 8px #ff8800;font-weight:700}
#bestTxt{color:#ffffff;text-shadow:0 0 8px #fff;font-weight:700;font-size:10px}
#coinDisp{color:#ffcc00;text-shadow:0 0 8px #ffcc00;font-weight:700;font-size:14px}
#diamondDisp{color:#00ddff;text-shadow:0 0 8px #00ddff;font-weight:700;font-size:13px}
#bonus{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);font-weight:900;font-size:32px;letter-spacing:.06em;pointer-events:none;z-index:6;opacity:0;transition:opacity .2s;text-shadow:0 0 20px currentColor;text-align:center}
#bonus.on{opacity:1;animation:popUp .8s ease-out}
@keyframes popUp{0%{transform:translate(-50%,-30%) scale(.5)}50%{transform:translate(-50%,-50%) scale(1.15)}100%{transform:translate(-50%,-70%) scale(1);opacity:0}}

/* === Bottom controls: BRAKE pedal | gauges/nitro | GAS pedal === */
.controls{position:fixed;bottom:0;left:0;right:0;padding:0 12px 22px;display:grid;grid-template-columns:auto 1fr auto;gap:10px;align-items:flex-end;z-index:5;pointer-events:none}
.pedal{height:96px;width:78px;border-radius:14px;background:linear-gradient(180deg,#3a3a48,#1a1a24);border:2px solid #555;display:flex;flex-direction:column;align-items:center;justify-content:center;font-size:13px;font-weight:800;letter-spacing:.18em;backdrop-filter:blur(10px);pointer-events:auto;transition:transform .08s,box-shadow .1s;color:#999;box-shadow:0 0 15px rgba(0,0,0,.5),inset 0 -3px 0 #0a0a14}
.pedal:active{transform:scale(.92) translateY(3px);box-shadow:0 0 20px rgba(255,255,255,.15),inset 0 -1px 0 #0a0a14}
.pedal .holes{display:grid;grid-template-columns:repeat(3,1fr);gap:5px;width:36px;margin-bottom:6px}
.pedal .holes i{width:8px;height:8px;border-radius:50%;background:#0a0a14;box-shadow:inset 0 1px 1px rgba(0,0,0,.7)}
#bL{color:#ff5588;border-color:#ff2266;text-shadow:0 0 6px #ff5588}
#bL.active{box-shadow:0 0 24px rgba(255,80,140,.6),inset 0 -1px 0 #0a0a14;background:linear-gradient(180deg,#5a3548,#2a1518)}
#bR{color:#0ff;border-color:#0ff;text-shadow:0 0 6px #0ff}
#bR.active{box-shadow:0 0 24px rgba(0,255,255,.6),inset 0 -1px 0 #0a0a14;background:linear-gradient(180deg,#1a4a5a,#0a2030)}
/* Center cluster: nitro bottle + 2 gauges */
.cluster{display:flex;align-items:flex-end;justify-content:center;gap:6px;height:96px;pointer-events:none}
.bottle{width:38px;height:60px;background:linear-gradient(180deg,#1a4488,#082850);border:1.5px solid #0099ff;border-radius:8px 8px 5px 5px;position:relative;box-shadow:0 0 10px rgba(0,150,255,.3),inset 0 0 8px rgba(0,200,255,.3);display:flex;flex-direction:column;align-items:center;padding-top:3px;pointer-events:auto;transition:all .15s;cursor:pointer}
.bottle.active{background:linear-gradient(180deg,#0099ff,#0033aa);box-shadow:0 0 22px rgba(0,200,255,.7);border-color:#88ddff}
.bottle .cap{width:18px;height:6px;background:#666;border:1px solid #888;border-radius:2px;margin-top:-9px;box-shadow:0 0 4px rgba(255,255,255,.2)}
.bottle .num{font-size:10px;font-weight:800;color:#fff;text-shadow:0 0 4px #00aaff;margin-top:6px;letter-spacing:0}
.bottle .lvl{position:absolute;left:3px;right:3px;bottom:3px;background:linear-gradient(180deg,#00ffff,#0088dd);border-radius:0 0 3px 3px;box-shadow:0 0 6px rgba(0,255,255,.5);transition:height .2s}
.gauge{width:62px;height:62px;border:2px solid #333;border-radius:50%;background:radial-gradient(ellipse at center,#1a1a24 0%,#0a0a14 100%);position:relative;box-shadow:0 0 8px rgba(0,0,0,.5),inset 0 0 8px rgba(0,0,0,.6)}
.gauge svg{width:100%;height:100%;position:absolute;top:0;left:0}
.gauge .lbl{position:absolute;bottom:-12px;left:0;right:0;text-align:center;font-size:8px;letter-spacing:.18em;color:#888;font-weight:700}
.gauge .needle{position:absolute;top:50%;left:50%;width:24px;height:2px;background:linear-gradient(90deg,#fff,#ff2266);transform-origin:0 50%;transform:translate(0,-50%) rotate(-130deg);transition:transform .15s;box-shadow:0 0 4px #ff2266}
.gauge .pivot{position:absolute;top:50%;left:50%;width:6px;height:6px;background:#ccc;border:1px solid #888;border-radius:50%;transform:translate(-50%,-50%);box-shadow:0 0 4px rgba(255,255,255,.4)}
.scr{position:fixed;inset:0;background:#02020a;z-index:10;display:none;flex-direction:column;align-items:center;justify-content:flex-start;padding:30px 18px;overflow-y:auto;-webkit-overflow-scrolling:touch}
.scr.on{display:flex}
.scr h1{font-size:34px;font-weight:900;letter-spacing:.18em;margin-bottom:6px;background:linear-gradient(90deg,#0ff,#f0c);-webkit-background-clip:text;-webkit-text-fill-color:transparent;background-clip:text}
.scr h2{font-size:13px;letter-spacing:.3em;color:#666;margin-bottom:32px}
.action{margin-top:28px;padding:14px 36px;background:transparent;border:2px solid #0ff;color:#0ff;font-weight:700;font-size:14px;letter-spacing:.2em;border-radius:8px;cursor:pointer;text-shadow:0 0 8px #0ff;box-shadow:0 0 18px rgba(0,255,255,.25);transition:all .15s}
.action:active{transform:scale(.96)}
.action.pink{border-color:#f0c;color:#f0c;text-shadow:0 0 8px #f0c;box-shadow:0 0 18px rgba(255,0,200,.25)}
/* Pilots */
#pilots{display:grid;grid-template-columns:1fr 1fr;gap:11px;width:100%;max-width:380px;margin-top:8px}
.pcard{background:linear-gradient(180deg,rgba(20,20,40,.6),rgba(5,5,15,.9));border:2px solid rgba(255,255,255,.12);border-radius:14px;padding:10px 8px 14px;display:flex;flex-direction:column;align-items:center;cursor:pointer;transition:all .2s;position:relative;overflow:hidden}
.pcard.sel{border-color:#0ff;box-shadow:0 0 24px rgba(0,255,255,.4),inset 0 0 22px rgba(0,255,255,.12)}
.portrait-wrap{width:100%;aspect-ratio:1;border-radius:8px;background:#040408;display:flex;align-items:center;justify-content:center;position:relative;overflow:hidden}
.portrait-wrap canvas{width:100%;height:100%;display:block}
.pname{margin-top:8px;font-size:11px;font-weight:800;letter-spacing:.14em;color:#0ff;text-shadow:0 0 8px rgba(0,255,255,.7);text-align:center;line-height:1.2;width:100%}
.pcard.sel .pname{color:#0ff}
.pquote{margin-top:5px;font-size:9px;color:#999;font-style:italic;text-align:center;line-height:1.35;letter-spacing:.02em;width:100%;padding:0 2px}
/* World */
#worlds{display:grid;grid-template-columns:1fr 1fr;gap:11px;width:100%;max-width:380px}
.wcard{background:linear-gradient(180deg,rgba(20,20,40,.6),rgba(5,5,15,.9));border:2px solid rgba(255,255,255,.12);border-radius:14px;padding:24px 12px;display:flex;flex-direction:column;align-items:center;cursor:pointer;transition:all .2s;text-align:center}
.wcard.sel{border-color:#f0c;box-shadow:0 0 24px rgba(255,0,200,.4)}
.wcard.lk{opacity:.4;cursor:not-allowed}
.wico{font-size:48px;margin-bottom:6px;filter:drop-shadow(0 0 12px currentColor)}
.wname{font-weight:900;letter-spacing:.18em;font-size:13px}
.wsub{font-size:10px;color:#888;letter-spacing:.15em;margin-top:3px}
/* Levels */
#levels{display:grid;grid-template-columns:1fr 1fr 1fr;gap:9px;width:100%;max-width:380px;margin-top:8px}
.lvl{background:linear-gradient(180deg,rgba(20,20,40,.6),rgba(5,5,15,.9));border:2px solid rgba(255,255,255,.12);border-radius:12px;padding:18px 6px;display:flex;flex-direction:column;align-items:center;cursor:pointer;transition:all .2s}
.lvl.sel{border-color:#0ff;box-shadow:0 0 22px rgba(0,255,255,.4)}
.lvl.lk{opacity:.4;cursor:not-allowed}
.ln{font-size:18px;font-weight:900;color:#0ff;text-shadow:0 0 10px #0ff}
.lt{font-size:9px;color:#888;letter-spacing:.12em;margin-top:6px;text-transform:uppercase}
.lstar{font-size:13px;margin-top:6px;color:#ff0;text-shadow:0 0 8px #ff0}
.lstar.zero{color:#333;text-shadow:none}
#actbar{margin-top:30px;display:flex;gap:12px}
.tag{display:inline-block;padding:3px 8px;border-radius:5px;background:rgba(0,255,255,.12);border:1px solid rgba(0,255,255,.3);font-size:9px;letter-spacing:.15em;color:#0ff;margin:0 3px}
#endscreen .panel{background:linear-gradient(180deg,rgba(20,20,40,.7),rgba(5,5,15,.9));border:2px solid rgba(255,255,255,.15);border-radius:18px;padding:30px;width:100%;max-width:340px;text-align:center}
#endscreen h1{margin-bottom:8px}
#endTitle{font-size:13px;letter-spacing:.3em;margin-bottom:24px;color:#888}
.endRow{display:flex;justify-content:space-between;font-size:13px;letter-spacing:.12em;padding:10px 0;border-bottom:1px solid rgba(255,255,255,.07)}
.endRow:last-child{border-bottom:none}
.endVal{font-weight:700;color:#0ff;text-shadow:0 0 8px #0ff}
</style>

</head>
<body>
<canvas id="c"></canvas>
<div id="hud">
  <div class="stat">
    <div class="row">
      <span class="icon">⛽</span>
      <div id="fuelbar"><i></i><span id="fuelMeters">100m</span></div>
    </div>
    <div class="row">
      <span class="icon">🪙</span>
      <span id="coinDisp">0</span>
    </div>
    <div class="row">
      <span class="icon">💎</span>
      <span id="diamondDisp">0</span>
    </div>
  </div>
  <div class="stat" style="align-items:center;text-align:center">
    <div id="distLbl">▼</div>
    <div id="dist">0M</div>
    <div style="font-size:9px;letter-spacing:.18em;color:#888" id="lvlInfo">--</div>
  </div>
  <div id="targetWrap">
    <div class="flag" id="targetTxt">🚩 0M</div>
    <div class="flag" id="bestTxt">🏁 0M</div>
    <div style="font-size:10px;color:#666;margin-top:4px">⏸</div>
  </div>
</div>
<div id="bonus"></div>
<div class="controls">
  <div class="pedal" id="bL"><div class="holes"><i></i><i></i><i></i><i></i><i></i><i></i></div>BRAKE</div>
  <div class="cluster">
    <div class="bottle" id="bU"><div class="cap"></div><div class="num" id="nitroNum">0</div><div class="lvl" id="nitroLvl"></div></div>
    <div class="gauge"><svg viewBox="0 0 62 62"><path d="M 11 47 A 22 22 0 1 1 51 47" stroke="#222" stroke-width="3" fill="none"/><path d="M 11 47 A 22 22 0 0 1 35 27" stroke="#0ff" stroke-width="2" fill="none" stroke-dasharray="3 2"/></svg><div class="needle" id="rpmNeedle"></div><div class="pivot"></div><div class="lbl">RPM</div></div>
    <div class="gauge"><svg viewBox="0 0 62 62"><path d="M 11 47 A 22 22 0 1 1 51 47" stroke="#222" stroke-width="3" fill="none"/><path d="M 38 28 A 22 22 0 0 1 51 47" stroke="#f0c" stroke-width="2" fill="none" stroke-dasharray="3 2"/></svg><div class="needle" id="boostNeedle" style="background:linear-gradient(90deg,#fff,#ff00cc)"></div><div class="pivot"></div><div class="lbl">BOOST</div></div>
  </div>
  <div class="pedal" id="bR"><div class="holes"><i></i><i></i><i></i><i></i><i></i><i></i></div>GAS</div>
</div>

<!-- Title -->

<div class="scr on" id="sTitle">
  <div style="margin-top:60px;text-align:center">
    <h1 style="font-size:48px;line-height:1">NEON</h1>
    <h1 style="font-size:48px;line-height:1;margin-top:-6px">CLIMB</h1>
    <h2 style="margin-top:18px">A C Y B E R P U N K  R A C E</h2>
  </div>
  <button class="action" onclick="goPilots()">START ▶</button>
  <div style="margin-top:20px;font-size:10px;color:#444;letter-spacing:.15em;text-align:center">v3 — REBUILT</div>
</div>

<!-- Pilots -->

<div class="scr" id="sPilots">
  <h1>PILOT</h1>
  <h2>// CHOOSE YOUR DRIVER //</h2>
  <div id="pilots"></div>
  <div id="actbar">
    <button class="action pink" onclick="back('sTitle','sPilots')">◀ BACK</button>
    <button class="action" onclick="goWorlds()">CONFIRM ▶</button>
  </div>
</div>

<!-- Worlds -->

<div class="scr" id="sWorlds">
  <h1>ARENA</h1>
  <h2>// SELECT TERRAIN //</h2>
  <div id="worlds"></div>
  <div id="actbar">
    <button class="action pink" onclick="back('sPilots','sWorlds')">◀ BACK</button>
    <button class="action" onclick="goLevels()">CONFIRM ▶</button>
  </div>
</div>

<!-- Levels -->

<div class="scr" id="sLevels">
  <h1>STAGE</h1>
  <h2 id="hL2">// SELECT LEVEL //</h2>
  <div id="levels"></div>
  <div id="actbar">
    <button class="action pink" onclick="back('sWorlds','sLevels')">◀ BACK</button>
    <button class="action" onclick="startGame()">PLAY ▶</button>
  </div>
</div>

<!-- End screen -->

<div class="scr" id="endscreen">
  <div class="panel">
    <h1 id="endLine">RACE DONE</h1>
    <div id="endTitle"></div>
    <div class="endRow"><span>DISTANCE</span><span class="endVal" id="rD">0m</span></div>
    <div class="endRow"><span>COINS</span><span class="endVal" id="rC">0</span></div>
    <div class="endRow"><span>FLIPS</span><span class="endVal" id="rF">0</span></div>
    <div class="endRow"><span>BEST AIR</span><span class="endVal" id="rA">0m</span></div>
    <div class="endRow"><span>STARS</span><span class="endVal" id="rS">⭐</span></div>
    <div style="display:flex;gap:10px;margin-top:24px">
      <button class="action pink" onclick="goLevels()" style="flex:1;padding:12px 0;font-size:11px">LEVELS</button>
      <button class="action" onclick="restart()" style="flex:1;padding:12px 0;font-size:11px">RETRY</button>
    </div>
  </div>
</div>

<script>
//============================== CANVAS SETUP ==============================
const C=document.getElementById('c'),X=C.getContext('2d');
let W=window.innerWidth,H=window.innerHeight,DPR=Math.min(2,window.devicePixelRatio||1);
function resize(){
  W=window.innerWidth;H=window.innerHeight;
  C.width=W*DPR;C.height=H*DPR;
  C.style.width=W+'px';C.style.height=H+'px';
  X.setTransform(DPR,0,0,DPR,0,0);
}
resize();
window.addEventListener('resize',resize);
window.addEventListener('orientationchange',()=>setTimeout(resize,200));

// Pause game when tab hidden (saves battery + prevents desync)
document.addEventListener('visibilitychange',()=>{
  if(document.hidden){
    try{speechSynthesis.cancel();}catch(e){}
  }
});

// iOS Safari: unlock speech synthesis on first user gesture
let _audioUnlocked=false;
function _unlockAudio(){
  if(_audioUnlocked||!('speechSynthesis' in window))return;
  _audioUnlocked=true;
  try{
    const u=new SpeechSynthesisUtterance(' ');
    u.volume=0;speechSynthesis.speak(u);
  }catch(e){}
}
['touchstart','mousedown','keydown'].forEach(ev=>{
  window.addEventListener(ev,_unlockAudio,{once:true,passive:true});
});

//============================== INPUT ==============================
const K={L:0,R:0,U:0,_uWas:0};
function setKey(k,v){if(k)K[k]=v?1:0;}
addEventListener('keydown',e=>{
  if(e.key==='ArrowLeft'||e.key==='a')setKey('L',1);
  if(e.key==='ArrowRight'||e.key==='d')setKey('R',1);
  if(e.key==='ArrowUp'||e.key===' '||e.key==='w')setKey('U',1);
});
addEventListener('keyup',e=>{
  if(e.key==='ArrowLeft'||e.key==='a')setKey('L',0);
  if(e.key==='ArrowRight'||e.key==='d')setKey('R',0);
  if(e.key==='ArrowUp'||e.key===' '||e.key==='w')setKey('U',0);
});
function bind(id,k){
  const e=document.getElementById(id);
  if(!e)return;
  e.addEventListener('touchstart',ev=>{ev.preventDefault();setKey(k,1);},{passive:false});
  e.addEventListener('touchend',ev=>{ev.preventDefault();setKey(k,0);},{passive:false});
  e.addEventListener('touchcancel',ev=>{setKey(k,0);},{passive:true});
  e.addEventListener('mousedown',ev=>{ev.preventDefault();setKey(k,1);});
  e.addEventListener('mouseup',()=>setKey(k,0));
  e.addEventListener('mouseleave',()=>setKey(k,0));
  e.addEventListener('contextmenu',ev=>ev.preventDefault());
}
bind('bL','L');bind('bR','R');bind('bU','U');

//============================== DATA ==============================
const PILOTS=[
  {id:'trump',name:'D. TRUMP',quote:'Greatest hill ever, believe me',
    voice:{rate:0.62,pitch:0.35,vol:0.85},
    intros:["Tremendous!","Believe me, this is huge","I'm gonna build a wall here","Nobody climbs hills like me"],
    onJump:["TREMENDOUS JUMP!","HUGE!","I'M FLYING!","BIGLY!"],
    onLand:["GREAT LANDING!","PERFECT! TREMENDOUS!","BIGLY LANDING"],
    onWin:["I WON BIGLY!","GREATEST RACE EVER!","TREMENDOUS VICTORY"],
    onDie:["FAKE NEWS!","SAD!","RIGGED!"],
    onCoin:["MORE GOLD!","BEAUTIFUL!","BILLIONS!"]
  },
  {id:'kim',  name:'KIM JONG-UN',quote:'My engine is the biggest',
    voice:{rate:1.25,pitch:0.25,vol:0.85},
    intros:["The Supreme Leader is fastest","My engine is biggest","Glorious victory awaits"],
    onJump:["SUPREME LEAP!","GLORIOUS!","ROCKET MAN!","JUCHE!"],
    onLand:["PERFECT LANDING!","SUPREME!","GLORIOUS"],
    onWin:["GLORIOUS VICTORY!","DEAR LEADER WINS!","ETERNAL GLORY!"],
    onDie:["IMPOSSIBLE!","TREASON!","WESTERN SABOTAGE!"],
    onCoin:["TRIBUTE!","FOR THE PEOPLE!","JUCHE!"]
  },
  {id:'biden',name:'J. BIDEN',quote:"C'mon man, let's ride",
    voice:{rate:0.55,pitch:1.55,vol:0.7},
    intros:["C'mon man, let's go","Folks, here's the deal","No malarkey here"],
    onJump:["WEEEE!","C'MON MAN!","FOLKS!","WHOA!"],
    onLand:["NICE FOLKS","GOTCHA!","HERE'S THE DEAL"],
    onWin:["FOLKS, I WON!","NO MALARKEY!","HERE'S THE THING"],
    onDie:["C'MON MAN!","MALARKEY!","WHERE AM I?"],
    onCoin:["MORE GOLD FOLKS","JACKPOT!","C'MON!"]
  },
  {id:'osama',name:'O. BIN LADEN',quote:'I was scouting a shortcut',
    voice:{rate:0.55,pitch:0.15,vol:0.85},
    intros:["I was scouting a shortcut","From the cave I rise","The path is mine"],
    onJump:["ALLAHU AKBAR!","RISING!","BLESSED LEAP!"],
    onLand:["BISMILLAH!","SAFE!","ALHAMDULILLAH"],
    onWin:["VICTORY DECREED!","INSHALLAH!","CAVE TO PODIUM"],
    onDie:["INSHALLAH...","WRITTEN!","FATE"],
    onCoin:["TREASURE!","BLESSED!","HIDDEN GOLD"]
  },
  {id:'obama',name:'B. OBAMA',quote:'Yes we climb',
    voice:{rate:1.05,pitch:0.7,vol:0.85},
    intros:["Yes we climb","Let me be clear","Hope and change"],
    onJump:["YES WE CAN!","HOPE!","SOARING!","CHANGE!"],
    onLand:["LET ME BE CLEAR","DIPLOMATIC!","SMOOTH"],
    onWin:["YES WE DID!","HOPE WINS!","CHANGE COMES"],
    onDie:["LET ME BE CLEAR...","HMMMM","I WON OHIO"],
    onCoin:["YES WE CAN","FOR THE PEOPLE","HOPE!"]
  },
];
const WORLDS=[
  {id:'earth',name:'EARTH',sub:'SUNSET CITY',ico:'🌆',g:.45,sky:['#ff6a3d','#3a1a55'],ground:['#3a1535','#150818'],line:'#ff5588',unlocked:true},
  {id:'moon', name:'MOON', sub:'LUNAR ARC',ico:'🌙',g:.16,sky:['#0a0822','#000004'],ground:['#3a3a44','#1a1a22'],line:'#aabbcc',unlocked:false},
  {id:'mars', name:'MARS', sub:'RED DESERT',ico:'🔴',g:.42,sky:['#d87444','#7a2818'],ground:['#8a3818','#3a1808'],line:'#ff7733',unlocked:false},
  {id:'ocean',name:'OCEAN',sub:'DEEP DIVE',ico:'🌊',g:.20,sky:['#0a3858','#001828'],ground:['#082040','#020815'],line:'#00ccff',unlocked:false},
];
// Levels — proper Hill Climb-style distances
const LVLS=[
  {n:1,name:'TUTORIAL',m:1000, st:.45,bumps:1,ramps:2,gaps:0,spikes:0,tramps:3},
  {n:2,name:'HILLS',   m:1500, st:.65,bumps:2,ramps:4,gaps:0,spikes:0,tramps:4},
  {n:3,name:'GAPS',    m:2000, st:.85,bumps:2,ramps:5,gaps:3,spikes:1,tramps:5},
  {n:4,name:'COMBO',   m:2800, st:1.05,bumps:3,ramps:7,gaps:5,spikes:3,tramps:7},
  {n:5,name:'MARATHON',m:3800, st:1.30,bumps:4,ramps:10,gaps:7,spikes:5,tramps:10},
];
// Save
let SV={pilot:'trump',world:'earth',level:0,coins:0,prog:{earth:[0,0,0,0,0],moon:[0,0,0,0,0],mars:[0,0,0,0,0],ocean:[0,0,0,0,0]},best:{}};
const _DEFAULT_SV=JSON.parse(JSON.stringify(SV));
function load(){
  try{
    const d=localStorage.getItem('nc3');
    if(!d)return;
    const parsed=JSON.parse(d);
    // Validate critical fields - fall back to defaults if corrupted
    if(typeof parsed!=='object'||!parsed)return;
    if(typeof parsed.pilot==='string'&&PILOTS.some(p=>p.id===parsed.pilot))SV.pilot=parsed.pilot;
    if(typeof parsed.world==='string'&&WORLDS.some(w=>w.id===parsed.world))SV.world=parsed.world;
    if(typeof parsed.level==='number'&&parsed.level>=0&&parsed.level<LVLS.length)SV.level=parsed.level;
    if(typeof parsed.coins==='number'&&parsed.coins>=0)SV.coins=parsed.coins;
    if(parsed.prog&&typeof parsed.prog==='object'){
      for(const k of Object.keys(SV.prog)){
        if(Array.isArray(parsed.prog[k])&&parsed.prog[k].length===5){
          SV.prog[k]=parsed.prog[k].map(v=>Math.max(0,Math.min(3,Number(v)||0)));
        }
      }
    }
    if(parsed.best&&typeof parsed.best==='object')SV.best=parsed.best;
  }catch(e){
    // Reset to default on parse failure
    Object.assign(SV,JSON.parse(JSON.stringify(_DEFAULT_SV)));
  }
}
function save(){try{localStorage.setItem('nc3',JSON.stringify(SV));}catch(e){}}
load();

//============================== VOICE ==============================
let _vEnabled=true;
function speak(text,pilot){
  if(!_vEnabled||!('speechSynthesis' in window))return;
  try{
    const p=PILOTS.find(x=>x.id===pilot)||PILOTS[0];
    const v=p.voice;
    const u=new SpeechSynthesisUtterance(text);
    u.rate=v.rate;u.pitch=v.pitch;u.volume=v.vol;
    u.lang='en-US';
    speechSynthesis.cancel();
    speechSynthesis.speak(u);
  }catch(e){}
}
function pickPhrase(pilot,event){
  const p=PILOTS.find(x=>x.id===pilot);
  if(!p||!p[event])return null;
  const arr=p[event];
  return arr[Math.floor(Math.random()*arr.length)];
}
function pilotReact(event,doSpeak){
  const phrase=pickPhrase(SV.pilot,event);
  if(!phrase)return;
  bonus(phrase,'#ff0',1100);
  if(doSpeak)speak(phrase,SV.pilot);
}

//============================== UI NAVIGATION ==============================
const scrIds=['sTitle','sPilots','sWorlds','sLevels','endscreen'];
function show(id){scrIds.forEach(s=>document.getElementById(s).classList.toggle('on',s===id));}
function back(to,from){show(to);}
function goPilots(){buildPilots();show('sPilots');}
function goWorlds(){buildWorlds();show('sWorlds');}
function goLevels(){buildLevels();show('sLevels');}

function buildPilots(){
  const c=document.getElementById('pilots');c.innerHTML='';
  PILOTS.forEach((p,i)=>{
    const d=document.createElement('div');d.className='pcard'+(p.id===SV.pilot?' sel':'');
    d.innerHTML=`<div class="portrait-wrap"><canvas width="160" height="160"></canvas></div><div class="pname">${p.name}</div><div class="pquote">"${p.quote}"</div>`;
    d.onclick=()=>{
      const wasNew=SV.pilot!==p.id;
      SV.pilot=p.id;save();
      buildPilots();
      // Speak intro phrase only if new selection
      if(wasNew){
        const intro=p.intros[Math.floor(Math.random()*p.intros.length)];
        speak(intro,p.id);
        // Trigger animation: re-draw with anim flag
        animatePortrait(p.id);
      }
    };
    c.appendChild(d);
    drawPortrait(d.querySelector('canvas'),p.id,0);
  });
}
let _animFrames=0,_animPilot=null;
function animatePortrait(pid){
  _animFrames=120;_animPilot=pid;
  function step(){
    if(_animFrames<=0||_animPilot!==pid)return;
    _animFrames--;
    const t=1-_animFrames/120;
    document.querySelectorAll('.pcard').forEach((card,i)=>{
      if(PILOTS[i].id===pid){
        const cnv=card.querySelector('canvas');
        if(cnv)drawPortrait(cnv,pid,t);
      }
    });
    requestAnimationFrame(step);
  }
  step();
}
function buildWorlds(){
  // unlock progress
  WORLDS.forEach((w,i)=>{
    if(i===0)w.unlocked=true;
    else{
      const prevW=WORLDS[i-1];
      const stars=SV.prog[prevW.id].reduce((a,b)=>a+b,0);
      w.unlocked=stars>=8; // need 8 stars to unlock next world
    }
  });
  const c=document.getElementById('worlds');c.innerHTML='';
  WORLDS.forEach(w=>{
    const d=document.createElement('div');d.className='wcard'+(w.id===SV.world?' sel':'')+(w.unlocked?'':' lk');
    const stars=SV.prog[w.id].reduce((a,b)=>a+b,0);
    d.innerHTML=`<div class="wico">${w.ico}</div><div class="wname">${w.name}</div><div class="wsub">${w.sub}</div><div style="margin-top:10px;font-size:11px;color:${w.unlocked?'#ff0':'#444'};text-shadow:${w.unlocked?'0 0 8px #ff0':'none'}">${w.unlocked?'⭐ '+stars+'/15':'🔒 LOCKED'}</div>`;
    d.onclick=()=>{if(!w.unlocked)return;SV.world=w.id;save();buildWorlds();};
    c.appendChild(d);
  });
}
function buildLevels(){
  const c=document.getElementById('levels');c.innerHTML='';
  const prog=SV.prog[SV.world];
  document.getElementById('hL2').textContent=`// ${WORLDS.find(w=>w.id===SV.world).name} //`;
  LVLS.forEach((l,i)=>{
    const unlocked=i===0||prog[i-1]>0;
    const stars=prog[i]||0;
    const d=document.createElement('div');d.className='lvl'+(i===SV.level?' sel':'')+(unlocked?'':' lk');
    d.innerHTML=`<div class="ln">${l.n}</div><div class="lt">${l.name}</div><div class="lstar ${stars===0?'zero':''}">${'★'.repeat(stars)+'☆'.repeat(3-stars)}</div>`;
    d.onclick=()=>{if(!unlocked)return;SV.level=i;save();buildLevels();};
    c.appendChild(d);
  });
}

//============================== PORTRAITS — characterized ==============================
function drawPortrait(cnv,id,animT){
  const ctx=cnv.getContext('2d');
  ctx.fillStyle='#040408';ctx.fillRect(0,0,160,160);
  // background scanlines
  for(let y=0;y<160;y+=3){ctx.fillStyle='rgba(255,255,255,'+(y%6===0?'.018':'.008')+')';ctx.fillRect(0,y,160,1);}
  ctx.save();ctx.translate(80,90); // center
  if(id==='trump') drawTrump(ctx,animT||0);
  else if(id==='kim') drawKim(ctx,animT||0);
  else if(id==='biden') drawBiden(ctx,animT||0);
  else if(id==='osama') drawOsama(ctx,animT||0);
  else if(id==='obama') drawObama(ctx,animT||0);
  ctx.restore();
}

function drawTrump(ctx,t){
  // Suit
  ctx.fillStyle='#1a2848';ctx.fillRect(-32,30,64,40);
  // White shirt
  ctx.fillStyle='#f0f0f0';ctx.beginPath();ctx.moveTo(-10,30);ctx.lineTo(0,42);ctx.lineTo(10,30);ctx.closePath();ctx.fill();
  // Red TIE (long, distinctive)
  ctx.fillStyle='#dd0033';ctx.beginPath();ctx.moveTo(-6,32);ctx.lineTo(6,32);ctx.lineTo(8,68);ctx.lineTo(-8,68);ctx.closePath();ctx.fill();
  ctx.fillStyle='#aa0022';ctx.beginPath();ctx.moveTo(-6,32);ctx.lineTo(6,32);ctx.lineTo(0,42);ctx.closePath();ctx.fill();
  // Neck
  ctx.fillStyle='#e89968';ctx.fillRect(-9,18,18,14);
  // FACE — orange (Trump's signature tan)
  ctx.fillStyle='#f4a060';ctx.beginPath();ctx.ellipse(0,0,32,38,0,0,Math.PI*2);ctx.fill();
  // White raccoon eye area (his tan line)
  ctx.fillStyle='#fce0c0';ctx.beginPath();ctx.ellipse(-10,-3,9,7,0,0,Math.PI*2);ctx.ellipse(10,-3,9,7,0,0,Math.PI*2);ctx.fill();
  // Double chin
  ctx.fillStyle='#e89058';ctx.beginPath();ctx.ellipse(0,28,18,8,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(0,32,15,5,0,0,Math.PI*2);ctx.fill();
  // POMPADOUR — assurda, gialla swept
  ctx.fillStyle='#ffd040';
  ctx.beginPath();
  ctx.moveTo(-32,-12);
  ctx.bezierCurveTo(-44,-44,-22,-58,8,-50);
  ctx.bezierCurveTo(34,-46,40,-30,32,-12);
  ctx.bezierCurveTo(28,-22,18,-26,8,-22);
  ctx.bezierCurveTo(-4,-18,-18,-22,-32,-12);
  ctx.fill();
  // Hair shine streaks
  ctx.strokeStyle='#ffea80';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(-20,-30);ctx.bezierCurveTo(-8,-44,12,-46,28,-32);ctx.stroke();
  ctx.beginPath();ctx.moveTo(-22,-22);ctx.bezierCurveTo(-12,-34,8,-36,24,-24);ctx.stroke();
  // Hair line at front
  ctx.strokeStyle='#cc8800';ctx.lineWidth=1;
  ctx.beginPath();ctx.moveTo(-30,-12);ctx.bezierCurveTo(-15,-15,15,-15,30,-12);ctx.stroke();
  // Eyes — small, intense
  ctx.fillStyle='#000';ctx.beginPath();ctx.ellipse(-10,-3,2.5,2,0,0,Math.PI*2);ctx.ellipse(10,-3,2.5,2,0,0,Math.PI*2);ctx.fill();
  // Eye highlights
  ctx.fillStyle='#fff';ctx.fillRect(-10,-4,1,1);ctx.fillRect(10,-4,1,1);
  // Brows — orange angled
  ctx.strokeStyle='#cc7020';ctx.lineWidth=2.5;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-16,-9);ctx.lineTo(-5,-7);ctx.stroke();
  ctx.beginPath();ctx.moveTo(5,-7);ctx.lineTo(16,-9);ctx.stroke();
  // Nose
  ctx.strokeStyle='#c87040';ctx.lineWidth=2;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(0,-2);ctx.lineTo(-2,10);ctx.lineTo(2,12);ctx.stroke();
  // Mouth — pursed U-shape (his signature)
  ctx.fillStyle='#aa3030';ctx.beginPath();ctx.ellipse(0,18,9,3.5,0,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#cc4040';ctx.beginPath();ctx.ellipse(0,17.5,8,2.5,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#660000';ctx.lineWidth=1.2;
  ctx.beginPath();ctx.moveTo(-7,18);ctx.lineTo(7,18);ctx.stroke();
  ctx.strokeStyle='#882020';ctx.lineWidth=.8;
  ctx.beginPath();ctx.moveTo(-2,15.5);ctx.lineTo(2,15.5);ctx.stroke();
  
  // ===== TRUMP DANCE — forearms up/down (signature dance) =====
  if(t>0){
    const cy=Math.sin(t*Math.PI*8); // 4 oscillations during 60-frame anim
    // Both arms: shoulders fixed, forearms swing up/down rhythmically
    [[-1,32],[1,32]].forEach(([side,baseY])=>{
      ctx.save();
      ctx.translate(side*30,baseY);
      // Upper arm (slightly oscillating)
      ctx.fillStyle='#1a2848';
      ctx.rotate(side*-0.1);
      ctx.fillRect(-3,0,6,16);
      // Forearm pivots up and down
      ctx.translate(0,15);
      ctx.rotate(-side*(0.6+cy*0.7));
      ctx.fillStyle='#1a2848';
      ctx.fillRect(-3,0,6,16);
      // White cuff
      ctx.fillStyle='#fff';ctx.fillRect(-3,15,6,1.5);
      // Hand
      ctx.translate(0,18);
      ctx.fillStyle='#f4a060';
      ctx.beginPath();ctx.arc(0,0,4.5,0,Math.PI*2);ctx.fill();
      // Fist look (closed)
      ctx.strokeStyle='#c87040';ctx.lineWidth=.6;
      ctx.beginPath();ctx.moveTo(-3,-1);ctx.lineTo(3,-1);ctx.stroke();
      ctx.restore();
    });
  }
}

function drawKim(ctx,t){
  // Olive drab military uniform
  ctx.fillStyle='#3a4828';ctx.fillRect(-36,30,72,40);
  // Collar with red trim
  ctx.fillStyle='#882020';ctx.fillRect(-36,30,72,4);
  // Gold buttons
  ctx.fillStyle='#ffcc00';ctx.beginPath();ctx.arc(-8,42,2,0,Math.PI*2);ctx.arc(-8,52,2,0,Math.PI*2);ctx.arc(-8,62,2,0,Math.PI*2);ctx.fill();
  // Gold epaulets/rank
  ctx.fillStyle='#ffaa00';ctx.fillRect(-34,32,10,5);ctx.fillRect(24,32,10,5);
  ctx.fillStyle='#ffee00';ctx.fillRect(-32,33,2,3);ctx.fillRect(-28,33,2,3);ctx.fillRect(26,33,2,3);ctx.fillRect(30,33,2,3);
  // Neck
  ctx.fillStyle='#f0d8a8';ctx.fillRect(-10,20,20,12);
  // FACE — round and very chubby (his signature)
  ctx.fillStyle='#f4d8a8';ctx.beginPath();ctx.ellipse(0,2,38,36,0,0,Math.PI*2);ctx.fill();
  // Chubby cheeks (slight pink)
  ctx.fillStyle='rgba(220,140,120,.4)';ctx.beginPath();ctx.ellipse(-22,8,7,6,0,0,Math.PI*2);ctx.ellipse(22,8,7,6,0,0,Math.PI*2);ctx.fill();
  // Double chin
  ctx.fillStyle='#e8c898';ctx.beginPath();ctx.ellipse(0,30,15,5,0,0,Math.PI*2);ctx.fill();
  
  // ===== KIM AUTHENTIC HAIRCUT =====
  // 1. SHAVED SIDES (skin showing where hair would be on sides - VERY high taper)
  // No hair on sides - just skin tone visible up to ~y=-12
  // 2. TOP: black squared block sitting on top of head, much taller than wide
  ctx.fillStyle='#0a0a0a';
  // Main top hair block - tall flat-top
  ctx.beginPath();
  ctx.moveTo(-19,-15);   // bottom-left
  ctx.lineTo(-21,-22);   // mid-left rising
  ctx.lineTo(-19,-34);   // top-left corner
  ctx.lineTo(-17,-38);   // very top-left (slightly tapered)
  ctx.lineTo(17,-38);    // top
  ctx.lineTo(19,-34);    // top-right corner
  ctx.lineTo(21,-22);    // mid-right
  ctx.lineTo(19,-15);    // bottom-right
  ctx.closePath();
  ctx.fill();
  // Top "flat" highlight (very subtle)
  ctx.fillStyle='#1a1a1a';
  ctx.fillRect(-15,-37,30,2);
  // Hairline ZERO at sides (sharp horizontal line where shave begins)
  ctx.strokeStyle='#000';ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(-19,-15);ctx.lineTo(19,-15);ctx.stroke();
  // Faint shaved-skin shadow on temples
  ctx.fillStyle='rgba(60,40,30,.18)';
  ctx.fillRect(-22,-15,3,12);
  ctx.fillRect(19,-15,3,12);
  
  // Eyes — small slits
  ctx.strokeStyle='#000';ctx.lineWidth=2.5;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-15,-3);ctx.lineTo(-6,-3);ctx.stroke();
  ctx.beginPath();ctx.moveTo(6,-3);ctx.lineTo(15,-3);ctx.stroke();
  // Brows — flat thick
  ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(-16,-10);ctx.lineTo(-5,-9);ctx.stroke();
  ctx.beginPath();ctx.moveTo(5,-9);ctx.lineTo(16,-10);ctx.stroke();
  // Nose — small
  ctx.strokeStyle='#c8a878';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.moveTo(0,2);ctx.lineTo(-1,10);ctx.lineTo(2,12);ctx.stroke();
  // Mouth — small serious line
  ctx.strokeStyle='#552020';ctx.lineWidth=2;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-5,18);ctx.lineTo(5,18);ctx.stroke();
  
  // ===== KIM ANIMATION: ROCKET LAUNCH → EXPLODES IN FACE =====
  if(t>0){
    if(t<0.5){
      // Phase 1: holding rocket up, both hands
      // Left hand
      ctx.save();
      ctx.translate(-22,32);
      ctx.fillStyle='#3a4828';ctx.fillRect(-3,0,6,14);  // upper arm
      ctx.translate(0,12);ctx.rotate(-0.4);
      ctx.fillStyle='#3a4828';ctx.fillRect(-3,0,6,14);  // forearm
      ctx.fillStyle='#f0d8a8';ctx.beginPath();ctx.arc(0,15,4,0,Math.PI*2);ctx.fill();  // hand
      ctx.restore();
      // Right hand
      ctx.save();
      ctx.translate(22,32);
      ctx.fillStyle='#3a4828';ctx.fillRect(-3,0,6,14);
      ctx.translate(0,12);ctx.rotate(0.4);
      ctx.fillStyle='#3a4828';ctx.fillRect(-3,0,6,14);
      ctx.fillStyle='#f0d8a8';ctx.beginPath();ctx.arc(0,15,4,0,Math.PI*2);ctx.fill();
      ctx.restore();
      // ROCKET (positioned in front of him, rising)
      const rocketY=15-t*40; // rises from y=15 up to y=-5 over 0.5
      ctx.save();
      ctx.translate(0,rocketY);
      // Rocket body
      ctx.fillStyle='#cccccc';
      ctx.beginPath();
      ctx.moveTo(0,-12);ctx.lineTo(5,0);ctx.lineTo(5,8);ctx.lineTo(-5,8);ctx.lineTo(-5,0);
      ctx.closePath();ctx.fill();
      // Red stripe (NK colors)
      ctx.fillStyle='#cc0000';ctx.fillRect(-4,-2,8,2);
      // Fins
      ctx.fillStyle='#888';
      ctx.beginPath();ctx.moveTo(-5,4);ctx.lineTo(-9,9);ctx.lineTo(-5,9);ctx.fill();
      ctx.beginPath();ctx.moveTo(5,4);ctx.lineTo(9,9);ctx.lineTo(5,9);ctx.fill();
      // Tip
      ctx.fillStyle='#ff0000';
      ctx.beginPath();ctx.moveTo(-5,-12);ctx.lineTo(5,-12);ctx.lineTo(0,-18);ctx.fill();
      // Exhaust flame
      ctx.fillStyle='#ff8800';
      ctx.beginPath();ctx.moveTo(-3,9);ctx.lineTo(0,15+Math.random()*4);ctx.lineTo(3,9);ctx.fill();
      ctx.fillStyle='#ffff00';
      ctx.beginPath();ctx.moveTo(-2,9);ctx.lineTo(0,12);ctx.lineTo(2,9);ctx.fill();
      ctx.restore();
    }else{
      // Phase 2 (t > 0.5): EXPLOSION in face
      const expT=(t-0.5)*2; // 0 to 1 over second half
      const radius=expT*45;
      // Multiple explosion rings
      for(let i=0;i<3;i++){
        const r=radius*(1-i*0.2);
        if(r<=0)continue;
        ctx.fillStyle=`rgba(${255-i*30},${100-i*20},0,${0.7-expT*0.5})`;
        ctx.beginPath();ctx.arc(0,5,r,0,Math.PI*2);ctx.fill();
      }
      // Inner bright core
      ctx.fillStyle=`rgba(255,255,200,${0.8-expT*0.7})`;
      ctx.beginPath();ctx.arc(0,5,radius*0.4,0,Math.PI*2);ctx.fill();
      // Smoke rising
      if(expT>0.3){
        ctx.fillStyle='rgba(60,60,60,'+(0.5-expT*0.3)+')';
        for(let i=0;i<5;i++){
          const px=(i-2)*8+(Math.random()-0.5)*4;
          const py=-30-i*6+(Math.random()-0.5)*4;
          ctx.beginPath();ctx.arc(px,py,5+Math.random()*3,0,Math.PI*2);ctx.fill();
        }
      }
      // Black soot on face after explosion (visible at end)
      if(expT>0.6){
        ctx.fillStyle='rgba(0,0,0,'+((expT-0.6)*1.5)+')';
        ctx.beginPath();ctx.ellipse(-8,2,8,4,0.2,0,Math.PI*2);ctx.fill();
        ctx.beginPath();ctx.ellipse(8,4,7,4,-0.2,0,Math.PI*2);ctx.fill();
        ctx.beginPath();ctx.ellipse(0,12,10,3,0,0,Math.PI*2);ctx.fill();
      }
      // Sparks flying outward
      ctx.fillStyle='#ffff00';
      for(let i=0;i<8;i++){
        const ang=i*Math.PI/4;
        const dist=radius*1.2;
        ctx.fillRect(Math.cos(ang)*dist,5+Math.sin(ang)*dist,1.5,1.5);
      }
    }
  }
}

function drawBiden(ctx,t){
  // Suit
  ctx.fillStyle='#243050';ctx.fillRect(-32,30,64,40);
  ctx.fillStyle='#f0f0f0';ctx.beginPath();ctx.moveTo(-10,30);ctx.lineTo(0,42);ctx.lineTo(10,30);ctx.closePath();ctx.fill();
  ctx.fillStyle='#1a4090';ctx.beginPath();ctx.moveTo(-5,32);ctx.lineTo(5,32);ctx.lineTo(7,68);ctx.lineTo(-7,68);ctx.closePath();ctx.fill();
  // Neck
  ctx.fillStyle='#dcb898';ctx.fillRect(-9,18,18,14);
  
  // Apply head tilt for sleep animation
  ctx.save();
  if(t>0){
    const sleepNod=Math.min(1,t*1.5)*0.35; // head nods forward over time
    ctx.translate(0,8);
    ctx.rotate(sleepNod);
    ctx.translate(0,-8);
  }
  
  // FACE — pale, weathered
  ctx.fillStyle='#e8c8a8';ctx.beginPath();ctx.ellipse(0,0,30,36,0,0,Math.PI*2);ctx.fill();
  // Forehead lines
  ctx.strokeStyle='#c8a888';ctx.lineWidth=.8;
  ctx.beginPath();ctx.moveTo(-12,-22);ctx.lineTo(12,-22);ctx.stroke();
  ctx.beginPath();ctx.moveTo(-10,-18);ctx.lineTo(10,-18);ctx.stroke();
  // White hair — sides only with bald spot
  ctx.fillStyle='#ffffff';
  ctx.beginPath();
  ctx.moveTo(-32,-8);
  ctx.bezierCurveTo(-36,-26,-24,-32,-12,-30);
  ctx.bezierCurveTo(-8,-26,-4,-25,0,-26);
  ctx.bezierCurveTo(4,-25,8,-26,12,-30);
  ctx.bezierCurveTo(24,-32,36,-26,32,-8);
  ctx.bezierCurveTo(28,-14,20,-12,12,-12);
  ctx.bezierCurveTo(8,-12,4,-10,0,-10);
  ctx.bezierCurveTo(-4,-10,-8,-12,-12,-12);
  ctx.bezierCurveTo(-20,-12,-28,-14,-32,-8);
  ctx.fill();
  // hair texture
  ctx.strokeStyle='#dddddd';ctx.lineWidth=.8;
  for(let i=-3;i<=3;i++){ctx.beginPath();ctx.moveTo(i*5,-26);ctx.lineTo(i*5+2,-18);ctx.stroke();}
  // AVIATOR SUNGLASSES — XXL
  ctx.fillStyle='#0a0a0a';
  ctx.beginPath();ctx.ellipse(-11,-3,8,7,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(11,-3,8,7,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#222';ctx.lineWidth=1.5;
  ctx.beginPath();ctx.ellipse(-11,-3,8,7,0,0,Math.PI*2);ctx.stroke();
  ctx.beginPath();ctx.ellipse(11,-3,8,7,0,0,Math.PI*2);ctx.stroke();
  ctx.beginPath();ctx.moveTo(-3,-3);ctx.lineTo(3,-3);ctx.stroke();
  ctx.fillStyle='rgba(255,255,255,.25)';
  ctx.beginPath();ctx.ellipse(-13,-5,2.5,2,0,0,Math.PI*2);ctx.ellipse(9,-5,2.5,2,0,0,Math.PI*2);ctx.fill();
  // Nose
  ctx.strokeStyle='#c8a888';ctx.lineWidth=1.5;ctx.beginPath();ctx.moveTo(0,4);ctx.lineTo(-2,12);ctx.lineTo(2,14);ctx.stroke();
  
  // === BIDEN SLEEP ANIMATION: open mouth + drool + Z ===
  if(t>0.3){
    // Open mouth (drooping)
    ctx.fillStyle='#1a0808';
    ctx.beginPath();ctx.ellipse(0,19,5,4,0,0,Math.PI*2);ctx.fill();
    // White teeth visible
    ctx.fillStyle='#ddd';ctx.fillRect(-3,17,6,2);
    // DROOL — shiny line from mouth corner
    const droolLen=Math.min(15,(t-0.3)*30);
    ctx.fillStyle='rgba(180,220,255,.85)';
    ctx.beginPath();
    ctx.moveTo(4,21);
    ctx.lineTo(5,21+droolLen);
    ctx.lineTo(7,21+droolLen);
    ctx.lineTo(6,21);
    ctx.closePath();ctx.fill();
    // Drool drop at the bottom
    ctx.fillStyle='rgba(180,220,255,.95)';
    ctx.beginPath();ctx.arc(6,21+droolLen,1.5,0,Math.PI*2);ctx.fill();
    // Drool highlight
    ctx.fillStyle='rgba(255,255,255,.6)';
    ctx.fillRect(5,22,1,droolLen-2);
  }else{
    // Smile (default)
    ctx.fillStyle='#ffffff';ctx.fillRect(-7,18,14,4);
    ctx.strokeStyle='#aa6060';ctx.lineWidth=1.5;
    ctx.beginPath();ctx.arc(0,17,7,.1,Math.PI-.1);ctx.stroke();
    ctx.strokeStyle='#cccccc';ctx.lineWidth=.8;
    for(let i=-2;i<=2;i++){ctx.beginPath();ctx.moveTo(i*3,18);ctx.lineTo(i*3,22);ctx.stroke();}
  }
  
  ctx.restore();
  
  // Sleep Zs above his head (animated floating up)
  if(t>0.4){
    for(let i=0;i<3;i++){
      const zT=(t-0.4)*1.5+i*0.2;
      if(zT<0||zT>1.5)continue;
      const zX=-22+i*8+Math.sin(zT*4)*3;
      const zY=-50-zT*30;
      ctx.fillStyle=`rgba(180,220,255,${1-zT*0.7})`;
      ctx.font='bold 16px monospace';
      ctx.fillText('z',zX,zY);
    }
  }
}

function drawOsama(ctx,t){
  // White robe
  ctx.fillStyle='#e8e8e0';ctx.fillRect(-36,30,72,40);
  ctx.strokeStyle='#c8c8c0';ctx.lineWidth=.8;
  for(let i=0;i<6;i++){ctx.beginPath();ctx.moveTo(-30+i*12,30);ctx.lineTo(-30+i*12,70);ctx.stroke();}
  // Neck
  ctx.fillStyle='#a88860';ctx.fillRect(-9,18,18,14);
  // Face — olive
  ctx.fillStyle='#b89870';ctx.beginPath();ctx.ellipse(0,-2,28,32,0,0,Math.PI*2);ctx.fill();
  // TURBAN — large white
  ctx.fillStyle='#f4f4f0';
  ctx.beginPath();
  ctx.moveTo(-32,-10);
  ctx.bezierCurveTo(-40,-40,-20,-58,0,-56);
  ctx.bezierCurveTo(20,-58,40,-40,32,-10);
  ctx.bezierCurveTo(28,-12,-28,-12,-32,-10);
  ctx.fill();
  ctx.strokeStyle='#d0d0c8';ctx.lineWidth=1.2;
  ctx.beginPath();ctx.moveTo(-30,-22);ctx.bezierCurveTo(-10,-32,10,-32,30,-22);ctx.stroke();
  ctx.beginPath();ctx.moveTo(-32,-14);ctx.bezierCurveTo(-12,-22,12,-22,32,-14);ctx.stroke();
  // Eyes — serious, deep
  ctx.fillStyle='#0a0a0a';ctx.beginPath();ctx.ellipse(-9,-4,2.5,3,0,0,Math.PI*2);ctx.ellipse(9,-4,2.5,3,0,0,Math.PI*2);ctx.fill();
  // Brows — bushy thick
  ctx.fillStyle='#1a1a1a';
  ctx.fillRect(-15,-12,11,3);ctx.fillRect(4,-12,11,3);
  // Nose
  ctx.strokeStyle='#806040';ctx.lineWidth=2;
  ctx.beginPath();ctx.moveTo(0,-2);ctx.lineTo(-2,8);ctx.lineTo(3,10);ctx.stroke();
  // BEARD — long dark
  ctx.fillStyle='#1a1410';
  ctx.beginPath();
  ctx.moveTo(-22,8);
  ctx.lineTo(-26,16);
  ctx.lineTo(-22,32);
  ctx.lineTo(-12,38);
  ctx.lineTo(0,42);
  ctx.lineTo(12,38);
  ctx.lineTo(22,32);
  ctx.lineTo(26,16);
  ctx.lineTo(22,8);
  ctx.lineTo(14,14);
  ctx.lineTo(-14,14);
  ctx.closePath();
  ctx.fill();
  ctx.strokeStyle='#0a0606';ctx.lineWidth=1;
  for(let i=-5;i<=5;i++){ctx.beginPath();ctx.moveTo(i*4,16);ctx.lineTo(i*4-1,30+Math.abs(i));ctx.stroke();}
  // Mustache
  ctx.fillStyle='#1a1410';ctx.beginPath();ctx.ellipse(-6,8,8,3,0,0,Math.PI*2);ctx.ellipse(6,8,8,3,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#000';ctx.lineWidth=1.2;
  ctx.beginPath();ctx.moveTo(-3,12);ctx.lineTo(3,12);ctx.stroke();
  
  // ===== OSAMA AK-47 ANIMATION =====
  if(t>0){
    // Phase 1 (0-0.3): pull out gun (slides into view from right)
    // Phase 2 (0.3-1.0): aim and shoot with muzzle flashes
    const reveal=Math.min(1,t/0.3);
    
    // Holding hands on AK
    ctx.save();
    // Right hand on grip (back of gun)
    ctx.translate(-15,38);
    ctx.fillStyle='#e8e8e0';ctx.fillRect(-3,0,6,12); // sleeve
    ctx.fillStyle='#a88860';ctx.beginPath();ctx.arc(0,12,4,0,Math.PI*2);ctx.fill(); // hand
    ctx.restore();
    // Left hand forward (forend)
    ctx.save();
    ctx.translate(20,42);
    ctx.fillStyle='#e8e8e0';ctx.fillRect(-3,-2,6,10); // sleeve
    ctx.fillStyle='#a88860';ctx.beginPath();ctx.arc(0,-2,4,0,Math.PI*2);ctx.fill();
    ctx.restore();
    
    // AK-47 body
    ctx.save();
    ctx.translate(-15+reveal*2,38);
    // Stock (back)
    ctx.fillStyle='#5a3818';
    ctx.beginPath();
    ctx.moveTo(-8,-3);
    ctx.lineTo(-12,2);
    ctx.lineTo(-12,8);
    ctx.lineTo(-3,5);
    ctx.closePath();
    ctx.fill();
    // Receiver (main body) - dark gray
    ctx.fillStyle='#222';
    ctx.fillRect(-3,-2,30*reveal,7);
    // Magazine (curved banana)
    ctx.fillStyle='#222';
    ctx.beginPath();
    ctx.moveTo(2,5);
    ctx.lineTo(0,15);
    ctx.lineTo(8,15);
    ctx.lineTo(8,5);
    ctx.closePath();
    ctx.fill();
    // Mag detail
    ctx.strokeStyle='#444';ctx.lineWidth=.5;
    ctx.beginPath();ctx.moveTo(2,8);ctx.lineTo(8,8);ctx.stroke();
    ctx.beginPath();ctx.moveTo(2,11);ctx.lineTo(8,11);ctx.stroke();
    // Pistol grip
    ctx.fillStyle='#5a3818';
    ctx.fillRect(-3,5,5,8);
    // Barrel + front sight
    if(reveal>0.7){
      ctx.fillStyle='#222';
      ctx.fillRect(28*reveal,-1,12*reveal,3);
      // Front sight post
      ctx.fillRect(38*reveal,-4,2,4);
    }
    
    // MUZZLE FLASH (during shooting phase)
    if(t>0.3){
      const shoot=Math.sin((t-0.3)*Math.PI*16)>0; // alternating fire
      if(shoot){
        const flashSize=4+Math.random()*5;
        // Yellow burst
        ctx.fillStyle='#ffff00';
        ctx.beginPath();
        ctx.moveTo(40,0);
        ctx.lineTo(40+flashSize*2,-flashSize);
        ctx.lineTo(40+flashSize*3,0);
        ctx.lineTo(40+flashSize*2,flashSize);
        ctx.closePath();
        ctx.fill();
        // White core
        ctx.fillStyle='#ffffff';
        ctx.beginPath();
        ctx.arc(42,0,flashSize*0.7,0,Math.PI*2);
        ctx.fill();
        // Smoke ring
        ctx.fillStyle='rgba(120,120,120,.5)';
        ctx.beginPath();
        ctx.arc(45+flashSize,0,flashSize,0,Math.PI*2);
        ctx.fill();
      }
      // Bullet shells ejecting (small brass casings)
      if(Math.random()>0.6){
        ctx.fillStyle='#ffaa44';
        ctx.fillRect(0+Math.random()*5,-15-Math.random()*15,2,3);
      }
    }
    ctx.restore();
    
    // Sound effect text
    if(t>0.3){
      const bangFrame=Math.floor(t*30);
      if(bangFrame%4===0){
        ctx.fillStyle='#ff4400';
        ctx.font='bold 12px monospace';
        ctx.fillText('BANG!',30,15);
      }
    }
  }
}

function drawObama(ctx,t){
  // Suit
  ctx.fillStyle='#1a2040';ctx.fillRect(-32,30,64,40);
  ctx.fillStyle='#f0f0f0';ctx.beginPath();ctx.moveTo(-10,30);ctx.lineTo(0,42);ctx.lineTo(10,30);ctx.closePath();ctx.fill();
  ctx.fillStyle='#cc1133';ctx.beginPath();ctx.moveTo(-5,32);ctx.lineTo(5,32);ctx.lineTo(7,68);ctx.lineTo(-7,68);ctx.closePath();ctx.fill();
  // American flag pin
  ctx.fillStyle='#ff0000';ctx.fillRect(-22,42,4,2);ctx.fillStyle='#ffffff';ctx.fillRect(-22,44,4,1);ctx.fillStyle='#ff0000';ctx.fillRect(-22,45,4,1);ctx.fillStyle='#0000aa';ctx.fillRect(-22,42,2,2);
  // Neck
  ctx.fillStyle='#5a3a20';ctx.fillRect(-9,18,18,14);
  
  // FACE — narrow, longer face (more authentic Obama)
  ctx.fillStyle='#7a4f28';
  ctx.beginPath();
  // Custom face shape: longer, more angular
  ctx.moveTo(-22,-15);
  ctx.bezierCurveTo(-26,-8,-28,5,-22,18);
  ctx.bezierCurveTo(-18,28,-8,32,0,32);
  ctx.bezierCurveTo(8,32,18,28,22,18);
  ctx.bezierCurveTo(28,5,26,-8,22,-15);
  ctx.bezierCurveTo(20,-22,12,-28,0,-28);
  ctx.bezierCurveTo(-12,-28,-20,-22,-22,-15);
  ctx.closePath();
  ctx.fill();
  
  // High forehead highlight
  ctx.fillStyle='#8a5d36';
  ctx.beginPath();
  ctx.ellipse(0,-22,16,5,0,0,Math.PI*2);ctx.fill();
  
  // Cheek shadows for definition
  ctx.fillStyle='rgba(60,40,20,.18)';
  ctx.beginPath();ctx.ellipse(-15,12,4,8,0.2,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(15,12,4,8,-0.2,0,Math.PI*2);ctx.fill();
  
  // EARS — proportional, slightly sticking out
  ctx.fillStyle='#7a4f28';
  ctx.beginPath();ctx.ellipse(-25,2,5,9,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(25,2,5,9,0,0,Math.PI*2);ctx.fill();
  // Ear inner
  ctx.fillStyle='#5a3818';
  ctx.beginPath();ctx.ellipse(-25,2,2.5,5,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(25,2,2.5,5,0,0,Math.PI*2);ctx.fill();
  
  // Hair — short black, receding (realistic)
  ctx.fillStyle='#0a0808';
  ctx.beginPath();
  ctx.moveTo(-20,-15);
  ctx.bezierCurveTo(-24,-25,-14,-30,0,-30);
  ctx.bezierCurveTo(14,-30,24,-25,20,-15);
  ctx.bezierCurveTo(18,-22,8,-23,0,-23);
  ctx.bezierCurveTo(-8,-23,-18,-22,-20,-15);
  ctx.fill();
  // Gray sprinkle (his salt-and-pepper)
  ctx.fillStyle='rgba(180,180,180,.3)';
  ctx.beginPath();ctx.arc(-12,-20,1,0,Math.PI*2);ctx.arc(-6,-25,1,0,Math.PI*2);ctx.arc(8,-24,1,0,Math.PI*2);ctx.arc(14,-18,1,0,Math.PI*2);ctx.fill();
  
  // Eyes — narrow almond, wide-set
  ctx.fillStyle='#ffffff';
  ctx.beginPath();ctx.ellipse(-9,-3,4.5,2.5,0,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.ellipse(9,-3,4.5,2.5,0,0,Math.PI*2);ctx.fill();
  // Iris (dark brown)
  ctx.fillStyle='#3a2010';
  ctx.beginPath();ctx.arc(-9,-3,1.8,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(9,-3,1.8,0,Math.PI*2);ctx.fill();
  // Pupils
  ctx.fillStyle='#000';
  ctx.beginPath();ctx.arc(-9,-3,.8,0,Math.PI*2);ctx.fill();
  ctx.beginPath();ctx.arc(9,-3,.8,0,Math.PI*2);ctx.fill();
  // Eye highlights
  ctx.fillStyle='#fff';ctx.fillRect(-10,-4,1,1);ctx.fillRect(8,-4,1,1);
  // Eye lines (subtle smile lines / crow's feet)
  ctx.strokeStyle='#5a3818';ctx.lineWidth=.6;
  ctx.beginPath();ctx.moveTo(-15,-1);ctx.lineTo(-13,1);ctx.stroke();
  ctx.beginPath();ctx.moveTo(13,1);ctx.lineTo(15,-1);ctx.stroke();
  
  // Brows — thin, well-groomed
  ctx.strokeStyle='#1a1a1a';ctx.lineWidth=2;ctx.lineCap='round';
  ctx.beginPath();ctx.moveTo(-13,-9);ctx.lineTo(-5,-8);ctx.stroke();
  ctx.beginPath();ctx.moveTo(5,-8);ctx.lineTo(13,-9);ctx.stroke();
  
  // Nose — longer, narrow, defined
  ctx.fillStyle='#5a3818';
  ctx.beginPath();
  ctx.moveTo(-1.5,-2);
  ctx.lineTo(-2.5,11);
  ctx.lineTo(-2,13);
  ctx.lineTo(2,13);
  ctx.lineTo(2.5,11);
  ctx.lineTo(1.5,-2);
  ctx.closePath();
  ctx.stroke();
  // Nostril hint
  ctx.fillStyle='#3a2010';
  ctx.fillRect(-1.5,12,1,1);
  ctx.fillRect(.5,12,1,1);
  
  // SMILE — wide, signature white teeth
  ctx.fillStyle='#1a0808';ctx.beginPath();ctx.arc(0,17,10,.05,Math.PI-.05);ctx.fill();
  ctx.fillStyle='#ffffff';ctx.fillRect(-8,16,16,3);
  ctx.strokeStyle='#888';ctx.lineWidth=.5;
  for(let i=-3;i<=3;i++){ctx.beginPath();ctx.moveTo(i*3,16);ctx.lineTo(i*3,19);ctx.stroke();}
  // Lip lines
  ctx.strokeStyle='#5a3a20';ctx.lineWidth=.8;
  ctx.beginPath();ctx.arc(0,17,10,.05,Math.PI-.05);ctx.stroke();
  // Chin dimple/cleft (Obama has a slight one)
  ctx.strokeStyle='#5a3818';ctx.lineWidth=.6;
  ctx.beginPath();ctx.moveTo(0,24);ctx.lineTo(0,28);ctx.stroke();
  
  // ===== OBAMA BASKETBALL DRIBBLE ANIMATION =====
  if(t>0){
    // Ball bounces between hand and ground
    const bounceCycle=Math.abs(Math.sin(t*Math.PI*5)); // 0-1, fast bounce
    const ballY=24+bounceCycle*30; // 24 (high near hand) to 54 (low near ground)
    const handY=22; // hand stays roughly in place
    
    // Right hand (forward)
    ctx.save();
    ctx.translate(28,handY);
    ctx.fillStyle='#1a2040';ctx.fillRect(-3,0,6,12); // sleeve
    ctx.fillStyle='#7a4f28';
    ctx.beginPath();ctx.arc(0,12,5,0,Math.PI*2);ctx.fill(); // hand palm down
    // Fingers spread (palm down, dribbling)
    ctx.strokeStyle='#5a3818';ctx.lineWidth=1.2;
    for(let i=-2;i<=2;i++){
      ctx.beginPath();ctx.moveTo(i*1.2,14);ctx.lineTo(i*1.5,18);ctx.stroke();
    }
    ctx.restore();
    
    // BASKETBALL (orange with seams)
    ctx.save();
    ctx.translate(28,ballY);
    ctx.fillStyle='#dd6611';
    ctx.beginPath();ctx.arc(0,0,6,0,Math.PI*2);ctx.fill();
    // Ball seams (4 curves)
    ctx.strokeStyle='#000';ctx.lineWidth=.8;
    ctx.beginPath();ctx.arc(0,0,6,0,Math.PI*2);ctx.stroke();
    ctx.beginPath();ctx.moveTo(-6,0);ctx.lineTo(6,0);ctx.stroke();
    ctx.beginPath();ctx.moveTo(0,-6);ctx.lineTo(0,6);ctx.stroke();
    // Curve seams
    ctx.beginPath();ctx.arc(0,-3,5,0.4,Math.PI-0.4);ctx.stroke();
    ctx.beginPath();ctx.arc(0,3,5,Math.PI+0.4,Math.PI*2-0.4);ctx.stroke();
    // Highlight
    ctx.fillStyle='rgba(255,180,80,.5)';
    ctx.beginPath();ctx.arc(-2,-2,2,0,Math.PI*2);ctx.fill();
    ctx.restore();
    
    // Bounce dust effect at ground level when ball is at bottom
    if(bounceCycle>0.85){
      ctx.fillStyle='rgba(180,180,180,.4)';
      for(let i=0;i<4;i++){
        const ang=i*Math.PI/2;
        ctx.beginPath();ctx.arc(28+Math.cos(ang)*8,55,2,0,Math.PI*2);ctx.fill();
      }
    }
  }
}

//============================== TERRAIN GENERATION ==============================
let terrain={pts:[],fin:0,obstacles:[]};
function genTerrain(world,lvl){
  const w=WORLDS.find(x=>x.id===world),l=LVLS[lvl];
  const SEG=40;
  const totalLen=l.m*10+800; // 10px=1m
  const N=Math.ceil(totalLen/SEG)+5;
  terrain.pts=[];terrain.obstacles=[];
  terrain.fin=l.m*10+400;
  // Seed for repeatability
  let sd=(world.charCodeAt(0)*97+lvl*131+world.charCodeAt(1)*7)|0;
  const rnd=()=>{sd=(sd*1664525+1013904223)&0x7fffffff;return sd/0x7fffffff;};
  // Base y around half height of canvas (world Y)
  const baseY=H*.62;
  // First 600px flat (start zone)
  let y=baseY;
  for(let i=0;i<N;i++){
    const x=i*SEG;
    if(x<600){terrain.pts.push({x,y:baseY});continue;}
    if(x>terrain.fin+200){terrain.pts.push({x,y:baseY});continue;}
    // Smooth wave terrain
    const t=(x-600)/100;
    const w1=Math.sin(t*.7+sd*.001)*32*l.st;
    const w2=Math.sin(t*1.3+sd*.0007)*16*l.st;
    const w3=Math.sin(t*2.1)*8*l.st;
    y=baseY+w1+w2+w3;
    terrain.pts.push({x,y});
  }
  // Smooth slightly
  for(let i=2;i<terrain.pts.length-2;i++){
    if(terrain.pts[i].x<600||terrain.pts[i].x>terrain.fin)continue;
    terrain.pts[i].y=(terrain.pts[i-1].y+terrain.pts[i].y*2+terrain.pts[i+1].y)/4;
  }
  // === Add bumps (small hills for jumps) ===
  const safeStart=Math.max(15,Math.floor(800/SEG));
  const safeEnd=Math.floor((terrain.fin-200)/SEG);
  const placed=[];
  function space(idx,minDist=8){return placed.every(p=>Math.abs(p-idx)>minDist);}
  // RAMPS (asymmetric, clear peak)
  for(let r=0;r<l.ramps;r++){
    let tries=0;let ri;
    do{ri=safeStart+Math.floor(rnd()*(safeEnd-safeStart-5));tries++;}while(!space(ri,12)&&tries<20);
    if(tries>=20)continue;
    placed.push(ri);
    // Build a peak: bigger ramps for more dramatic jumps
    const peakH=24+l.st*15+rnd()*8;
    terrain.pts[ri].y-=peakH*.2;
    terrain.pts[ri+1].y-=peakH*.55;
    terrain.pts[ri+2].y-=peakH;     // peak
    terrain.pts[ri+3].y-=peakH*.6;
    terrain.pts[ri+4].y-=peakH*.2;
  }
  // BUMPS — bumps that smooth out the line
  for(let b=0;b<l.bumps;b++){
    let tries=0;let bi;
    do{bi=safeStart+Math.floor(rnd()*(safeEnd-safeStart-2));tries++;}while(!space(bi,6)&&tries<20);
    if(tries>=20)continue;
    placed.push(bi);
    terrain.pts[bi+1].y-=18+rnd()*8;
  }
  // === BIG MOUNTAINS ===
  // Wide tall peaks that require speed to overcome (per level: 1 from L2 onwards)
  const mountainCount=Math.max(0,LVLS.indexOf(l));// L0=0, L1=1, L2=2, L3=3, L4=4
  for(let m=0;m<mountainCount;m++){
    let tries=0;let mi;
    // Big mountains need MORE space (12 segs wide)
    do{mi=safeStart+8+Math.floor(rnd()*(safeEnd-safeStart-16));tries++;}while(!space(mi,18)&&tries<25);
    if(tries>=25)continue;
    // Reserve all 12 segs
    for(let k=-2;k<=10;k++)placed.push(mi+k);
    // Mountain profile (~12 segs wide, peak height 60-90px)
    const peakH=55+l.st*20+rnd()*15;
    // Smooth bell-curve mountain
    const segs=12;
    for(let k=0;k<segs;k++){
      const idx=mi+k;
      if(idx<0||idx>=terrain.pts.length)continue;
      // Bell curve: max at k=6
      const t=(k/(segs-1))*2-1; // -1 to 1
      const h=peakH*Math.cos(t*Math.PI*0.5)*Math.cos(t*Math.PI*0.5); // cos² bell
      terrain.pts[idx].y-=h;
    }
  }
  // === Place obstacles ===
  // GAPS — replace several segments with lower y (= falls)
  for(let g=0;g<l.gaps;g++){
    let tries=0;let gi;
    do{gi=safeStart+5+Math.floor(rnd()*(safeEnd-safeStart-15));tries++;}while(!space(gi,15)&&tries<20);
    if(tries>=20)continue;
    placed.push(gi);
    const gapW=2+Math.floor(rnd()*2); // 2-3 segments wide (80-120px)
    const startGap=terrain.pts[gi].x;
    for(let k=1;k<=gapW;k++){
      if(gi+k>=terrain.pts.length)break;
      terrain.pts[gi+k].y=H+200; // far below
    }
    terrain.obstacles.push({type:'gap',x1:startGap+SEG/2,x2:startGap+gapW*SEG+SEG/2,y:terrain.pts[gi].y});
    // Add trampoline before gap (~80px before)
    const trampX=startGap-80;
    terrain.obstacles.push({type:'tramp',x:trampX,y:terrainAt(trampX)});
  }
  // SPIKES — always preceded by trampoline (telegraphed jump)
  for(let s=0;s<l.spikes;s++){
    let tries=0;let si;
    do{si=safeStart+10+Math.floor(rnd()*(safeEnd-safeStart-15));tries++;}while(!space(si,15)&&tries<20);
    if(tries>=20)continue;
    placed.push(si);
    const x=terrain.pts[si].x;
    terrain.obstacles.push({type:'spike',x,y:terrainAt(x)});
    // Trampoline 130px before to launch over
    const trampX=x-130;
    terrain.obstacles.push({type:'tramp',x:trampX,y:terrainAt(trampX)});
  }
  // TRAMPOLINES (extras beyond the gap-related ones)
  for(let t=0;t<l.tramps;t++){
    let tries=0;let ti;
    do{ti=safeStart+Math.floor(rnd()*(safeEnd-safeStart));tries++;}while(!space(ti,15)&&tries<20);
    if(tries>=20)continue;
    placed.push(ti);
    const x=terrain.pts[ti].x;
    terrain.obstacles.push({type:'tramp',x,y:terrainAt(x)});
  }
  // FUEL CANS — strategic placement so player MUST collect to finish
  // Distance covered per fuel% at throttle = ~9px (vx ≈ 10, fuel drops 0.055/frame)
  // Each 100% fuel lasts ~1800px = 180m. For 1000m+ levels, need fuel cans!
  const fuelCansCount=Math.max(3,Math.ceil(l.m/300));
  for(let f=0;f<fuelCansCount;f++){
    let tries=0;let fi;
    do{fi=safeStart+Math.floor(rnd()*(safeEnd-safeStart));tries++;}while(!space(fi,8)&&tries<25);
    if(tries>=25)continue;
    placed.push(fi);
    const x=terrain.pts[fi].x;
    const ty=terrainAt(x);
    if(ty>H+50)continue;
    terrain.obstacles.push({type:'fuel',x,y:ty-26,collected:false,amount:35+rnd()*15});
  }
  terrain.coins=[];
  for(let i=safeStart;i<safeEnd;i+=4){
    if(!space(i,2))continue; // skip near obstacles
    const x=terrain.pts[i].x;
    const ty=terrainAt(x);
    if(ty>H+50)continue; // skip over gaps
    terrain.coins.push({x,y:ty-32,got:0});
  }
  // Coin trails over each ramp peak
  for(const p of placed){
    if(terrain.pts[p+2]&&terrain.pts[p+2].y<terrain.pts[p].y-15){ // a ramp peak
      const px=terrain.pts[p+2].x;
      for(let dx=-30;dx<=30;dx+=20){
        terrain.coins.push({x:px+dx,y:terrain.pts[p+2].y-50-Math.abs(dx)*.3,got:0,bonus:1});
      }
    }
  }
}

// Terrain Y at world X (linear interp between segments)
function terrainAt(x){
  if(terrain.pts.length===0)return H*.62;
  if(x<=terrain.pts[0].x)return terrain.pts[0].y;
  if(x>=terrain.pts[terrain.pts.length-1].x)return terrain.pts[terrain.pts.length-1].y;
  // binary search
  let lo=0,hi=terrain.pts.length-1;
  while(hi-lo>1){const m=(lo+hi)>>1;if(terrain.pts[m].x<=x)lo=m;else hi=m;}
  const a=terrain.pts[lo],b=terrain.pts[hi];
  const t=(x-a.x)/(b.x-a.x);
  return a.y+(b.y-a.y)*t;
}

//============================== CAR — kinematic physics (HCR-style) ==============================
const CAR={
  x:0,y:0,    // chassis center (world coords)
  vx:0,vy:0,  // velocity
  angle:0,va:0, // rotation, angular velocity
  airborne:false,
  airTime:0,    // frames in air
  airSpinStart:0, // starting angle when becoming airborne
  fuel:100,nitro:100,coins:0,flips:0,maxAir:0,
  dead:false,deadReason:'',deathT:0,
  done:false,
  wheelSpinR:0,wheelSpinF:0, // visual wheel rotation
  tipBias:0, // dynamic tilt offset from slope (wheelie/dive effect)
  lastVx:0,gForce:0, // G-force for driver inertia animation
  // Head decapitation state (when crashing upside down)
  headDetached:false,
  headX:0,headY:0,headVx:0,headVy:0,headAng:0,headVa:0,
  bloodParts:[],
};
const WHEELBASE=66;     // wider wheelbase
const WHEEL_R=8;        // wheel radius - small Hill Climb proportion
const SUSP=14;          // SHORTER suspension - wheels closer to body
const ENGINE=0.38;
const REVERSE=0.20;
const MAX_SPD=10.0;
// Driver head position (local frame, relative to chassis center)
const DRIVER_X=-2;      // slightly behind center (in cabin)
const DRIVER_Y=-22;     // ABOVE the chassis - sticking out (will hit ground if upside down)
const DRIVER_R=10;      // collision radius for driver head
const FRICT=0.96;
const NITRO_BOOST=1.7;
let WORLD_G=0.45; // set per world

function initCar(){
  // Place at start: x=300, on terrain
  CAR.x=300;
  CAR.y=terrainAt(300)-SUSP-WHEEL_R;
  CAR.vx=0;CAR.vy=0;CAR.angle=0;CAR.va=0;
  CAR.airborne=false;CAR.airTime=0;
  CAR.fuel=100;CAR.nitro=100;CAR.coins=0;CAR.flips=0;CAR.maxAir=0;
  CAR.dead=false;CAR.deadReason='';CAR.deathT=0;
  CAR.done=false;CAR.wheelSpinR=0;CAR.wheelSpinF=0;
  CAR.airSpinStart=0;
  CAR.tipBias=0;
  CAR.lastVx=0;CAR.gForce=0;
  CAR.bobXFilt=0;CAR.bobYFilt=0;CAR.gOffFilt=0;CAR.tiltFilt=0;
  CAR.headDetached=false;CAR.bloodParts=[];
  CAR.headX=0;CAR.headY=0;CAR.headVx=0;CAR.headVy=0;CAR.headAng=0;CAR.headVa=0;
}

function getWheelPositions(){
  const cs=Math.cos(CAR.angle),sn=Math.sin(CAR.angle);
  const halfWB=WHEELBASE/2;
  // Ideal wheel positions (rest pose)
  const irx=CAR.x+cs*(-halfWB)-sn*SUSP;
  const iry=CAR.y+sn*(-halfWB)+cs*SUSP;
  const ifx=CAR.x+cs*(halfWB)-sn*SUSP;
  const ify=CAR.y+sn*(halfWB)+cs*SUSP;
  // ACTUAL wheel positions: if ground is closer than ideal, compress suspension
  // (wheel rides on top of ground, suspension takes the difference)
  let rx=irx,ry=iry,fx=ifx,fy=ify;
  if(!CAR.airborne){
    const groundR=terrainAt(irx);
    const groundF=terrainAt(ifx);
    // Wheel sits ON ground (top of tire = groundY - WHEEL_R + something)
    // Compress suspension: wheel position is whichever is HIGHER (smaller Y) between ideal and ground
    if(groundR<H+50&&groundR-WHEEL_R<iry)ry=groundR-WHEEL_R;
    if(groundF<H+50&&groundF-WHEEL_R<ify)fy=groundF-WHEEL_R;
  }
  return {rx,ry,fx,fy,irx,iry,ifx,ify};
}

function updateCar(){
  // === DECAPITATION ANIMATION UPDATE ===
  // Head + blood physics continue even after death
  if(CAR.headDetached){
    // Head physics: gravity + ground collision
    CAR.headVy+=WORLD_G*0.7;
    CAR.headX+=CAR.headVx;
    CAR.headY+=CAR.headVy;
    CAR.headAng+=CAR.headVa;
    CAR.headVa*=0.97;
    const headGround=terrainAt(CAR.headX);
    if(CAR.headY>headGround-6&&headGround<H+50){
      CAR.headY=headGround-6;
      CAR.headVy*=-0.35; // bounce
      CAR.headVx*=0.72; // friction
      if(Math.abs(CAR.headVy)<0.5)CAR.headVy=0;
    }
    // Blood particles physics
    for(let i=CAR.bloodParts.length-1;i>=0;i--){
      const p=CAR.bloodParts[i];
      p.vy+=WORLD_G*0.6;
      p.x+=p.vx;p.y+=p.vy;
      p.life--;
      // Stick to ground or fade
      const g=terrainAt(p.x);
      if(p.y>g-1&&g<H+50){p.y=g-1;p.vx*=0.3;p.vy=0;}
      if(p.life<=0)CAR.bloodParts.splice(i,1);
    }
  }
  
  if(CAR.dead){CAR.deathT++;return;}
  if(CAR.done)return;
  
  // === DRIVER HEAD COLLISION CHECK ===
  // If driver's head hits ground (upside-down crash), DECAPITATION animation triggers
  {
    const cs=Math.cos(CAR.angle),sn=Math.sin(CAR.angle);
    const hx=CAR.x+cs*DRIVER_X-sn*DRIVER_Y;
    const hy=CAR.y+sn*DRIVER_X+cs*DRIVER_Y;
    const groundAtHead=terrainAt(hx);
    if(groundAtHead<H+50&&hy+DRIVER_R*0.7>=groundAtHead){
      // TRIGGER DECAPITATION
      CAR.dead=true;CAR.deadReason='HEAD SMASHED';
      CAR.headDetached=true;
      // Initial head position/velocity (it flies off based on impact)
      CAR.headX=hx;CAR.headY=hy;
      CAR.headVx=CAR.vx*0.6+(Math.random()-0.5)*2;
      CAR.headVy=-Math.abs(CAR.vy)*0.4-3;
      CAR.headAng=CAR.angle;
      CAR.headVa=(Math.random()-0.5)*0.4;
      // Spawn blood particles from neck location (where head was)
      const neckX=CAR.x+cs*DRIVER_X-sn*(DRIVER_Y+8);
      const neckY=CAR.y+sn*DRIVER_X+cs*(DRIVER_Y+8);
      for(let i=0;i<24&&CAR.bloodParts.length<80;i++){
        CAR.bloodParts.push({
          x:neckX,y:neckY,
          vx:(Math.random()-0.5)*4+CAR.vx*0.3,
          vy:-Math.random()*5-1,
          life:60+Math.random()*30,
          size:2+Math.random()*3,
        });
      }
      pilotReact('onDie',true);
      cam.shake=12;
      return;
    }
  }
  // Throttle / fuel
  let throttle=0;
  if(K.R&&CAR.fuel>0)throttle=1;
  else if(K.L&&CAR.fuel>0)throttle=-.5;
  if(throttle!==0&&!CAR.airborne)CAR.fuel=Math.max(0,CAR.fuel-.055); // ~2x faster
  // No regen - must collect fuel cans to refill
  // Manual jump has priority - detect rising edge of K.U (just pressed)
  let didJump=false;
  const justTapped=(K.U&&!K._uWas);
  if(justTapped&&!CAR.airborne&&CAR.fuel>2){
    CAR.airborne=true;
    CAR.vy=-11.5;
    CAR.fuel=Math.max(0,CAR.fuel-3);
    CAR.airSpinStart=CAR.angle;
    CAR.airTime=0;
    pilotReact('onJump',true);
    didJump=true;
  }
  // Nitro: only if NOT jumping this frame, and U held continuously (not first tap)
  let nitroOn=false;
  if(!didJump&&K.U&&K._uWas&&CAR.nitro>2&&!CAR.airborne&&CAR.vx>1){nitroOn=true;CAR.nitro=Math.max(0,CAR.nitro-.6);}
  else CAR.nitro=Math.min(100,CAR.nitro+.18);
  K._uWas=K.U;

  if(!CAR.airborne){
    // === KINEMATIC GROUND-FOLLOW WITH WHEELIE/INERTIA ===
    const halfWB=WHEELBASE/2;
    const rx=CAR.x-halfWB,fx=CAR.x+halfWB;
    const ry=terrainAt(rx),fy=terrainAt(fx);
    const gapUnder=(ry>H+50||fy>H+50);
    const slopeAng=Math.atan2(fy-ry,WHEELBASE);
    
    // === WHEELIE/TIP BIAS based on throttle ===
    // Heavy gas → rear wheel pushes down, front lifts (rear-up = positive bias = NEGATIVE angle delta in our system)
    // In our coord system, +angle = nose down, -angle = nose up
    // So wheelie = -tipBias offset
    if(throttle>0&&CAR.vx>0.5){
      // Accumulate wheelie based on speed (visual only - no auto-launch)
      CAR.tipBias=Math.max(-0.30,(CAR.tipBias||0)-0.0028-CAR.vx*0.0005);
    }else if(throttle<0){
      CAR.tipBias=Math.min(0.18,(CAR.tipBias||0)+0.005);
    }else{
      CAR.tipBias=(CAR.tipBias||0)*0.93; // recovers when not throttling
    }
    
    // Angle lerp - slower at high speed = smoother rolling over bumps
    const targetAngle=slopeAng+(CAR.tipBias||0);
    const angLerp=Math.max(0.10,0.22-Math.abs(CAR.vx)*0.012);
    CAR.angle=lerpAng(CAR.angle,targetAngle,angLerp);
    
    // Y position smoothly follows wheel average - speed-adaptive lerp
    // Slower lerp at high speed = smoother ride over bumps
    const targetY=(ry+fy)/2-SUSP-WHEEL_R;
    const yLerp=Math.max(0.35,0.65-Math.abs(CAR.vx)*0.035);
    CAR.y=CAR.y*(1-yLerp)+targetY*yLerp;
    
    // Throttle physics
    if(throttle>0){
      const accel=(nitroOn?NITRO_BOOST:1)*ENGINE;
      // Wheelie reduces grip slightly (less acceleration when front wheels are off)
      const wheelieAmt=Math.max(0,-(CAR.tipBias||0));
      const gripFactor=1-Math.min(0.5,wheelieAmt*0.6);
      const maxV=MAX_SPD*(nitroOn?1.25:1);
      // Easing: stronger acceleration at low speed, gentler near top
      const speedRatio=Math.min(1,Math.abs(CAR.vx)/maxV);
      const easedAccel=accel*gripFactor*(1.15-speedRatio*0.65);
      CAR.vx=Math.min(maxV,CAR.vx+easedAccel);
    }else if(throttle<0){
      CAR.vx=Math.max(-MAX_SPD*.6,CAR.vx-REVERSE);
    }else{
      CAR.vx*=FRICT;
    }
    
    // Slope gravity: harder uphill - if not enough throttle on uphill, can roll back
    const slope=Math.atan2(fy-ry,WHEELBASE);
    if(slope>0)CAR.vx-=Math.sin(slope)*WORLD_G*.7; // gravity pulls down slope
    if(slope<0)CAR.vx-=Math.sin(slope)*WORLD_G*.4; // downhill boosts (gentler)
    
    CAR.x+=CAR.vx;
    CAR.y+=CAR.vy*.5;
    CAR.vy*=0.7;
    CAR.wheelSpinR+=CAR.vx*.06;CAR.wheelSpinF+=CAR.vx*.06;
    // === G-FORCE (acceleration tracking for driver inertia animation) ===
    const dvx=CAR.vx-CAR.lastVx;
    CAR.gForce=CAR.gForce*0.82+dvx*0.18;
    CAR.lastVx=CAR.vx;
    
    // === PEAK LAUNCH DETECTION (montagnette a punta) ===
    // Physics: when momentum carries vehicle over a sharp peak, it launches into air
    // following the tangent direction of the ramp it just climbed.
    const lookahead=18;
    const yBehind=terrainAt(CAR.x-lookahead);
    const yAhead2=terrainAt(CAR.x+lookahead);
    // Average elevation right under us
    const yNow=(ry+fy)/2;
    // We're at/past a peak if: terrain was rising AND will fall
    // (in screen coords, "rising" = behind has higher Y value = lower elevation)
    const justClimbed=yBehind>yNow+3;
    const willDescend=yAhead2>yNow+4;
    if(justClimbed&&willDescend&&CAR.vx>3){
      // The slope angle we just came up
      const slopeBefore=Math.atan2(yNow-yBehind,lookahead); // negative (rising)
      // Velocity component along the slope projects upward when slope turns over
      // vy_world = vx * sin(slopeBefore) → negative (upward)
      const launchVy=CAR.vx*Math.sin(slopeBefore);
      CAR.airborne=true;
      CAR.vy=Math.min(-1.5,launchVy*1.3); // amplify slightly + ensure upward
      CAR.va=(CAR.tipBias||0)*0.05;
      CAR.tipBias=0;
      CAR.airSpinStart=CAR.angle;
      CAR.airTime=0;
    }else{
      // === Existing detection (sharp drop ahead) ===
      const aheadY=terrainAt(CAR.x+halfWB+30);
      const aheadDrop=aheadY-fy;
      if(aheadDrop>22&&CAR.vx>4){
        CAR.airborne=true;
        CAR.vy=-Math.min(8,1.5+CAR.vx*.4);
        CAR.va=(CAR.tipBias||0)*0.05;
        CAR.tipBias=0;
        CAR.airSpinStart=CAR.angle;
        CAR.airTime=0;
      }
      if(gapUnder){
        CAR.airborne=true;
        CAR.vy=-2;
        CAR.va=(CAR.tipBias||0)*0.05;
        CAR.tipBias=0;
        CAR.airSpinStart=CAR.angle;
        CAR.airTime=0;
      }
    }
    
    // Wheelie remains visual - no auto-launch into airborne
    // ==== Manual jump handled at top of updateCar ====

    // Auto-orient: smooth chassis to ride angle (already done via lerp above)
  }else{
    // === FREE BODY ===
    CAR.airTime++;
    // HANG TIME: at apex of jump (vy between -2 and +2), reduced gravity for floaty feel
    // HANG TIME: smoothly reduce gravity near apex (vy close to 0)
    // Continuous gradient from 0.45 to 1.0 based on |vy|
    const vyAbs=Math.abs(CAR.vy);
    const gravFactor=CAR.airTime>15?(0.45+Math.min(0.55,vyAbs*0.14)):1.0;
    CAR.vy+=WORLD_G*gravFactor;
    CAR.x+=CAR.vx;
    CAR.y+=CAR.vy;
    CAR.angle+=CAR.va;
    // Air control (rotation) - much more controllable than before
    if(K.L)CAR.va-=0.0048;
    if(K.R)CAR.va+=0.0048;
    CAR.va*=0.987;
    // Lower angular velocity cap for predictable flips
    if(CAR.va>0.13)CAR.va=0.13;
    if(CAR.va<-0.13)CAR.va=-0.13;
    // G-force decays in air (no engine thrust)
    CAR.gForce*=0.88;
    CAR.lastVx=CAR.vx;
    // Track max air height
    const altitude=Math.max(0,terrainAt(CAR.x)-CAR.y-SUSP-WHEEL_R);
    if(altitude>CAR.maxAir)CAR.maxAir=altitude;
    // Wheel spin in air slows
    CAR.wheelSpinR*=0.997;CAR.wheelSpinF*=0.997;
    // ==== Detect landing ====
    const halfWB=WHEELBASE/2;
    const cs=Math.cos(CAR.angle),sn=Math.sin(CAR.angle);
    const rx=CAR.x+cs*(-halfWB)-sn*SUSP;
    const ry=CAR.y+sn*(-halfWB)+cs*SUSP;
    const fx=CAR.x+cs*(halfWB)-sn*SUSP;
    const fy=CAR.y+sn*(halfWB)+cs*SUSP;
    const groundR=terrainAt(rx),groundF=terrainAt(fx);
    const wheelR_y=ry+WHEEL_R,wheelF_y=fy+WHEEL_R;
    if(wheelR_y>=groundR||wheelF_y>=groundF){
      // Landed
      // Compute flips during this air-time
      const totalSpin=Math.abs(CAR.angle-CAR.airSpinStart);
      const flips=Math.floor(totalSpin/(Math.PI*1.85));
      // Check landing angle - only crash if FULLY upside down
      const landAngle=normalizeAng(CAR.angle);
      const slopeAng=Math.atan2(groundF-groundR,WHEELBASE);
      const angDiffSigned=normalizeAng(CAR.angle-slopeAng);
      const angDiff=Math.abs(angDiffSigned);
      const sign=Math.sign(angDiffSigned);
      
      if(Math.abs(landAngle)>Math.PI*0.85){// >153° = stuck upside down
        CAR.dead=true;CAR.deadReason='CRASHED';
        return;
      }
      
      // CLEAN LANDING (angle close to slope ±25°)
      if(angDiff<0.45){
        CAR.airborne=false;
        const targetY=(groundR+groundF)/2-SUSP-WHEEL_R;
        CAR.y=targetY;
        CAR.angle=slopeAng;
        CAR.va=0;
        CAR.vy=0;
        // Bonus for flips
        if(flips>0){
          const pts=flips*100;CAR.coins+=pts;CAR.flips+=flips;
          bonus(flips+'× FLIP! +'+pts,'#f0c',1200);
          speak('Flip! '+pickPhrase(SV.pilot,'onJump'),SV.pilot);
        }else if(CAR.airTime>20){
          pilotReact('onLand',CAR.airTime>30);
          CAR.coins+=10;
        }
      }else if(angDiff>Math.PI*0.55){
        // SEVERE CRASH (>99°) — unrecoverable, dies immediately
        CAR.dead=true;CAR.deadReason='CRASHED';
        bonus('CRASH!','#ff2200',900);
        pilotReact('onDie',true);
        cam.shake=14;
        return;
      }else{
        // ROUGH LANDING (45° < tilt < 99°) — chassis sits on ground at current angle
        // Recovery rotation speed depends on IMPACT MOMENTUM (vy/vx at landing),
        // NOT on how tilted the car is. A hard impact = more kinetic energy
        // transferred to angular momentum during recovery.
        CAR.airborne=false;
        const targetY=(groundR+groundF)/2-SUSP-WHEEL_R;
        CAR.y=targetY;
        // Capture impact magnitude BEFORE zeroing vy
        const impactE=Math.sqrt(CAR.vy*CAR.vy+CAR.vx*CAR.vx*0.4);
        CAR.vy=0;
        CAR.vx*=Math.max(0.25,1-angDiff*0.4); // friction loss
        // Recovery torque: scales with impact, NOT with tilt
        // Higher impact = more momentum = faster self-righting
        const recoverTorque=-sign*Math.min(0.055,0.008+impactE*0.005);
        CAR.va=recoverTorque;
        bonus('ROUGH LANDING!','#ff8800',700);
        cam.shake=Math.min(8,2+impactE*0.6);
        // Partial flip bonus
        if(flips>0){
          const pts=flips*50;CAR.coins+=pts;CAR.flips+=flips;
          bonus(flips+'× ROUGH FLIP! +'+pts,'#ff8800',1000);
        }
        return;
      }
      // Bonus for flips
      if(flips>0){
        const pts=flips*100;CAR.coins+=pts;CAR.flips+=flips;
        bonus(flips+'× FLIP! +'+pts,'#f0c',1200);
        speak('Flip! '+pickPhrase(SV.pilot,'onJump'),SV.pilot);
      }else if(CAR.airTime>20){
        // Smooth landing bonus
        pilotReact('onLand',CAR.airTime>30);
        CAR.coins+=10;
      }
      CAR.airTime=0;
    }
  }
  // Distance/score
  if(CAR.x>=terrain.fin&&!CAR.dead&&!CAR.done){
    CAR.done=true;
    pilotReact('onWin',true);
    finishLevel();
  }
  // Coin pickups
  let coinsCollected=0;
  for(const c of terrain.coins){
    if(c.got)continue;
    const dx=CAR.x-c.x,dy=CAR.y-c.y;
    if(dx*dx+dy*dy<32*32){
      c.got=1;
      CAR.coins+=c.bonus?5:1;
      coinsCollected++;
    }
  }
  if(coinsCollected>=3)pilotReact('onCoin',false);// occasional coin reaction
  // Obstacle collisions
  for(const o of terrain.obstacles){
    if(o.collected)continue;
    if(o.type==='spike'){
      const dx=CAR.x-o.x;
      if(Math.abs(dx)<22){
        const dy=CAR.y-(o.y-12);
        if(Math.abs(dy)<28){
          CAR.dead=true;CAR.deadReason='IMPALED';
          pilotReact('onDie',true);
          return;
        }
      }
    }else if(o.type==='tramp'){
      const dx=CAR.x-o.x;
      if(Math.abs(dx)<26&&!o.collected){
        const dy=CAR.y-(o.y-20);
        if(Math.abs(dy)<26){
          o.collected=true;
          // Big launch - higher than before for hang time
          CAR.airborne=true;
          CAR.vy=-16;
          CAR.airSpinStart=CAR.angle;
          CAR.airTime=0;
          // Add slight forward boost
          CAR.vx=Math.max(CAR.vx,5);
          bonus('BOOST!','#0f0',400);
          // Reset trampoline after 1.5s
          setTimeout(()=>{o.collected=false;},1500);
        }
      }
    }else if(o.type==='fuel'){
      const dx=CAR.x-o.x;
      if(Math.abs(dx)<24&&!o.collected){
        const dy=CAR.y-o.y;
        if(Math.abs(dy)<28){
          o.collected=true;
          CAR.fuel=Math.min(100,CAR.fuel+o.amount);
          bonus('+FUEL '+Math.floor(o.amount)+'L','#0f8',700);
        }
      }
    }
  }
  // Cap chassis Y - if falls way below, dead
  if(CAR.y>H+200){CAR.dead=true;CAR.deadReason='FELL';pilotReact('onDie',true);return;}
  // Out of fuel
  if(CAR.fuel<=0&&CAR.vx<.2&&!CAR.airborne){
    CAR.dead=true;CAR.deadReason='OUT OF FUEL';pilotReact('onDie',true);return;
  }
}

function lerpAng(a,b,t){
  // Lerp with shortest path
  let d=b-a;
  while(d>Math.PI)d-=Math.PI*2;
  while(d<-Math.PI)d+=Math.PI*2;
  return a+d*t;
}
function normalizeAng(a){
  while(a>Math.PI)a-=Math.PI*2;
  while(a<-Math.PI)a+=Math.PI*2;
  return a;
}

//============================== CAMERA ==============================
const cam={x:0,y:0,shake:0};
function updateCam(){
  // Center camera on car
  const targetX=CAR.x-W*.35;
  const targetY=CAR.y-H*.55;
  // Camera: smoother lerp + speed-based look-ahead
  cam.x+=(targetX-cam.x)*0.085;
  cam.y+=(targetY-cam.y)*0.07;
  // Don't show below terrain too much
  if(cam.shake>0)cam.shake=Math.max(0,cam.shake*0.88-0.05);
}

//============================== RENDER ==============================
let frame=0;
function render(){
  const w=WORLDS.find(x=>x.id===SV.world);
  // Sky gradient
  const sky=X.createLinearGradient(0,0,0,H);
  sky.addColorStop(0,w.sky[0]);sky.addColorStop(1,w.sky[1]);
  X.fillStyle=sky;X.fillRect(0,0,W,H);
  
  // === WORLD-SPECIFIC BACKGROUND ===
  if(w.id==='earth')drawBgEarth();
  else if(w.id==='moon')drawBgMoon();
  else if(w.id==='mars')drawBgMars();
  else if(w.id==='ocean')drawBgOcean();
  // Apply camera shake
  X.save();
  X.translate(-cam.x+(cam.shake?Math.sin(frame*.6)*cam.shake:0),-cam.y);
  // === Terrain ===
  drawTerrain(w);
  // === Coins ===
  for(const c of terrain.coins){
    if(c.got)continue;
    if(c.x<cam.x-30||c.x>cam.x+W+30)continue;
    drawCoin(c.x,c.y+Math.sin(frame*.08+c.x*.01)*3,c.bonus);
  }
  // === Obstacles ===
  for(const o of terrain.obstacles){
    if(o.x<cam.x-50||o.x>cam.x+W+50)continue;
    if(o.type==='spike')drawSpike(o.x,o.y);
    else if(o.type==='tramp')drawTramp(o.x,o.y,o.collected);
    else if(o.type==='fuel'&&!o.collected)drawFuelCan(o.x,o.y);
  }
  // === Finish line ===
  if(terrain.fin>cam.x-50&&terrain.fin<cam.x+W+50){
    drawFinish(terrain.fin,terrainAt(terrain.fin));
  }
  // === Car ===
  drawCar();
  X.restore();
  // === HUD update ===
  updateHUD();
  frame++;
}

// === RICH WORLD BACKGROUNDS ===

function drawBgEarth(){
  // SUNSET OVER A CITY: orange-red sky, sun on horizon, city silhouettes
  X.save();
  // SUN on the horizon (large glowing disc)
  const sunX=W*0.7-cam.x*0.02;
  const sunY=H*0.42;
  X.shadowBlur=30;X.shadowColor='#ffcc66';
  X.fillStyle='#ffeebb';
  X.beginPath();X.arc(sunX,sunY,28,0,Math.PI*2);X.fill();
  X.shadowBlur=0;
  // Sun halo
  const halo=X.createRadialGradient(sunX,sunY,28,sunX,sunY,90);
  halo.addColorStop(0,'rgba(255,180,80,.4)');
  halo.addColorStop(1,'rgba(255,180,80,0)');
  X.fillStyle=halo;X.fillRect(sunX-90,sunY-90,180,180);
  // Sun rays warm streak on sky
  X.fillStyle='rgba(255,150,80,.15)';
  for(let i=-3;i<=3;i++){
    X.fillRect(0,sunY+i*3,W,1);
  }
  // Birds silhouettes (V shapes)
  for(let i=0;i<4;i++){
    const bx=((i*150+frame*0.4)%W);
    const by=H*0.18+i*8+Math.sin(frame*0.03+i)*3;
    X.strokeStyle='rgba(20,5,20,.7)';X.lineWidth=1.5;
    X.beginPath();X.moveTo(bx-4,by+2);X.lineTo(bx,by);X.lineTo(bx+4,by+2);X.stroke();
  }
  // FAR PARALLAX - distant skyscrapers (silhouette against sunset)
  const px1=cam.x*0.10;
  for(let i=-2;i<14;i++){
    const bx=i*90-((px1%90+90)%90);
    const seed=(i*97+13)%100;
    const bh=50+(seed%60);
    const bw=55+(seed%25);
    X.fillStyle='rgba(30,10,40,.85)';
    X.fillRect(bx,H*.55-bh,bw,bh+80);
    // Few warm-lit windows (sunset reflection)
    const winCols=Math.floor(bw/6);
    const winRows=Math.floor(bh/7);
    for(let wc=0;wc<winCols;wc++){
      for(let wr=0;wr<winRows;wr++){
        const litRng=(seed+wc*13+wr*7)%100;
        if(litRng<25){
          const col=litRng<10?'rgba(255,180,80,.7)':'rgba(255,220,120,.6)';
          X.fillStyle=col;
          X.fillRect(bx+3+wc*6,H*.55-bh+3+wr*7,2.5,3.5);
        }
      }
    }
    if(seed%30<10){
      X.fillStyle='rgba(40,15,30,.9)';
      X.fillRect(bx+bw/2-1,H*.55-bh-12,2,12);
      X.fillStyle='#ff4444';
      X.beginPath();X.arc(bx+bw/2,H*.55-bh-14,2,0,Math.PI*2);X.fill();
    }
  }
  // MID PARALLAX - closer building cluster (darker silhouettes)
  const px2=cam.x*0.25;
  for(let i=-2;i<10;i++){
    const bx=i*140-((px2%140+140)%140);
    const seed=(i*53+27)%100;
    const bh=80+(seed%50);
    const bw=70+(seed%30);
    X.fillStyle='rgba(15,5,25,.95)';
    X.fillRect(bx,H*.68-bh,bw,bh+60);
    for(let wc=0;wc<Math.floor(bw/8);wc++){
      for(let wr=0;wr<Math.floor(bh/9);wr++){
        const litRng=(seed+wc*17+wr*11)%100;
        if(litRng<35){
          const col=litRng<15?'rgba(255,200,80,.85)':'rgba(255,140,60,.7)';
          X.fillStyle=col;X.shadowBlur=3;X.shadowColor=col;
          X.fillRect(bx+4+wc*8,H*.68-bh+4+wr*9,3.5,5);
          X.shadowBlur=0;
        }
      }
    }
  }
  // Hill silhouettes
  const px3=cam.x*0.5;
  X.fillStyle='rgba(25,10,30,.85)';
  X.beginPath();X.moveTo(0,H);
  for(let x=0;x<W+50;x+=20){
    const h=H*.75+Math.sin((x+px3)*.005)*25;
    X.lineTo(x,h);
  }
  X.lineTo(W,H);X.closePath();X.fill();
  X.restore();
}

function drawBgMoon(){
  // MOON: deep starfield, Earth visible, lunar craters silhouettes
  X.save();
  // Dense starfield (many stars in vacuum)
  for(let i=0;i<80;i++){
    const sx=((i*131+cam.x*0.01)%W+W)%W;
    const sy=(i*41)%(H*.7);
    const tw=Math.sin(frame*0.04+i*0.7)*0.5+0.5;
    const sz=(i%5===0)?2:1;
    X.fillStyle=`rgba(255,255,255,${0.3+tw*0.5})`;
    X.fillRect(sx,sy,sz,sz);
  }
  // Shooting star occasionally
  if(frame%180<30){
    const ssX=(frame*8)%W;
    const ssY=80+(frame%180)*1.5;
    X.fillStyle='rgba(255,255,255,.8)';X.fillRect(ssX,ssY,3,1);
    X.fillStyle='rgba(200,220,255,.5)';X.fillRect(ssX-6,ssY-1,6,1);
  }
  // EARTH in the sky (the iconic blue marble)
  const earthX=W*0.78-cam.x*0.005;
  const earthY=H*0.18;
  X.shadowBlur=15;X.shadowColor='#4488ff';
  X.fillStyle='#1a3a88';
  X.beginPath();X.arc(earthX,earthY,28,0,Math.PI*2);X.fill();
  X.shadowBlur=0;
  // Earth continents (random patches)
  X.fillStyle='#2a8844';
  X.beginPath();X.arc(earthX-8,earthY-5,8,0,Math.PI*2);X.fill();
  X.beginPath();X.arc(earthX+10,earthY+8,6,0,Math.PI*2);X.fill();
  X.beginPath();X.arc(earthX-4,earthY+12,5,0,Math.PI*2);X.fill();
  // Cloud streaks
  X.fillStyle='rgba(255,255,255,.4)';
  X.beginPath();X.ellipse(earthX-3,earthY-10,12,3,0.2,0,Math.PI*2);X.fill();
  X.beginPath();X.ellipse(earthX+5,earthY+15,10,2,-.2,0,Math.PI*2);X.fill();
  // Day/night terminator
  X.fillStyle='rgba(0,0,30,.45)';
  X.beginPath();X.arc(earthX,earthY,28,Math.PI*0.3,Math.PI*1.3);X.fill();
  // FAR PARALLAX - lunar mountain silhouettes
  const px1=cam.x*0.12;
  X.fillStyle='rgba(40,40,55,.7)';
  X.beginPath();X.moveTo(0,H*.7);
  for(let x=-50;x<W+100;x+=15){
    const sx=x-((px1)%30);
    const h=H*.55+Math.sin(sx*0.006)*40+Math.sin(sx*0.013)*15;
    X.lineTo(sx,h);
  }
  X.lineTo(W,H);X.lineTo(0,H);X.closePath();X.fill();
  // Crater rims on horizon
  for(let i=-1;i<8;i++){
    const cx=i*180-((cam.x*0.18%180+180)%180);
    X.fillStyle='rgba(60,60,80,.5)';
    X.beginPath();X.arc(cx,H*.6,30,Math.PI,Math.PI*2);X.fill();
    X.strokeStyle='rgba(120,140,180,.4)';X.lineWidth=1;
    X.beginPath();X.arc(cx,H*.6,30,Math.PI,Math.PI*2);X.stroke();
  }
  X.restore();
}

function drawBgMars(){
  // MARS: red dusty atmosphere, small pale sun, dust particles floating, twin moons (Phobos, Deimos)
  X.save();
  // Dust haze gradient
  const dust=X.createLinearGradient(0,0,0,H);
  dust.addColorStop(0,'rgba(80,20,5,.3)');
  dust.addColorStop(0.5,'rgba(120,40,10,.2)');
  dust.addColorStop(1,'rgba(60,15,5,.4)');
  X.fillStyle=dust;X.fillRect(0,0,W,H);
  // Pale distant sun (smaller than Earth's)
  const sunX=W*0.75-cam.x*0.003;
  const sunY=H*0.15;
  X.shadowBlur=18;X.shadowColor='#ffcc88';
  X.fillStyle='#ffeebb';
  X.beginPath();X.arc(sunX,sunY,14,0,Math.PI*2);X.fill();
  X.shadowBlur=0;
  X.fillStyle='rgba(255,200,150,.3)';
  X.beginPath();X.arc(sunX,sunY,22,0,Math.PI*2);X.fill();
  // TWIN MOONS - Phobos and Deimos (potato-shaped)
  const m1X=W*0.18-cam.x*0.006;
  const m1Y=H*0.12;
  X.fillStyle='#888';
  X.beginPath();X.ellipse(m1X,m1Y,5,4,0.3,0,Math.PI*2);X.fill();
  X.fillStyle='#666';
  X.fillRect(m1X-2,m1Y-1,1.5,1);
  // Deimos (smaller, farther)
  const m2X=W*0.45-cam.x*0.004;
  const m2Y=H*0.08;
  X.fillStyle='#999';
  X.beginPath();X.ellipse(m2X,m2Y,3,2.5,-.2,0,Math.PI*2);X.fill();
  // Dust particles floating
  for(let i=0;i<25;i++){
    const dx=((i*87+cam.x*0.15+frame*0.5)%W+W)%W;
    const dy=(i*43+Math.sin(frame*0.02+i)*8)%(H*.7);
    X.fillStyle=`rgba(${180+i%30},${60+i%20},${20+i%10},${0.3+(i%3)*0.15})`;
    X.fillRect(dx,dy,2,1);
  }
  // Dust storm horizontal streaks
  X.fillStyle='rgba(180,80,30,.12)';
  for(let i=0;i<4;i++){
    const y=H*.3+i*40+Math.sin(frame*0.01+i)*5;
    X.fillRect(0,y,W,2);
  }
  // FAR PARALLAX - red rocky mountains/spires
  const px1=cam.x*0.12;
  X.fillStyle='rgba(80,20,10,.7)';
  X.beginPath();X.moveTo(0,H);
  for(let x=-50;x<W+100;x+=12){
    const sx=x-((px1)%24);
    let h=H*.55+Math.sin(sx*0.005)*35;
    // Random sharp spires
    if(Math.floor(sx/80)%4===0)h-=20+Math.sin(sx*0.03)*15;
    X.lineTo(sx,h);
  }
  X.lineTo(W,H);X.closePath();X.fill();
  // Mid range red dunes
  const px2=cam.x*0.28;
  X.fillStyle='rgba(120,40,15,.6)';
  X.beginPath();X.moveTo(0,H);
  for(let x=0;x<W+50;x+=20){
    const h=H*.72+Math.sin((x+px2)*.006)*22;
    X.lineTo(x,h);
  }
  X.lineTo(W,H);X.closePath();X.fill();
  X.restore();
}

function drawBgOcean(){
  // OCEAN: light rays from surface, bubbles rising, seaweed swaying, fish silhouettes, coral
  X.save();
  // Light rays from surface (god-rays effect)
  for(let i=0;i<8;i++){
    const rx=((i*150+cam.x*0.05+Math.sin(frame*0.02+i)*15)%W+W)%W;
    const grad=X.createLinearGradient(rx-25,0,rx+25,H*.8);
    grad.addColorStop(0,'rgba(120,220,255,.15)');
    grad.addColorStop(1,'rgba(120,220,255,0)');
    X.fillStyle=grad;
    X.beginPath();
    X.moveTo(rx-15,0);X.lineTo(rx+15,0);
    X.lineTo(rx+40,H);X.lineTo(rx-40,H);
    X.closePath();X.fill();
  }
  // Water particle motes
  for(let i=0;i<35;i++){
    const px=((i*73+cam.x*0.08+frame*0.3)%W+W)%W;
    const py=((i*37+frame*0.5+Math.sin(frame*0.03+i)*6)%H);
    X.fillStyle=`rgba(180,240,255,${0.2+(i%3)*0.15})`;
    X.fillRect(px,py,1.5,1.5);
  }
  // BUBBLES rising
  for(let i=0;i<12;i++){
    const bx=((i*113+cam.x*0.15+Math.sin(frame*0.04+i)*8)%W+W)%W;
    const cycleT=((frame*1.5+i*40)%200)/200; // 0 to 1, rising
    const by=H-cycleT*H;
    const bs=2+i%4;
    X.fillStyle=`rgba(200,250,255,${0.4-cycleT*0.3})`;
    X.beginPath();X.arc(bx,by,bs,0,Math.PI*2);X.fill();
    X.strokeStyle=`rgba(255,255,255,${0.5-cycleT*0.4})`;X.lineWidth=.5;
    X.beginPath();X.arc(bx,by,bs,0,Math.PI*2);X.stroke();
    // Highlight
    X.fillStyle=`rgba(255,255,255,${0.6-cycleT*0.5})`;
    X.fillRect(bx-bs*.4,by-bs*.4,bs*.3,bs*.3);
  }
  // FISH silhouettes (passing by in distance)
  for(let i=0;i<3;i++){
    const fishT=(frame*0.5+i*150)%(W+200)-100;
    const fx=fishT;
    const fy=H*.3+i*60+Math.sin(frame*0.03+i)*10;
    X.fillStyle='rgba(0,150,200,.6)';
    // Body
    X.beginPath();X.ellipse(fx,fy,10,4,0,0,Math.PI*2);X.fill();
    // Tail
    X.beginPath();
    X.moveTo(fx-10,fy);X.lineTo(fx-15,fy-4);X.lineTo(fx-15,fy+4);X.closePath();
    X.fill();
    // Eye
    X.fillStyle='#fff';X.fillRect(fx+5,fy-1,1,1);
  }
  // FAR PARALLAX - coral reef silhouettes
  const px1=cam.x*0.15;
  X.fillStyle='rgba(0,60,90,.6)';
  X.beginPath();X.moveTo(0,H);
  for(let x=-50;x<W+100;x+=15){
    const sx=x-((px1)%30);
    let h=H*.65+Math.sin(sx*0.008)*25;
    if(Math.floor(sx/70)%3===0)h-=10+Math.sin(sx*0.04)*8;
    X.lineTo(sx,h);
  }
  X.lineTo(W,H);X.closePath();X.fill();
  // SEAWEED swaying on mid layer
  const px2=cam.x*0.4;
  for(let i=-2;i<12;i++){
    const sx=i*60-((px2%60+60)%60);
    const sway=Math.sin(frame*0.04+i*0.5)*4;
    X.strokeStyle='rgba(0,140,80,.7)';X.lineWidth=2;
    X.beginPath();
    X.moveTo(sx,H*.85);
    X.bezierCurveTo(sx+sway,H*.78,sx-sway,H*.72,sx+sway*.5,H*.65);
    X.stroke();
    // Leaves
    X.strokeStyle='rgba(0,180,100,.5)';X.lineWidth=1;
    X.beginPath();X.moveTo(sx+sway*.5,H*.7);X.lineTo(sx+sway+5,H*.68);X.stroke();
    X.beginPath();X.moveTo(sx-sway*.3,H*.76);X.lineTo(sx-sway-4,H*.74);X.stroke();
  }
  // Coral patches (close)
  for(let i=-1;i<8;i++){
    const cx=i*180-((cam.x*0.5%180+180)%180);
    X.fillStyle='rgba(255,100,150,.5)';X.shadowBlur=8;X.shadowColor='#ff5599';
    X.beginPath();X.arc(cx,H*.88,6,0,Math.PI*2);X.fill();
    X.beginPath();X.arc(cx+8,H*.86,4,0,Math.PI*2);X.fill();
    X.beginPath();X.arc(cx-6,H*.87,5,0,Math.PI*2);X.fill();
    X.shadowBlur=0;
  }
  X.restore();
}

function drawTerrain(world){
  // Filled ground area
  X.beginPath();
  X.moveTo(terrain.pts[0].x,terrain.pts[0].y);
  for(const p of terrain.pts)X.lineTo(p.x,p.y);
  X.lineTo(terrain.pts[terrain.pts.length-1].x,H+cam.y+200);
  X.lineTo(terrain.pts[0].x,H+cam.y+200);
  X.closePath();
  const grad=X.createLinearGradient(0,H*.5,0,H+cam.y);
  grad.addColorStop(0,world.ground[0]);grad.addColorStop(1,world.ground[1]);
  X.fillStyle=grad;X.fill();
  // Top neon line
  X.strokeStyle=world.line;
  X.lineWidth=2.5;
  X.shadowBlur=12;X.shadowColor=world.line;
  X.beginPath();
  for(let i=0;i<terrain.pts.length;i++){
    const p=terrain.pts[i];
    if(p.y>H+cam.y+100)continue; // skip gap segments
    if(i===0)X.moveTo(p.x,p.y);
    else{
      const prev=terrain.pts[i-1];
      if(prev.y>H+cam.y+100)X.moveTo(p.x,p.y);
      else X.lineTo(p.x,p.y);
    }
  }
  X.stroke();
  X.shadowBlur=0;
  // Grid lines below
  X.strokeStyle='rgba(255,255,255,.04)';X.lineWidth=1;
  for(let i=0;i<10;i++){const yy=H*.7+i*30+cam.y;
    if(yy>cam.y&&yy<cam.y+H){X.beginPath();X.moveTo(cam.x,yy);X.lineTo(cam.x+W,yy);X.stroke();}
  }
}

function drawCoin(x,y,isBonus){
  X.save();X.translate(x,y);
  const r=isBonus?9:7;
  const pulse=1+Math.sin(frame*.18)*.1;
  X.scale(pulse,1);
  X.shadowBlur=12;X.shadowColor=isBonus?'#ff0':'#ffaa00';
  X.fillStyle=isBonus?'#ffff00':'#ffaa22';
  X.beginPath();X.arc(0,0,r,0,Math.PI*2);X.fill();
  X.fillStyle=isBonus?'#fff588':'#ffdd66';
  X.beginPath();X.arc(0,-r*.3,r*.4,0,Math.PI*2);X.fill();
  X.restore();
}

function drawSpike(x,y){
  X.save();X.translate(x,y);
  X.shadowBlur=10;X.shadowColor='#ff0044';
  X.fillStyle='#ff0044';
  // 3 spikes
  for(let i=-1;i<=1;i++){
    X.beginPath();
    X.moveTo(i*8-5,0);X.lineTo(i*8,-22);X.lineTo(i*8+5,0);
    X.closePath();X.fill();
  }
  X.shadowBlur=0;
  X.strokeStyle='#ffaaaa';X.lineWidth=1;
  for(let i=-1;i<=1;i++){
    X.beginPath();X.moveTo(i*8,-22);X.lineTo(i*8,0);X.stroke();
  }
  X.restore();
}

function drawTramp(x,y,used){
  X.save();X.translate(x,y);
  // Base
  X.fillStyle='#222';X.fillRect(-22,-4,44,8);
  // Spring
  X.strokeStyle='#888';X.lineWidth=2;
  X.beginPath();
  for(let i=-15;i<=15;i+=5){X.moveTo(i,-4);X.lineTo(i+2,-12);X.lineTo(i+4,-4);}
  X.stroke();
  // Top pad — green=ready, gray=used
  X.shadowBlur=used?0:14;X.shadowColor='#00ff00';
  X.fillStyle=used?'#444':'#00ff00';
  X.fillRect(-20,-22,40,4);
  X.fillStyle=used?'#666':'#88ff88';
  X.fillRect(-20,-22,40,1);
  X.restore();
}

function drawFuelCan(x,y){
  X.save();X.translate(x,y);
  // Pulsing glow
  const pulse=0.6+Math.sin(frame*0.1)*0.4;
  X.shadowBlur=14*pulse;X.shadowColor='#00ff66';
  // Bobbing animation
  const bob=Math.sin(frame*0.05+x*0.01)*2;
  X.translate(0,bob);
  // Body (red jerrycan)
  X.fillStyle='#cc1818';
  X.fillRect(-10,-15,20,20);
  // Highlight
  X.fillStyle='#ee3333';
  X.fillRect(-9,-14,4,18);
  // Cap
  X.fillStyle='#222';
  X.fillRect(-3,-19,6,4);
  X.fillStyle='#888';
  X.fillRect(-2,-19,4,1);
  // Handle (top)
  X.strokeStyle='#222';X.lineWidth=2;
  X.beginPath();X.moveTo(-7,-15);X.lineTo(-7,-20);X.lineTo(0,-20);X.stroke();
  // "F" label
  X.fillStyle='#ffff00';X.shadowBlur=4;X.shadowColor='#ffff00';
  X.font='bold 10px monospace';
  X.fillText('F',-4,-3);
  X.shadowBlur=0;
  // Outline
  X.strokeStyle='#660000';X.lineWidth=1;
  X.strokeRect(-10,-15,20,20);
  X.restore();
}

function drawFinish(x,y){
  X.save();
  // Pole
  X.shadowBlur=15;X.shadowColor='#ffff00';
  X.fillStyle='#ffff00';X.fillRect(x-1,y-100,2,100);
  X.shadowBlur=0;
  // Checkered flag
  X.fillStyle='#fff';X.fillRect(x,y-100,30,18);
  X.fillStyle='#000';
  for(let i=0;i<5;i++)for(let j=0;j<3;j++){
    if((i+j)%2===0)X.fillRect(x+i*6,y-100+j*6,6,6);
  }
  // FINISH text
  X.fillStyle='#ffff00';X.font='bold 12px sans-serif';X.textAlign='center';
  X.fillText('FINISH',x,y-110);
  X.restore();
}

function drawCar(){
  const {rx,ry,fx,fy}=getWheelPositions();
  X.save();
  // Bigger shadow
  X.fillStyle='rgba(0,0,0,.5)';
  X.beginPath();X.ellipse(CAR.x,Math.min(terrainAt(CAR.x)+3,H+cam.y+10),48,6,0,0,Math.PI*2);X.fill();
  X.translate(CAR.x,CAR.y);
  X.rotate(CAR.angle);
  
  // ======= FERRARI CABRIOLET BODY (Rosso Corsa) - LARGER =======
  X.shadowBlur=22;X.shadowColor='#ff2200';
  
  // Lower chassis (dark red base, full underbody)
  X.fillStyle='#7a0000';
  X.beginPath();
  X.moveTo(-40,14);
  X.lineTo(-42,4);
  X.lineTo(-40,2);
  X.lineTo(40,2);
  X.lineTo(42,7);
  X.lineTo(40,14);
  X.closePath();
  X.fill();
  
  // Main body — wide cabriolet, low and sporty
  X.fillStyle='#cc0000';
  X.beginPath();
  X.moveTo(-40,2);          // rear bottom
  X.lineTo(-42,-4);         // rear corner
  X.lineTo(-36,-12);        // rear deck (raised)
  X.lineTo(-26,-14);        // rear deck top
  X.lineTo(-22,-12);        // rear seat back
  X.lineTo(-16,-10);        // cabin floor edge (rear)
  X.lineTo(-8,-10);         // (open cabin - flat floor)
  X.lineTo(8,-10);          // (cabin floor front edge)
  X.lineTo(14,-10);
  X.lineTo(20,-12);         // dashboard rise
  X.lineTo(28,-10);         // hood top
  X.lineTo(38,-6);          // hood front
  X.lineTo(42,0);           // front bumper
  X.lineTo(40,2);
  X.closePath();
  X.fill();
  
  // Body glossy highlight (sun reflection along top)
  X.shadowBlur=0;
  X.fillStyle='#ee2222';
  X.fillRect(-36,-13,12,2); // rear deck shine
  X.fillRect(20,-11,18,2);  // hood shine
  
  // Hood detail crease (Ferrari signature long hood line)
  X.strokeStyle='#660000';X.lineWidth=1;
  X.beginPath();X.moveTo(20,-12);X.lineTo(38,-6);X.stroke();
  
  // ======= COCKPIT (open cabriolet - shows driver) =======
  // Dashboard (front of cockpit)
  X.fillStyle='#1a1a24';
  X.beginPath();
  X.moveTo(8,-10);
  X.lineTo(14,-10);
  X.lineTo(18,-6);
  X.lineTo(8,-6);
  X.closePath();
  X.fill();
  // Steering wheel (small)
  X.fillStyle='#000';
  X.beginPath();X.arc(13,-8,2.5,0,Math.PI*2);X.fill();
  X.strokeStyle='#444';X.lineWidth=.6;
  X.beginPath();X.arc(13,-8,2.5,0,Math.PI*2);X.stroke();
  
  // Seat back (visible behind driver in open cabin)
  X.fillStyle='#1a0808';
  X.beginPath();
  X.moveTo(-20,-22);
  X.lineTo(-12,-22);
  X.lineTo(-8,-10);
  X.lineTo(-20,-10);
  X.closePath();
  X.fill();
  // Seat highlight
  X.fillStyle='#3a1010';
  X.fillRect(-19,-20,7,2);
  
  // Tiny windshield (small frame in front of driver)
  X.fillStyle='rgba(120,200,240,.4)';
  X.beginPath();
  X.moveTo(8,-10);
  X.lineTo(8,-18);
  X.lineTo(18,-12);
  X.lineTo(14,-10);
  X.closePath();
  X.fill();
  X.strokeStyle='#666';X.lineWidth=.8;
  X.beginPath();
  X.moveTo(8,-10);X.lineTo(8,-18);X.lineTo(18,-12);
  X.stroke();
  
  // ======= DRIVER (BIG, recognizable, oscillates) =======
  if(!CAR.headDetached)drawDriverHead(DRIVER_X,DRIVER_Y);
  
  // ======= SIDE INTAKE (Ferrari signature) =======
  X.fillStyle='#0a0a0a';
  X.beginPath();
  X.moveTo(-18,-3);
  X.lineTo(-4,-5);
  X.lineTo(-2,-1);
  X.lineTo(-16,1);
  X.closePath();
  X.fill();
  X.strokeStyle='#444';X.lineWidth=.5;
  for(let i=0;i<3;i++){
    X.beginPath();
    X.moveTo(-16+i*4,-2.5);X.lineTo(-6+i*4,-4);
    X.stroke();
  }
  
  // ======= SIDE STRIPE + LOWER SKIRT =======
  X.fillStyle='#000';
  X.fillRect(-38,4,76,1.5);
  X.fillStyle='#440000';
  X.fillRect(-40,8,80,4);
  
  // ======= HEADLIGHTS =======
  X.shadowBlur=12;X.shadowColor='#ffffaa';
  X.fillStyle='#ffffaa';
  X.beginPath();
  X.moveTo(34,-6);X.lineTo(42,-1);X.lineTo(38,2);X.closePath();
  X.fill();
  X.fillStyle='#ffffff';
  X.beginPath();X.arc(38,-2,1.3,0,Math.PI*2);X.fill();
  
  // ======= REAR LIGHTS (twin) =======
  X.shadowBlur=12;X.shadowColor='#ff0044';
  X.fillStyle='#ff2244';
  X.beginPath();X.arc(-40,-4,2.5,0,Math.PI*2);X.fill();
  X.beginPath();X.arc(-40,1,2.5,0,Math.PI*2);X.fill();
  X.fillStyle='#ff8888';
  X.beginPath();X.arc(-40,-4,1.2,0,Math.PI*2);X.fill();
  X.beginPath();X.arc(-40,1,1.2,0,Math.PI*2);X.fill();
  
  // ======= REAR SPOILER =======
  X.shadowBlur=4;X.shadowColor='#ff2200';
  X.fillStyle='#0a0a0a';
  X.fillRect(-42,-15,11,2);
  X.fillStyle='#222';
  X.fillRect(-42,-15,11,.6);
  X.fillStyle='#0a0a0a';
  X.fillRect(-38,-13,1,3);
  X.fillRect(-32,-13,1,3);
  
  // ======= ROLL BAR (cabriolet safety hoop behind seat) =======
  X.shadowBlur=0;
  X.fillStyle='#222';
  X.fillRect(-22,-26,2,16);
  X.fillRect(-12,-26,2,16);
  X.fillStyle='#666';
  X.fillRect(-23,-26,12,2);
  
  // ======= FERRARI BADGE on rear deck =======
  X.fillStyle='#ffdd00';
  X.beginPath();
  X.moveTo(-32,-8);X.lineTo(-26,-8);X.lineTo(-25,-4);X.lineTo(-29,-2);X.lineTo(-33,-4);
  X.closePath();
  X.fill();
  X.strokeStyle='#000';X.lineWidth=.4;X.stroke();
  // Tiny horse mark
  X.fillStyle='#000';
  X.fillRect(-30,-7,1.5,2);
  X.fillRect(-29,-5,1,1.5);
  
  // ======= EXHAUST PIPES (twin chrome) =======
  X.fillStyle='#666';
  X.fillRect(-46,4,6,3);
  X.fillRect(-46,8,6,3);
  X.fillStyle='#222';
  X.fillRect(-46.5,4.5,1.5,2);
  X.fillRect(-46.5,8.5,1.5,2);
  X.fillStyle='#aaa';
  X.fillRect(-46,4,6,.6);
  X.fillRect(-46,8,6,.6);
  
  // ======= NITRO FLAME =======
  if(K.U&&CAR.nitro>2&&CAR.vx>1&&!CAR.airborne&&K._uWas){
    X.shadowBlur=24;X.shadowColor='#ff6600';
    X.fillStyle='#ff8800';
    X.beginPath();
    X.moveTo(-46,4);X.lineTo(-62-Math.random()*12,2+Math.random()*10);X.lineTo(-46,12);
    X.closePath();X.fill();
    X.fillStyle='#ffcc00';
    X.beginPath();
    X.moveTo(-46,5);X.lineTo(-56,7);X.lineTo(-46,11);
    X.closePath();X.fill();
    X.fillStyle='#ffff88';
    X.beginPath();
    X.moveTo(-46,7);X.lineTo(-50,8);X.lineTo(-46,9);
    X.closePath();X.fill();
  }
  X.restore();
  
  // ===== Suspensions + Wheels =====
  drawSuspension(CAR.x,CAR.y,CAR.angle,rx,ry,fx,fy);
  drawWheel(rx,ry,CAR.wheelSpinR);
  drawWheel(fx,fy,CAR.wheelSpinF);
  
  // ===== DECAPITATION (head flying + blood) =====
  if(CAR.headDetached)drawDecapitation();
}

function drawDecapitation(){
  // Blood particles (drawn first, behind head)
  for(const p of CAR.bloodParts){
    const alpha=Math.min(1,p.life/40);
    X.fillStyle=`rgba(${160+Math.random()*40},${10+Math.random()*20},20,${alpha})`;
    X.beginPath();X.arc(p.x,p.y,p.size,0,Math.PI*2);X.fill();
    // Drip trail effect
    if(p.life>30&&Math.abs(p.vy)>1){
      X.fillStyle=`rgba(120,5,10,${alpha*0.5})`;
      X.beginPath();X.arc(p.x-p.vx*0.5,p.y-p.vy*0.5,p.size*0.7,0,Math.PI*2);X.fill();
    }
  }
  // Neck stump spurt - continuous blood from neck while detached
  if(CAR.deathT<60){
    const cs=Math.cos(CAR.angle),sn=Math.sin(CAR.angle);
    const neckX=CAR.x+cs*DRIVER_X-sn*(DRIVER_Y+8);
    const neckY=CAR.y+sn*DRIVER_X+cs*(DRIVER_Y+8);
    // Spawn fresh blood from neck
    if(CAR.deathT%3===0&&CAR.bloodParts.length<80){
      CAR.bloodParts.push({
        x:neckX+Math.random()*2-1,y:neckY,
        vx:(Math.random()-0.5)*3,
        vy:-Math.random()*4-2,
        life:50+Math.random()*20,
        size:2+Math.random()*2.5,
      });
    }
    // Visible "fountain" of blood around neck
    X.fillStyle='rgba(200,20,20,.7)';
    X.beginPath();X.arc(neckX,neckY,4,0,Math.PI*2);X.fill();
    X.fillStyle='rgba(160,10,15,.8)';
    X.beginPath();X.arc(neckX,neckY+2,3,0,Math.PI*2);X.fill();
  }
  // Flying head (drawn last on top)
  X.save();
  X.translate(CAR.headX,CAR.headY);
  X.rotate(CAR.headAng);
  X.scale(2.0,2.0);
  // Draw head specific to pilot (small portrait)
  drawDetachedHead();
  X.restore();
}

function drawDetachedHead(){
  // Generic head shape with pilot characteristics
  // Bloody neck stump at bottom (visible since head is detached)
  X.fillStyle='#aa1010';
  X.beginPath();X.ellipse(0,5,4,2,0,0,Math.PI*2);X.fill();
  X.fillStyle='#660808';
  X.beginPath();X.ellipse(0,6,3,1,0,0,Math.PI*2);X.fill();
  // Drips from neck
  X.fillStyle='#cc1414';
  X.fillRect(-2,6,1,2);X.fillRect(1,6,1,3);
  
  if(SV.pilot==='trump'){
    X.fillStyle='#f4a060';X.beginPath();X.arc(0,-2,7,0,Math.PI*2);X.fill();
    X.fillStyle='#ffd040';
    X.beginPath();X.ellipse(0,-7,7,4,0,0,Math.PI*2);X.fill();
    X.fillStyle='#000';X.fillRect(-3,-3,1.2,1);X.fillRect(2,-3,1.2,1);
    X.fillStyle='#aa3030';X.beginPath();X.ellipse(0,2,2.5,1,0,0,Math.PI*2);X.fill();
  }else if(SV.pilot==='kim'){
    X.fillStyle='#f4d8a8';X.beginPath();X.ellipse(0,-2,8,7,0,0,Math.PI*2);X.fill();
    X.fillStyle='#0a0a0a';X.fillRect(-5,-9,10,4);
    X.strokeStyle='#000';X.lineWidth=1.2;
    X.beginPath();X.moveTo(-4,-3);X.lineTo(-1.5,-3);X.moveTo(1.5,-3);X.lineTo(4,-3);X.stroke();
  }else if(SV.pilot==='biden'){
    X.fillStyle='#e8c8a8';X.beginPath();X.arc(0,-2,7,0,Math.PI*2);X.fill();
    X.fillStyle='#ffffff';X.beginPath();X.ellipse(0,-7,7,3,0,0,Math.PI*2);X.fill();
    X.fillStyle='#0a0a0a';
    X.beginPath();X.ellipse(-3,-2,3,2.5,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(3,-2,3,2.5,0,0,Math.PI*2);X.fill();
  }else if(SV.pilot==='osama'){
    X.fillStyle='#b89870';X.beginPath();X.arc(0,-2,7,0,Math.PI*2);X.fill();
    X.fillStyle='#f4f4f0';X.beginPath();X.ellipse(0,-9,9,5,0,0,Math.PI*2);X.fill();
    X.fillStyle='#1a1410';
    X.beginPath();X.moveTo(-5,1);X.lineTo(0,5);X.lineTo(5,1);X.lineTo(3,-1);X.lineTo(-3,-1);X.fill();
    X.fillStyle='#000';X.fillRect(-3,-3,1.2,1.2);X.fillRect(2,-3,1.2,1.2);
  }else if(SV.pilot==='obama'){
    X.fillStyle='#7a4f28';X.beginPath();X.ellipse(0,-2,7,8,0,0,Math.PI*2);X.fill();
    X.fillStyle='#7a4f28';
    X.beginPath();X.ellipse(-7,-1,2,3,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(7,-1,2,3,0,0,Math.PI*2);X.fill();
    X.fillStyle='#0a0808';
    X.beginPath();X.ellipse(0,-6,7,3,0,0,Math.PI*2);X.fill();
    X.fillStyle='#fff';X.beginPath();X.ellipse(-2.5,-2,1.3,.8,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(2.5,-2,1.3,.8,0,0,Math.PI*2);X.fill();
  }
}

function drawSuspension(cx,cy,ang,rx,ry,fx,fy){
  X.save();
  X.shadowBlur=0;
  const cs=Math.cos(ang),sn=Math.sin(ang);
  const halfWB=WHEELBASE/2;
  // Chassis attachment points (just below body bottom edge)
  const bodyBottom=10; // local y where suspension attaches to body
  const raX=cx+cs*(-halfWB)-sn*bodyBottom;
  const raY=cy+sn*(-halfWB)+cs*bodyBottom;
  const faX=cx+cs*halfWB-sn*bodyBottom;
  const faY=cy+sn*halfWB+cs*bodyBottom;
  
  // Draw each suspension as a coil spring
  drawCoilSpring(raX,raY,rx,ry);
  drawCoilSpring(faX,faY,fx,fy);
  X.restore();
}

function drawCoilSpring(x1,y1,x2,y2){
  const dx=x2-x1,dy=y2-y1;
  const len=Math.sqrt(dx*dx+dy*dy);
  if(len<1)return;
  const nx=dx/len,ny=dy/len; // unit dir
  // Perpendicular
  const px=-ny,py=nx;
  // Number of coils based on length (more compressed = denser coils)
  const coils=Math.max(4,Math.floor(len/3.5));
  
  X.save();
  // Outer dark axle behind spring
  X.strokeStyle='#1a1a1a';X.lineWidth=3;
  X.beginPath();X.moveTo(x1,y1);X.lineTo(x2,y2);X.stroke();
  
  // Coil spring (zigzag perpendicular to axle)
  X.strokeStyle='#888';X.lineWidth=1.5;
  X.beginPath();
  X.moveTo(x1,y1);
  const amp=2.5; // coil amplitude
  for(let i=1;i<=coils;i++){
    const t=i/coils;
    const cx=x1+dx*t;
    const cy=y1+dy*t;
    const off=(i%2?1:-1)*amp;
    X.lineTo(cx+px*off,cy+py*off);
  }
  X.lineTo(x2,y2);
  X.stroke();
  
  // Highlight on coils (chrome look)
  X.strokeStyle='#ccc';X.lineWidth=.6;
  X.beginPath();
  X.moveTo(x1+px*0.5,y1+py*0.5);
  for(let i=1;i<=coils;i++){
    const t=i/coils;
    const cx=x1+dx*t;
    const cy=y1+dy*t;
    const off=(i%2?1:-1)*amp*0.7;
    X.lineTo(cx+px*off+px*0.5,cy+py*off+py*0.5);
  }
  X.stroke();
  
  // End mounts (small boxes at chassis and wheel attachment)
  X.fillStyle='#444';
  X.fillRect(x1-2,y1-2,4,4);
  X.fillStyle='#222';
  X.fillRect(x2-2,y2-2,4,4);
  X.restore();
}

function drawWheel(x,y,spin){
  X.save();
  X.translate(x,y);
  X.rotate(spin);
  // Tire (black with red glow Ferrari style)
  X.shadowBlur=10;X.shadowColor='#ff2200';
  X.fillStyle='#0a0a0a';
  X.beginPath();X.arc(0,0,WHEEL_R,0,Math.PI*2);X.fill();
  // Rim outer (silver)
  X.shadowBlur=0;
  X.fillStyle='#888';
  X.beginPath();X.arc(0,0,WHEEL_R-3,0,Math.PI*2);X.fill();
  // Brake disc visible (red caliper - Ferrari signature)
  X.fillStyle='#cc0000';
  X.beginPath();X.arc(0,0,WHEEL_R-5,0,Math.PI*2);X.fill();
  // Spokes (5 Y-shape racing wheels)
  X.strokeStyle='#222';X.lineWidth=2;
  for(let i=0;i<5;i++){
    X.save();X.rotate(i*Math.PI*2/5);
    X.beginPath();X.moveTo(0,-2);X.lineTo(0,-WHEEL_R+3);X.stroke();
    X.restore();
  }
  // Center cap (yellow Ferrari logo)
  X.fillStyle='#ffdd00';
  X.beginPath();X.arc(0,0,3,0,Math.PI*2);X.fill();
  X.fillStyle='#000';
  X.fillRect(-1,-1,2,2);
  X.restore();
}

function drawDriverHead(cx,cy){
  X.save();
  X.translate(cx,cy);
  // FILTERED OSCILLATION: low-pass filter on bob signals = smoother motion
  // Initialize filters lazily on CAR
  if(CAR.bobXFilt===undefined){CAR.bobXFilt=0;CAR.bobYFilt=0;CAR.gOffFilt=0;CAR.tiltFilt=0;}
  const bobXTarget=CAR.va*8;
  const bobYTarget=-CAR.vy*0.3;
  const gOffTarget=-CAR.gForce*9;
  const tiltTarget=-CAR.va*0.5-CAR.gForce*0.12;
  CAR.bobXFilt=CAR.bobXFilt*0.78+bobXTarget*0.22;
  CAR.bobYFilt=CAR.bobYFilt*0.78+bobYTarget*0.22;
  CAR.gOffFilt=CAR.gOffFilt*0.82+gOffTarget*0.18;
  CAR.tiltFilt=CAR.tiltFilt*0.85+tiltTarget*0.15;
  X.translate(CAR.bobXFilt+CAR.gOffFilt,CAR.bobYFilt);
  X.rotate(CAR.tiltFilt);
  // Air drag effect
  const wind=Math.min(1,CAR.vx/MAX_SPD);
  // SCALE 2.0 — much bigger character
  X.scale(2.0,2.0);
  
  if(SV.pilot==='trump'){
    // Body/torso (visible above seat back, blue suit)
    X.fillStyle='#1a2848';
    X.fillRect(-5,4,10,8);
    // Red tie visible
    X.fillStyle='#dd0033';
    X.fillRect(-1.5,4,3,7);
    // White collar
    X.fillStyle='#fff';
    X.fillRect(-3,3,6,2);
    // LONG NECK (taller - emphasizes face)
    X.fillStyle='#e89968';
    X.fillRect(-2.5,-1,5,6);
    // Neck shadow (gives depth)
    X.fillStyle='#c87040';
    X.fillRect(-2.5,3,5,1);
    // FACE - large & orange
    X.fillStyle='#f4a060';
    X.beginPath();X.arc(0,-6,7,0,Math.PI*2);X.fill();
    // Forehead highlight
    X.fillStyle='#f8b078';
    X.beginPath();X.ellipse(0,-9,5,2,0,0,Math.PI*2);X.fill();
    // Tan line below eyes (his signature raccoon)
    X.fillStyle='#fce0c0';
    X.beginPath();X.ellipse(-2.5,-6,2.2,1.5,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(2.5,-6,2.2,1.5,0,0,Math.PI*2);X.fill();
    // Pompadour - YELLOW iconic (windswept back)
    X.fillStyle='#ffd040';
    X.beginPath();
    X.moveTo(-7,-10);
    X.bezierCurveTo(-9-wind*3,-16,-2-wind*3,-18,4-wind*2,-16);
    X.bezierCurveTo(8-wind,-14,8,-10,4,-9);
    X.bezierCurveTo(0,-10,-4,-10,-7,-10);
    X.fill();
    // Hair shine streak
    X.strokeStyle='#ffea80';X.lineWidth=.7;
    X.beginPath();X.moveTo(-4-wind*2,-14);X.bezierCurveTo(-1,-16,3,-16,5-wind,-12);X.stroke();
    // Hair root line (dark)
    X.strokeStyle='#cc8800';X.lineWidth=.5;
    X.beginPath();X.moveTo(-6,-10);X.bezierCurveTo(-2,-11,2,-11,6,-10);X.stroke();
    // Eyes - small intense
    X.fillStyle='#000';
    X.fillRect(-3,-7,1.2,1);
    X.fillRect(2,-7,1.2,1);
    // Eye glints
    X.fillStyle='#fff';
    X.fillRect(-2.8,-7,.4,.4);
    X.fillRect(2.2,-7,.4,.4);
    // Brows - bushy angled
    X.strokeStyle='#cc7020';X.lineWidth=1;X.lineCap='round';
    X.beginPath();X.moveTo(-4,-8.5);X.lineTo(-1.5,-8);X.stroke();
    X.beginPath();X.moveTo(1.5,-8);X.lineTo(4,-8.5);X.stroke();
    // Nose
    X.strokeStyle='#c87040';X.lineWidth=.8;
    X.beginPath();X.moveTo(0,-5);X.lineTo(-.5,-3);X.lineTo(.5,-2.5);X.stroke();
    // Mouth pursed (small U-shape)
    X.fillStyle='#aa3030';
    X.beginPath();X.ellipse(0,-2,2.5,1,0,0,Math.PI*2);X.fill();
    X.strokeStyle='#660000';X.lineWidth=.5;
    X.beginPath();X.moveTo(-2,-2);X.lineTo(2,-2);X.stroke();
    // Chin double (subtle)
    X.fillStyle='#e89058';
    X.beginPath();X.ellipse(0,1,3,1,0,0,Math.PI*2);X.fill();
    
  }else if(SV.pilot==='kim'){
    // Olive military uniform
    X.fillStyle='#3a4828';
    X.fillRect(-6,4,12,8);
    // Gold buttons
    X.fillStyle='#ffcc00';
    X.fillRect(-1,5,1.5,1.5);
    X.fillRect(-1,8,1.5,1.5);
    // Red collar trim
    X.fillStyle='#882020';
    X.fillRect(-6,4,12,1);
    // Epaulets (gold rank)
    X.fillStyle='#ffaa00';
    X.fillRect(-6,4,2,1.5);X.fillRect(4,4,2,1.5);
    // LONG NECK
    X.fillStyle='#f0d8a8';
    X.fillRect(-3,-1,6,6);
    X.fillStyle='#d8b888';
    X.fillRect(-3,3,6,1);
    // FACE - chubby round (bigger)
    X.fillStyle='#f4d8a8';
    X.beginPath();X.ellipse(0,-6,8.5,7.5,0,0,Math.PI*2);X.fill();
    // Cheek blush (chubby cheeks)
    X.fillStyle='rgba(220,140,120,.5)';
    X.beginPath();X.arc(-5,-4,2,0,Math.PI*2);X.arc(5,-4,2,0,Math.PI*2);X.fill();
    // Double chin
    X.fillStyle='#e8c898';
    X.beginPath();X.ellipse(0,0,4,1.5,0,0,Math.PI*2);X.fill();
    // HAIR - top flat block (signature high flat-top)
    X.fillStyle='#0a0a0a';
    X.beginPath();
    X.moveTo(-5,-10);X.lineTo(-5,-14);X.lineTo(5,-14);X.lineTo(5,-10);
    X.closePath();X.fill();
    // Hairline
    X.fillStyle='#1a1a1a';X.fillRect(-5,-10,10,1);
    // Shaved sides indicator (faint shadow on temples)
    X.fillStyle='rgba(50,40,30,.2)';
    X.fillRect(-6,-10,1,3);X.fillRect(5,-10,1,3);
    // Eyes - slits closed
    X.strokeStyle='#000';X.lineWidth=1.2;X.lineCap='round';
    X.beginPath();X.moveTo(-4,-6.5);X.lineTo(-1.5,-6.5);X.stroke();
    X.beginPath();X.moveTo(1.5,-6.5);X.lineTo(4,-6.5);X.stroke();
    // Brows
    X.lineWidth=1;
    X.beginPath();X.moveTo(-4,-8);X.lineTo(-1.5,-8);X.stroke();
    X.beginPath();X.moveTo(1.5,-8);X.lineTo(4,-8);X.stroke();
    // Nose small
    X.strokeStyle='#c8a878';X.lineWidth=.6;
    X.beginPath();X.moveTo(0,-5);X.lineTo(-.5,-3);X.lineTo(.5,-2.5);X.stroke();
    // Mouth - serious thin line
    X.strokeStyle='#552020';X.lineWidth=1;
    X.beginPath();X.moveTo(-1.5,-1.5);X.lineTo(1.5,-1.5);X.stroke();
    
  }else if(SV.pilot==='biden'){
    // Blue suit
    X.fillStyle='#243050';
    X.fillRect(-5,4,10,8);
    // Blue tie
    X.fillStyle='#1a4090';
    X.fillRect(-1,4,2,7);
    // White collar
    X.fillStyle='#fff';
    X.fillRect(-3,3,6,2);
    // American flag pin
    X.fillStyle='#cc0000';X.fillRect(-4,5,1,1);
    X.fillStyle='#0033aa';X.fillRect(-4.3,5,.5,1);
    // LONG NECK
    X.fillStyle='#dcb898';
    X.fillRect(-2.5,-1,5,6);
    X.fillStyle='#c8a888';
    X.fillRect(-2.5,3,5,1);
    // FACE - pale weathered
    X.fillStyle='#e8c8a8';
    X.beginPath();X.arc(0,-6,7.5,0,Math.PI*2);X.fill();
    // Forehead lines (age)
    X.strokeStyle='#c8a888';X.lineWidth=.4;
    X.beginPath();X.moveTo(-4,-10);X.lineTo(4,-10);X.stroke();
    X.beginPath();X.moveTo(-4,-9);X.lineTo(4,-9);X.stroke();
    // White hair (sides + thin top, windswept)
    X.fillStyle='#ffffff';
    X.beginPath();
    X.moveTo(-7,-7);X.bezierCurveTo(-9-wind*2,-13,-3,-15,-2,-13);
    X.bezierCurveTo(-1,-12,1,-12,2,-13);X.bezierCurveTo(3,-15,9-wind,-13,7,-7);
    X.bezierCurveTo(5,-10,-5,-10,-7,-7);
    X.fill();
    // Hair texture
    X.strokeStyle='#dddddd';X.lineWidth=.3;
    for(let i=-2;i<=2;i++){X.beginPath();X.moveTo(i*2-wind,-12);X.lineTo(i*2-wind+.5,-9);X.stroke();}
    // AVIATOR SUNGLASSES (XXL)
    X.fillStyle='#0a0a0a';
    X.beginPath();X.ellipse(-3,-6,3,2.5,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(3,-6,3,2.5,0,0,Math.PI*2);X.fill();
    // Glasses bridge
    X.strokeStyle='#222';X.lineWidth=.8;
    X.beginPath();X.moveTo(-1,-6);X.lineTo(1,-6);X.stroke();
    // Lens reflection
    X.fillStyle='rgba(255,255,255,.35)';
    X.beginPath();X.ellipse(-3.5,-7,1,.7,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(2.5,-7,1,.7,0,0,Math.PI*2);X.fill();
    // Nose
    X.strokeStyle='#c8a888';X.lineWidth=.8;
    X.beginPath();X.moveTo(0,-4);X.lineTo(-.5,-2);X.lineTo(.5,-1.5);X.stroke();
    // Toothy wide smile (confused)
    X.fillStyle='#1a0808';
    X.beginPath();X.arc(0,-1,2.5,0,Math.PI);X.fill();
    X.fillStyle='#fff';
    X.fillRect(-2,-1.5,4,1.5);
    X.strokeStyle='#aaa';X.lineWidth=.2;
    for(let i=-2;i<=1;i++){X.beginPath();X.moveTo(i*1.3,-1.5);X.lineTo(i*1.3,0);X.stroke();}
    
  }else if(SV.pilot==='osama'){
    // White robe
    X.fillStyle='#e8e8e0';
    X.fillRect(-6,4,12,8);
    X.strokeStyle='#c8c8c0';X.lineWidth=.4;
    X.beginPath();X.moveTo(-3,4);X.lineTo(-3,12);X.stroke();
    X.beginPath();X.moveTo(3,4);X.lineTo(3,12);X.stroke();
    // LONG NECK
    X.fillStyle='#a88860';
    X.fillRect(-2.5,-1,5,6);
    // FACE - olive
    X.fillStyle='#b89870';
    X.beginPath();X.arc(0,-6,7.5,0,Math.PI*2);X.fill();
    // TURBAN white (large)
    X.fillStyle='#f4f4f0';
    X.beginPath();
    X.moveTo(-8,-8);
    X.bezierCurveTo(-11,-15,-4,-17,0,-16);
    X.bezierCurveTo(4,-17,11,-15,8,-8);
    X.bezierCurveTo(6,-10,-6,-10,-8,-8);
    X.fill();
    // Turban wrap lines
    X.strokeStyle='#d0d0c8';X.lineWidth=.6;
    X.beginPath();X.moveTo(-7,-12);X.bezierCurveTo(-3,-14,3,-14,7,-12);X.stroke();
    X.beginPath();X.moveTo(-8,-9);X.bezierCurveTo(-3,-11,3,-11,8,-9);X.stroke();
    // Turban shadow underside
    X.fillStyle='rgba(0,0,0,.15)';
    X.beginPath();X.ellipse(0,-8,7,1,0,0,Math.PI*2);X.fill();
    // Eyes intense
    X.fillStyle='#000';X.fillRect(-3,-7,1.4,1.4);X.fillRect(2,-7,1.4,1.4);
    // Eye whites peeking
    X.fillStyle='#fff';X.fillRect(-3.2,-7,.4,.4);X.fillRect(2.2,-7,.4,.4);
    // Brows thick bushy
    X.fillStyle='#1a1a1a';
    X.fillRect(-4,-9,3,1);X.fillRect(1.5,-9,3,1);
    // Nose
    X.strokeStyle='#806040';X.lineWidth=1;
    X.beginPath();X.moveTo(0,-5);X.lineTo(-.5,-3);X.lineTo(1,-2);X.stroke();
    // BEARD long dark (windswept dynamically)
    X.fillStyle='#1a1410';
    X.beginPath();
    X.moveTo(-5.5,-3);
    X.lineTo(-7+wind*4,2);
    X.lineTo(-4+wind*5,7);
    X.lineTo(0+wind*5,10);
    X.lineTo(4+wind*4,7);
    X.lineTo(7+wind*3,2);
    X.lineTo(5.5,-3);
    X.lineTo(3.5,-1);X.lineTo(-3.5,-1);
    X.closePath();X.fill();
    // Beard strand lines
    X.strokeStyle='#0a0606';X.lineWidth=.3;
    for(let i=-4;i<=4;i++){X.beginPath();X.moveTo(i+wind*2,1);X.lineTo(i*1.1+wind*4,5+Math.abs(i)*.6);X.stroke();}
    // Mustache
    X.fillStyle='#1a1410';
    X.beginPath();X.ellipse(-1.5,-4,2,1,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(1.5,-4,2,1,0,0,Math.PI*2);X.fill();
    // Mouth line (hidden in beard)
    X.strokeStyle='#000';X.lineWidth=.5;
    X.beginPath();X.moveTo(-1.5,-3);X.lineTo(1.5,-3);X.stroke();
    
  }else if(SV.pilot==='obama'){
    // Blue suit
    X.fillStyle='#1a2040';
    X.fillRect(-5,4,10,8);
    // Red tie
    X.fillStyle='#cc1133';
    X.fillRect(-1,4,2,7);
    // White collar
    X.fillStyle='#fff';
    X.fillRect(-3,3,6,2);
    // Flag pin
    X.fillStyle='#cc0000';X.fillRect(-4,5,1,1);
    X.fillStyle='#0033aa';X.fillRect(-4.3,5,.5,1);
    // LONG NECK
    X.fillStyle='#5a3a20';
    X.fillRect(-2.5,-1,5,6);
    X.fillStyle='#4a2a10';
    X.fillRect(-2.5,3,5,1);
    // FACE - brown narrow (taller for emphasis)
    X.fillStyle='#7a4f28';
    X.beginPath();X.ellipse(0,-6,7,8,0,0,Math.PI*2);X.fill();
    // Forehead highlight (high forehead)
    X.fillStyle='#8a5d36';
    X.beginPath();X.ellipse(0,-11,4,1.5,0,0,Math.PI*2);X.fill();
    // Cheek shadows (definition)
    X.fillStyle='rgba(40,20,10,.2)';
    X.beginPath();X.ellipse(-5,-4,1.5,2.5,0.2,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(5,-4,1.5,2.5,-0.2,0,Math.PI*2);X.fill();
    // BIG ears (Obama signature)
    X.fillStyle='#7a4f28';
    X.beginPath();X.ellipse(-7,-5,2,3.5,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(7,-5,2,3.5,0,0,Math.PI*2);X.fill();
    X.fillStyle='#5a3818';
    X.beginPath();X.ellipse(-7,-5,1,2,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(7,-5,1,2,0,0,Math.PI*2);X.fill();
    // Ear inner shadow
    X.fillStyle='#3a2010';
    X.beginPath();X.ellipse(-7,-4,.5,1,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(7,-4,.5,1,0,0,Math.PI*2);X.fill();
    // Short black hair
    X.fillStyle='#0a0808';
    X.beginPath();
    X.moveTo(-6,-9);X.bezierCurveTo(-7-wind*2,-13,-3,-14,0,-14);
    X.bezierCurveTo(3,-14,7-wind,-13,6,-9);
    X.bezierCurveTo(4,-11,-4,-11,-6,-9);
    X.fill();
    // Salt-and-pepper gray sprinkle
    X.fillStyle='rgba(180,180,180,.4)';
    X.beginPath();X.arc(-3,-12,.3,0,Math.PI*2);X.arc(1,-13,.3,0,Math.PI*2);X.arc(3,-11,.3,0,Math.PI*2);X.fill();
    // Eyes - almond
    X.fillStyle='#fff';
    X.beginPath();X.ellipse(-2.5,-6,1.3,.9,0,0,Math.PI*2);X.fill();
    X.beginPath();X.ellipse(2.5,-6,1.3,.9,0,0,Math.PI*2);X.fill();
    X.fillStyle='#1a0a00';
    X.beginPath();X.arc(-2.5,-6,.55,0,Math.PI*2);X.fill();
    X.beginPath();X.arc(2.5,-6,.55,0,Math.PI*2);X.fill();
    // Eye highlights
    X.fillStyle='#fff';
    X.fillRect(-2.7,-6.2,.3,.3);
    X.fillRect(2.3,-6.2,.3,.3);
    // Brows
    X.strokeStyle='#1a1a1a';X.lineWidth=.7;
    X.beginPath();X.moveTo(-4,-8);X.lineTo(-1.5,-7.5);X.stroke();
    X.beginPath();X.moveTo(1.5,-7.5);X.lineTo(4,-8);X.stroke();
    // Nose - longer narrow defined
    X.strokeStyle='#5a3a20';X.lineWidth=.7;
    X.beginPath();X.moveTo(0,-5);X.lineTo(-.7,-2);X.lineTo(.7,-1.5);X.stroke();
    // Wide white smile (his iconic)
    X.fillStyle='#1a0808';
    X.beginPath();X.arc(0,-1.5,2.8,0,Math.PI);X.fill();
    X.fillStyle='#fff';
    X.fillRect(-2.3,-2,4.6,1.3);
    X.strokeStyle='#aaa';X.lineWidth=.2;
    for(let i=-2;i<=1;i++){X.beginPath();X.moveTo(i*1.5,-2);X.lineTo(i*1.5,-.7);X.stroke();}
    // Chin
    X.fillStyle='#5a3a20';
    X.beginPath();X.ellipse(0,1,2.5,1,0,0,Math.PI*2);X.fill();
  }
  X.restore();
}

//============================== HUD ==============================
// HUD DOM refs cached lazily on first access (avoids 13 getElementById calls per frame)
const _hud={};
function _h(id){return _hud[id]||(_hud[id]=document.getElementById(id));}

function updateHUD(){
  const dist=Math.floor((CAR.x-300)/10);
  const targetM=LVLS[SV.level].m;
  _h('dist').textContent=dist+'M';
  // Fuel bar
  _h('fuelbar').firstElementChild.style.width=CAR.fuel+'%';
  _h('fuelMeters').textContent=Math.round(CAR.fuel*0.5)+'m';
  // Coin / diamond
  _h('coinDisp').textContent=CAR.coins;
  _h('diamondDisp').textContent=CAR.flips;
  // Target / Best
  _h('targetTxt').innerHTML='🚩 '+targetM+'M';
  _h('bestTxt').innerHTML='🏁 '+(SV.best[SV.world+'_'+SV.level]||0)+'M';
  // Level info
  _h('lvlInfo').textContent=`L${SV.level+1} • ${LVLS[SV.level].name}`;
  // RPM needle (based on speed: 0 to MAX_SPD maps to -130° to +130°)
  const rpmFrac=Math.max(0,Math.min(1,Math.abs(CAR.vx)/MAX_SPD));
  const rpmDeg=-130+rpmFrac*260;
  _h('rpmNeedle').style.transform=`translate(0,-50%) rotate(${rpmDeg}deg)`;
  // BOOST needle (based on nitro)
  const boostFrac=Math.max(0,Math.min(1,(100-CAR.nitro)/100));
  const boostDeg=-130+boostFrac*260;
  _h('boostNeedle').style.transform=`translate(0,-50%) rotate(${boostDeg}deg)`;
  // Nitro bottle
  _h('nitroNum').textContent=Math.floor(CAR.nitro);
  _h('nitroLvl').style.height=Math.max(0,CAR.nitro*0.55)+'px';
  // Pedal active states
  _h('bL').classList.toggle('active',!!K.L);
  _h('bR').classList.toggle('active',!!K.R);
  _h('bU').classList.toggle('active',!!K.U&&CAR.nitro>2);
}

//============================== BONUS POPUP ==============================
let bonusTO;
function bonus(text,color,duration=900){
  const el=document.getElementById('bonus');
  el.textContent=text;el.style.color=color;
  el.classList.remove('on');void el.offsetWidth; // restart anim
  el.classList.add('on');
  clearTimeout(bonusTO);
  bonusTO=setTimeout(()=>el.classList.remove('on'),duration);
}

//============================== GAME LOOP ==============================
let running=false;
function loop(){
  if(!running)return;
  try{
    updateCar();
    updateCam();
    render();
  }catch(e){
    // Loop must never die silently - log but continue
    console.error('frame error:',e);
  }
  if(CAR.dead&&CAR.deathT>40){
    running=false;
    showEnd(false);
    return;
  }
  if(CAR.done&&!running)return;
  requestAnimationFrame(loop);
}

function startGame(){
  show(null);scrIds.forEach(s=>document.getElementById(s).classList.remove('on'));
  WORLD_G=WORLDS.find(w=>w.id===SV.world).g;
  genTerrain(SV.world,SV.level);
  initCar();
  cam.x=0;cam.y=0;cam.shake=0;
  running=true;
  loop();
}
function restart(){startGame();}

function finishLevel(){
  // Calculate stars based on coins+flips+time
  const totalCoinsAvail=terrain.coins.length;
  let stars=1; // for finishing
  if(CAR.coins>=totalCoinsAvail*.5)stars=2;
  if(CAR.coins>=totalCoinsAvail*.85||CAR.flips>=2)stars=3;
  // Save
  if(stars>(SV.prog[SV.world][SV.level]||0)){
    SV.prog[SV.world][SV.level]=stars;save();
  }
  setTimeout(()=>{running=false;showEnd(true,stars);},1000);
}
function showEnd(won,stars){
  show('endscreen');
  document.getElementById('endLine').textContent=won?'VICTORY':'CRASHED';
  document.getElementById('endLine').style.color=won?'#0ff':'#f0c';
  document.getElementById('endTitle').textContent=won?`// ${LVLS[SV.level].name} CLEARED //`:`// ${CAR.deadReason||'GAME OVER'} //`;
  document.getElementById('rD').textContent=Math.floor((CAR.x-300)/10)+'m';
  document.getElementById('rC').textContent=CAR.coins;
  document.getElementById('rF').textContent=CAR.flips;
  document.getElementById('rA').textContent=Math.floor(CAR.maxAir/10)+'m';
  document.getElementById('rS').textContent=won?'★'.repeat(stars||1)+'☆'.repeat(3-(stars||1)):'☆☆☆';
}

// Set initial selections
SV.world='earth';SV.level=0;
buildPilots();buildWorlds();buildLevels();
</script>

</body></html>
