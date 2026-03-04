<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Chess Tactics</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;400;600&display=swap');
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
:root{
  --bg:#0a0e1a;--panel:#0d1425;--border:#1e3a5f;
  --accent:#00d4ff;--accent2:#ff6b00;--gold:#ffd700;
  --red:#ff2244;--green:#00ff88;--text:#c8dff0;--dim:#4a6a8a;
  --cell-light:#1a2a3a;--cell-dark:#0f1e2e;
  --hp-green:#00ff88;--hp-yellow:#ffdd00;--hp-red:#ff3355;
}
body{background:var(--bg);min-height:100vh;font-family:'Rajdhani',sans-serif;color:var(--text);overflow-x:hidden;}
body::before{content:'';position:fixed;inset:0;pointer-events:none;z-index:999;
  background:repeating-linear-gradient(0deg,transparent,transparent 2px,#00000008 2px,#00000008 4px);}
.screen{display:none;min-height:100vh;flex-direction:column;align-items:center;}
.screen.active{display:flex;}
.gtitle{font-family:'Orbitron',monospace;font-size:clamp(1.1rem,4vw,1.7rem);font-weight:900;
  color:var(--accent);letter-spacing:.2em;text-shadow:0 0 20px var(--accent);
  padding:12px 0 4px;text-align:center;}
.big-btn{font-family:'Orbitron',monospace;font-size:clamp(.7rem,2.5vw,.9rem);padding:11px 28px;
  background:transparent;border:2px solid var(--accent);color:var(--accent);cursor:pointer;
  letter-spacing:.12em;transition:all .25s;border-radius:3px;text-transform:uppercase;margin:5px;}
.big-btn:hover{background:var(--accent);color:var(--bg);}
.big-btn.warn{border-color:var(--accent2);color:var(--accent2);}
.big-btn.warn:hover{background:var(--accent2);color:var(--bg);}
/* TABS */
.tab-bar{display:flex;width:100%;max-width:720px;border-bottom:1px solid var(--border);margin-bottom:8px;}
.tab-btn{font-family:'Orbitron',monospace;font-size:.62rem;padding:7px 14px;cursor:pointer;
  letter-spacing:.1em;color:var(--dim);border-bottom:2px solid transparent;
  transition:all .2s;background:none;border-top:none;border-left:none;border-right:none;}
.tab-btn.active{color:var(--accent);border-bottom-color:var(--accent);}
.tab-pane{display:none;}.tab-pane.active{display:block;}
/* ARMORY */
#armory{padding:10px;justify-content:flex-start;}
.arm-inner{width:100%;max-width:720px;}
.piece-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(120px,1fr));gap:7px;margin-bottom:9px;}
.pc{background:var(--panel);border:1px solid var(--border);border-radius:4px;
  padding:8px 6px;cursor:pointer;transition:all .2s;}
