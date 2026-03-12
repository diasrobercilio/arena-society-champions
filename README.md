<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Arena Society Champions</title>
<style>
:root{--b1:#041026;--b2:#0a1e49;--b3:#12367c;--c:rgba(8,20,52,.84);--l:rgba(255,255,255,.14);--t:#f8fbff;--m:#b8c7ea;--g:#ffd76a;--u:#7ec3ff;--s:0 14px 34px rgba(0,0,0,.38)}
*{box-sizing:border-box}body{margin:0;padding:12px;font-family:Inter,Arial,sans-serif;color:var(--t);background:radial-gradient(circle at top,rgba(118,170,255,.24),transparent 32%),radial-gradient(circle at bottom,rgba(255,255,255,.06),transparent 25%),linear-gradient(180deg,var(--b3),var(--b2) 46%,var(--b1));min-height:100vh}.app{max-width:560px;margin:auto}
.top,.card,.mini{background:var(--c);backdrop-filter:blur(12px);border:1px solid var(--l);border-radius:24px;padding:16px;margin-bottom:14px;box-shadow:var(--s)}
.top{text-align:center;position:relative;overflow:hidden}.top:before{content:"";position:absolute;inset:-30%;background:radial-gradient(circle,rgba(255,255,255,.1) 0,transparent 35%),radial-gradient(circle at 25% 35%,rgba(90,169,255,.18) 0,transparent 22%),radial-gradient(circle at 75% 35%,rgba(255,255,255,.1) 0,transparent 18%);animation:f 10s linear infinite}
.logo{width:90px;height:90px;margin:2px auto 8px;display:flex;align-items:center;justify-content:center;border-radius:50%;border:1px solid rgba(255,255,255,.18);background:radial-gradient(circle at 30% 30%,rgba(255,255,255,.18),rgba(255,255,255,.04) 50%,transparent 75%);box-shadow:0 0 28px rgba(90,169,255,.18),inset 0 0 22px rgba(255,255,255,.04);position:relative;z-index:1}.logo svg{width:66px;height:66px;opacity:.95}
.badge,.count,.tag,.go,.pill{display:inline-block;border:1px solid rgba(255,255,255,.18);border-radius:999px;background:rgba(255,255,255,.06)}
.badge{margin-bottom:8px;padding:6px 12px;font-size:.72rem;color:#eaf2ff;letter-spacing:.08em;text-transform:uppercase;position:relative;z-index:1}
.title{margin:8px 0 6px;font:900 1.1rem/1 Inter,Arial,sans-serif;letter-spacing:.08em;text-transform:uppercase;text-shadow:0 0 18px rgba(255,255,255,.18);position:relative;z-index:1}
.timer-wrap{position:relative;display:inline-block;z-index:1}.timer{font:900 3rem monospace;color:var(--g);text-shadow:0 0 8px rgba(255,215,106,.46),0 0 18px rgba(255,215,106,.28),0 0 34px rgba(255,215,106,.14);margin:6px 0 8px;animation:p 1.9s ease-in-out infinite}.timer-wrap:after{content:"";position:absolute;left:-10%;top:50%;width:120%;height:10px;transform:translateY(-50%);background:linear-gradient(90deg,transparent,rgba(255,255,255,.24),transparent);filter:blur(8px);animation:sw 3.2s linear infinite}
.score{display:flex;justify-content:space-around;align-items:center;gap:10px;position:relative;z-index:1}.score-box{flex:1}.val{font-size:3rem;font-weight:900;line-height:1}.xmark{font-size:1.7rem;font-weight:900;color:var(--u);text-shadow:0 0 18px rgba(90,169,255,.45)}
.lab,h3,.info,.section{font-size:.82rem;color:var(--m)}.lab{text-transform:uppercase;letter-spacing:.06em}.goals{font-size:.82rem;color:#d6e2ff;min-height:1.2rem;margin-top:6px}
h3{margin:0 0 12px;padding-bottom:7px;text-transform:uppercase;letter-spacing:.08em;border-bottom:1px solid var(--l)}
.btn,.ball,.miss,.mb{border:0;color:#fff;font-weight:800;cursor:pointer;transition:.15s}.btn{width:100%;border-radius:14px;padding:12px;text-transform:uppercase;margin-top:8px;letter-spacing:.04em}.btn:hover:not(:disabled),.ball:hover:not(:disabled),.miss:hover:not(:disabled),.mb:hover{transform:translateY(-1px);filter:brightness(1.08)}.btn:disabled,.ball:disabled,.miss:disabled,select:disabled,input:disabled,textarea:disabled{background:#48516a!important;opacity:.55;cursor:not-allowed}
.g{background:linear-gradient(135deg,#1fc96e,#169d56)}.b{background:linear-gradient(135deg,#418dff,#225fe0)}.o{background:linear-gradient(135deg,#ffae54,#f07e18)}.r{background:linear-gradient(135deg,#ff6f8f,#dd3c61)}.x{background:transparent;border:1px solid var(--l);color:#d7e2ff;font-size:.76rem}
.row{display:flex;justify-content:space-between;align-items:center;background:rgba(255,255,255,.06);padding:8px 10px;margin-bottom:6px;border-radius:12px;gap:8px;border:1px solid rgba(255,255,255,.06)}.player{display:flex;flex-direction:column;gap:2px}.small{font-size:.68rem;color:#c9d8fb}.actions{display:flex;gap:6px}.ball,.miss{border-radius:8px;padding:5px 9px}.ball{background:linear-gradient(135deg,#1fc96e,#169d56)}.miss{background:linear-gradient(135deg,#ff6f8f,#dd3c61)}.pulse{animation:gp .9s ease-in-out infinite;box-shadow:0 0 0 0 rgba(31,201,110,.65),0 0 16px rgba(31,201,110,.55)}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.status{font-size:.84rem;font-weight:800;color:#ffd0d9;display:block;margin-bottom:10px}.ready{color:#93ffbf}
textarea,input,select{background:rgba(0,0,0,.2);color:#fff;border:1px solid var(--l);border-radius:12px}
textarea.names{width:100%;height:132px;padding:14px 14px 14px 42px;margin-bottom:10px;resize:vertical;background:linear-gradient(180deg,rgba(255,255,255,.07),rgba(255,255,255,.03)),rgba(0,0,0,.18);box-shadow:inset 0 0 0 1px rgba(255,255,255,.04),0 0 16px rgba(126,195,255,.06);line-height:1.45}
.names-wrap{position:relative}.names-wrap:before{content:"👥";position:absolute;left:14px;top:12px;font-size:1rem;opacity:.9;z-index:1}
.names-tip{font-size:.74rem;color:#d6e2ff;margin:-2px 0 8px}
.name-stats{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin:-2px 0 10px}
.ns{padding:8px 10px;border-radius:12px;border:1px solid var(--l);background:rgba(255,255,255,.05);font-size:.74rem;text-align:center}
.ns b{display:block;font-size:.95rem;color:#fff;margin-bottom:2px}
.ns.ok b{color:#93ffbf}.ns.warn b{color:#ffd76a}.ns.bad b{color:#ff9fb1}
input,select{padding:10px}
.turno{margin-top:6px;font-size:.88rem;color:#9fd2ff;font-weight:800}.subinfo{margin-top:4px;font-size:.76rem;color:#d7e2ff}
.stack{display:grid;gap:14px;margin-top:4px}.box{position:relative;padding:14px;border-radius:18px;border:1px solid var(--l);background:linear-gradient(180deg,rgba(255,255,255,.06),rgba(255,255,255,.03));overflow:hidden}.box:before{content:"";position:absolute;inset:0;background:radial-gradient(circle at top right,rgba(255,255,255,.08),transparent 32%)}
.result{border-color:rgba(255,215,106,.28);background:linear-gradient(180deg,rgba(255,215,106,.12),rgba(255,255,255,.03)),linear-gradient(180deg,rgba(255,255,255,.05),rgba(255,255,255,.03))}
.queue{border-color:rgba(126,195,255,.2);background:radial-gradient(circle at top left,rgba(126,195,255,.16),transparent 34%),linear-gradient(180deg,rgba(126,195,255,.08),rgba(255,255,255,.03))}
.section{text-transform:uppercase;letter-spacing:.12em;font-size:.72rem;margin-bottom:8px;color:#dbe7ff}.loss{font-size:.95rem;color:#f9d6de;font-weight:800;margin-bottom:4px}.lossn{font-size:1rem;font-weight:800;line-height:1.4;margin-bottom:12px}
.board{position:relative;display:grid;grid-template-columns:1fr auto 1fr;align-items:center;gap:10px;padding:14px 12px;border-radius:18px;background:radial-gradient(circle at top,rgba(255,255,255,.1),transparent 45%),linear-gradient(180deg,rgba(18,37,84,.95),rgba(8,17,44,.96));border:1px solid rgba(255,215,106,.22)}.board:before{content:"FINAL";position:absolute;top:6px;left:50%;transform:translateX(-50%);font-size:.58rem;letter-spacing:.22em;color:#d9e5ff;opacity:.75}.tm{text-align:center;padding-top:10px}.tml{font-size:.68rem;text-transform:uppercase;letter-spacing:.16em;color:#b9c9ef;margin-bottom:6px}.tms{font-size:2rem;font-weight:900}.sep{font-size:1rem;font-weight:900;color:var(--g);padding:0 4px;margin-top:16px}.pnote{margin-top:10px;padding:8px 10px;border-radius:12px;background:rgba(255,215,106,.1);border:1px solid rgba(255,215,106,.14);color:#ffe8a5;font-size:.78rem;font-weight:700;text-align:center}
.head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:12px;padding:10px 12px;border-radius:14px;background:linear-gradient(135deg,rgba(126,195,255,.14),rgba(255,255,255,.04));border:1px solid rgba(126,195,255,.18)}.title2{font-size:.9rem;font-weight:900;letter-spacing:.06em;color:#eef6ff;text-transform:uppercase}.count{min-width:40px;text-align:center;padding:6px 10px;color:#9fd2ff;font-size:.78rem;font-weight:900}
.list{display:grid;gap:10px}
.item{position:relative;display:grid;grid-template-columns:auto 1fr auto;align-items:center;gap:10px;padding:12px;border-radius:16px;background:linear-gradient(135deg,rgba(255,255,255,.08),rgba(255,255,255,.03));border:1px solid rgba(255,255,255,.08);overflow:hidden}
.item:before{content:"";position:absolute;inset:0;background:linear-gradient(90deg,rgba(126,195,255,.1),transparent 55%)}
.item.next{border-color:rgba(255,215,106,.28);background:linear-gradient(135deg,rgba(255,215,106,.16),rgba(255,255,255,.04));box-shadow:0 0 16px rgba(255,215,106,.08)}
.item.next:before{background:linear-gradient(90deg,rgba(255,215,106,.16),transparent 60%)}
.item.next .pos{background:linear-gradient(135deg,#ffd76a,#e5ae1a);color:#18213f}
.item.next .tag{color:#ffe9a6;background:rgba(255,215,106,.1);border-color:rgba(255,215,106,.22)}
.item.next .name{color:#fff8da}
.item.waiting{opacity:.92}
.pos{width:34px;height:34px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.82rem;font-weight:900;background:linear-gradient(135deg,#56a9ff,#2d7dff);box-shadow:0 0 14px rgba(45,125,255,.18);position:relative;z-index:1}.name,.tag,.go{position:relative;z-index:1}.name{font-size:.94rem;font-weight:800}.tag{padding:6px 10px;font-size:.68rem;font-weight:800;text-transform:uppercase;letter-spacing:.08em;color:#dff0ff;background:rgba(126,195,255,.1)}.lead{border-color:rgba(255,215,106,.28);background:linear-gradient(135deg,rgba(255,215,106,.16),rgba(255,255,255,.04))}.lead .pos{background:linear-gradient(135deg,#ffd76a,#e5ae1a);color:#18213f}.lead .tag,.lead .go{color:#ffe9a6;background:rgba(255,215,106,.1)}.go{min-width:54px;text-align:center;padding:7px 10px;font-size:.76rem;font-weight:900;border:1px solid rgba(255,255,255,.12);color:#eef5ff}.empty{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;min-height:100px;border-radius:16px;border:1px dashed rgba(255,255,255,.14);background:linear-gradient(180deg,rgba(255,255,255,.04),rgba(255,255,255,.02));text-align:center;color:#c8d7fa}
.art,.sub,.addw{margin-top:12px;padding-top:10px;border-top:1px solid var(--l)}.subg,.addg{display:grid;grid-template-columns:1fr 1fr;gap:10px}.note{margin-top:8px;font-size:.76rem;color:#cfdcff}.footer{text-align:center;color:#cfdcff;font-size:.72rem;margin-top:2px;opacity:.8}
.modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(2,8,24,.62);backdrop-filter:blur(8px);z-index:9999;padding:18px}.modal.show{display:flex}.mbox{width:min(100%,420px);display:flex;flex-direction:column;border-radius:24px;border:1px solid rgba(255,255,255,.14);background:radial-gradient(circle at top,rgba(126,195,255,.14),transparent 42%),linear-gradient(180deg,rgba(12,24,58,.96),rgba(6,14,38,.98));box-shadow:0 18px 48px rgba(0,0,0,.42);overflow:hidden}.mt{padding:18px 18px 10px;text-align:center}.mi{width:64px;height:64px;margin:0 auto 12px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,rgba(255,215,106,.22),rgba(126,195,255,.18));border:1px solid rgba(255,255,255,.14);font-size:1.7rem}.mti{font-size:1rem;font-weight:900;letter-spacing:.06em;text-transform:uppercase;color:#fff}.mm{padding:0 18px 18px;color:#dbe7ff;line-height:1.45;text-align:center;white-space:pre-line}.ma{display:grid;grid-template-columns:1fr 1fr;gap:10px;padding:0 18px 18px}.single .ma{grid-template-columns:1fr}.ok{background:linear-gradient(135deg,#418dff,#225fe0)}.cancel{background:linear-gradient(135deg,#ff6f8f,#dd3c61)}
.mini{position:sticky;top:8px;z-index:50;padding:8px 12px;border-radius:18px;display:none}.mini.show{display:flex}.mini-in{display:grid;grid-template-columns:1fr auto 1fr auto;gap:10px;align-items:center;width:100%}.mini-t{font:900 1rem monospace;color:var(--g);text-align:center}.mini-s{font-weight:900;font-size:1rem;text-align:center}.mini-x{color:var(--u);font-weight:900}.mini-l{font-size:.62rem;text-transform:uppercase;color:var(--m);letter-spacing:.08em}
@keyframes p{0%,100%{transform:scale(1)}50%{transform:scale(1.02)}}@keyframes sw{0%{transform:translate(-130%,-50%)}100%{transform:translate(130%,-50%)}}@keyframes f{0%{transform:translateX(-2%) rotate(0)}50%{transform:translateX(2%) rotate(180deg)}100%{transform:translateX(-2%) rotate(360deg)}}@keyframes gp{0%{transform:scale(1);box-shadow:0 0 0 0 rgba(31,201,110,.55),0 0 14px rgba(31,201,110,.38)}50%{transform:scale(1.12);box-shadow:0 0 0 10px rgba(31,201,110,0),0 0 24px rgba(31,201,110,.72)}100%{transform:scale(1)}}
</style>
</head>
<body>
<div class="app">
  <div id="mini" class="mini">
    <div class="mini-in">
      <div><div class="mini-l">Time A</div><div id="mA" class="mini-s">0</div></div>
      <div class="mini-x">X</div>
      <div><div class="mini-l">Time B</div><div id="mB" class="mini-s">0</div></div>
      <div id="mT" class="mini-t">07:00</div>
    </div>
  </div>

  <div id="hero" class="top">
    <div class="logo"><svg viewBox="0 0 100 100" fill="none"><circle cx="50" cy="50" r="35" stroke="rgba(255,255,255,.9)" stroke-width="2"/><path d="M50 18l6 12 13 2-9.5 9 2.2 13L50 47.5 38.3 54 40.5 41 31 32l13-2 6-12z" fill="rgba(255,255,255,.95)"/><circle cx="24" cy="34" r="5" fill="rgba(255,255,255,.85)"/><circle cx="76" cy="34" r="5" fill="rgba(255,255,255,.85)"/><circle cx="18" cy="58" r="4.5" fill="rgba(255,255,255,.8)"/><circle cx="82" cy="58" r="4.5" fill="rgba(255,255,255,.8)"/><circle cx="34" cy="78" r="4.5" fill="rgba(255,255,255,.8)"/><circle cx="66" cy="78" r="4.5" fill="rgba(255,255,255,.8)"/></svg></div>
    <div class="badge">Arena Society • Night Match</div><div class="title">Champions Mode</div>
    <div class="timer-wrap"><div class="timer" id="displayTimer">07:00</div></div>
    <div class="score">
      <div class="score-box"><div class="val" id="placarA">0</div><div class="lab">Time A</div><div class="goals" id="golsTimeA"></div></div>
      <div class="xmark">X</div>
      <div class="score-box"><div class="val" id="placarB">0</div><div class="lab">Time B</div><div class="goals" id="golsTimeB"></div></div>
    </div>
  </div>

  <div class="card">
    <h3>Jogadores</h3>
    <span id="statusJogo" class="status">⚠️ TIMES NÃO SORTEADOS</span>
    <div id="turnoPenalti" class="turno"></div><div id="subInfoPenalti" class="subinfo"></div>

    <div class="names-wrap">
      <textarea class="names" id="inputNomes" oninput="atualizarContagemNomes();svN()" placeholder="Digite um jogador por linha..."></textarea>
    </div>
    <div class="names-tip">Sem nomes repetidos. Um nome por linha.</div>
    <div class="name-stats">
      <div class="ns ok"><b id="nomesValidos">0</b>válidos</div>
      <div class="ns warn"><b id="nomesFaltam">0</b>faltando</div>
      <div class="ns bad"><b id="nomesRepetidos">0</b>repetidos</div>
    </div>

    <div style="margin-bottom:10px"><label class="info">Jogadores por time:</label> <input type="number" id="numJogadores" value="5" min="2" oninput="atualizarContagemNomes();pt()"></div>
    <button class="btn g" id="btnSortear" onclick="dr()">🚀 Sortear Times</button>
    <button class="btn b" id="btnTimer" onclick="tt()" disabled>Iniciar Cronômetro</button>
    <button class="btn o" id="btnCorrigir" onclick="ud()" disabled>Corrigir Último Lance</button>

    <div class="addw">
      <h3>Adicionar à fila</h3>
      <div class="addg">
        <input id="novoFila" type="text" placeholder="Nome do jogador">
        <button class="btn g" onclick="af()" id="btnAddFila" style="margin-top:0">➕ Inserir na fila</button>
      </div>
      <div class="note">Disponível após o sorteio. Não aceita nome repetido nem lesionado.</div>
    </div>

    <div class="sub">
      <h3>Substituição</h3>
      <div class="subg">
        <select id="subTeam" onchange="fl()"><option value="A">Time A</option><option value="B">Time B</option></select>
        <select id="subIn"></select>
      </div>
      <div style="margin-top:10px"><select id="subOut"></select></div>
      <button class="btn b" id="btnSub" onclick="sb(0)">🔄 Substituição Normal</button>
      <button class="btn r" id="btnInjury" onclick="sb(1)">🤕 Jogador Machucado</button>
      <div class="note">Lesionado não entra em sorteio, fila nem time até ser liberado.</div>
    </div>
  </div>

  <div id="timesArea" class="grid">
    <div class="card"><h3>Time A</h3><div id="listaTimeA"><i class="info">Aguardando sorteio...</i></div></div>
    <div class="card"><h3>Time B</h3><div id="listaTimeB"><i class="info">Aguardando sorteio...</i></div></div>
  </div>

  <div class="card">
    <h3>Central da Partida</h3>
    <div class="stack">
      <div class="box result">
        <div class="section">Último resultado</div>
        <div class="loss">Último time perdedor</div>
        <div class="lossn" id="ultimoPerdedor">-</div>
        <div id="placarUltimoPerdedor"></div>
      </div>
      <div class="box queue">
        <div class="section">Fila dos ruins</div>
        <div id="infoEspera"></div>
      </div>
    </div>
    <div class="art"><div id="listaArtilharia"></div></div>
    <button class="btn x" onclick="rz()">Zerar Sistema</button>
  </div>

  <div class="card">
    <h3>Lesionados</h3>
    <select id="injuredList"></select>
    <button class="btn o" id="btnHeal" onclick="hl()">🩹 Tirar Condição de Machucado</button>
  </div>

  <div class="footer">Formato mata-mata • Robercílio Dias</div>
</div>

<div id="modal" class="modal">
  <div id="modalBox" class="mbox single">
    <div class="mt"><div class="mi" id="modalIcon">🏆</div><div class="mti" id="modalTitle">Aviso</div></div>
    <div class="mm" id="modalMsg"></div>
    <div class="ma" id="modalActions"></div>
  </div>
</div>

<script>
const $=id=>document.getElementById(id),K='arenaSocietyChampionsState_v15',B=420,M=420000;
let S={A:[],B:[],Q:[],L:[],I:[],a:{},g:{A:{},B:{}},h:[],sa:0,sb:0,t:B,r:0,o:0,p:0,pa:0,pb:0,tr:'A',ls:'-',rd:{A:null,B:null},sh:{A:[],B:[]},e:0,l:M,x:{A:null,B:null}};
const T=t=>S[t],tx=(i,v)=>$(i).innerText=v,ht=(i,v)=>$(i).innerHTML=v,es=s=>s.replace(/\\/g,'\\\\').replace(/'/g,"\\'").replace(/"/g,'&quot;');
const mx=a=>{a=[...a];for(let i=a.length-1;i>0;i--){let j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const norm=s=>s.trim().replace(/\s+/g,' ');
const dedup=a=>{const seen=new Set(),dup=[];const ok=[];for(const n of a){const k=n.toLowerCase();if(seen.has(k))dup.push(n);else{seen.add(k);ok.push(n)}}return {ok,dup}};
const allNames=()=>[...S.A,...S.B,...S.Q,...S.L,...S.I,...Object.keys(S.a),...inputNomes.value.split('\n').map(v=>norm(v)).filter(Boolean)];
const hasName=n=>allNames().some(x=>x.toLowerCase()===n.toLowerCase());
const pg=()=>S.o&&(S.r||S.p||S.t<B||S.h.length),cm=()=>S.o&&(S.r||S.p),tk=(n,t)=>S.sh[t].includes(n),at=t=>T(t).length&&T(t).every(n=>tk(n,t)),ck=(n,t)=>!S.p||T(t).includes(n)&&!tk(n,t),hm=()=>S.ls!=='-'||S.L.length;
const nm=()=>{let raw=inputNomes.value.split('\n').map(v=>norm(v)).filter(Boolean);return dedup(raw).ok.filter(v=>!S.I.some(i=>i.toLowerCase()===v.toLowerCase()))};
let dn=null,ac=null;

function atualizarContagemNomes(){
  let raw=inputNomes.value.split('\n').map(v=>norm(v)).filter(Boolean),d=dedup(raw),aptos=d.ok.filter(v=>!S.I.some(i=>i.toLowerCase()===v.toLowerCase()));
  let precisa=(+numJogadores.value||0)*2, faltam=Math.max(0,precisa-aptos.length);
  tx('nomesValidos',aptos.length);
  tx('nomesFaltam',faltam);
  tx('nomesRepetidos',d.dup.length);
}

function md({title='Aviso',msg='',icon='✨',cf=0,ok='OK',cancel='Cancelar'}={}){return new Promise(r=>{dn=r;tx('modalTitle',title);$('modalMsg').textContent=msg;tx('modalIcon',icon);$('modalBox').className='mbox'+(cf?'':' single');ht('modalActions',cf?`<button class="mb cancel" onclick="cmd(0)">${cancel}</button><button class="mb ok" onclick="cmd(1)">${ok}</button>`:`<button class="mb ok" onclick="cmd(1)">${ok}</button>`);$('modal').classList.add('show')})}
function cmd(v){$('modal').classList.remove('show');if(dn)dn(v),dn=null}
const wn=(m,t='Aviso',i='✨')=>md({msg:m,title:t,icon:i}),ak=(m,t='Confirmação',i='⚠️',ok='Confirmar',cancel='Cancelar')=>md({msg:m,title:t,icon:i,cf:1,ok,cancel}),svN=()=>localStorage.setItem('nomesSociety',$('inputNomes').value);

function alarme(){
  try{
    ac?.close?.();
    ac=new (window.AudioContext||window.webkitAudioContext)();
    const now=ac.currentTime;
    [0,0.22,0.44].forEach((d,i)=>{
      const o=ac.createOscillator(),g=ac.createGain();
      o.type='sine';o.frequency.value=i===2?1046:880;
      g.gain.setValueAtTime(.0001,now+d);
      g.gain.exponentialRampToValueAtTime(.18,now+d+.01);
      g.gain.exponentialRampToValueAtTime(.0001,now+d+.16);
      o.connect(g);g.connect(ac.destination);o.start(now+d);o.stop(now+d+.18);
    });
  }catch(e){}
}

onload=()=>{inputNomes.value=localStorage.getItem('nomesSociety')||'';ld();atualizarContagemNomes();sy();pt();addEventListener('scroll',st,{passive:true});st()};
function st(){mini.classList.toggle('show',scrollY>hero.offsetHeight-80)}
document.addEventListener('visibilitychange',()=>sy());addEventListener('focus',()=>sy());

function sv(){localStorage.setItem(K,JSON.stringify({...S,status:statusJogo.innerText,klass:statusJogo.className,names:inputNomes.value,num:numJogadores.value}))}
function ld(){let x=localStorage.getItem(K);if(!x)return cl();try{x=JSON.parse(x);Object.assign(S,x);inputNomes.value=x.names??inputNomes.value;numJogadores.value=x.num||5;tx('statusJogo',x.status||'⚠️ TIMES NÃO SORTEADOS');statusJogo.className=x.klass||'status';btnTimer.disabled=!S.o;btnCorrigir.disabled=!S.h.length}catch{localStorage.removeItem(K)}cl()}
function cp(){localStorage.removeItem(K)}

async function dr(){
  if(pg())return wn('Durante uma partida, o sorteio fica bloqueado. Termine ou zere a partida atual antes de sortear novamente.','Sorteio bloqueado','⛔');
  let raw=inputNomes.value.split('\n').map(v=>norm(v)).filter(Boolean),chk=dedup(raw),n=+numJogadores.value;
  if(chk.dup.length)return wn(`Existem nomes repetidos na lista.\n\nRemova as duplicidades antes de sortear.\n\nExemplo repetido: ${chk.dup[0]}`,'Nome repetido','🚫');
  let a=chk.ok.filter(v=>!S.I.some(i=>i.toLowerCase()===v.toLowerCase()));
  if(a.length<n*2)return wn(`Você precisa de pelo menos ${n*2} jogadores aptos! Jogadores machucados não entram no sorteio.`,'Jogadores insuficientes','👥');
  if(!await ak(hm()?'Tem certeza que deseja sortear os times novamente?\n\nJá houve partida(s) neste ciclo. Ao refazer o sorteio, jogadores que já atuaram podem voltar imediatamente e acabar jogando partidas seguidas.':'Tem certeza que deseja sortear os times agora?','Confirmar sorteio','🎲','Sortear'))return;
  a=mx(a);S.A=a.slice(0,n);S.B=a.slice(n,n*2);S.Q=a.slice(n*2);S.o=1;rm();tx('statusJogo','✅ TIMES PRONTOS! Pode iniciar o jogo');statusJogo.className='status ready';pt();sv();
  btnTimer.disabled=false;
  setTimeout(()=>timesArea.scrollIntoView({behavior:'smooth',block:'start'}),120);
}

async function af(){
  if(!S.o)return wn('Primeiro faça o sorteio dos times para poder inserir alguém na fila.','Fila indisponível','➕');
  let n=norm(novoFila.value);
  if(!n)return wn('Digite o nome do jogador que deseja colocar na fila.','Nome vazio','✍️');
  if(hasName(n))return wn(`O nome "${n}" já existe no sistema. Não pode ter jogador repetido.`,'Nome repetido','🚫');
  if(S.I.some(x=>x.toLowerCase()===n.toLowerCase()))return wn(`"${n}" está marcado como lesionado e não pode entrar na fila.`,'Jogador lesionado','🤕');
  S.Q.push(n);
  inputNomes.value=(inputNomes.value.trim()?inputNomes.value.trim()+'\n':'')+n;
  novoFila.value='';
  atualizarContagemNomes();
  pt();sv();svN();
  await wn(`${n} foi adicionado à fila de espera.`,'Jogador incluído','✅');
}

async function gl(n,t){
  if(!cm())return wn('A partida precisa estar em andamento para marcar gol!','Partida pausada','⏱️');
  if(S.p)return pn(n,t,1);
  S.a[n]=(S.a[n]||0)+1;S.g[t][n]=(S.g[t][n]||0)+1;S.h.push({k:'g',n,t,p:0});S.x[t]=n;S[t==='A'?'sa':'sb']++;pt();sv();
  if(S.sa>=2||S.sb>=2)return fn(S.sa>=2?'A':'B','VITÓRIA POR 2 GOLS!');
  btnCorrigir.disabled=!S.h.length
}
function ms(n,t){if(S.p&&cm())pn(n,t,0)}
async function pn(n,t,g){
  if(t!==S.tr)return wn(`É a vez do Time ${S.tr} cobrar!`,'Ordem dos pênaltis','🎯');
  if(S.rd[t]!==null)return wn(`O Time ${t} já cobrou nesta rodada.`,'Cobrança já registrada','🚫');
  if(!ck(n,t))return wn(`O jogador ${n} já cobrou e não pode repetir nesta disputa antes de fechar o ciclo.`,'Cobrador repetido','❌');
  S.h.push({k:g?'g':'e',n,t,p:1});if(!tk(n,t))S.sh[t].push(n);if(g)S[t==='A'?'pa':'pb']++;S.rd[t]=!!g;S.tr=t==='A'?'B':'A';pt();sv();vp();btnCorrigir.disabled=!S.h.length
}
async function vp(){
  if(S.rd.A===null||S.rd.B===null)return;
  if(S.rd.A!==S.rd.B)return fn(S.rd.A?'A':'B','VITÓRIA NOS PÊNALTIS!');
  if(at('A')&&at('B')){
    S.sh={A:[],B:[]};
    S.rd={A:null,B:null};
    S.tr='A';
    pt();sv();
    return wn('Todos os jogadores completaram o ciclo de cobranças e o empate continua.\n\nUm novo ciclo de pênaltis vai começar.','Novo ciclo de pênaltis','⚽');
  }
  S.rd={A:null,B:null};S.tr='A';pt();sv()
}
function rb(){S.sh={A:[],B:[]};S.h.filter(e=>e.p).forEach(e=>{let posteriores=S.h.filter(x=>x.p&&x!==e);});for(const t of ['A','B']){let seq=[];for(const ev of S.h.filter(e=>e.p&&e.t===t)){if(!seq.includes(ev.n))seq.push(ev.n)}S.sh[t]=seq.filter(n=>T(t).includes(n))}}
function ud(){
  let u=S.h.pop();if(!u)return;
  if(u.p){
    if(u.k==='g')S[u.t==='A'?'pa':'pb']=Math.max(0,S[u.t==='A'?'pa':'pb']-1);
    let pen=S.h.filter(e=>e.p);
    let seq={A:[],B:[]},round={A:null,B:null},turn='A';
    for(const e of pen){
      if(!seq[e.t].includes(e.n))seq[e.t].push(e.n);
      round[e.t]=e.k==='g';
      turn=e.t==='A'?'B':'A';
      if(round.A!==null&&round.B!==null&&round.A===round.B){
        if(seq.A.length===T('A').length&&seq.B.length===T('B').length)seq={A:[],B:[]};
        round={A:null,B:null};
        turn='A';
      }
    }
    S.sh=seq;S.rd=round;S.tr=round.A===null&&round.B===null?'A':turn;
  }else if(u.k==='g'){
    if(S.a[u.n]&&!--S.a[u.n])delete S.a[u.n];
    if(S.g[u.t][u.n]&&!--S.g[u.t][u.n])delete S.g[u.t][u.n];
    S[u.t==='A'?'sa':'sb']=Math.max(0,S[u.t==='A'?'sa':'sb']-1);
    let x=[...S.h].reverse().find(e=>e.k==='g'&&!e.p&&e.t===u.t);S.x[u.t]=x?x.n:null;
  }
  btnCorrigir.disabled=!S.h.length;pt();sv()
}

function fl(){
  let t=subTeam.value;
  ht('subOut',T(t).length?T(t).map(n=>`<option value="${n}">${n}</option>`).join(''):'<option value="">Sem jogador</option>');
  ht('subIn',S.Q.length?S.Q.map(n=>`<option value="${n}">${n}</option>`).join(''):'<option value="">Fila vazia</option>');
  ht('injuredList',S.I.length?S.I.map(n=>`<option value="${n}">${n}</option>`).join(''):'<option value="">Nenhum lesionado</option>')
}
async function sb(i=0){
  if(!pg())return wn('A substituição só pode ser feita durante uma partida em andamento.','Substituição indisponível','🔄');
  if(!S.Q.length)return wn('Não há ninguém na fila de espera para entrar.','Fila vazia','🪑');
  let t=subTeam.value,o=subOut.value,n=subIn.value;
  if(!o||!n)return wn('Selecione quem sai e quem entra para concluir a substituição.','Dados incompletos','📋');
  if(!T(t).includes(o)||!S.Q.includes(n))return wn('A substituição ficou desatualizada. Revise as opções e tente novamente.','Dados inválidos','⚠️');
  let m=i?`${n} vai entrar no Time ${t} no lugar de ${o}.\n\n${o} será marcado como machucado e não poderá mais participar até que a condição seja removida.`:`${n} vai entrar no Time ${t} no lugar de ${o}.\n\nDeseja confirmar a substituição?`;
  if(!await ak(m,i?'Confirmar substituição por lesão':'Confirmar substituição',i?'🤕':'🔄',i?'Confirmar lesão':'Substituir'))return;
  S[t]=T(t).map(x=>x===o?n:x);S.Q=S.Q.filter(x=>x!==n);
  if(i){if(!S.I.includes(o))S.I.push(o);S.Q=S.Q.filter(x=>x!==o);S.A=S.A.filter(x=>x!==o);S.B=S.B.filter(x=>x!==o)}else S.Q.push(o);
  if(S.x[t]===o)S.x[t]=n;
  pt();sv();await wn(i?`Substituição realizada.\nEntrou: ${n}\nMachucado: ${o}`:`Substituição realizada.\nEntrou: ${n}\nSaiu: ${o}`,'Substituição concluída','✅')
}
async function hl(){
  let n=injuredList.value;if(!n)return wn('Não há jogador machucado selecionado.','Lista vazia','🩹');
  if(!await ak(`${n} deixará a lista de lesionados e voltará a ficar disponível para sorteio e substituições.\n\nDeseja continuar?`,'Remover condição de machucado','🩹','Liberar jogador'))return;
  S.I=S.I.filter(x=>x!==n);
  if(!S.Q.includes(n)&&!S.A.includes(n)&&!S.B.includes(n)&&!inputNomes.value.split('\n').map(v=>norm(v)).filter(Boolean).some(x=>x.toLowerCase()===n.toLowerCase())){
    inputNomes.value=(inputNomes.value.trim()?inputNomes.value.trim()+'\n':'')+n;
    svN();
  }
  if(!S.Q.includes(n)&&!S.A.includes(n)&&!S.B.includes(n))S.Q.push(n);
  atualizarContagemNomes();
  pt();sv();await wn(`${n} voltou a ficar apto para jogar.`,'Jogador liberado','✅')
}

function lp(){clearInterval(S.c);S.c=setInterval(()=>sy(1),250)}
function sy(s=0){
  if(!S.r||S.p||!S.e){if(!s)pt();return}
  let m=S.e-Date.now();S.t=Math.max(0,Math.ceil(m/1000));
  if(m<=0){
    clearInterval(S.c);S.r=0;S.t=0;S.l=0;btnTimer.innerText='Iniciar Jogo';btnTimer.disabled=true;alarme();
    if(S.sa===S.sb){S.p=1;S.tr='A';S.rd={A:null,B:null};S.sh={A:[],B:[]};tx('statusJogo','⚽ DISPUTA DE PÊNALTIS!');statusJogo.className='status';pt();sv()}
    else{pt();sv();fn(S.sa>S.sb?'A':'B','FIM DE TEMPO!')}
  }else{cl();if(!s)pt();sv()}
}
async function tt(){
  if(!S.o)return wn('Primeiro sorteie os times!','Ação indisponível','🎲');
  if(S.p)return wn('Já estamos na disputa de pênaltis!','Pênaltis em andamento','⚽');
  if(S.r){clearInterval(S.c);S.r=0;S.l=Math.max(0,S.e-Date.now());S.t=Math.ceil(S.l/1000);btnTimer.innerText='Retomar Tempo'}
  else{if(S.l<=0)S.l=M;S.e=Date.now()+S.l;S.r=1;btnTimer.innerText='Pausar Tempo';lp()}
  pt();sv();btnCorrigir.disabled=!S.h.length
}
async function fn(w,m){
  clearInterval(S.c);S.r=0;btnTimer.disabled=true;btnCorrigir.disabled=true;
  let n=+numJogadores.value,l=w==='A'?'B':'A';S.L=[...T(l)];S.ls=`${S.sa} x ${S.sb}`+(S.p?` (${S.pa} x ${S.pb} nos pênaltis)`:'');await wn(`${m}\nTime ${w} venceu!`,'Fim da partida','🏆');
  S.Q=S.Q.filter(x=>!S.I.includes(x));let z=S.L.filter(x=>!S.I.includes(x));
  if(S.Q.length>=n){let nw=S.Q.splice(0,n);S.Q=S.Q.concat(z);w==='A'?S.B=nw:S.A=nw}
  else if(S.Q.length+z.length>=n){let d=n-S.Q.length,nw=S.Q.concat(z.slice(0,d));S.Q=z.slice(d);w==='A'?S.B=nw:S.A=nw}
  rm();sv()
}
function rm(){Object.assign(S,{sa:0,sb:0,pa:0,pb:0,tr:'A',rd:{A:null,B:null},sh:{A:[],B:[]},t:B,l:M,e:0,r:0,p:0,h:[],g:{A:{},B:{}},x:{A:null,B:null}});clearInterval(S.c);btnTimer.disabled=!S.o;btnTimer.innerText='Iniciar Cronômetro';btnCorrigir.disabled=true;pt()}
function cl(){let v=S.p?'PÊNALTIS':`${String(Math.floor(S.t/60)).padStart(2,'0')}:${String(S.t%60).padStart(2,'0')}`;tx('displayTimer',v);tx('mT',v)}

const pr=(n,t)=>`<div class="row"><div class="player"><span>${n}</span>${S.I.includes(n)?'<span class="small">Machucado</span>':S.p&&tk(n,t)?'<span class="small">Já cobrou</span>':''}</div><div class="actions"><button class="ball ${!S.p&&S.x[t]===n?'pulse':''}" ${!cm()||S.p&&t!==S.tr||S.p&&!ck(n,t)?'disabled':''} onclick="gl('${es(n)}','${t}')">⚽</button><button class="miss" ${!S.p||t!==S.tr||!ck(n,t)?'disabled':''} onclick="ms('${es(n)}','${t}')">❌</button></div></div>`;
function lv(ttl,c,it,em){
  if(!it.length)return `<div class="head"><div class="title2">${ttl}</div><div class="count">0</div></div><div class="empty">${em}</div>`;
  let v=+numJogadores.value||0;
  return `<div class="head"><div class="title2">${ttl}</div><div class="count">${c}</div></div><div class="list">${it.map((n,i)=>`<div class="item ${i<v?'next':'waiting'}"><div class="pos">${i+1}</div><div class="name">${n}</div><div class="tag">${i<v?'Próximo jogo':'Espera'}</div></div>`).join('')}</div>`
}
function sc(){
  if(S.ls==='-')return `<div class="board"><div class="tm"><div class="tml">Time A</div><div class="tms">-</div></div><div class="sep">X</div><div class="tm"><div class="tml">Time B</div><div class="tms">-</div></div></div>`;
  let m=S.ls.match(/^(\d+)\s*x\s*(\d+)(?:\s*\((\d+)\s*x\s*(\d+)\s*nos pênaltis\))?$/i);if(!m)return `<div class="board"><div class="tms">${S.ls}</div></div>`;
  let[,a,b,pa,pb]=m;return `<div class="board"><div class="tm"><div class="tml">Time A</div><div class="tms">${a}</div></div><div class="sep">X</div><div class="tm"><div class="tml">Time B</div><div class="tms">${b}</div></div></div>${pa!=null?`<div class="pnote">Pênaltis: Time A ${pa} × ${pb} Time B</div>`:''}`
}
function ar(){
  let a=Object.entries(S.a).sort((x,y)=>y[1]-x[1]||x[0].localeCompare(y[0],'pt-BR'));
  return !a.length?`<div class="head" style="background:linear-gradient(135deg,rgba(255,215,106,.14),rgba(255,255,255,.04));border-color:rgba(255,215,106,.18)"><div class="title2" style="color:#fff3c9">Artilharia Geral</div><div class="count" style="color:#ffd76a">0</div></div><div class="empty"><div>🥅</div><div>Nenhum gol marcado ainda</div></div>`:`<div class="head" style="background:linear-gradient(135deg,rgba(255,215,106,.14),rgba(255,255,255,.04));border-color:rgba(255,215,106,.18)"><div class="title2" style="color:#fff3c9">Artilharia Geral</div><div class="count" style="color:#ffd76a">${a.length}</div></div><div class="list">${a.map(([n,g],i)=>`<div class="item ${!i?'lead':''}" style="grid-template-columns:auto 1fr auto"><div class="pos">${!i?'👑':i+1}</div><div class="name">${n}</div><div class="go">${g} ${g===1?'gol':'gols'}</div></div>`).join('')}</div>`
}
function pt(){
  atualizarContagemNomes();
  tx('placarA',S.p?S.pa:S.sa);tx('placarB',S.p?S.pb:S.sb);tx('mA',S.p?S.pa:S.sa);tx('mB',S.p?S.pb:S.sb);cl();
  tx('turnoPenalti',S.p?`Vez do Time ${S.tr} cobrar`:'');
  tx('subInfoPenalti',S.p?'Nos pênaltis, cada jogador bate uma vez por ciclo antes de repetir. Se continuar empatado, começa um novo ciclo.':'');
  btnTimer.innerText=S.p?'Disputa de Pênaltis':S.r?'Pausar Tempo':S.t<B&&S.t>0?'Retomar Tempo':'Iniciar Cronômetro';
  ht('listaTimeA',S.A.map(n=>pr(n,'A')).join('')||'<i class="info">Aguardando...</i>');
  ht('listaTimeB',S.B.map(n=>pr(n,'B')).join('')||'<i class="info">Aguardando...</i>');
  tx('ultimoPerdedor',S.L.join(', ')||'-');ht('placarUltimoPerdedor',sc());ht('infoEspera',lv('Fila de Espera',S.Q.length,S.Q,'<div>🪑</div><div>Nenhum jogador aguardando no momento</div>'));ht('listaArtilharia',ar());
  tx('golsTimeA',Object.entries(S.g.A).map(([n,q])=>`${n} (${q})`).join(' • '));tx('golsTimeB',Object.entries(S.g.B).map(([n,q])=>`${n} (${q})`).join(' • '));
  btnSortear.disabled=pg();btnAddFila.disabled=!S.o;novoFila.disabled=!S.o;[btnSub,btnInjury,subTeam,subOut,subIn].forEach(x=>x.disabled=!pg()||!S.Q.length);btnHeal.disabled=!S.I.length;fl()
}
async function rz(){if(await ak('Tem certeza que deseja resetar TODO o sistema? Essa ação apaga nomes, placares, fila, lesionados e histórico.','Zerar sistema','🗑️','Zerar tudo')){localStorage.removeItem('nomesSociety');cp();location.reload()}}
</script>
</body>
</html> 