.pc:hover{border-color:var(--accent);}
.pc.sel{border-color:var(--accent);box-shadow:0 0 10px #00d4ff44;}
.pc-icon{font-size:1.8rem;text-align:center;margin-bottom:3px;}
.pc-name{font-family:'Orbitron',monospace;font-size:.58rem;color:var(--accent);
  text-align:center;letter-spacing:.08em;}
.pc-hp{font-size:.62rem;color:var(--green);text-align:center;margin:2px 0;}
.pc-slots{display:flex;gap:3px;flex-wrap:wrap;justify-content:center;margin-top:4px;}
.stag{font-size:.48rem;padding:2px 4px;border-radius:2px;border:1px solid var(--border);
  color:var(--dim);background:#0a1020;white-space:nowrap;}
.stag.w{border-color:#ff6b0055;color:var(--accent2);}
.stag.s{border-color:#00d4ff44;color:var(--accent);}
.stag.a{border-color:#ffd70044;color:var(--gold);}
/* LOADOUT DETAIL */
#ld-box{background:var(--panel);border:1px solid var(--border);border-radius:4px;
  padding:10px;margin-bottom:9px;}
.ld-title{font-family:'Orbitron',monospace;font-size:.8rem;color:var(--accent);margin-bottom:7px;}
.slot-row{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:7px;}
.eq-slot{flex:1;min-width:105px;background:#0a1020;border:1px dashed var(--border);
  border-radius:3px;padding:6px;cursor:pointer;transition:all .2s;}
.eq-slot:hover{border-color:var(--accent);}
.eq-slot.filled{border-style:solid;border-color:var(--accent2);}
.eq-slot.aslot{border-color:var(--accent);background:#0a1a2a;}
.sl-label{font-size:.52rem;color:var(--dim);letter-spacing:.1em;text-transform:uppercase;margin-bottom:2px;}
.sl-content{font-size:.7rem;color:var(--text);}
.sl-content.empty{color:var(--dim);font-style:italic;}
.sl-stat{font-size:.58rem;color:var(--dim);margin-top:1px;}
.ip-label{font-size:.58rem;color:var(--dim);letter-spacing:.1em;text-transform:uppercase;margin-bottom:4px;}
.ip-list{display:flex;gap:5px;flex-wrap:wrap;}
.ip-item{background:#0a1020;border:1px solid var(--border);border-radius:3px;
  padding:4px 8px;cursor:pointer;transition:all .2s;font-size:.7rem;}
.ip-item:hover{border-color:var(--accent2);color:var(--accent2);}
.ip-item.cur{border-color:var(--accent2);background:#150800;color:var(--accent2);}
.ip-item.locked{opacity:.35;cursor:not-allowed;}
.ip-stat{font-size:.56rem;color:var(--dim);margin-top:1px;}
/* STORE */
.store-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:7px;}
.s-gold{font-family:'Orbitron',monospace;font-size:.85rem;color:var(--gold);}
.s-filters{display:flex;gap:5px;flex-wrap:wrap;margin-bottom:7px;}
.fb{font-family:'Orbitron',monospace;font-size:.54rem;padding:3px 8px;
  border:1px solid var(--border);color:var(--dim);background:none;cursor:pointer;
  border-radius:2px;letter-spacing:.05em;transition:all .15s;}
.fb.on{border-color:var(--accent);color:var(--accent);}
.store-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(145px,1fr));gap:7px;}
.sc{background:var(--panel);border:1px solid var(--border);border-radius:4px;padding:8px;}
.sc:hover{border-color:#2a4a6a;}
.sc-name{font-family:'Orbitron',monospace;font-size:.58rem;color:var(--accent);
  letter-spacing:.07em;margin-bottom:3px;}
.sc-tags{display:flex;gap:3px;flex-wrap:wrap;margin-bottom:4px;}
.tag{font-size:.47rem;padding:1px 5px;border-radius:10px;letter-spacing:.03em;}
.tag.cannon{background:#1a1000;border:1px solid #ff6b0055;color:var(--accent2);}
.tag.laser{background:#001a1a;border:1px solid #00d4ff55;color:var(--accent);}
.tag.missile{background:#1a001a;border:1px solid #ff44ff55;color:#ff88ff;}
.tag.shield{background:#001a0a;border:1px solid #00ff8855;color:var(--green);}
.tag.armor{background:#1a1a00;border:1px solid #ffd70055;color:var(--gold);}
.tag.light{background:#0a1a0a;border:1px solid #00ff8833;color:#88ff88;}
.tag.medium{background:#1a0a00;border:1px solid #ff880033;color:#ff8844;}
.tag.heavy{background:#1a0000;border:1px solid #ff224433;color:#ff4466;}
.tag.basic{color:#777;border:1px solid #33333333;background:#0a0a0a;}
.tag.advanced{color:#4488ff;border:1px solid #4488ff44;background:#00001a;}
.tag.premium{color:var(--gold);border:1px solid #ffd70044;background:#1a1000;}
.sc-stat{font-size:.6rem;color:var(--dim);margin-bottom:4px;line-height:1.4;}
.sc-price{font-family:'Orbitron',monospace;font-size:.68rem;color:var(--gold);margin-bottom:5px;}
.sc-price.owned{color:var(--green);}
.buy-btn{width:100%;font-family:'Orbitron',monospace;font-size:.56rem;padding:5px;
  border:1px solid var(--accent);color:var(--accent);background:none;border-radius:2px;
  cursor:pointer;transition:all .2s;}
.buy-btn:hover:not([disabled]){background:var(--accent);color:var(--bg);}
.buy-btn[disabled]{border-color:var(--dim);color:var(--dim);cursor:default;}
.buy-btn.obtn{border-color:var(--green);color:var(--green);cursor:default;}
/* BATTLE */
#battle{padding:7px;justify-content:flex-start;}
.b-top{display:flex;justify-content:space-between;align-items:flex-start;
  width:100%;max-width:560px;margin-bottom:3px;flex-wrap:wrap;gap:3px;}
.turn-box{font-family:'Orbitron',monospace;font-size:clamp(.58rem,2.2vw,.78rem);
  color:var(--accent);letter-spacing:.1em;}
.turn-sub{font-size:.6rem;color:var(--dim);margin-top:1px;}
.gold-box{font-family:'Orbitron',monospace;font-size:.68rem;color:var(--gold);}
.alog{font-size:clamp(.55rem,1.9vw,.7rem);color:var(--dim);min-height:1em;
  max-width:560px;width:100%;text-align:center;margin-bottom:3px;font-style:italic;}
#board-wrap{display:flex;align-items:center;}
#board-wrap>div{position:relative;}
.coords-col{display:flex;flex-direction:column;justify-content:space-around;
  height:var(--bs);padding:0 3px;font-family:'Orbitron',monospace;font-size:.48rem;color:var(--dim);}
.coords-row{display:flex;justify-content:space-around;width:var(--bs);
  padding:2px 0;font-family:'Orbitron',monospace;font-size:.48rem;color:var(--dim);}
#board{display:grid;grid-template-columns:repeat(8,1fr);grid-template-rows:repeat(8,1fr);
  width:var(--bs);height:var(--bs);border:1px solid var(--border);
  box-shadow:0 0 25px #00000099,0 0 50px #00d4ff0d;}
.cell{display:flex;align-items:center;justify-content:center;cursor:pointer;
  position:relative;transition:background .1s;user-select:none;overflow:hidden;}
.cell.light{background:var(--cell-light);}
.cell.dark{background:var(--cell-dark);}
.cell.sel-cell{background:#1a3a1a!important;box-shadow:inset 0 0 7px #00ff8866;}
.cell.mv{background:#0c2818!important;}
.cell.mv::after{content:'';width:27%;height:27%;border-radius:50%;
  background:#00ff8866;position:absolute;pointer-events:none;}
.cell.atk{background:#280c0c!important;box-shadow:inset 0 0 6px #ff224455;}
.cell.flash{animation:flash .4s ease-out;}
@keyframes flash{0%{background:#ff3355!important;}100%{}}
.pw{display:flex;flex-direction:column;align-items:center;justify-content:center;
  width:100%;height:100%;position:relative;z-index:1;}
.picon{font-size:clamp(.85rem,3.6vw,1.65rem);line-height:1;pointer-events:none;}
.picon.wh{filter:drop-shadow(0 0 4px #00d4ff88) drop-shadow(0 1px 2px #000);}
.picon.bl{filter:drop-shadow(0 0 4px #ff442288) drop-shadow(0 1px 2px #000);}
.hpbw{width:80%;height:3px;background:#111;border-radius:2px;
  position:absolute;bottom:1px;left:50%;transform:translateX(-50%);}
.hpb{height:100%;border-radius:2px;transition:width .3s;}
.ahpbw{width:80%;height:3px;background:#111;border-radius:2px;
  position:absolute;bottom:5px;left:50%;transform:translateX(-50%);}
.ahpb{height:100%;border-radius:2px;background:#cc2222;transition:width .3s;}
.shpbw{width:80%;height:3px;background:#111;border-radius:2px;
  position:absolute;bottom:9px;left:50%;transform:translateX(-50%);}
.shpb{height:100%;border-radius:2px;background:#2288ff;transition:width .3s;}
#piece-info{width:100%;max-width:560px;background:var(--panel);border:1px solid var(--border);
  border-radius:3px;padding:6px 9px;margin-top:4px;min-height:46px;
  display:flex;gap:7px;align-items:center;flex-wrap:wrap;}
.pi-icon{font-size:1.5rem;}
.pi-stats{flex:1;}
.pi-name{font-family:'Orbitron',monospace;font-size:.62rem;color:var(--accent);letter-spacing:.07em;}
.pi-hp{font-size:.62rem;margin-top:1px;}
.pi-w{font-size:.56rem;color:var(--dim);margin-top:1px;line-height:1.4;}
.b-bot{display:flex;gap:5px;flex-wrap:wrap;justify-content:center;
  margin-top:5px;width:100%;max-width:560px;}
.abtn{font-family:'Orbitron',monospace;font-size:clamp(.52rem,1.9vw,.7rem);padding:6px 12px;
  background:transparent;border:1px solid var(--border);color:var(--dim);cursor:pointer;
  letter-spacing:.07em;transition:all .2s;border-radius:2px;}
.abtn:hover{border-color:var(--accent);color:var(--accent);}
.abtn.end{border-color:var(--accent2);color:var(--accent2);}
.abtn.end:hover{background:var(--accent2);color:var(--bg);}
#gameover{display:none;position:fixed;inset:0;background:#000000cc;z-index:200;
  align-items:center;justify-content:center;flex-direction:column;gap:13px;}
#gameover.show{display:flex;}
.go-title{font-family:'Orbitron',monospace;font-size:clamp(1.3rem,6vw,2.6rem);
  color:var(--gold);text-shadow:0 0 30px var(--gold);letter-spacing:.2em;}
.go-sub{font-size:.9rem;color:var(--text);letter-spacing:.1em;}
#ai-msg{display:none;position:fixed;bottom:18px;left:50%;transform:translateX(-50%);
  background:var(--panel);border:1px solid var(--accent2);border-radius:3px;
  padding:5px 14px;font-family:'Orbitron',monospace;font-size:.62rem;
  color:var(--accent2);letter-spacing:.1em;z-index:100;}
#ai-msg.show{display:block;}

/* dim green — white pieces that have unfired weapons with valid targets */
.cell.can-atk-dim.light{background:#0d1f0d!important;box-shadow:inset 0 0 6px #00ff4433;}
.cell.can-atk-dim.dark{background:#091509!important;box-shadow:inset 0 0 6px #00ff4433;}
/* dim red — global attackable targets (any white piece) */
.cell.atk-dim{background:#1a0808!important;box-shadow:inset 0 0 4px #ff224433;}
/* bright red — selected piece's specific targets */
.cell.atk{background:#280c0c!important;box-shadow:inset 0 0 8px #ff224477;}

/* WEAPON PICKER overlay */
#wpick-box{display:none;position:fixed;bottom:0;left:0;right:0;z-index:150;
  background:#0a0e1aee;border-top:2px solid var(--accent2);
  flex-direction:column;align-items:center;padding:10px 12px 14px;gap:7px;}
#wpick-title{font-family:'Orbitron',monospace;font-size:.7rem;color:var(--accent2);letter-spacing:.12em;}
#wpick-list{display:flex;gap:7px;flex-wrap:wrap;justify-content:center;}
.wpick-btn{font-family:'Rajdhani',sans-serif;font-size:.72rem;padding:7px 14px;
  background:var(--panel);border:1px solid var(--accent2);color:var(--text);
  border-radius:3px;cursor:pointer;transition:all .2s;text-align:center;min-width:120px;}
.wpick-btn:hover:not([disabled]):not(.cancel){background:var(--accent2);color:var(--bg);}
.wpick-btn.cancel{border-color:var(--dim);color:var(--dim);}
.wpick-btn.cancel:hover{border-color:var(--red);color:var(--red);}
.wpick-btn.fired,.wpick-btn[disabled]{opacity:.35;cursor:not-allowed;border-color:var(--dim);color:var(--dim);}
</style>
</head>
<body>

<div id="armory" class="screen active">
  <div class="gtitle">CHESS TACTICS</div>
  <div class="arm-inner">
    <div class="tab-bar">
      <button class="tab-btn active" data-tab="loadout">LOADOUT</button>
      <button class="tab-btn" data-tab="store">STORE</button>
    </div>
    <div id="tab-loadout" class="tab-pane active">
      <div class="piece-grid" id="piece-grid"></div>
      <div id="ld-box">
        <div class="ld-title" id="ld-title">Select a piece to configure</div>
        <div class="slot-row" id="slot-row"></div>
        <div id="item-picker" style="display:none">
          <div class="ip-label" id="ip-label">Choose item</div>
          <div class="ip-list" id="ip-list"></div>
        </div>
      </div>
      <div style="text-align:center">
        <button class="big-btn" id="deploy-btn">DEPLOY FORCES</button>
      </div>
    </div>
    <div id="tab-store" class="tab-pane">
      <div class="store-head">
        <div style="font-size:.68rem;color:var(--dim)">Buy items, equip in Loadout</div>
        <div class="s-gold">Gold: <span id="sgold">0</span></div>
      </div>
      <div class="s-filters" id="store-filters"></div>
      <div class="store-grid" id="store-grid"></div>
    </div>
  </div>
</div>

<div id="battle" class="screen">
  <div class="gtitle" style="padding:6px 0 2px">CHESS TACTICS</div>
  <div class="b-top">
    <div>
      <div class="turn-box" id="turn-info">YOUR TURN</div>
      <div class="turn-sub" id="turn-sub">Click a piece to select</div>
    </div>
    <div class="gold-box">Gold: <span id="bgold">0</span></div>
  </div>
  <div class="alog" id="alog">Select a piece — green = move, red = attack targets</div>
  <div id="board-wrap">
    <div class="coords-col" id="ranks"></div>
    <div>
      <div id="board"></div>
      <canvas id="anim-canvas" style="position:absolute;top:0;left:0;pointer-events:none;z-index:50;"></canvas>
      <div class="coords-row" id="files"></div>
    </div>
  </div>
  <div id="piece-info">
    <div style="color:var(--dim);font-size:.7rem;font-style:italic;width:100%;text-align:center">
      Click a piece to inspect</div>
  </div>
  <div class="b-bot">
    <button class="abtn" id="end-turn-btn">END TURN</button>
    <button class="abtn" id="to-armory-btn">ARMORY</button>
  </div>
</div>

<div id="gameover">
  <div class="go-title" id="go-title">VICTORY</div>
  <div class="go-sub" id="go-sub">The enemy King is destroyed.</div>
  <button class="big-btn" id="go-armory-btn">ARMORY</button>
  <button class="big-btn warn" id="go-rematch-btn">REMATCH</button>
</div>
<div id="ai-msg">AI CALCULATING...</div>

<script>
// ============================================================
//  ITEM INDEX
//  Slot compatibility: heavy accepts heavy/medium/light
//                      medium accepts medium/light
//                      light accepts light only
//  Cannon  -> Kinetic  (diagonal, LoS)
//  Laser   -> Heat     (straight H/V, LoS)
//  Missile -> mixed    (all dirs, no LoS, min range 2)
//  Damage:  Cannon/Laser Basic: Light 15-20 / Medium 20-25 / Heavy 25-30
//           Missile Basic: Light 10-15 / Medium 15-20 / Heavy 20-25
//           Advanced: +30% (floors): Light 19-26 / Medium 26-32 / Heavy 32-39
//           Missile Adv: Light 13-19 / Medium 19-26 / Heavy 26-32
//           Premium: same damage as Advanced + 1 extra range
// ============================================================
const ITEMS = {};

function weapon(id,name,type,size,quality,dmg,range,pattern,price,desc){
  ITEMS[id]={id,name,cat:'weapon',type,size,quality,damage:dmg,range,pattern,price,desc};
}
function shield(id,name,size,quality,shieldHp,shieldRegen,price,desc){
  ITEMS[id]={id,name,cat:'shield',type:'shield',size,quality,shieldHp,shieldRegen,price,desc};
}
function armor(id,name,size,quality,armorHp,price,desc){
  ITEMS[id]={id,name,cat:'armor',type:'armor',size,quality,armorHp,price,desc};
}
function slotAccepts(slotSize,itemSize){
  if(slotSize==='heavy') return true;
  if(slotSize==='medium') return itemSize==='medium'||itemSize==='light';
  return itemSize==='light';
}

weapon('basic_light_cannon',  'Basic Light Cannon',  'cannon','light', 'basic',   [15,20],1,'diagonal',0,  '15-20 Kinetic, diag, r1');
weapon('basic_medium_cannon', 'Basic Medium Cannon', 'cannon','medium','basic',   [20,25],1,'diagonal',0,  '20-25 Kinetic, diag, r1');
weapon('basic_heavy_cannon',  'Basic Heavy Cannon',  'cannon','heavy', 'basic',   [25,30],1,'diagonal',0,  '25-30 Kinetic, diag, r1');
weapon('adv_light_cannon',    'Adv Light Cannon',    'cannon','light', 'advanced',[19,26],2,'diagonal',150,'19-26 Kinetic, diag, r2');
weapon('adv_medium_cannon',   'Adv Medium Cannon',   'cannon','medium','advanced',[26,32],2,'diagonal',250,'26-32 Kinetic, diag, r2');
weapon('adv_heavy_cannon',    'Adv Heavy Cannon',    'cannon','heavy', 'advanced',[32,39],2,'diagonal',400,'32-39 Kinetic, diag, r2');
weapon('prem_light_cannon',   'Prem Light Cannon',   'cannon','light', 'premium', [19,26],3,'diagonal',350,'19-26 Kinetic, diag, r3');
weapon('prem_medium_cannon',  'Prem Medium Cannon',  'cannon','medium','premium', [26,32],3,'diagonal',550,'26-32 Kinetic, diag, r3');
weapon('prem_heavy_cannon',   'Prem Heavy Cannon',   'cannon','heavy', 'premium', [32,39],3,'diagonal',850,'32-39 Kinetic, diag, r3');

weapon('basic_light_laser',   'Basic Light Laser',   'laser','light', 'basic',   [15,20],1,'straight',0,  '15-20 Heat, straight, r1');
weapon('basic_medium_laser',  'Basic Medium Laser',  'laser','medium','basic',   [20,25],1,'straight',0,  '20-25 Heat, straight, r1');
weapon('basic_heavy_laser',   'Basic Heavy Laser',   'laser','heavy', 'basic',   [25,30],1,'straight',0,  '25-30 Heat, straight, r1');
weapon('adv_light_laser',     'Adv Light Laser',     'laser','light', 'advanced',[19,26],2,'straight',140,'19-26 Heat, straight, r2');
weapon('adv_medium_laser',    'Adv Medium Laser',    'laser','medium','advanced',[26,32],2,'straight',230,'26-32 Heat, straight, r2');
weapon('adv_heavy_laser',     'Adv Heavy Laser',     'laser','heavy', 'advanced',[32,39],2,'straight',380,'32-39 Heat, straight, r2');
weapon('prem_light_laser',    'Prem Light Laser',    'laser','light', 'premium', [19,26],3,'straight',320,'19-26 Heat, straight, r3');
weapon('prem_medium_laser',   'Prem Medium Laser',   'laser','medium','premium', [26,32],3,'straight',520,'26-32 Heat, straight, r3');
weapon('prem_heavy_laser',    'Prem Heavy Laser',    'laser','heavy', 'premium', [32,39],3,'straight',820,'32-39 Heat, straight, r3');

weapon('basic_light_missile', 'Basic Light Missile', 'missile','light', 'basic',  [10,15],2,'omni',0,  '10-15 Mixed, all dirs, r2+');
weapon('basic_medium_missile','Basic Medium Missile','missile','medium','basic',  [15,20],2,'omni',0,  '15-20 Mixed, all dirs, r2+');
weapon('basic_heavy_missile', 'Basic Heavy Missile', 'missile','heavy', 'basic',  [20,25],2,'omni',0,  '20-25 Mixed, all dirs, r2+');
weapon('adv_light_missile',   'Adv Light Missile',   'missile','light', 'advanced',[13,19],3,'omni',180,'13-19 Mixed, all dirs, r2-3');
weapon('adv_medium_missile',  'Adv Medium Missile',  'missile','medium','advanced',[19,26],3,'omni',300,'19-26 Mixed, all dirs, r2-3');
weapon('adv_heavy_missile',   'Adv Heavy Missile',   'missile','heavy', 'advanced',[26,32],3,'omni',480,'26-32 Mixed, all dirs, r2-3');
weapon('prem_light_missile',  'Prem Light Missile',  'missile','light', 'premium', [13,19],4,'omni',400,'13-19 Mixed, all dirs, r2-4');
weapon('prem_medium_missile', 'Prem Medium Missile', 'missile','medium','premium', [19,26],4,'omni',620,'19-26 Mixed, all dirs, r2-4');
weapon('prem_heavy_missile',  'Prem Heavy Missile',  'missile','heavy', 'premium', [26,32],4,'omni',950,'26-32 Mixed, all dirs, r2-4');

// Shields: shieldHp=max HP, shieldRegen=HP restored each turn end
// Heat dmg: 100% to shield. Kinetic: 80%. Mixed(missile): 90%.
// Overkill bleeds to piece. Armor only applies to piece HP damage.
shield('basic_light_shield',  'Basic Light Shield',  'light', 'basic',   15,2, 0,  '15hp shield, +2 regen/turn');
shield('basic_medium_shield', 'Basic Medium Shield', 'medium','basic',   20,3, 0,  '20hp shield, +3 regen/turn');
shield('basic_heavy_shield',  'Basic Heavy Shield',  'heavy', 'basic',   25,4, 0,  '25hp shield, +4 regen/turn');
shield('adv_light_shield',    'Adv Light Shield',    'light', 'advanced',20,3,120, '20hp shield, +3 regen/turn');
shield('adv_medium_shield',   'Adv Medium Shield',   'medium','advanced',26,4,200, '26hp shield, +4 regen/turn');
shield('adv_heavy_shield',    'Adv Heavy Shield',    'heavy', 'advanced',33,5,320, '33hp shield, +5 regen/turn');
shield('prem_light_shield',   'Prem Light Shield',   'light', 'premium', 23,3,300, '23hp shield, +3 regen/turn');
shield('prem_medium_shield',  'Prem Medium Shield',  'medium','premium', 30,5,480, '30hp shield, +5 regen/turn');
shield('prem_heavy_shield',   'Prem Heavy Shield',   'heavy', 'premium', 38,6,720, '38hp shield, +6 regen/turn');

// Armor HP: Kinetic(cannon)=100%, Heat(laser)=70%, Mixed(missile)=85%. No regen.
armor('basic_light_armor',   'Basic Light Armor',   'light', 'basic',   15, 0,  '15hp armor, no regen');
armor('basic_medium_armor',  'Basic Medium Armor',  'medium','basic',   20, 0,  '20hp armor, no regen');
armor('basic_heavy_armor',   'Basic Heavy Armor',   'heavy', 'basic',   25, 0,  '25hp armor, no regen');
armor('adv_light_armor',     'Adv Light Armor',     'light', 'advanced',20,110, '20hp armor, no regen');
armor('adv_medium_armor',    'Adv Medium Armor',    'medium','advanced',26,190, '26hp armor, no regen');
armor('adv_heavy_armor',     'Adv Heavy Armor',     'heavy', 'advanced',33,300, '33hp armor, no regen');
armor('prem_light_armor',    'Prem Light Armor',    'light', 'premium', 23,280, '23hp armor, no regen');
armor('prem_medium_armor',   'Prem Medium Armor',   'medium','premium', 30,440, '30hp armor, no regen');
armor('prem_heavy_armor',    'Prem Heavy Armor',    'heavy', 'premium', 38,680, '38hp armor, no regen');

// ============================================================
//  PIECE DEFINITIONS
// ============================================================
const PDEFS = {
  P:{name:'Pawn',  hp:100,gold:20, slots:{weapons:[{size:'heavy'}],shield:'medium',armor:'light'},
     dw:['basic_light_missile'],ds:null,da:null},
  N:{name:'Knight',hp:140,gold:45, slots:{weapons:[{size:'medium'},{size:'medium'}],shield:'light',armor:'light'},
     dw:['basic_light_missile',null],ds:null,da:null},
  B:{name:'Bishop',hp:120,gold:40, slots:{weapons:[{size:'medium'},{size:'light'}],shield:'medium',armor:'light'},
     dw:['basic_light_laser',null],ds:null,da:null},
  R:{name:'Rook',  hp:180,gold:60, slots:{weapons:[{size:'light'},{size:'light'},{size:'light'}],shield:'light',armor:'heavy'},
     dw:['basic_light_cannon',null,null],ds:null,da:null},
  Q:{name:'Queen', hp:220,gold:100,slots:{weapons:[{size:'medium'},{size:'medium'},{size:'light'},{size:'light'}],shield:'medium',armor:'medium'},
     dw:['basic_light_cannon','basic_light_laser',null,null],ds:null,da:null},
  K:{name:'King',  hp:300,gold:0,  slots:{weapons:[{size:'light'},{size:'light'},{size:'light'},{size:'light'}],shield:'heavy',armor:'heavy'},
     dw:['basic_light_missile','basic_light_cannon','basic_light_laser',null],ds:null,da:null}
};

const PIECE_ICONS={Pw:'\u2659',Pb:'\u265f',Nw:'\u2658',Nb:'\u265e',
  Bw:'\u2657',Bb:'\u265d',Rw:'\u2656',Rb:'\u265c',Qw:'\u2655',Qb:'\u265b',Kw:'\u2654',Kb:'\u265a'};
function pieceIcon(t,c){return PIECE_ICONS[t+c]||t;}

// ============================================================
//  PLAYER STATE
// ============================================================
let playerGold=0, inventory=new Map(), loadout={};

// Inventory helpers — Map<id, count>
function invCount(id){ return inventory.get(id)||0; }
function invAdd(id,n){
  if(n===undefined) n=1;
  inventory.set(id,(inventory.get(id)||0)+n);
}
function invRemove(id,n){
  if(n===undefined) n=1;
  const cur=inventory.get(id)||0;
  const nxt=cur-n;
  if(nxt<=0) inventory.delete(id); else inventory.set(id,nxt);
}
// How many copies of this item are currently equipped across all loadout slots?
function invEquippedCount(id){
  let n=0;
  for(const ld of Object.values(loadout)){
    ld.weapons.forEach(function(wid){if(wid===id) n++;});
    if(ld.shield===id) n++;
    if(ld.armor===id)  n++;
  }
  return n;
}
// Free copies = owned - already equipped elsewhere
function invAvailable(id){ return invCount(id)-invEquippedCount(id); }

function initLoadout(){
  loadout={};
  inventory=new Map();
  for(const[t,d]of Object.entries(PDEFS)){
    loadout[t]={weapons:[...d.dw],shield:d.ds,armor:d.da};
    // One copy per pre-equipped item slot (duplicates stack the count)
    d.dw.forEach(function(wid){if(wid) invAdd(wid);});
    if(d.ds) invAdd(d.ds);
    if(d.da) invAdd(d.da);
  }
}

// ============================================================
//  UTILITY
// ============================================================
function typeIcon(t){
  return t==='cannon'?'\u{1F4A5}':t==='laser'?'\u26A1':t==='missile'?'\u{1F680}':t==='shield'?'\u{1F6E1}':'\u{1F530}';
}
function goldDisplay(){
  ['sgold','bgold'].forEach(function(id){const e=document.getElementById(id);if(e)e.textContent=playerGold;});
}
function showScreen(id){
  document.querySelectorAll('.screen').forEach(function(s){s.classList.remove('active');});
  document.getElementById(id).classList.add('active');
}
function setLog(m){document.getElementById('alog').textContent=m;}

// ============================================================
//  ARMORY UI
// ============================================================
let selType=null,selSlot=null,sfilt='all';

function goToArmory(){
  document.getElementById('gameover').classList.remove('show');
  showScreen('armory');renderPGrid();renderLD();goldDisplay();
}
document.querySelectorAll('.tab-btn').forEach(function(btn){
  btn.addEventListener('click',function(){
    document.querySelectorAll('.tab-btn').forEach(function(b){b.classList.remove('active');});
    document.querySelectorAll('.tab-pane').forEach(function(p){p.classList.remove('active');});
    btn.classList.add('active');
    const tab=btn.dataset.tab;
    document.getElementById('tab-'+tab).classList.add('active');
    if(tab==='store') renderStore();
  });
});

function renderPGrid(){
  const g=document.getElementById('piece-grid');g.innerHTML='';
  for(const[type,def]of Object.entries(PDEFS)){
    const ld=loadout[type];
    const div=document.createElement('div');
    div.className='pc'+(selType===type?' sel':'');
    div.dataset.type=type;
    let sh='';
    def.slots.weapons.forEach(function(sd,i){
      const w=ld.weapons[i]?ITEMS[ld.weapons[i]]:null;
      sh+='<span class="stag w">'+(w?w.size.charAt(0).toUpperCase()+typeIcon(w.type):sd.size.charAt(0).toUpperCase()+'W')+'</span>';
    });
    if(def.slots.shield){
      const s=ld.shield?ITEMS[ld.shield]:null;
      sh+='<span class="stag s">'+(s?s.size.charAt(0).toUpperCase()+'\u{1F6E1}':def.slots.shield.charAt(0).toUpperCase()+'\u{1F6E1}')+'</span>';
    }
    if(def.slots.armor){
      const a=ld.armor?ITEMS[ld.armor]:null;
      sh+='<span class="stag a">'+(a?a.size.charAt(0).toUpperCase()+'\u{1F530}':def.slots.armor.charAt(0).toUpperCase()+'\u{1F530}')+'</span>';
    }
    div.innerHTML='<div class="pc-icon">'+pieceIcon(type,'w')+'</div>'+
      '<div class="pc-name">'+def.name+'</div>'+
      '<div class="pc-hp">HP:'+def.hp+'  +'+def.gold+'g</div>'+
      '<div class="pc-slots">'+sh+'</div>';
    div.addEventListener('click',function(){selType=type;selSlot=null;renderPGrid();renderLD();});
    g.appendChild(div);
  }
}

function renderLD(){
  const titleEl=document.getElementById('ld-title');
  const slotRow=document.getElementById('slot-row');
  const picker=document.getElementById('item-picker');
  if(!selType){titleEl.textContent='Select a piece to configure';slotRow.innerHTML='';picker.style.display='none';return;}
  const def=PDEFS[selType];const ld=loadout[selType];
  titleEl.textContent=def.name+' - Loadout';slotRow.innerHTML='';

  def.slots.weapons.forEach(function(sd,i){
    const wid=ld.weapons[i];const w=wid?ITEMS[wid]:null;
    const isA=selSlot&&selSlot.cat==='weapon'&&selSlot.idx===i;
    const sl=document.createElement('div');
    sl.className='eq-slot'+(wid?' filled':'')+(isA?' aslot':'');
    sl.innerHTML='<div class="sl-label">'+sd.size+' Weapon '+(i+1)+'</div>'+
      '<div class="sl-content'+(wid?'':' empty')+'">'+(w?typeIcon(w.type)+' '+w.name:'-- Empty --')+'</div>'+
      (w?'<div class="sl-stat">'+w.desc+'</div>':'');
    sl.addEventListener('click',function(){selSlot={cat:'weapon',idx:i};renderLD();renderPicker();});
    slotRow.appendChild(sl);
  });
  if(def.slots.shield){
    const sid=ld.shield;const s=sid?ITEMS[sid]:null;
    const isA=selSlot&&selSlot.cat==='shield';
    const sl=document.createElement('div');
    sl.className='eq-slot'+(sid?' filled':'')+(isA?' aslot':'');
    sl.innerHTML='<div class="sl-label">'+def.slots.shield+' Shield</div>'+
      '<div class="sl-content'+(sid?'':' empty')+'">'+(s?'\u{1F6E1} '+s.name:'-- Empty --')+'</div>'+
      (s?'<div class="sl-stat">'+s.desc+'</div>':'');
    sl.addEventListener('click',function(){selSlot={cat:'shield',idx:0};renderLD();renderPicker();});
    slotRow.appendChild(sl);
  }
  if(def.slots.armor){
    const aid=ld.armor;const a=aid?ITEMS[aid]:null;
    const isA=selSlot&&selSlot.cat==='armor';
    const sl=document.createElement('div');
    sl.className='eq-slot'+(aid?' filled':'')+(isA?' aslot':'');
    sl.innerHTML='<div class="sl-label">'+def.slots.armor+' Armor</div>'+
      '<div class="sl-content'+(aid?'':' empty')+'">'+(a?'\u{1F530} '+a.name:'-- Empty --')+'</div>'+
      (a?'<div class="sl-stat">'+a.desc+'</div>':'');
    sl.addEventListener('click',function(){selSlot={cat:'armor',idx:0};renderLD();renderPicker();});
    slotRow.appendChild(sl);
  }
  if(selSlot) renderPicker(); else picker.style.display='none';
}

function renderPicker(){
  const picker=document.getElementById('item-picker');
  const lbl=document.getElementById('ip-label');
  const list=document.getElementById('ip-list');
  if(!selSlot||!selType){picker.style.display='none';return;}
  picker.style.display='block';list.innerHTML='';
  const def=PDEFS[selType];const ld=loadout[selType];
  let reqSize,reqCat;
  if(selSlot.cat==='weapon'){
    reqSize=def.slots.weapons[selSlot.idx].size;reqCat='weapon';
    lbl.textContent=reqSize.toUpperCase()+' WEAPON SLOT '+(selSlot.idx+1);
  }else if(selSlot.cat==='shield'){
    reqSize=def.slots.shield;reqCat='shield';
    lbl.textContent=reqSize.toUpperCase()+' SHIELD SLOT';
  }else{
    reqSize=def.slots.armor;reqCat='armor';
    lbl.textContent=reqSize.toUpperCase()+' ARMOR SLOT';
  }
  const rem=document.createElement('div');
  rem.className='ip-item';
  rem.innerHTML='<div>Remove</div><div class="ip-stat">Empty slot</div>';
  rem.addEventListener('click',function(){equip(null);});
  list.appendChild(rem);
  // Current item in this slot doesn't consume an 'extra' copy for availability
  const curSlotId=selSlot.cat==='weapon'?ld.weapons[selSlot.idx]:ld[selSlot.cat];
  const matches=Object.values(ITEMS).filter(function(it){
    if(it.cat!==reqCat||!slotAccepts(reqSize,it.size)) return false;
    // Available = owned - equipped elsewhere; current slot's item doesn't count against itself
    const avail=invAvailable(it.id)+(curSlotId===it.id?1:0);
    return avail>0;
  });
  if(!matches.length){
    const none=document.createElement('div');
    none.className='ip-item locked';
    none.innerHTML='<div>No items available</div><div class="ip-stat">Buy from Store</div>';
    list.appendChild(none);
  }
  matches.forEach(function(item){
    const curId=selSlot.cat==='weapon'?ld.weapons[selSlot.idx]:ld[selSlot.cat];
    const total=invCount(item.id);
    const avail=invAvailable(item.id)+(curId===item.id?1:0);
    const el=document.createElement('div');
    el.className='ip-item'+(curId===item.id?' cur':'');
    el.innerHTML='<div>'+typeIcon(item.type)+' '+item.name+
      ' <span style="color:var(--dim);font-size:.58rem">('+avail+'/'+total+')</span></div>'
      +'<div class="ip-stat">'+item.desc+'</div>';
    el.addEventListener('click',function(){equip(item.id);});
    list.appendChild(el);
  });
}

function equip(id){
  if(!selSlot||!selType) return;
  const ld=loadout[selType];
  if(selSlot.cat==='weapon') ld.weapons[selSlot.idx]=id;
  else ld[selSlot.cat]=id;
  renderPGrid();renderLD();
}

// ============================================================
//  STORE UI
// ============================================================
const FILTERS=['all','cannon','laser','missile','shield','armor','light','medium','heavy'];
function buildStoreFilters(){
  const cont=document.getElementById('store-filters');
  FILTERS.forEach(function(f){
    const btn=document.createElement('button');
    btn.className='fb'+(f==='all'?' on':'');
    btn.textContent=f.toUpperCase();
    btn.dataset.filt=f;
    btn.addEventListener('click',function(){
      sfilt=f;
      document.querySelectorAll('.fb').forEach(function(b){b.classList.remove('on');});
      btn.classList.add('on');renderStore();
    });
    cont.appendChild(btn);
  });
}

function renderStore(){
  goldDisplay();
  const g=document.getElementById('store-grid');g.innerHTML='';
  const items=Object.values(ITEMS).filter(function(it){
    return sfilt==='all'||it.type===sfilt||it.size===sfilt;
  });
  items.sort(function(a,b){return a.price-b.price;});
  items.forEach(function(item){
    const owned=invCount(item.id)>0;
    const card=document.createElement('div');card.className='sc';
    let extra='';
    if(item.shieldHp) extra+='  '+item.shieldHp+'hp +'+item.shieldRegen+'/turn';
    if(item.armorHp)  extra+='  '+item.armorHp+'hp no regen';
    const tags='<span class="tag '+item.type+'">'+item.type.toUpperCase()+'</span>'+
      '<span class="tag '+item.size+'">'+item.size.toUpperCase()+'</span>'+
      '<span class="tag '+item.quality+'">'+item.quality.toUpperCase()+'</span>';
    const ownedCount=invCount(item.id);
    const ownedLabel=ownedCount>0?'OWNED x'+ownedCount:(item.price===0?'FREE':'Cost: '+item.price+'g');
    card.innerHTML='<div class="sc-name">'+typeIcon(item.type)+' '+item.name+'</div>'+
      '<div class="sc-tags">'+tags+'</div>'+
      '<div class="sc-stat">'+item.desc+extra+'</div>'+
      '<div class="sc-price'+(ownedCount>0?' owned':'')+'">'+ownedLabel+'</div>';
    const btn=document.createElement('button');
    btn.className='buy-btn';
    btn.textContent='BUY'+(ownedCount>0?' ('+ownedCount+')':'');
    btn.addEventListener('click',function(){buyItem(item.id);});
    card.appendChild(btn);g.appendChild(card);
  });
}

function buyItem(id){
  const item=ITEMS[id];
  if(!item) return;
  if(playerGold<item.price){alert('Not enough gold!');return;}
  playerGold-=item.price;invAdd(id);
  goldDisplay();renderStore();
}

// ============================================================
//  BATTLE STATE
// ============================================================
const BS=Math.min(window.innerWidth-34,window.innerHeight-230,520);
document.documentElement.style.setProperty('--bs',BS+'px');

let board=[], currentTurn='w', selPiece=null, movedT=false;
// weaponsFired: Map of "r,c" -> Set of weapon indices that have fired this turn
let weaponsFired=new Map();
let pendingWeapon=null;  // {ar,ac,targets[],weaponIdx} — waiting for player to pick target
let aiPending=false;

const INIT=[
  ['bR','bN','bB','bQ','bK','bB','bN','bR'],
  ['bP','bP','bP','bP','bP','bP','bP','bP'],
  [null,null,null,null,null,null,null,null],
  [null,null,null,null,null,null,null,null],
  [null,null,null,null,null,null,null,null],
  [null,null,null,null,null,null,null,null],
  ['wP','wP','wP','wP','wP','wP','wP','wP'],
  ['wR','wN','wB','wQ','wK','wB','wN','wR']
];

function mkPiece(code){
  if(!code) return null;
  const color=code[0],type=code[1],def=PDEFS[type];
  const ld=color==='w'?loadout[type]:{weapons:[...def.dw],shield:def.ds,armor:def.da};
  const shieldItem = ld.shield ? Object.assign({},ITEMS[ld.shield]) : null;
  const armorItem  = ld.armor  ? Object.assign({},ITEMS[ld.armor])  : null;
  return{color,type,hp:def.hp,maxHp:def.hp,
    weapons:ld.weapons.map(function(wid){return wid?Object.assign({},ITEMS[wid]):null;}),
    shield:shieldItem,
    currentShieldHp: shieldItem ? shieldItem.shieldHp : 0,
    armor:armorItem,
    currentArmorHp:  armorItem  ? armorItem.armorHp   : 0};
}

function startBattle(){
  board=INIT.map(function(r){return r.map(mkPiece);});
  currentTurn='w';selPiece=null;movedT=false;
  weaponsFired=new Map();pendingWeapon=null;aiPending=false;
  document.getElementById('gameover').classList.remove('show');
  document.getElementById('ai-msg').classList.remove('show');
  hideWeaponPicker();
  showScreen('battle');renderBoard();updateBUI();ANIM.resize();
  setLog('Select a piece to move or attack. All attackable enemies shown in red.');
}

// ============================================================
//  HELPERS
// ============================================================
function pcKey(r,c){return r+','+c;}

// Has this weapon index been fired by the piece at (r,c) this turn?
function weaponFired(r,c,wIdx){
  const k=pcKey(r,c);
  return weaponsFired.has(k)&&weaponsFired.get(k).has(wIdx);
}

// Mark weapon wIdx on piece at (r,c) as fired
function markWeaponFired(r,c,wIdx){
  const k=pcKey(r,c);
  if(!weaponsFired.has(k)) weaponsFired.set(k,new Set());
  weaponsFired.get(k).add(wIdx);
}

// Does piece at (r,c) have any unfired weapons that have targets?
function hasUnfiredWeaponsWithTargets(r,c){
  const p=board[r][c];if(!p) return false;
  const opp=p.color==='w'?'b':'w';
  for(let i=0;i<p.weapons.length;i++){
    if(!p.weapons[i]) continue;
    if(weaponFired(r,c,i)) continue;
    if(weapTargets(r,c,p.weapons[i],opp).length>0) return true;
  }
  return false;
}

// All enemy cells reachable by unfired weapons of piece at (r,c)
function getUnfiredAtkCells(r,c){
  const p=board[r][c];if(!p) return[];
  const opp=p.color==='w'?'b':'w';
  const cells=[];
  for(let i=0;i<p.weapons.length;i++){
    if(!p.weapons[i]||weaponFired(r,c,i)) continue;
    weapTargets(r,c,p.weapons[i],opp).forEach(function(t){
      if(!cells.some(function(c2){return c2[0]===t[0]&&c2[1]===t[1];})) cells.push(t);
    });
  }
  return cells;
}

// ALL enemy cells any white piece can currently attack with unfired weapons
function getAllAtkCells(){
  const cells=[];
  for(let r=0;r<8;r++){
    for(let c=0;c<8;c++){
      if(board[r][c]&&board[r][c].color==='w'){
        getUnfiredAtkCells(r,c).forEach(function(t){
          if(!cells.some(function(c2){return c2[0]===t[0]&&c2[1]===t[1];})) cells.push(t);
        });
      }
    }
  }
  return cells;
}

// ============================================================
//  MOVEMENT & TARGETING
// ============================================================
function inB(r,c){return r>=0&&r<8&&c>=0&&c<8;}

function getMoves(row,col){
  const p=board[row][col];if(!p) return[];
  const t=p.type,cells=[];
  function empty(r,c){return inB(r,c)&&!board[r][c];}
  function slide(dr,dc){let r=row+dr,c=col+dc;while(empty(r,c)){cells.push([r,c]);r+=dr;c+=dc;}}
  if(t==='P'){[[-1,0],[1,0],[0,-1],[0,1]].forEach(function(d){if(empty(row+d[0],col+d[1]))cells.push([row+d[0],col+d[1]]);});}
  else if(t==='N'){[[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]].forEach(function(d){if(empty(row+d[0],col+d[1]))cells.push([row+d[0],col+d[1]]);});}
  else if(t==='K'){[[-1,-1],[-1,0],[-1,1],[0,-1],[0,1],[1,-1],[1,0],[1,1]].forEach(function(d){if(empty(row+d[0],col+d[1]))cells.push([row+d[0],col+d[1]]);});}
  else if(t==='R'){[[1,0],[-1,0],[0,1],[0,-1]].forEach(function(d){slide(d[0],d[1]);});}
  else if(t==='B'){[[1,1],[1,-1],[-1,1],[-1,-1]].forEach(function(d){slide(d[0],d[1]);});}
  else if(t==='Q'){[[1,0],[-1,0],[0,1],[0,-1],[1,1],[1,-1],[-1,1],[-1,-1]].forEach(function(d){slide(d[0],d[1]);});}
  return cells;
}

function weapTargets(row,col,weapon,opp){
  const targets=[];
  const isMissile=weapon.pattern==='omni';
  let dirs;
  if(weapon.pattern==='diagonal') dirs=[[-1,-1],[-1,1],[1,-1],[1,1]];
  else if(weapon.pattern==='straight') dirs=[[-1,0],[1,0],[0,-1],[0,1]];
  else dirs=[[-1,-1],[-1,1],[1,-1],[1,1],[-1,0],[1,0],[0,-1],[0,1]];
  dirs.forEach(function(d){
    for(let step=1;step<=weapon.range;step++){
      const r=row+d[0]*step,c=col+d[1]*step;
      if(!inB(r,c)) break;
      if(isMissile){
        if(step>=2&&board[r][c]&&board[r][c].color===opp) targets.push([r,c]);
      }else{
        if(board[r][c]){if(board[r][c].color===opp) targets.push([r,c]); break;}
      }
    }
  });
  return targets;
}

// Which weapon indices on piece at (ar,ac) can reach (tr,tc) and are unfired?
function unfiredWeaponsFor(ar,ac,tr,tc){
  const p=board[ar][ac];if(!p) return[];
  const opp=p.color==='w'?'b':'w';
  const result=[];
  for(let i=0;i<p.weapons.length;i++){
    if(!p.weapons[i]||weaponFired(ar,ac,i)) continue;
    if(weapTargets(ar,ac,p.weapons[i],opp).some(function(t){return t[0]===tr&&t[1]===tc;}))
      result.push(i);
  }
  return result;
}

// ============================================================
//  WEAPON PICKER UI  (shown when piece has multiple weapons for a target)
// ============================================================
function showWeaponPicker(ar,ac,tr,tc,weapIdxList){
  pendingWeapon={ar,ac,tr,tc};
  const p=board[ar][ac];
  const box=document.getElementById('wpick-box');
  const list=document.getElementById('wpick-list');
  box.style.display='flex';
  list.innerHTML='';
  weapIdxList.forEach(function(wIdx){
    const w=p.weapons[wIdx];
    const fired=weaponFired(ar,ac,wIdx);
    const btn=document.createElement('button');
    btn.className='wpick-btn'+(fired?' fired':'');
    btn.disabled=fired;
    btn.innerHTML=typeIcon(w.type)+' <b>'+w.name+'</b><br><small>'+w.desc+'</small>';
    btn.addEventListener('click',function(){
      hideWeaponPicker();
      fireSingleWeapon(ar,ac,tr,tc,wIdx);
    });
    list.appendChild(btn);
  });
  const cancel=document.createElement('button');
  cancel.className='wpick-btn cancel';
  cancel.textContent='Cancel';
  cancel.addEventListener('click',function(){hideWeaponPicker();selPiece=null;renderBoard();});
  list.appendChild(cancel);
}

function hideWeaponPicker(){
  document.getElementById('wpick-box').style.display='none';
  pendingWeapon=null;
}

// ============================================================
//  FIRE SINGLE WEAPON
// ============================================================
// Damage fractions per layer per weapon type:
//   Shield: Kinetic(cannon)=80%  Heat(laser)=100%  Mixed(missile)=90%
//   Armor:  Kinetic(cannon)=100% Heat(laser)=70%   Mixed(missile)=85%
// Damage chain: Shield -> Armor -> Piece HP, overkill flows through each layer.
function dmgFrac(layer, wtype){
  if(layer==='shield'){
    if(wtype==='laser')  return 1.0;
    if(wtype==='cannon') return 0.8;
    return 0.9;
  } else { // armor
    if(wtype==='cannon') return 1.0;
    if(wtype==='laser')  return 0.7;
    return 0.85;
  }
}

// Returns {shieldDmg, armorDmg, pieceDmg, total}
function applyDmg(target, raw, weaponType){
  let remaining=raw;
  let shieldDmg=0, armorDmg=0, pieceDmg=0;

  // Layer 1: Shield
  if(target.shield && target.currentShieldHp>0){
    const f=dmgFrac('shield', weaponType);
    const toShield=Math.round(remaining*f);
    const absorbed=Math.min(toShield, target.currentShieldHp);
    target.currentShieldHp=Math.max(0, target.currentShieldHp-toShield);
    shieldDmg=absorbed;
    remaining=Math.round(remaining*(1-f))+(toShield-absorbed);
  }

  // Layer 2: Armor
  if(remaining>0 && target.armor && target.currentArmorHp>0){
    const f=dmgFrac('armor', weaponType);
    const toArmor=Math.round(remaining*f);
    const absorbed=Math.min(toArmor, target.currentArmorHp);
    target.currentArmorHp=Math.max(0, target.currentArmorHp-toArmor);
    armorDmg=absorbed;
    remaining=Math.round(remaining*(1-f))+(toArmor-absorbed);
  }

  // Layer 3: Piece HP
  if(remaining>0){
    target.hp=Math.max(0, target.hp-remaining);
    pieceDmg=remaining;
  }

  return {shieldDmg, armorDmg, pieceDmg, total:shieldDmg+armorDmg+pieceDmg,
    _shieldBroke: shieldDmg>0 && target.currentShieldHp===0,
    _armorBroke:  armorDmg>0  && target.currentArmorHp===0};
}

// ============================================================
//  SOUND ENGINE — Web Audio API, fully procedural
// ============================================================
const AC = (function(){
  try{ return new (window.AudioContext||window.webkitAudioContext)(); }
  catch(e){ return null; }
})();

function resumeAC(){
  if(AC && AC.state==='suspended') AC.resume();
}

// Master gain
const masterGain = AC ? (function(){
  const g=AC.createGain(); g.gain.value=0.5; g.connect(AC.destination); return g;
})() : null;

function playSound(fn){
  if(!AC||!masterGain) return;
  resumeAC();
  try{ fn(AC, masterGain); } catch(e){}
}

// ── Helpers ──────────────────────────────────────────────────
function osc(ac, type, freq, startT, endT, gainPeak, gainEnd, dest){
  const o=ac.createOscillator();
  const g=ac.createGain();
  o.type=type; o.frequency.setValueAtTime(freq,startT);
  g.gain.setValueAtTime(0,startT);
  g.gain.linearRampToValueAtTime(gainPeak, startT+0.01);
  g.gain.exponentialRampToValueAtTime(Math.max(gainEnd,0.0001), endT);
  o.connect(g); g.connect(dest);
  o.start(startT); o.stop(endT+0.05);
}

function noise(ac, dur, gainPeak, gainEnd, filterFreq, dest){
  const buf=ac.createBuffer(1,Math.ceil(ac.sampleRate*dur),ac.sampleRate);
  const d=buf.getChannelData(0);
  for(let i=0;i<d.length;i++) d[i]=(Math.random()*2-1);
  const src=ac.createBufferSource();
  src.buffer=buf;
  const f=ac.createBiquadFilter();
  f.type='lowpass'; f.frequency.value=filterFreq;
  const g=ac.createGain();
  const t=ac.currentTime;
  g.gain.setValueAtTime(gainPeak,t);
  g.gain.exponentialRampToValueAtTime(Math.max(gainEnd,0.0001),t+dur);
  src.connect(f); f.connect(g); g.connect(dest);
  src.start(t); src.stop(t+dur+0.05);
}

// ── FIRE sounds ──────────────────────────────────────────────
function sndCannonFire(counter){
  playSound(function(ac,master){
    const t=ac.currentTime;
    const pitch = counter ? 0.85 : 1.0;
    // Low boom
    osc(ac,'sine',  80*pitch, t, t+0.35, 0.7, 0.001, master);
    osc(ac,'sine',  45*pitch, t, t+0.5,  0.5, 0.001, master);
    // Noise burst
    noise(ac, 0.18, 0.6, 0.001, 400, master);
    // Click attack
    osc(ac,'square',200*pitch, t, t+0.06, 0.3, 0.001, master);
  });
}

function sndLaserFire(counter){
  playSound(function(ac,master){
    const t=ac.currentTime;
    const pitch = counter ? 1.3 : 1.0;
    // Descending zap
    const o=ac.createOscillator();
    const g=ac.createGain();
    o.type='sawtooth';
    o.frequency.setValueAtTime(1800*pitch, t);
    o.frequency.exponentialRampToValueAtTime(300*pitch, t+0.22);
    g.gain.setValueAtTime(0.5,t);
    g.gain.exponentialRampToValueAtTime(0.001, t+0.25);
    o.connect(g); g.connect(master);
    o.start(t); o.stop(t+0.3);
    // High buzz layer
    osc(ac,'square', 2400*pitch, t, t+0.08, 0.2, 0.001, master);
  });
}

function sndMissileFire(counter){
  playSound(function(ac,master){
    const t=ac.currentTime;
    const pitch = counter ? 0.85 : 1.0;
    // High-pitch whoosh — noise filtered through a highpass that sweeps upward then cuts
    const buf=ac.createBuffer(1,Math.ceil(ac.sampleRate*0.5),ac.sampleRate);
    const d=buf.getChannelData(0);
    for(let i=0;i<d.length;i++) d[i]=(Math.random()*2-1);
    const src=ac.createBufferSource(); src.buffer=buf;
    // Highpass sweep: starts mid, rockets up
    const hp=ac.createBiquadFilter();
    hp.type='highpass';
    hp.frequency.setValueAtTime(400*pitch, t);
    hp.frequency.exponentialRampToValueAtTime(4000*pitch, t+0.28);
    hp.Q.value=2.5;
    // Narrow bandpass on top for the "whistle" character
    const bp=ac.createBiquadFilter();
    bp.type='bandpass';
    bp.frequency.setValueAtTime(1200*pitch, t);
    bp.frequency.exponentialRampToValueAtTime(5500*pitch, t+0.28);
    bp.Q.value=3.0;
    const g=ac.createGain();
    g.gain.setValueAtTime(0.0, t);
    g.gain.linearRampToValueAtTime(0.7, t+0.06);   // fast attack
    g.gain.exponentialRampToValueAtTime(0.001, t+0.45); // tail off
    src.connect(hp); hp.connect(bp); bp.connect(g); g.connect(master);
    src.start(t); src.stop(t+0.5);
    // Thin high oscillator whistle riding over the noise
    const wo=ac.createOscillator();
    const wg=ac.createGain();
    wo.type='sine';
    wo.frequency.setValueAtTime(1800*pitch, t);
    wo.frequency.exponentialRampToValueAtTime(4200*pitch, t+0.25);
    wg.gain.setValueAtTime(0.18, t);
    wg.gain.exponentialRampToValueAtTime(0.001, t+0.3);
    wo.connect(wg); wg.connect(master);
    wo.start(t); wo.stop(t+0.35);
  });
}

// ── HIT sounds ───────────────────────────────────────────────
function sndHitShield(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // High energy deflection ping — rising then falling
    const o=ac.createOscillator();
    const g=ac.createGain();
    o.type='sine';
    o.frequency.setValueAtTime(1200, t);
    o.frequency.linearRampToValueAtTime(1800, t+0.04);
    o.frequency.exponentialRampToValueAtTime(600, t+0.3);
    g.gain.setValueAtTime(0.55, t);
    g.gain.exponentialRampToValueAtTime(0.001, t+0.35);
    o.connect(g); g.connect(master);
    o.start(t); o.stop(t+0.4);
    // Shimmer
    osc(ac,'sine', 3200, t, t+0.12, 0.15, 0.001, master);
  });
}

function sndHitShieldBreak(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // Shield break — descending shatter
    osc(ac,'sine',  1400, t,      t+0.15, 0.6,  0.001, master);
    osc(ac,'sine',   700, t+0.05, t+0.3,  0.45, 0.001, master);
    osc(ac,'sine',   350, t+0.1,  t+0.45, 0.3,  0.001, master);
    noise(ac, 0.3, 0.4, 0.001, 3000, master);
  });
}

function sndHitArmor(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // Metallic clang
    osc(ac,'square', 180, t,      t+0.18, 0.5,  0.001, master);
    osc(ac,'sine',   320, t,      t+0.22, 0.35, 0.001, master);
    osc(ac,'sine',   520, t,      t+0.12, 0.2,  0.001, master);
    noise(ac, 0.12, 0.35, 0.001, 1200, master);
  });
}

function sndHitArmorBreak(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // Armor crack — lower and heavier
    osc(ac,'sawtooth', 140, t,      t+0.25, 0.55, 0.001, master);
    osc(ac,'square',   90,  t+0.05, t+0.4,  0.45, 0.001, master);
    noise(ac, 0.28, 0.5, 0.001, 800, master);
  });
}

function sndHitHull(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // Dull thud — direct damage to piece
    osc(ac,'sine',  95, t,      t+0.28, 0.6,  0.001, master);
    osc(ac,'sine',  60, t+0.02, t+0.4,  0.45, 0.001, master);
    noise(ac, 0.15, 0.3, 0.001, 500, master);
  });
}

function sndDestroy(){
  playSound(function(ac,master){
    const t=ac.currentTime;
    // Explosion — layered low boom + noise burst
    osc(ac,'sine',  120, t,      t+0.12, 0.8,  0.001, master);
    osc(ac,'sine',   60, t+0.05, t+0.55, 0.65, 0.001, master);
    osc(ac,'sine',   35, t+0.1,  t+0.7,  0.5,  0.001, master);
    noise(ac, 0.55, 0.75, 0.001, 600,  master);
    noise(ac, 0.3,  0.5,  0.001, 2400, master);
  });
}

// Play fire sound for a weapon, optionally as counter
function sndFire(weapType, isCounter){
  if(weapType==='cannon')  sndCannonFire(isCounter);
  else if(weapType==='laser')   sndLaserFire(isCounter);
  else if(weapType==='missile') sndMissileFire(isCounter);
}

// Play hit sound(s) based on damage result
function sndHit(res, targetDead){
  if(targetDead){ sndDestroy(); return; }
  // Play the highest-priority layer hit (shield > armor > hull)
  // Small delay between layers if multiple are hit
  let delay=0;
  if(res.shieldDmg>0){
    setTimeout(function(){
      // Check if shield broke (currentShieldHp will be 0)
      res._shieldBroke ? sndHitShieldBreak() : sndHitShield();
    }, delay);
    delay+=120;
  }
  if(res.armorDmg>0){
    setTimeout(function(){
      res._armorBroke ? sndHitArmorBreak() : sndHitArmor();
    }, delay);
    delay+=120;
  }
  if(res.pieceDmg>0){
    setTimeout(function(){ sndHitHull(); }, delay);
  }
}


// ============================================================
//  ANIMATION ENGINE — canvas overlay projectiles + damage numbers
// ============================================================
const ANIM = (function(){
  let canvas=null, ctx=null, cellSz=0, boardOff={x:0,y:0};
  const particles=[];
  let raf=null;

  function init(){
    canvas=document.getElementById('anim-canvas');
    if(!canvas) return;
    ctx=canvas.getContext('2d');
    resize();
    window.addEventListener('resize',resize);
    loop();
  }

  function resize(){
    const board=document.getElementById('board');
    if(!board||!canvas) return;
    const br=board.getBoundingClientRect();
    const cr=canvas.parentElement.getBoundingClientRect();
    cellSz=br.width/8;
    canvas.width=br.width;
    canvas.height=br.height;
    canvas.style.width=br.width+'px';
    canvas.style.height=br.height+'px';
    boardOff={x:br.left-cr.left, y:br.top-cr.top};
    canvas.style.left=boardOff.x+'px';
    canvas.style.top=boardOff.y+'px';
  }

  // Cell center in canvas coords
  function cellCenter(r,c){
    return {x:(c+0.5)*cellSz, y:(r+0.5)*cellSz};
  }

  function loop(){
    raf=requestAnimationFrame(loop);
    if(!ctx) return;
    ctx.clearRect(0,0,canvas.width,canvas.height);
    const now=performance.now();
    for(let i=particles.length-1;i>=0;i--){
      const p=particles[i];
      p.update(now);
      p.draw(ctx);
      if(p.dead) particles.splice(i,1);
    }
  }

  // ── Projectiles ──────────────────────────────────────────────

  // CANNON: solid orange/yellow ball that leaves a brief trail
  function spawnCannon(ar,ac,tr,tc,delay){
    const start=performance.now()+delay;
    const dur=220;
    const trail=[];
    particles.push({
      dead:false,
      update(now){
        if(now<start){return;}
        const t=Math.min(1,(now-start)/dur);
        const s=cellCenter(ar,ac), e=cellCenter(tr,tc);
        const x=s.x+(e.x-s.x)*t, y=s.y+(e.y-s.y)*t;
        trail.push({x,y,age:0});
        for(const pt of trail) pt.age+=(now-start)/dur*0.08;
        if(t>=1) this.dead=true;
      },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=Math.min(1,(now2-start)/dur);
        const s=cellCenter(ar,ac),e=cellCenter(tr,tc);
        const x=s.x+(e.x-s.x)*t,y=s.y+(e.y-s.y)*t;
        // Trail
        for(let i=0;i<trail.length;i++){
          const pt=trail[i];
          const a=Math.max(0,0.6-pt.age);
          ctx.beginPath();
          ctx.arc(pt.x,pt.y,3,0,Math.PI*2);
          ctx.fillStyle=`rgba(255,160,30,${a})`;
          ctx.fill();
        }
        // Ball
        ctx.beginPath();
        ctx.arc(x,y,5,0,Math.PI*2);
        ctx.fillStyle='#ffcc44';
        ctx.shadowColor='#ff8800';
        ctx.shadowBlur=10;
        ctx.fill();
        ctx.shadowBlur=0;
      }
    });
  }

  // LASER: instant bright beam that flashes and fades
  function spawnLaser(ar,ac,tr,tc,delay){
    const start=performance.now()+delay;
    const dur=280;
    particles.push({
      dead:false,
      update(now){ if(now>start+dur) this.dead=true; },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=Math.min(1,(now2-start)/dur);
        const s=cellCenter(ar,ac),e=cellCenter(tr,tc);
        // Fade in fast, hold, then fade out
        const alpha = t<0.15 ? t/0.15 : t<0.6 ? 1 : 1-(t-0.6)/0.4;
        ctx.save();
        ctx.beginPath();
        ctx.moveTo(s.x,s.y);
        ctx.lineTo(s.x+(e.x-s.x)*Math.min(1,t/0.15), s.y+(e.y-s.y)*Math.min(1,t/0.15));
        ctx.strokeStyle=`rgba(80,220,255,${alpha})`;
        ctx.lineWidth=3;
        ctx.shadowColor='#00ddff';
        ctx.shadowBlur=12;
        ctx.stroke();
        // Inner bright core
        ctx.beginPath();
        ctx.moveTo(s.x,s.y);
        ctx.lineTo(s.x+(e.x-s.x)*Math.min(1,t/0.15), s.y+(e.y-s.y)*Math.min(1,t/0.15));
        ctx.strokeStyle=`rgba(200,255,255,${alpha*0.8})`;
        ctx.lineWidth=1;
        ctx.shadowBlur=0;
        ctx.stroke();
        ctx.restore();
      }
    });
  }

  // MISSILE: small triangle that arcs toward target with smoke trail
  function spawnMissile(ar,ac,tr,tc,delay){
    const start=performance.now()+delay;
    const dur=320;
    const smoke=[];
    particles.push({
      dead:false,
      update(now){
        if(now<start) return;
        const t=Math.min(1,(now-start)/dur);
        const s=cellCenter(ar,ac),e=cellCenter(tr,tc);
        // Slight arc using quadratic bezier midpoint
        const mx=(s.x+e.x)/2-(e.y-s.y)*0.15;
        const my=(s.y+e.y)/2+(e.x-s.x)*0.15;
        const x=Math.pow(1-t,2)*s.x+2*(1-t)*t*mx+t*t*e.x;
        const y=Math.pow(1-t,2)*s.y+2*(1-t)*t*my+t*t*e.y;
        smoke.push({x,y,r:3,a:0.5});
        for(const sm of smoke){sm.r+=0.4;sm.a=Math.max(0,sm.a-0.035);}
        if(t>=1) this.dead=true;
      },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=Math.min(1,(now2-start)/dur);
        const s=cellCenter(ar,ac),e=cellCenter(tr,tc);
        const mx=(s.x+e.x)/2-(e.y-s.y)*0.15;
        const my=(s.y+e.y)/2+(e.x-s.x)*0.15;
        const x=Math.pow(1-t,2)*s.x+2*(1-t)*t*mx+t*t*e.x;
        const y=Math.pow(1-t,2)*s.y+2*(1-t)*t*my+t*t*e.y;
        const dx=e.x-s.x, dy=e.y-s.y;
        const angle=Math.atan2(dy,dx);
        // Smoke
        for(const sm of smoke){
          ctx.beginPath();
          ctx.arc(sm.x,sm.y,sm.r,0,Math.PI*2);
          ctx.fillStyle=`rgba(180,180,180,${sm.a})`;
          ctx.fill();
        }
        // Missile body — small triangle pointing in direction
        ctx.save();
        ctx.translate(x,y);
        ctx.rotate(angle);
        ctx.beginPath();
        ctx.moveTo(8,0);
        ctx.lineTo(-5,4);
        ctx.lineTo(-5,-4);
        ctx.closePath();
        ctx.fillStyle='#ff6622';
        ctx.shadowColor='#ff4400';
        ctx.shadowBlur=8;
        ctx.fill();
        // Engine glow
        ctx.beginPath();
        ctx.arc(-5,0,3,0,Math.PI*2);
        ctx.fillStyle='#ffdd00';
        ctx.fill();
        ctx.restore();
      }
    });
  }

  // ── Impact effects ───────────────────────────────────────────

  // SHIELD HIT: blue energy burst rings
  function spawnImpactShield(tr,tc,delay,broke){
    const start=performance.now()+delay;
    const dur=broke?500:350;
    particles.push({
      dead:false,
      update(now){ if(now>start+dur) this.dead=true; },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=(now2-start)/dur;
        const {x,y}=cellCenter(tr,tc);
        const rings=broke?3:2;
        for(let i=0;i<rings;i++){
          const rt=Math.max(0,t-i*0.1);
          const r=rt*cellSz*0.52;
          const a=Math.max(0,1-rt*1.4)*(broke?0.9:0.7);
          ctx.beginPath();
          ctx.arc(x,y,r,0,Math.PI*2);
          ctx.strokeStyle=broke?`rgba(100,180,255,${a})`:`rgba(60,160,255,${a})`;
          ctx.lineWidth=broke?3:2;
          ctx.shadowColor='#44aaff';
          ctx.shadowBlur=broke?14:8;
          ctx.stroke();
          ctx.shadowBlur=0;
        }
        // Flash center on break
        if(broke && t<0.25){
          ctx.beginPath();
          ctx.arc(x,y,cellSz*0.28*(1-t/0.25),0,Math.PI*2);
          ctx.fillStyle=`rgba(180,230,255,${0.6*(1-t/0.25)})`;
          ctx.fill();
        }
      }
    });
  }

  // ARMOR HIT: orange/red sparks burst
  function spawnImpactArmor(tr,tc,delay,broke){
    const start=performance.now()+delay;
    const count=broke?18:10;
    const sparks=Array.from({length:count},()=>({
      angle:Math.random()*Math.PI*2,
      speed:(broke?2.5:1.8)+Math.random()*(broke?2:1.5),
      len:(broke?12:8)+Math.random()*(broke?10:6),
      life:1
    }));
    const dur=broke?500:380;
    particles.push({
      dead:false,
      update(now){ if(now>start+dur) this.dead=true; },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=(now2-start)/dur;
        const {x,y}=cellCenter(tr,tc);
        ctx.save();
        for(const sp of sparks){
          const progress=t;
          const sx=x+Math.cos(sp.angle)*sp.speed*cellSz*0.08*progress*8;
          const sy=y+Math.sin(sp.angle)*sp.speed*cellSz*0.08*progress*8;
          const a=Math.max(0,1-progress*1.3);
          ctx.beginPath();
          ctx.moveTo(sx,sy);
          ctx.lineTo(sx+Math.cos(sp.angle)*sp.len*(1-progress),
                     sy+Math.sin(sp.angle)*sp.len*(1-progress));
          ctx.strokeStyle=broke?`rgba(255,120,20,${a})`:`rgba(255,180,40,${a})`;
          ctx.lineWidth=broke?2:1.5;
          ctx.shadowColor=broke?'#ff4400':'#ffaa00';
          ctx.shadowBlur=6;
          ctx.stroke();
        }
        ctx.restore();
        // Flash
        if(t<0.2){
          const {x:cx,y:cy}=cellCenter(tr,tc);
          ctx.beginPath();
          ctx.arc(cx,cy,cellSz*0.22*(1-t/0.2),0,Math.PI*2);
          ctx.fillStyle=`rgba(255,160,30,${0.5*(1-t/0.2)})`;
          ctx.fill();
        }
      }
    });
  }

  // HULL HIT: red shockwave + screen shake-like flash
  function spawnImpactHull(tr,tc,delay,destroyed){
    const start=performance.now()+delay;
    const dur=destroyed?600:400;
    particles.push({
      dead:false,
      update(now){ if(now>start+dur) this.dead=true; },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=(now2-start)/dur;
        const {x,y}=cellCenter(tr,tc);
        const waves=destroyed?3:1;
        for(let i=0;i<waves;i++){
          const rt=Math.max(0,t-i*0.12);
          const r=rt*cellSz*(destroyed?0.72:0.55);
          const a=Math.max(0,(1-rt*1.2))*(destroyed?0.85:0.65);
          ctx.beginPath();
          ctx.arc(x,y,r,0,Math.PI*2);
          ctx.strokeStyle=`rgba(255,${destroyed?40:80},${destroyed?20:40},${a})`;
          ctx.lineWidth=destroyed?4:2.5;
          ctx.shadowColor='#ff2200';
          ctx.shadowBlur=destroyed?20:10;
          ctx.stroke();
          ctx.shadowBlur=0;
        }
        if(t<0.3){
          ctx.beginPath();
          ctx.arc(x,y,cellSz*0.35*(1-t/0.3),0,Math.PI*2);
          ctx.fillStyle=`rgba(255,60,20,${0.55*(1-t/0.3)})`;
          ctx.fill();
        }
      }
    });
  }

  // DAMAGE NUMBER: floating text
  function spawnDmgNumber(tr,tc,text,color,delay){
    const start=performance.now()+delay;
    const dur=900;
    const ox=(Math.random()-0.5)*cellSz*0.4;
    particles.push({
      dead:false,
      update(now){ if(now>start+dur) this.dead=true; },
      draw(ctx){
        const now2=performance.now();
        if(now2<start) return;
        const t=(now2-start)/dur;
        const {x,y}=cellCenter(tr,tc);
        const fy=y-t*cellSz*0.7;
        const a=t<0.15?t/0.15:Math.max(0,1-(t-0.5)/0.5);
        ctx.save();
        ctx.font=`bold ${Math.round(cellSz*0.28)}px Orbitron,monospace`;
        ctx.textAlign='center';
        ctx.textBaseline='middle';
        ctx.shadowColor=color;
        ctx.shadowBlur=8;
        ctx.fillStyle=color.replace(')',`,${a})`).replace('rgb','rgba');
        ctx.fillText(text, x+ox, fy);
        ctx.restore();
      }
    });
  }

  return {
    init,
    spawnCannon, spawnLaser, spawnMissile,
    spawnImpactShield, spawnImpactArmor, spawnImpactHull,
    spawnDmgNumber,
    resize
  };
})();

// Wire up animation after DOM ready (called from init code at bottom)
function initAnim(){ ANIM.init(); }

// Spawn the right projectile for a weapon type
function animFire(weapType, ar, ac, tr, tc, delay, isCounter){
  const d = delay||0;
  if(weapType==='cannon')  ANIM.spawnCannon(ar,ac,tr,tc,d);
  else if(weapType==='laser')   ANIM.spawnLaser(ar,ac,tr,tc,d);
  else if(weapType==='missile') ANIM.spawnMissile(ar,ac,tr,tc,d);
}

// Spawn impact effects based on damage result
function animImpact(tr, tc, res, destroyed, delay){
  const d=delay||0;
  // Travel time offset — projectile hits slightly after it's fired
  const hitDelay = d + (destroyed ? 0 : 0);
  let impDelay = hitDelay;
  if(res.shieldDmg>0){
    ANIM.spawnImpactShield(tr,tc,impDelay,res._shieldBroke);
    impDelay+=80;
  }
  if(res.armorDmg>0){
    ANIM.spawnImpactArmor(tr,tc,impDelay,res._armorBroke);
    impDelay+=80;
  }
  if(res.pieceDmg>0){
    ANIM.spawnImpactHull(tr,tc,impDelay,destroyed);
  }
  // Damage number — pick color based on what was hit first
  const totalDmg=res.total;
  if(totalDmg>0){
    const numColor = destroyed ? 'rgb(255,60,60)'
      : res.shieldDmg>0 ? 'rgb(80,180,255)'
      : res.armorDmg>0  ? 'rgb(255,140,30)'
      : 'rgb(255,80,80)';
    ANIM.spawnDmgNumber(tr,tc,destroyed?'💥'+totalDmg:'-'+totalDmg, numColor, hitDelay);
  }
}


function flashCell(r,c){
  const el=document.querySelector('[data-row="'+r+'"][data-col="'+c+'"]');
  if(el){el.classList.add('flash');setTimeout(function(){el.classList.remove('flash');},440);}
}

function fireSingleWeapon(ar,ac,tr,tc,wIdx){
  const attacker=board[ar][ac];
  const defender=board[tr][tc];
  if(!attacker||!defender) return;

  markWeaponFired(ar,ac,wIdx);
  const w=attacker.weapons[wIdx];
  const aN=PDEFS[attacker.type].name;
  const dN=PDEFS[defender.type].name;
  const raw=w.damage[0]+Math.floor(Math.random()*(w.damage[1]-w.damage[0]+1));
  sndFire(w.type, false);
  animFire(w.type, ar, ac, tr, tc, 0, false);
  const res=applyDmg(defender,raw,w.type);
  // Delay flash and impact to match projectile travel (~180-220ms)
  const travelMs = w.type==='laser' ? 80 : w.type==='cannon' ? 220 : 320;
  setTimeout(function(){ flashCell(tr,tc); }, travelMs);

  const logs=[];
  let defDead=false;
  // Build hit description across all 3 layers
  const hitParts=[];
  if(res.shieldDmg>0) hitParts.push('shld:'+res.shieldDmg+(defender.currentShieldHp===0?'[X]':''));
  if(res.armorDmg>0)  hitParts.push('armr:'+res.armorDmg+(defender.currentArmorHp===0?'[X]':''));
  if(res.pieceDmg>0)  hitParts.push('pc:'+res.pieceDmg);
  const hitDesc=hitParts.length?hitParts.join(' '):'0dmg';

  if(defender.hp<=0){
    if(attacker.color==='w'){const g=PDEFS[defender.type].gold;if(g>0){playerGold+=g;goldDisplay();}}
    board[tr][tc]=null;defDead=true;
    setTimeout(function(){ sndHit(res, true); animImpact(tr,tc,res,true,0); }, travelMs);
    logs.push(typeIcon(w.type)+' '+aN+' destroys '+dN+' ['+hitDesc+']');
  }else{
    setTimeout(function(){ sndHit(res, false); animImpact(tr,tc,res,false,0); }, travelMs);
    logs.push(typeIcon(w.type)+' '+aN+' hits '+dN+': '+hitDesc+' hp:'+defender.hp+'/'+defender.maxHp);
  }

  // Counter-attack: defender fires back with their best UNFIRED weapon that can reach.
  // Each of the defender's weapons can counter at most once per turn (same rule as attacker).
  if(!defDead){
    const opp2=defender.color==='w'?'b':'w';
    let bestCW=null, bestIdx=-1, bestAvg=-1;
    for(let ci=0;ci<defender.weapons.length;ci++){
      const cw=defender.weapons[ci];
      if(!cw) continue;
      if(weaponFired(tr,tc,ci)) continue;
      if(weapTargets(tr,tc,cw,opp2).some(function(t){return t[0]===ar&&t[1]===ac;})){
        const avg=(cw.damage[0]+cw.damage[1])/2;
        if(avg>bestAvg){bestAvg=avg;bestCW=cw;bestIdx=ci;}
      }
    }
    if(bestCW){
      markWeaponFired(tr,tc,bestIdx);
      const rawC=bestCW.damage[0]+Math.floor(Math.random()*(bestCW.damage[1]-bestCW.damage[0]+1));
      const cTravelMs = bestCW.type==='laser' ? 80 : bestCW.type==='cannon' ? 220 : 320;
      const cDelay = travelMs + 180; // counter fires after initial impact
      setTimeout(function(){
        sndFire(bestCW.type, true);
        animFire(bestCW.type, tr, tc, ar, ac, 0, true);
      }, cDelay);
      const resC=applyDmg(attacker,rawC,bestCW.type);
      const cHitTime = cDelay + cTravelMs;
      setTimeout(function(){
        flashCell(ar,ac);
        sndHit(resC, attacker.hp<=0);
        animImpact(ar,ac,resC,attacker.hp<=0,0);
      }, cHitTime);
      if(attacker.hp<=0){
        board[ar][ac]=null;
        logs.push(typeIcon(bestCW.type)+' '+dN+' counter destroys '+aN+' ('+resC.total+')');
        selPiece=null;
      }else{
        const cParts=[];
        if(resC.shieldDmg>0) cParts.push('shld:'+resC.shieldDmg+(attacker.currentShieldHp===0?'[X]':''));
        if(resC.armorDmg>0)  cParts.push('armr:'+resC.armorDmg+(attacker.currentArmorHp===0?'[X]':''));
        if(resC.pieceDmg>0)  cParts.push('pc:'+resC.pieceDmg);
        const cHitDesc=cParts.join(' ')||'0dmg';
        logs.push(typeIcon(bestCW.type)+' '+dN+' counters: '+cHitDesc+' hp:'+attacker.hp+'/'+attacker.maxHp);
      }
    }else{
      logs.push(dN+' has no weapons left to counter.');
    }
  }

  setLog(logs.join('  /  '));
  checkWin();
  renderBoard();
  updateBUI();
}

// ============================================================
//  CELL CLICK
// ============================================================
function onCell(e){
  resumeAC();
  if(currentTurn!=='w'||aiPending) return;
  if(pendingWeapon) return; // weapon picker is open

  const row=parseInt(e.currentTarget.dataset.row);
  const col=parseInt(e.currentTarget.dataset.col);
  const p=board[row][col];

  // No selection yet
  if(!selPiece){
    if(p&&p.color==='w'){
      selPiece={row,col};renderBoard();showPI(row,col);
      const atks=getUnfiredAtkCells(row,col);
      if(atks.length) setLog('Select enemy to attack, or green square to move.');
      else if(!movedT) setLog('No attack targets. Select green square to move.');
      else setLog('All weapons spent for this piece. Select another.');
    }else{
      setLog('Select one of your pieces.');
    }
    return;
  }

  // Deselect
  if(selPiece.row===row&&selPiece.col===col){selPiece=null;renderBoard();return;}

  // Reselect another own piece
  if(p&&p.color==='w'){selPiece={row,col};renderBoard();showPI(row,col);return;}

  // Try MOVE (empty square, move not yet used)
  if(!movedT&&!p){
    const mvs=getMoves(selPiece.row,selPiece.col);
    if(mvs.some(function(m){return m[0]===row&&m[1]===col;})){
      board[row][col]=board[selPiece.row][selPiece.col];
      board[selPiece.row][selPiece.col]=null;
      // Re-key any weaponsFired entry for the moved piece
      const oldKey=pcKey(selPiece.row,selPiece.col);
      if(weaponsFired.has(oldKey)){
        weaponsFired.set(pcKey(row,col),weaponsFired.get(oldKey));
        weaponsFired.delete(oldKey);
      }
      movedT=true;selPiece=null;
      setLog('Moved. Select any piece to fire its weapons, or end turn.');
      renderBoard();updateBUI();return;
    }
  }

  // Try ATTACK (enemy square)
  if(p&&p.color==='b'){
    const wIdxs=unfiredWeaponsFor(selPiece.row,selPiece.col,row,col);
    if(wIdxs.length===0){
      setLog('No unfired weapons can reach that target from this piece.');
      return;
    }
    if(wIdxs.length===1){
      // Single weapon — fire immediately
      const ar=selPiece.row,ac=selPiece.col;
      fireSingleWeapon(ar,ac,row,col,wIdxs[0]);
      // Keep selPiece so player can fire more weapons / select more targets
      selPiece={row:ar,col:ac};
      if(!board[ar][ac]) selPiece=null; // piece was destroyed by counter
    }else{
      // Multiple weapons — show picker
      showWeaponPicker(selPiece.row,selPiece.col,row,col,wIdxs);
    }
    return;
  }

  // Fallthrough
  if(movedT) setLog('Already moved. Select a piece to fire weapons, or end turn.');
  else setLog('Not a valid move or attack target from this piece.');
}

// ============================================================
//  BOARD RENDER
//  - All attackable enemies always shown red (from any white piece with unfired weapons)
//  - When a piece is selected, also show its specific move squares (green) and
//    the PIECE-SPECIFIC attack highlights (bright red) on top of global red
// ============================================================
function renderBoard(){
  const el=document.getElementById('board');el.innerHTML='';

  // Global: all squares any white piece can attack with unfired weapons
  const globalAtk=new Set();
  // Global: all white piece squares that have at least one unfired weapon with a target
  const globalCanAtk=new Set();
  if(currentTurn==='w'){
    getAllAtkCells().forEach(function(t){globalAtk.add(t[0]*8+t[1]);});
    for(let r=0;r<8;r++){
      for(let c=0;c<8;c++){
        if(board[r][c]&&board[r][c].color==='w'&&hasUnfiredWeaponsWithTargets(r,c)){
          globalCanAtk.add(r*8+c);
        }
      }
    }
  }

  const selMv=new Set();
  const selAtk=new Set();
  if(selPiece){
    if(!movedT) getMoves(selPiece.row,selPiece.col).forEach(function(m){selMv.add(m[0]*8+m[1]);});
    getUnfiredAtkCells(selPiece.row,selPiece.col).forEach(function(a){selAtk.add(a[0]*8+a[1]);});
  }

  for(let r=0;r<8;r++){
    for(let c=0;c<8;c++){
      const p=board[r][c];
      const cell=document.createElement('div');
      const k=r*8+c;
      cell.className='cell '+((r+c)%2===0?'light':'dark');
      cell.dataset.row=r;cell.dataset.col=c;

      if(selPiece&&selPiece.row===r&&selPiece.col===c) cell.classList.add('sel-cell');
      else if(globalCanAtk.has(k))  cell.classList.add('can-atk-dim'); // faded green on attackers
      if(selMv.has(k))         cell.classList.add('mv');
      if(globalAtk.has(k))     cell.classList.add('atk-dim');  // global dim red
      if(selAtk.has(k))        cell.classList.add('atk');       // bright red overrides

      if(p){
        const wrap=document.createElement('div');wrap.className='pw';
        const icon=document.createElement('div');
        icon.className='picon '+(p.color==='w'?'wh':'bl');
        icon.textContent=pieceIcon(p.type,p.color);
        const hpPct=p.hp/p.maxHp;
        const hpC=hpPct>0.6?'var(--hp-green)':hpPct>0.3?'var(--hp-yellow)':'var(--hp-red)';
        const hbw=document.createElement('div');hbw.className='hpbw';
        const hb=document.createElement('div');hb.className='hpb';
        hb.style.width=(hpPct*100)+'%';hb.style.background=hpC;
        hbw.appendChild(hb);wrap.appendChild(icon);wrap.appendChild(hbw);
        // Armor bar (red) — middle bar
        if(p.armor && p.armor.armorHp){
          const ahpPct=p.currentArmorHp/p.armor.armorHp;
          const ahbw=document.createElement('div');ahbw.className='ahpbw';
          const ahb=document.createElement('div');ahb.className='ahpb';
          ahb.style.width=(ahpPct*100)+'%';
          ahbw.appendChild(ahb);wrap.appendChild(ahbw);
        }
        // Shield bar (blue) — top bar
        if(p.shield && p.shield.shieldHp){
          const shpPct=p.currentShieldHp/p.shield.shieldHp;
          const shbw=document.createElement('div');shbw.className='shpbw';
          const shb=document.createElement('div');shb.className='shpb';
          shb.style.width=(shpPct*100)+'%';
          shbw.appendChild(shb);wrap.appendChild(shbw);
        }
        cell.appendChild(wrap);
      }
      cell.addEventListener('click',onCell);
      el.appendChild(cell);
    }
  }
  const ranks=document.getElementById('ranks');ranks.innerHTML='';
  const files=document.getElementById('files');files.innerHTML='';
  for(let i=0;i<8;i++){
    const sr=document.createElement('span');sr.textContent=8-i;ranks.appendChild(sr);
    const sf=document.createElement('span');sf.textContent=String.fromCharCode(97+i);files.appendChild(sf);
  }
}

// ============================================================
//  TURN
// ============================================================
function endTurn(){
  if(currentTurn!=='w') return;
  hideWeaponPicker();
  selPiece=null;movedT=false;
  weaponsFired=new Map();
  regenAllShields('w');   // white's turn ends — regen white shields
  currentTurn='b';updateBUI();renderBoard();
  setLog('AI thinking...');
  aiPending=true;
  document.getElementById('ai-msg').classList.add('show');
  setTimeout(doAI,700);
}

function updateBUI(){
  const ti=document.getElementById('turn-info');
  const ts=document.getElementById('turn-sub');
  const endBtn=document.getElementById('end-turn-btn');
  if(currentTurn==='w'){
    ti.textContent='YOUR TURN';ti.style.color='var(--accent)';
    // All actions depleted = moved AND no white piece has any unfired weapons with targets
    const anyCanStillAtk = (function(){
      for(let r=0;r<8;r++) for(let c=0;c<8;c++)
        if(board[r]&&board[r][c]&&board[r][c].color==='w'&&hasUnfiredWeaponsWithTargets(r,c)) return true;
      return false;
    })();
    const allDone = movedT && !anyCanStillAtk;
    endBtn.classList.toggle('end', allDone);
    if(allDone){
      ts.textContent='All actions done — End Turn.';
    }else if(movedT){
      ts.textContent='Moved. Fire weapons or end turn.';
    }else{
      ts.textContent='Select a piece to move or fire weapons.';
    }
  }else{
    ti.textContent='AI TURN';ti.style.color='var(--accent2)';
    ts.textContent='AI calculating...';
    endBtn.classList.remove('end');
  }
  goldDisplay();
}

function showPI(row,col){
  const p=board[row][col];
  const el=document.getElementById('piece-info');
  if(!p){el.innerHTML='<div style="color:var(--dim);font-size:.7rem;font-style:italic;width:100%;text-align:center">Click a piece to inspect</div>';return;}
  const def=PDEFS[p.type];
  const hpPct=p.hp/p.maxHp;
  const hpC=hpPct>0.6?'var(--hp-green)':hpPct>0.3?'var(--hp-yellow)':'var(--hp-red)';
  const wstr=p.weapons.map(function(w,i){
    if(!w) return '[slot '+(i+1)+' empty]';
    const fired=weaponFired(row,col,i);
    return typeIcon(w.type)+' '+w.name+' ['+w.damage[0]+'-'+w.damage[1]+' r'+w.range+']'+(fired?' SPENT':'');
  }).join(' | ');
  const shpStr=p.shield
    ?'Shield: '+p.currentShieldHp+'/'+p.shield.shieldHp+'hp +'+p.shield.shieldRegen+'/turn'
    :'No shield';
  const ahpStr=p.armor
    ?'Armor: '+p.currentArmorHp+'/'+p.armor.armorHp+'hp'
    :'No armor';
  const dstr=[shpStr, ahpStr].join(' | ');
  el.innerHTML='<div class="pi-icon">'+pieceIcon(p.type,p.color)+'</div>'+
    '<div class="pi-stats">'+
      '<div class="pi-name">'+(p.color==='w'?'White':'Black')+' '+def.name+'</div>'+
      '<div class="pi-hp" style="color:'+hpC+'">'+p.hp+'/'+p.maxHp+' HP</div>'+
      '<div class="pi-w">'+wstr+'</div>'+
      '<div class="pi-w" style="color:#4a8a6a">'+dstr+'</div>'+
    '</div>';
}

// ============================================================
//  SHIELD REGEN — called at the end of each side's turn
// ============================================================
function regenAllShields(color){
  for(let r=0;r<8;r++){
    for(let c=0;c<8;c++){
      const p=board[r][c];
      if(!p||p.color!==color||!p.shield) continue;
      const maxShp=p.shield.shieldHp;
      if(p.currentShieldHp<maxShp){
        p.currentShieldHp=Math.min(maxShp, p.currentShieldHp+p.shield.shieldRegen);
      }
    }
  }
}

// ============================================================
//  AI TURN — each piece fires all weapons, one piece moves
// ============================================================
function shuffle(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));const t=a[i];a[i]=a[j];a[j]=t;}}
function nearestDist(r,c,col){
  let best=999;
  for(let rr=0;rr<8;rr++)for(let cc=0;cc<8;cc++){
    if(board[rr][cc]&&board[rr][cc].color===col) best=Math.min(best,Math.abs(r-rr)+Math.abs(c-cc));
  }
  return best;
}

function doAI(){
  const pcs=[];
  for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(board[r][c]&&board[r][c].color==='b') pcs.push({r,c});
  shuffle(pcs);

  // Fire all weapons from every black piece — routed through fireSingleWeapon
  // so white pieces counter-attack just as black does on the player's turn.
  pcs.forEach(function(pos){
    const {r,c}=pos;
    const attacker=board[r][c];if(!attacker||attacker.color!=='b') return;
    for(let wIdx=0;wIdx<attacker.weapons.length;wIdx++){
      const w=attacker.weapons[wIdx];if(!w) continue;
      if(weaponFired(r,c,wIdx)) continue;
      const tgts=weapTargets(r,c,w,'w');
      if(!tgts.length) continue;
      // Target highest-value piece
      tgts.sort(function(a,b){
        const va=board[a[0]][a[1]]?PDEFS[board[a[0]][a[1]].type].gold:0;
        const vb=board[b[0]][b[1]]?PDEFS[board[b[0]][b[1]].type].gold:0;
        return vb-va;
      });
      const[tr,tc]=tgts[0];
      if(!board[tr][tc]) continue; // already killed by earlier shot
      fireSingleWeapon(r,c,tr,tc,wIdx);
      if(!board[r][c]) break; // attacker was destroyed by a counter-attack
    }
  });

  // Move one piece toward nearest white
  const movable=[];
  for(let r=0;r<8;r++)for(let c=0;c<8;c++)if(board[r][c]&&board[r][c].color==='b') movable.push({r,c});
  shuffle(movable);
  for(const{r,c}of movable){
    const mvs=getMoves(r,c);if(!mvs.length) continue;
    mvs.sort(function(a,b){return nearestDist(a[0],a[1],'w')-nearestDist(b[0],b[1],'w');});
    const[mr,mc]=mvs[0];board[mr][mc]=board[r][c];board[r][c]=null;break;
  }

  document.getElementById('ai-msg').classList.remove('show');
  regenAllShields('b');   // black's turn ends — regen black shields
  aiPending=false;currentTurn='w';movedT=false;weaponsFired=new Map();
  checkWin();updateBUI();renderBoard();
  setLog('AI turn complete. Your turn.');
}

// ============================================================
//  WIN
// ============================================================
function checkWin(){
  let wK=false,bK=false;
  for(let r=0;r<8;r++)for(let c=0;c<8;c++){
    if(board[r][c]&&board[r][c].type==='K'){
      if(board[r][c].color==='w') wK=true; else bK=true;
    }
  }
  if(!wK||!bK){
    document.getElementById('go-title').textContent=(wK?'WHITE':'BLACK')+' WINS';
    document.getElementById('go-sub').textContent='The enemy King has been destroyed.';
    document.getElementById('gameover').classList.add('show');
  }
}

// ============================================================
//  BUTTON WIRING & INIT
// ============================================================
document.getElementById('deploy-btn').addEventListener('click',startBattle);
document.getElementById('end-turn-btn').addEventListener('click',endTurn);
document.getElementById('to-armory-btn').addEventListener('click',goToArmory);
document.getElementById('go-armory-btn').addEventListener('click',goToArmory);
document.getElementById('go-rematch-btn').addEventListener('click',startBattle);

initLoadout();
buildStoreFilters();
goToArmory();
initAnim();
</script>

<div id="wpick-box">
  <div id="wpick-title">SELECT WEAPON TO FIRE</div>
  <div id="wpick-list"></div>
</div>
</body>
</html># my-html-game