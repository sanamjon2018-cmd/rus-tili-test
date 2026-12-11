<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Rus tili attestatsiya testi</title>
<meta name="claude:search" content="Test trenajyori: texnikum rus tili o'qituvchilari attestatsiyaga tayyorlanishi uchun savollar. Ikki rejim bor: javob va izoh darhol ko'rsatiladigan mashq, hamda taymer, savollar ro'yxati va yakuniy natija bilan imtihon. Savollar 5-11-sinf rus tili darsliklari asosida tuzilgan. Test, quiz, kompyuter testi.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=PT+Sans:wght@400;700&family=PT+Serif:wght@400;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script src="config.js"></script>
<style>
/* Plan: cool paper, ink-blue accent, red-pen red for corrections. PT Serif for questions (printed test feel), PT Sans for interface. Layout: one centered column; exam adds a navigator column. */
:root{
  --bg:#f2f4f7;--card:#ffffff;--ink:#17202c;--muted:#566377;--line:#d8dee7;
  --accent:#223f94;--accent-ink:#ffffff;--accent-soft:#e6ebfa;
  --good:#1b7a4b;--good-soft:#e1f4ea;--bad:#c1352c;--bad-soft:#fbe7e5;--warn:#8a5a00;--warn-soft:#fff1cc;
  --bar:#1c2f6e;--bar-ink:#ffffff;--ey:#f2c230;--ey-soft:#fbf2d6;--ey-mid:#f7e2a0;--eink:#17233b;
  --serif:'PT Serif',Georgia,'Times New Roman',serif;
  --sans:'PT Sans',system-ui,-apple-system,'Segoe UI',Roboto,sans-serif;
  color-scheme:light;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#0e131a;--card:#161d27;--ink:#e6ebf2;--muted:#9aa6b6;--line:#2a3441;
    --accent:#9bb1ff;--accent-ink:#0e131a;--accent-soft:#1f2a4a;
    --good:#5cc58d;--good-soft:#16301f;--bad:#ff7b72;--bad-soft:#3a1c1b;--warn:#f0c15a;--warn-soft:#3a2f12;
    --bar:#0a1020;--bar-ink:#e6ebf2;--ey-soft:#3a3214;--ey-mid:#5a4a14;--eink:#e6ebf2;
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0e131a;--card:#161d27;--ink:#e6ebf2;--muted:#9aa6b6;--line:#2a3441;
  --accent:#9bb1ff;--accent-ink:#0e131a;--accent-soft:#1f2a4a;
  --good:#5cc58d;--good-soft:#16301f;--bad:#ff7b72;--bad-soft:#3a1c1b;--warn:#f0c15a;--warn-soft:#3a2f12;
  --bar:#0a1020;--bar-ink:#e6ebf2;--ey-soft:#3a3214;--ey-mid:#5a4a14;--eink:#e6ebf2;
  color-scheme:dark;
}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--sans);font-size:17px;line-height:1.5}
button,input,select{font:inherit;color:inherit}
h1,h2,h3{font-family:var(--serif);line-height:1.2;margin:0;text-wrap:balance}
p{margin:0}
.wrap{max-width:1040px;margin:0 auto;padding:22px 16px 64px}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px;border-radius:6px}

/* buttons */
.btn{display:inline-flex;align-items:center;justify-content:center;gap:8px;min-height:44px;padding:9px 18px;border-radius:10px;border:1px solid var(--line);background:var(--card);cursor:pointer;font-weight:700;transition:background .15s,border-color .15s}
.btn:hover{border-color:var(--accent)}
.btn.primary{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.btn.primary:hover{filter:brightness(1.08)}
.btn.danger{border-color:var(--bad);color:var(--bad)}
.btn[disabled]{opacity:.45;cursor:not-allowed;filter:none}
.link{background:none;border:0;padding:4px 2px;cursor:pointer;color:var(--accent);font-weight:700;text-decoration:underline;text-underline-offset:3px}

/* home */
.top{display:flex;flex-direction:column;gap:14px;padding:18px 0 22px}
.eyebrow{font-size:14px;font-weight:700;letter-spacing:.06em;text-transform:uppercase;color:var(--muted)}
.top h1{font-size:clamp(28px,5vw,44px)}
.pen{text-decoration:underline wavy var(--bad);text-decoration-thickness:2px;text-underline-offset:7px}
.lead{max-width:62ch;color:var(--muted)}
.stats{display:flex;flex-wrap:wrap;gap:10px 26px;margin-top:4px}
.stat b{font-family:var(--serif);font-size:26px;margin-right:6px}
.stat span{color:var(--muted)}
.tabs{display:grid;grid-template-columns:1fr 1fr;gap:0;border:1px solid var(--line);border-radius:12px;overflow:hidden;background:var(--card)}
.tab{padding:14px 12px;border:0;background:transparent;cursor:pointer;text-align:left;display:flex;flex-direction:column;gap:2px}
.tab+.tab{border-left:1px solid var(--line)}
.tab b{font-family:var(--serif);font-size:20px}
.tab small{color:var(--muted);font-size:14px}
.tab[aria-selected="true"]{background:var(--accent-soft);box-shadow:inset 0 -3px 0 var(--accent)}
.panel{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:20px;margin-top:14px;display:flex;flex-direction:column;gap:18px}
.field{display:flex;flex-direction:column;gap:8px}
.field>label,.field>.lab{font-weight:700;font-size:15px}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chip{min-height:40px;padding:6px 14px;border-radius:999px;border:1px solid var(--line);background:var(--card);cursor:pointer;font-weight:700}
.chip[aria-pressed="true"]{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
select{min-height:44px;padding:8px 10px;border-radius:10px;border:1px solid var(--line);background:var(--card);max-width:100%}
input[type=text]{min-height:46px;padding:8px 12px;border-radius:10px;border:1px solid var(--line);background:var(--card);width:100%}
.row{display:flex;flex-wrap:wrap;gap:16px}
.row>.field{flex:1 1 220px;min-width:0}
.seg{display:flex;flex-wrap:wrap;gap:8px}
.seg label{display:flex;align-items:center;gap:8px;padding:8px 12px;border:1px solid var(--line);border-radius:10px;cursor:pointer;min-height:44px}
.seg input{accent-color:var(--accent);width:18px;height:18px}
.seg label:has(input:checked){border-color:var(--accent);background:var(--accent-soft)}
.check{display:flex;gap:10px;align-items:flex-start;cursor:pointer}
.check input{accent-color:var(--accent);width:20px;height:20px;margin-top:2px}
.foot-row{display:flex;flex-wrap:wrap;align-items:center;gap:14px;justify-content:space-between}
.muted{color:var(--muted)}
.banner{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;margin-top:14px;padding:14px 16px;border-radius:12px;background:var(--warn-soft);border:1px solid var(--warn)}
.hist{width:100%;border-collapse:collapse;font-size:15px}
.hist th,.hist td{padding:8px 6px;border-bottom:1px solid var(--line);text-align:left}
.hist th{color:var(--muted);font-weight:700;font-size:13px}
.hist .num{font-variant-numeric:tabular-nums;text-align:right}
.hist-wrap{overflow-x:auto}
.pill{display:inline-block;padding:2px 10px;border-radius:999px;font-size:13px;font-weight:700;background:var(--accent-soft);color:var(--accent)}
.pill.good{background:var(--good-soft);color:var(--good)}
.pill.bad{background:var(--bad-soft);color:var(--bad)}

/* question cards */
.qhead{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:10px 16px;margin-bottom:14px}
.bar{height:8px;border-radius:99px;background:var(--line);overflow:hidden;flex:1 1 160px;min-width:120px}
.bar>i{display:block;height:100%;background:var(--accent);transition:width .25s}
.qcard{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:22px 22px 20px}
.qmeta{display:flex;flex-wrap:wrap;gap:8px;align-items:center;font-size:14px;color:var(--muted);margin-bottom:12px}
.qtext{font-family:var(--serif);font-size:clamp(20px,2.6vw,24px);line-height:1.4;margin-bottom:18px}
.pre{white-space:pre-line}
.psg{background:var(--bg,#f6f3ec);border:1px solid var(--line);border-left:4px solid var(--accent);border-radius:10px;padding:14px 16px;margin-bottom:16px;font-family:var(--serif);font-size:17px;line-height:1.55;white-space:pre-line;max-height:46vh;overflow:auto}
.opts{display:flex;flex-direction:column;gap:10px}
.opt{display:flex;gap:14px;align-items:flex-start;text-align:left;width:100%;min-height:52px;padding:12px 14px;border-radius:12px;border:1.5px solid var(--line);background:var(--card);cursor:pointer;font-family:var(--serif);font-size:19px;line-height:1.4}
.opt:hover:not([disabled]){border-color:var(--accent)}
.opt .let{flex:none;width:30px;height:30px;border-radius:50%;border:1.5px solid var(--line);display:grid;place-items:center;font-family:var(--sans);font-weight:700;font-size:14px;color:var(--muted)}
.opt .tx{padding-top:2px;min-width:0;overflow-wrap:anywhere}
.opt[aria-checked="true"]{border-color:var(--accent);background:var(--accent-soft)}
.opt[aria-checked="true"] .let{background:var(--accent);border-color:var(--accent);color:var(--accent-ink)}
.opt.ok{border-color:var(--good);background:var(--good-soft)}
.opt.ok .let{background:var(--good);border-color:var(--good);color:#fff}
.opt.bad{border-color:var(--bad);background:var(--bad-soft)}
.opt.bad .let{background:var(--bad);border-color:var(--bad);color:#fff}
.opt.dim{opacity:.6}
.opt[disabled]{cursor:default}
.expl{margin-top:16px;padding:14px 16px;border-radius:12px;border-left:5px solid var(--accent);background:var(--accent-soft)}
.expl.ok{border-left-color:var(--good)}
.expl.bad{border-left-color:var(--bad)}
.expl b{display:block;margin-bottom:2px}
.expl p{font-family:var(--serif);font-size:17px}
.actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:18px;justify-content:space-between}
.actions .grp{display:flex;flex-wrap:wrap;gap:10px}

/* exam: attestation screen */
.ex{max-width:780px;margin:0 auto;padding:16px 16px 56px;display:flex;flex-direction:column;gap:14px}
.ruler{position:relative;height:68px;border-radius:12px;background:var(--ey);border:1px solid #c9a22a;overflow:hidden;color:#17233b}
.ruler .fill{position:absolute;left:0;top:0;bottom:0;background:rgba(0,0,0,.2);border-right:4px solid #17233b}
.ruler .tk,.ruler .tk2{position:absolute;left:0;right:0;bottom:0;pointer-events:none}
.ruler .tk{height:20px;background:linear-gradient(90deg,#17233b 0 2px,transparent 2px) 0 0/calc(100% / var(--n)) 100% repeat-x}
.ruler .tk2{height:9px;background:linear-gradient(90deg,#17233b 0 1px,transparent 1px) 0 0/calc(100% / (var(--n) * 4)) 100% repeat-x}
.ruler b{position:absolute;left:18px;top:12px;font-size:24px;font-variant-numeric:tabular-nums}
.tpill{align-self:flex-end;border:2px solid var(--eink);border-radius:999px;padding:8px 22px;font-size:19px;background:var(--card);display:flex;gap:8px;align-items:baseline}
.tpill b{font-size:24px;font-variant-numeric:tabular-nums}
.tpill.low{border-color:var(--bad);color:var(--bad)}
.ecard{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:22px 20px;display:flex;flex-direction:column;gap:20px}
.ehead{display:flex;justify-content:space-between;gap:12px;color:var(--muted);font-size:17px}
.ehead span:last-child{text-align:right;overflow-wrap:anywhere}
.eq{font-family:var(--sans);font-weight:700;font-size:clamp(22px,3.4vw,28px);line-height:1.3;margin:0}
.ecard .opt{font-family:var(--sans);font-size:20px;border:2px solid var(--line);border-radius:16px;min-height:56px;align-items:center}
.ecard .opt .let{width:36px;height:36px;border-radius:10px;border:0;background:var(--bg);color:var(--ink);font-size:16px}
.ecard .opt .tx{padding-top:0}
.ecard .opt[aria-checked="true"]{background:var(--ey-soft);border-color:var(--eink)}
.ecard .opt[aria-checked="true"] .let{background:var(--ey);color:#17233b}
.egrid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:10px}
@media (min-width:640px){.egrid{grid-template-columns:repeat(10,minmax(0,1fr))}}
.eb{min-height:50px;border-radius:10px;border:1.5px solid var(--line);background:var(--card);font-size:19px;font-weight:700;cursor:pointer;font-variant-numeric:tabular-nums}
.eb.done{background:var(--ey-mid);border-color:var(--ey)}
.eb.cur{outline:3px solid var(--eink);outline-offset:1px}
.erow{display:flex;flex-wrap:wrap;gap:12px}
.ebtn{min-height:52px;padding:10px 22px;border-radius:14px;border:2px solid var(--eink);background:var(--card);font-weight:700;font-size:18px;cursor:pointer}
.ebtn.fill{background:var(--eink);color:var(--card)}
.ebtn[disabled]{opacity:.4;cursor:not-allowed}
.noselect{user-select:none;-webkit-user-select:none}
.rules{margin:0;padding-left:22px;display:flex;flex-direction:column;gap:6px}

/* modal */
.scrim{position:fixed;inset:0;background:rgba(8,12,20,.6);display:grid;place-items:center;padding:16px;z-index:20}
.modal{background:var(--card);border-radius:16px;max-width:460px;width:100%;padding:22px;display:flex;flex-direction:column;gap:14px;border:1px solid var(--line)}
.modal h2{font-size:22px}

/* result */
.score{display:flex;flex-wrap:wrap;align-items:center;gap:18px 32px}
.score .big{font-family:var(--serif);font-size:clamp(56px,12vw,92px);line-height:1;font-weight:700}
.verdict{font-size:20px;font-weight:700;padding:6px 16px;border-radius:999px}
.verdict.good{background:var(--good-soft);color:var(--good)}
.verdict.bad{background:var(--bad-soft);color:var(--bad)}
.brow{display:grid;grid-template-columns:76px minmax(0,1fr) 64px;align-items:center;gap:10px;font-size:15px}
.brow .bar{height:10px}
.brow .bar>i.low{background:var(--bad)}
.brow .num{text-align:right;font-variant-numeric:tabular-nums}
.rev{border:1px solid var(--line);border-radius:12px;padding:14px 16px;background:var(--card);display:flex;flex-direction:column;gap:8px}
.rev.w{border-left:5px solid var(--bad)}
.rev.r{border-left:5px solid var(--good)}
.rev .q{font-family:var(--serif);font-size:18px}
.rev .a{font-size:15px}
.rev .a b{font-weight:700}
.rev .a .ok{color:var(--good)}
.rev .a .no{color:var(--bad)}
.rev p.e{font-family:var(--serif);font-size:16px;color:var(--muted)}
.stack{display:flex;flex-direction:column;gap:12px}
.sec-h{font-size:22px;margin-bottom:2px}
.center{text-align:center;padding:60px 16px}

input[type=password]{min-height:46px;padding:8px 12px;border-radius:10px;border:1px solid var(--line);background:var(--card);width:100%}
.authbox{max-width:460px;margin:0 auto;display:flex;flex-direction:column;gap:14px}
.aform{display:flex;flex-direction:column;gap:14px}
.msg{padding:10px 12px;border-radius:10px;border:1px solid var(--line);font-size:15px}
.msg.no{border-color:var(--bad);color:var(--bad)}
.msg.ok{border-color:var(--accent);background:var(--accent-soft)}
.userbar{display:flex;gap:8px;flex-wrap:wrap;align-items:center;justify-content:flex-end;margin-bottom:12px;font-size:14px}
.btn.sm{min-height:36px;padding:5px 12px;font-size:14px}
.urow{display:flex;gap:10px;align-items:center;justify-content:space-between;flex-wrap:wrap;padding:10px 0;border-top:1px solid var(--line)}
.urow:first-child{border-top:0}
.badge{display:inline-block;padding:2px 8px;border-radius:99px;font-size:12px;font-weight:700;border:1px solid var(--line)}
.badge.ok{border-color:var(--accent);color:var(--accent)}
.badge.wait{border-color:var(--bad);color:var(--bad)}
</style>
</head>
<body>
<div id="app"><div class="center muted">Savollar yuklanmoqda…</div></div>

<script>
(function(){
'use strict';

/* ---------- helpers ---------- */
var PASS = 60;
var GRADES = [5,6,7,8,9,10,11];
var PRESETS = {
  std:{n:40,min:50,label:'Imtihon'}
};
var LETTERS = ['A','B','C','D'];
var K_HIST='attest:history', K_MIS='attest:mistakes', K_EXAM='attest:exam';

function esc(s){return String(s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
var store={
  get:function(k,d){try{var v=localStorage.getItem(k);return v?JSON.parse(v):d;}catch(e){return d;}},
  set:function(k,v){try{localStorage.setItem(k,JSON.stringify(v));}catch(e){}},
  del:function(k){try{localStorage.removeItem(k);}catch(e){}}
};
function hash(s){var h=5381;for(var i=0;i<s.length;i++){h=((h<<5)+h+s.charCodeAt(i))|0;}return (h>>>0).toString(36);}
function shuffle(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1));var t=a[i];a[i]=a[j];a[j]=t;}return a;}
function fmt(sec){sec=Math.max(0,Math.round(sec));var m=Math.floor(sec/60),s=sec%60;return (m<10?'0':'')+m+':'+(s<10?'0':'')+s;}
function pct(a,b){return b?Math.round(a*100/b):0;}
function two(n){return n<10?'0'+n:''+n;}
function dateStr(t){var d=new Date(t);return two(d.getDate())+'.'+two(d.getMonth()+1)+'.'+d.getFullYear()+' '+two(d.getHours())+':'+two(d.getMinutes());}

var app=document.getElementById('app');
var Q=[], byId={};
var S={
  view:'home', tab:'practice',
  cfg:{grades:GRADES.slice(), topic:'', hard:true, count:0, order:'random', onlyMistakes:false},
  preset:'std', name:'', agree:false,
  run:null, res:null, rev:'wrong', modal:null, timer:null
};

/* ---------- backend ---------- */
var CFG=window.CFG||{};
var sb=null, ME=null;
function loginEmail(l){return l.toLowerCase()+'@'+(CFG.emailDomain||'atestatsiya.uz');}
function errText(e){
  var m=((e&&e.message)||'').toLowerCase();
  if(m.indexOf('invalid login')>-1) return 'Login yoki parol noto\'g\'ri.';
  if(m.indexOf('already')>-1||m.indexOf('duplicate')>-1||m.indexOf('database error')>-1) return 'Bu login band. Boshqa login tanlang.';
  if(m.indexOf('password')>-1&&m.indexOf('6')>-1) return 'Parol kamida 6 belgidan iborat bo\'lishi kerak.';
  if(m.indexOf('rate')>-1||m.indexOf('too many')>-1) return 'Juda ko\'p urinish. Birozdan keyin qayta urinib ko\'ring.';
  if(m.indexOf('fetch')>-1||m.indexOf('network')>-1) return 'Internet bilan aloqa yo\'q. Qayta urinib ko\'ring.';
  return 'Xatolik: '+((e&&e.message)||'noma\'lum');
}
function loading(t){app.innerHTML='<div class="center muted">'+esc(t||'Yuklanmoqda…')+'</div>';}

function start(){
  if(!CFG.url||!CFG.key||!window.supabase){
    app.innerHTML='<div class="center"><h2>Sayt sozlanmagan</h2><p class="muted" style="margin-top:8px">config.js fayli yoki internet aloqasi topilmadi.</p></div>';
    return;
  }
  sb=window.supabase.createClient(CFG.url,CFG.key);
  loading();
  sb.auth.getSession().then(function(r){
    var ses=r&&r.data&&r.data.session;
    if(ses) enter(ses.user.id); else authScreen('login');
  }).catch(function(e){authScreen('login',errText(e));});
}

function enter(uid){
  loading();
  sb.from('att_profiles').select('login,full_name,approved,is_admin').eq('id',uid).single().then(function(r){
    if(r.error||!r.data) throw (r.error||new Error('Profil topilmadi'));
    var p=r.data;
    ME={id:uid,login:p.login,full_name:p.full_name,approved:!!p.approved,is_admin:!!p.is_admin};
    K_HIST='attest:'+uid+':history'; K_MIS='attest:'+uid+':mistakes'; K_EXAM='attest:'+uid+':exam';
    if(!(ME.approved||ME.is_admin)) return pendingScreen();
    return loadQuestions().then(function(){
      S.name=ME.full_name||S.name;
      boot();
    });
  }).catch(function(e){
    sb.auth.signOut().then(function(){authScreen('login',errText(e));});
  });
}

function psg(q){return q.p?'<div class="psg">'+esc(q.p)+'</div>':'';}
function loadQuestions(){
  var rows=[];
  function page(from){
    return sb.from('att_questions').select('g,t,q,o,e,d,p').order('id',{ascending:true}).range(from,from+999).then(function(r){
      if(r.error) throw r.error;
      rows=rows.concat(r.data);
      if(r.data.length===1000) return page(from+1000);
    });
  }
  return page(0).then(function(){
    Q=rows.map(function(x,i){return {g:x.g,t:x.t,q:x.q,o:x.o,e:x.e,d:x.d||1,p:x.p||'',i:i,id:hash((x.p?x.p.length+'#':'')+x.q+'|'+x.o[0])};});
    byId={};
    Q.forEach(function(q){byId[q.id]=q;});
  });
}

function logout(){
  stopTimer();
  sb.auth.signOut().then(function(){
    ME=null;Q=[];byId={};S.run=null;S.res=null;S.name='';S.agree=false;S.tab='practice';
    authScreen('login');
  });
}

/* ---------- auth screens ---------- */
function authScreen(tab,err,info){
  stopTimer(); S.view='auth';
  var reg=tab==='register';
  var h='<div class="wrap"><div class="authbox">';
  h+='<header class="top"><div class="eyebrow">Texnikum rus tili o\'qituvchilari uchun</div><h1 style="font-size:clamp(26px,4vw,34px)">Rus tili <span class="pen">attestatsiyasiga</span> tayyorgarlik</h1>';
  h+='<p class="lead">Birinchi marta kirsangiz, ro\'yxatdan o\'ting. Administrator tasdiqlagandan keyin login va parol bilan kira olasiz.</p></header>';
  h+='<section class="panel"><div class="seg" role="tablist"><label><input type="radio" name="tb" value="login"'+(reg?'':' checked')+'><span>Kirish</span></label><label><input type="radio" name="tb" value="register"'+(reg?' checked':'')+'><span>Ro\'yxatdan o\'tish</span></label></div>';
  if(err) h+='<p class="msg no" role="alert" style="margin-top:14px">'+esc(err)+'</p>';
  if(info) h+='<p class="msg ok" style="margin-top:14px">'+esc(info)+'</p>';
  h+='<form id="af" class="aform" style="margin-top:14px" novalidate>';
  if(reg) h+='<div class="field"><label for="fn">Familiya va ism</label><input id="fn" type="text" autocomplete="name" placeholder="Masalan: Karimova Dilnoza" required></div>';
  h+='<div class="field"><label for="lg">Login</label><input id="lg" type="text" autocomplete="username" autocapitalize="none" spellcheck="false" placeholder="lotin harf va raqam" required></div>';
  h+='<div class="field"><label for="pw">Parol</label><input id="pw" type="password" autocomplete="'+(reg?'new-password':'current-password')+'" required></div>';
  if(reg) h+='<div class="field"><label for="pw2">Parolni takrorlang</label><input id="pw2" type="password" autocomplete="new-password" required></div>';
  h+='<button class="btn primary" type="submit" id="asub">'+(reg?'Ro\'yxatdan o\'tish':'Kirish')+'</button></form></section>';
  h+='</div></div>';
  app.innerHTML=h; window.scrollTo(0,0);
  app.querySelectorAll('input[name="tb"]').forEach(function(r){r.onchange=function(){authScreen(r.value);};});
  document.getElementById('af').onsubmit=function(e){
    e.preventDefault();
    var login=document.getElementById('lg').value.trim().toLowerCase(), pw=document.getElementById('pw').value;
    var bad=null,full='';
    if(!/^[a-z0-9_.]{3,20}$/.test(login)) bad='Login 3–20 ta belgi: lotin harflari, raqam, nuqta yoki pastki chiziq.';
    else if(pw.length<6) bad='Parol kamida 6 belgidan iborat bo\'lishi kerak.';
    if(reg&&!bad){
      full=document.getElementById('fn').value.trim();
      if(full.length<3) bad='Familiya va ismni to\'liq kiriting.';
      else if(pw!==document.getElementById('pw2').value) bad='Parollar bir xil emas.';
    }
    if(bad){authScreen(tab,bad);return;}
    var btn=document.getElementById('asub'); btn.disabled=true; btn.textContent='Kuting…';
    var email=loginEmail(login);
    var p=reg
      ? sb.auth.signUp({email:email,password:pw,options:{data:{full_name:full}}}).then(function(r){
          if(r.error) throw r.error;
          if(r.data&&r.data.session) return r.data.session.user.id;
          return sb.auth.signInWithPassword({email:email,password:pw}).then(function(x){
            if(x.error) throw new Error('Ro\'yxatdan o\'tdi, lekin kirish bo\'lmadi. Administratorga murojaat qiling.');
            return x.data.user.id;
          });
        })
      : sb.auth.signInWithPassword({email:email,password:pw}).then(function(r){
          if(r.error) throw r.error;
          return r.data.user.id;
        });
    p.then(enter).catch(function(e){authScreen(tab,errText(e));});
  };
  var first=document.getElementById(reg?'fn':'lg'); if(first&&!/Mobi|Android/i.test(navigator.userAgent)) first.focus();
}

function pendingScreen(){
  S.view='auth';
  var h='<div class="wrap"><div class="authbox"><section class="panel">';
  h+='<div class="eyebrow">Ariza yuborildi</div><h1 style="font-size:clamp(24px,4vw,32px)">Tasdiqlashni kuting</h1>';
  h+='<p class="lead">'+esc(ME.full_name||ME.login)+', arizangiz administratorga yuborildi. Administrator tasdiqlagach, sayt ochiladi. Shundan keyin shu login va parol bilan kirasiz.</p>';
  h+='<div style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn primary" data-act="recheck">Tekshirish</button><button class="btn" data-act="logout">Chiqish</button></div>';
  h+='</section></div></div>';
  app.innerHTML=h; window.scrollTo(0,0);
}

/* ---------- admin ---------- */
var ADM={rows:[],msg:'',err:''};
function adminScreen(){
  stopTimer(); S.view='admin';
  loading();
  sb.rpc('att_admin_users').then(function(r){
    if(r.error) throw r.error;
    ADM.rows=r.data||[];
    renderAdmin();
  }).catch(function(e){ADM.err=errText(e);ADM.rows=[];renderAdmin();});
}
function renderAdmin(){
  var wait=ADM.rows.filter(function(u){return !u.approved&&!u.is_admin;});
  var ok=ADM.rows.filter(function(u){return u.approved&&!u.is_admin;});
  function row(u){
    var b=u.approved
      ? '<button class="btn sm danger" data-act="setappr" data-u="'+u.id+'" data-v="0">Bekor qilish</button>'
      : '<button class="btn sm primary" data-act="setappr" data-u="'+u.id+'" data-v="1">Tasdiqlash</button>';
    return '<div class="urow"><div><b>'+esc(u.full_name||u.login)+'</b><br><span class="muted">'+esc(u.login)+' · '+dateStr(u.created_at)+'</span></div><div>'+b+'</div></div>';
  }
  var h='<div class="wrap"><button class="link" data-act="home">← Bosh sahifa</button>';
  h+='<section class="panel" style="margin-top:12px"><div><div class="eyebrow">Administrator</div><h1 style="font-size:clamp(26px,4vw,34px);margin-top:4px">Foydalanuvchilar</h1></div>';
  if(ADM.err) h+='<p class="msg no" role="alert">'+esc(ADM.err)+'</p>';
  if(ADM.msg) h+='<p class="msg ok">'+esc(ADM.msg)+'</p>';
  h+='<h2 style="font-size:20px">Tasdiqlashni kutayotganlar ('+wait.length+')</h2>';
  h+= wait.length ? wait.map(row).join('') : '<p class="muted">Yangi arizalar yo\'q.</p>';
  h+='<h2 style="font-size:20px;margin-top:10px">Tasdiqlanganlar ('+ok.length+')</h2>';
  h+= ok.length ? ok.map(row).join('') : '<p class="muted">Hali hech kim tasdiqlanmagan.</p>';
  h+='</section>';
  h+='<section class="panel" style="margin-top:14px"><h2 style="font-size:20px">Savollar bazasi</h2>';
  h+='<p class="muted">Hozir bazada <b>'+Q.length+'</b> ta savol bor. Yangi <code>questions.json</code> faylini tanlasangiz, mavjud savollar to\'liq almashtiriladi.</p>';
  h+='<div class="field"><label for="qfile">questions.json fayli</label><input type="file" id="qfile" accept=".json,application/json"></div>';
  h+='<button class="btn primary" data-act="importq" id="b-imp">Savollarni yuklash</button>';
  h+='</section></div>';
  app.innerHTML=h; window.scrollTo(0,0);
}
function importQuestions(){
  var f=document.getElementById('qfile'), btn=document.getElementById('b-imp');
  if(!f||!f.files.length){ADM.err='Avval questions.json faylini tanlang.';ADM.msg='';renderAdmin();return;}
  var rd=new FileReader();
  rd.onload=function(){
    var data;
    try{data=JSON.parse(rd.result);}catch(e){ADM.err='Fayl noto\'g\'ri formatda.';ADM.msg='';renderAdmin();return;}
    var okShape=Array.isArray(data)&&data.length>0&&data.every(function(x){return x&&typeof x.q==='string'&&Array.isArray(x.o)&&x.o.length>=2&&x.o.length<=4&&typeof x.g==='number'&&typeof x.t==='string'&&(x.p===undefined||typeof x.p==='string');});
    if(!okShape){ADM.err='Fayl tuzilishi mos emas (g, t, q, o, e maydonlari kerak).';ADM.msg='';renderAdmin();return;}
    if(!confirm('Bazadagi barcha savollar o\'chirilib, '+data.length+' ta yangi savol yuklanadi. Davom etamizmi?')) return;
    btn.disabled=true;
    var total=0;
    function chunk(i){
      if(i>=data.length) return Promise.resolve();
      btn.textContent='Yuklanmoqda… '+Math.min(i,data.length)+' / '+data.length;
      return sb.rpc('att_import_questions',{p_rows:data.slice(i,i+150),p_replace:i===0}).then(function(r){
        if(r.error) throw r.error;
        total+=r.data;
        return chunk(i+150);
      });
    }
    chunk(0).then(function(){return loadQuestions();}).then(function(){
      ADM.err='';ADM.msg='Yuklandi: '+total+' ta savol.';renderAdmin();
    }).catch(function(e){
      ADM.err='Yuklashda xatolik: '+errText(e)+'. Faylni qayta yuklab ko\'ring.';ADM.msg='';renderAdmin();
    });
  };
  rd.readAsText(f.files[0],'utf-8');
}

function boot(){go('home');}
start();

/* ---------- stores ---------- */
function mistakes(){return store.get(K_MIS,[]).filter(function(id){return byId[id];});}
function setMistakes(list){store.set(K_MIS,Array.from(new Set(list)));}
function history(){return store.get(K_HIST,[]);}

/* ---------- navigation ---------- */
function stopTimer(){if(S.timer){clearInterval(S.timer);S.timer=null;}}
function go(view){
  S.view=view;S.modal=null;
  if(view!=='exam') stopTimer();
  render();
  window.scrollTo(0,0);
}

function render(){
  var v=S.view;
  if(v==='home') app.innerHTML=homeHTML();
  else if(v==='intro') app.innerHTML=introHTML();
  else if(v==='practice') app.innerHTML=practiceHTML();
  else if(v==='exam'){app.innerHTML=examHTML();startTimer();}
  else if(v==='result') app.innerHTML=resultHTML();
}

/* ---------- pool ---------- */
function pool(){
  var c=S.cfg;
  var p=Q.filter(function(q){return c.grades.indexOf(q.g)>-1&&(!c.hard||q.d>=2);});
  if(c.topic) p=p.filter(function(q){return q.t===c.topic;});
  if(c.onlyMistakes){var m=mistakes();p=p.filter(function(q){return m.indexOf(q.id)>-1;});}
  return p;
}
function topicsFor(grades){
  var seen={},out=[];
  Q.forEach(function(q){if(grades.indexOf(q.g)>-1&&(!S.cfg.hard||q.d>=2)&&!seen[q.t]){seen[q.t]=1;out.push(q.t);}});
  return out;
}

/* ---------- home ---------- */
function homeHTML(){
  var h='';
  h+='<div class="wrap">';
  h+='<div class="userbar"><span class="muted">'+esc(ME?(ME.full_name||ME.login):'')+'</span>'+(ME&&ME.is_admin?'<button class="btn sm" data-act="admin">Administrator</button>':'')+'<button class="btn sm" data-act="logout">Chiqish</button></div>';
  h+='<header class="top">';
  h+='<div class="eyebrow">Texnikum rus tili o\'qituvchilari uchun</div>';
  h+='<h1>Rus tili <span class="pen">attestatsiyasiga</span> tayyorgarlik</h1>';
  h+='<p class="lead">Savollar 5–11-sinf «Русский язык как иностранный» darsliklari asosida tuzilgan: grammatika, so\'z yasalishi, sintaksis va darslik matnlaridagi faktlar.</p>';
  h+='<div class="stats"><div class="stat"><b>'+Q.length+'</b><span>savol</span></div><div class="stat"><b>7</b><span>sinf darsligi</span></div><div class="stat"><b>2</b><span>rejim</span></div></div>';
  h+='</header>';

  var saved=store.get(K_EXAM,null);
  if(saved&&saved.ids){
    var left=Math.round((saved.endAt-Date.now())/1000);
    h+='<div class="banner"><div><b>Tugallanmagan imtihon</b><br><span class="muted">'+esc(saved.name)+(left>0?' · qolgan vaqt '+fmt(left):' · vaqt tugagan')+'</span></div>'
      +'<div class="grp" style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn primary" data-act="resume">'+(left>0?'Davom ettirish':'Natijani ko\'rish')+'</button><button class="btn" data-act="discard">Bekor qilish</button></div></div>';
  }

  h+='<div class="tabs" role="tablist" style="margin-top:14px">';
  h+='<button class="tab" role="tab" data-act="tab" data-v="practice" aria-selected="'+(S.tab==='practice')+'"><b>Mashq</b><small>Javob va izoh darhol ko\'rinadi</small></button>';
  h+='<button class="tab" role="tab" data-act="tab" data-v="exam" aria-selected="'+(S.tab==='exam')+'"><b>Imtihon</b><small>Taymer, savollar ro\'yxati, yakuniy natija</small></button>';
  h+='</div>';

  h+= S.tab==='practice' ? practicePanel() : examPanel();

  var hist=history();
  if(hist.length){
    h+='<section class="panel"><h2 class="sec-h">So\'nggi natijalar</h2><div class="hist-wrap"><table class="hist"><thead><tr><th>Sana</th><th>Rejim</th><th>Nomzod</th><th class="num">To\'g\'ri</th><th class="num">Natija</th></tr></thead><tbody>';
    hist.slice(0,8).forEach(function(r){
      var badge=r.mode==='exam'?(r.passed?' <span class="pill good">o\'tdi</span>':' <span class="pill bad">o\'tmadi</span>'):'';
      h+='<tr><td>'+dateStr(r.t)+'</td><td>'+(r.mode==='exam'?'Imtihon':'Mashq')+'</td><td>'+esc(r.name||'—')+'</td><td class="num">'+r.correct+' / '+r.total+'</td><td class="num"><b>'+r.pct+'%</b>'+badge+'</td></tr>';
    });
    h+='</tbody></table></div><div><button class="link" data-act="clearhist">Tarixni tozalash</button></div></section>';
  }
  h+='</div>';
  return h;
}

function practicePanel(){
  var c=S.cfg, p=pool(), mis=mistakes().length;
  var topics=topicsFor(c.grades);
  var h='<section class="panel" id="pp">';
  h+='<div class="field"><span class="lab">Sinflar</span><div class="chips">';
  GRADES.forEach(function(g){h+='<button class="chip" data-act="grade" data-g="'+g+'" aria-pressed="'+(c.grades.indexOf(g)>-1)+'">'+g+'-sinf</button>';});
  h+='<button class="link" data-act="allgrades">Hammasi</button></div></div>';
  h+='<div class="row">';
  h+='<div class="field"><label for="f-topic">Mavzu</label><select id="f-topic" data-act="topic"><option value="">Barcha mavzular</option>';
  topics.forEach(function(t){h+='<option value="'+esc(t)+'"'+(t===c.topic?' selected':'')+'>'+esc(t)+'</option>';});
  h+='</select></div>';
  h+='<div class="field"><label for="f-count">Savollar soni</label><select id="f-count" data-act="count">';
  [[0,'Hammasi'],[10,'10 ta'],[20,'20 ta'],[30,'30 ta'],[50,'50 ta'],[100,'100 ta']].forEach(function(o){h+='<option value="'+o[0]+'"'+(c.count===o[0]?' selected':'')+'>'+o[1]+'</option>';});
  h+='</select></div></div>';
  h+='<div class="field"><span class="lab">Tartib</span><div class="seg">';
  h+='<label><input type="radio" name="ord" data-act="order" value="random"'+(c.order==='random'?' checked':'')+'> Aralash</label>';
  h+='<label><input type="radio" name="ord" data-act="order" value="book"'+(c.order==='book'?' checked':'')+'> Darslik tartibida</label>';
  h+='</div></div>';
  h+='<label class="check"><input type="checkbox" data-act="onlymis"'+(c.onlyMistakes?' checked':'')+(mis?'':' disabled')+'><span>Faqat xato qilgan savollarim <span class="muted">('+mis+')</span></span></label>';
  var n=c.count?Math.min(c.count,p.length):p.length;
  h+='<div class="foot-row"><span class="muted">Tanlangan savollar: <b>'+n+'</b></span><button class="btn primary" data-act="startPractice"'+(p.length?'':' disabled')+'>Mashqni boshlash</button></div>';
  h+='</section>';
  return h;
}

function examPanel(){
  var p=PRESETS[S.preset];
  var h='<section class="panel">';
  h+='<div class="row" style="gap:28px"><div class="stat"><b>'+p.n+'</b><span>savol</span></div><div class="stat"><b>'+p.min+'</b><span>daqiqa</span></div><div class="stat"><b>'+PASS+'%</b><span>o\'tish chegarasi</span></div></div>';
  h+='<ul class="rules muted"><li>Savollar barcha sinf darsliklaridan teng taqsimlab tanlanadi va har safar aralashtiriladi.</li><li>To\'g\'ri javoblar faqat test yakunlangandan keyin ko\'rsatiladi.</li><li>Vaqt tugasa test o\'zi yakunlanadi.</li></ul>';
  h+='<div class="foot-row"><span class="muted">Keyingi bosqich: yo\'riqnoma va nomzod ma\'lumoti</span><button class="btn primary" data-act="toIntro">Davom etish</button></div>';
  h+='</section>';
  return h;
}

/* ---------- exam intro ---------- */
function introHTML(){
  var p=PRESETS[S.preset];
  var h='<div class="wrap"><button class="link" data-act="home">← Bosh sahifa</button>';
  h+='<section class="panel" style="margin-top:12px">';
  h+='<div><div class="eyebrow">Attestatsiya testi</div><h1 style="font-size:clamp(26px,4vw,34px);margin-top:4px">Yo\'riqnoma</h1></div>';
  h+='<ol class="rules"><li>Test <b>'+p.n+' ta</b> savoldan iborat. Ajratilgan vaqt — <b>'+p.min+' daqiqa</b>.</li>'
    +'<li>Har bir savolda faqat bitta to\'g\'ri javob bor.</li>'
    +'<li>Javobni o\'zgartirish va savollar orasida o\'tish mumkin. Pastdagi raqamlar orqali istalgan savolga qaytishingiz mumkin.</li>'
    +'<li>To\'g\'ri javoblar test yakunlangandan keyin ko\'rsatiladi.</li>'
    +'<li>Vaqt tugasa, test o\'zi yakunlanadi. Javobsiz savollar xato hisoblanadi.</li>'
    +'<li>Sahifani yopib qo\'ysangiz ham vaqt davom etadi. Javoblar shu qurilmada saqlanadi.</li>'
    +'<li>Klaviatura: <b>1–4</b> yoki <b>A–D</b> — javob tanlash, <b>←</b> <b>→</b> — savollar orasida o\'tish.</li></ol>';
  h+='<div class="field"><label for="f-name">Familiya va ism</label><input type="text" id="f-name" data-act="name" autocomplete="name" value="'+esc(S.name)+'" placeholder="Masalan: Karimova Dilnoza"></div>';
  h+='<label class="check"><input type="checkbox" id="f-agree" data-act="agree"'+(S.agree?' checked':'')+'><span>Yo\'riqnoma bilan tanishdim</span></label>';
  h+='<div class="foot-row"><span></span><button class="btn primary" id="b-start" data-act="startExam"'+(S.agree&&S.name.trim().length>1?'':' disabled')+'>Testni boshlash</button></div>';
  h+='</section></div>';
  return h;
}

/* ---------- runs ---------- */
function makeRun(mode,items,extra){
  var r={mode:mode,ids:items.map(function(q){return q.id;}),perms:items.map(function(q){var a=[];for(var k=0;k<q.o.length;k++)a.push(k);return shuffle(a);}),ans:items.map(function(){return null;}),flag:items.map(function(){return false;}),idx:0,t0:Date.now()};
  for(var k in extra) r[k]=extra[k];
  return r;
}
function startPractice(){
  var c=S.cfg,p=pool();
  p=c.order==='random'?shuffle(p):p.slice().sort(function(a,b){return a.g-b.g||a.i-b.i;});
  if(c.count>0) p=p.slice(0,c.count);
  if(!p.length) return;
  S.run=makeRun('practice',p,{});
  go('practice');
}
var STRESS='Орфоэпия: ударение';
function pickExam(n){
  var sN=Math.round(n*0.1);
  var pools={};GRADES.forEach(function(g){pools[g]=shuffle(Q.filter(function(q){return q.g===g&&q.t!==STRESS&&q.d>=2;}));});
  var out=[],more=true,target=n-sN;
  while(out.length<target&&more){
    more=false;
    for(var k=0;k<GRADES.length&&out.length<target;k++){
      var g=GRADES[k];
      if(pools[g].length){out.push(pools[g].pop());more=true;}
    }
  }
  var st=shuffle(Q.filter(function(q){return q.t===STRESS;}));
  while(out.length<n&&st.length) out.push(st.pop());
  return shuffle(out);
}
function startExam(){
  var p=PRESETS[S.preset];
  var items=pickExam(p.n);
  S.run=makeRun('exam',items,{name:S.name.trim(),preset:S.preset,minutes:p.min,ticket:1+Math.floor(Math.random()*99),endAt:Date.now()+p.min*60000});
  saveExam();
  go('exam');
}
function saveExam(){
  var r=S.run;
  if(!r||r.mode!=='exam') return;
  store.set(K_EXAM,r);
}

/* ---------- shared question UI ---------- */
function optsHTML(r,i,reveal){
  var q=byId[r.ids[i]],perm=r.perms[i],sel=r.ans[i];
  var h='<div class="opts" role="radiogroup" aria-label="Javob variantlari">';
  for(var k=0;k<perm.length;k++){
    var orig=perm[k],cls='opt',chk=(sel===orig);
    if(reveal&&sel!==null){cls+= orig===0?' ok':(orig===sel?' bad':' dim');}
    h+='<button class="'+cls+'" role="radio" aria-checked="'+chk+'" data-act="pick" data-o="'+orig+'"'+(reveal&&sel!==null?' disabled':'')+'><span class="let">'+LETTERS[k]+'</span><span class="tx">'+esc(q.o[orig])+'</span></button>';
  }
  return h+'</div>';
}

/* ---------- practice ---------- */
function practiceHTML(){
  var r=S.run,i=r.idx,n=r.ids.length,q=byId[r.ids[i]],sel=r.ans[i];
  var done=r.ans.filter(function(a){return a!==null;}).length;
  var okc=r.ans.filter(function(a){return a===0;}).length;
  var h='<div class="wrap">';
  h+='<div class="qhead"><button class="link" data-act="quit">← Chiqish</button><div class="bar" aria-hidden="true"><i style="width:'+pct(done,n)+'%"></i></div><span class="muted">Savol <b>'+(i+1)+'</b> / '+n+' · to\'g\'ri: <b>'+okc+'</b></span></div>';
  h+='<article class="qcard"><div class="qmeta"><span class="pill">'+q.g+'-sinf</span><span>'+esc(q.t)+'</span></div>';
  h+=psg(q)+'<h2 class="qtext pre" style="font-weight:400">'+esc(q.q)+'</h2>';
  h+=optsHTML(r,i,true);
  if(sel!==null){
    var ok=sel===0;
    h+='<div class="expl '+(ok?'ok':'bad')+'" role="status"><b>'+(ok?'To\'g\'ri':'Noto\'g\'ri. To\'g\'ri javob: '+esc(q.o[0]))+'</b><p>'+esc(q.e)+'</p></div>';
  }
  h+='<div class="actions"><span></span><div class="grp">';
  if(sel===null) h+='<button class="btn" data-act="skip">O\'tkazib yuborish</button>';
  else h+='<button class="btn primary" id="b-next" data-act="next">'+(i===n-1?'Natijani ko\'rish':'Keyingi savol →')+'</button>';
  h+='</div></div></article></div>';
  return h;
}

/* ---------- exam ---------- */
function examHTML(){
  var r=S.run,i=r.idx,n=r.ids.length,q=byId[r.ids[i]];
  var left=Math.round((r.endAt-Date.now())/1000);
  var h='<div class="ex noselect">';
  h+='<div class="ruler" style="--n:'+n+'"><div class="fill" style="width:'+((i+1)*100/n)+'%"></div><div class="tk"></div><div class="tk2"></div><b>'+(i+1)+' / '+n+'</b></div>';
  h+='<div class="tpill'+(left<=300?' low':'')+'" role="timer">Qolgan vaqt <b id="timer">'+fmt(left)+'</b></div>';
  h+='<article class="ecard"><div class="ehead"><span>Bilet №'+(r.ticket||1)+'</span><span>'+esc(r.name)+'</span></div>';
  h+=psg(q)+'<h2 class="eq pre">'+esc(q.q)+'</h2>';
  h+=optsHTML(r,i,false);
  h+='<div class="egrid">';
  for(var k=0;k<n;k++){
    h+='<button class="eb'+(r.ans[k]!==null?' done':'')+(k===i?' cur':'')+'" data-act="goto" data-i="'+k+'" aria-label="Savol '+(k+1)+(r.ans[k]!==null?', javob berilgan':', javobsiz')+'">'+(k+1)+'</button>';
  }
  h+='</div>';
  h+='<div class="erow"><button class="ebtn" data-act="prev"'+(i===0?' disabled':'')+'>Oldingi</button><button class="ebtn" data-act="finishAsk">Imtihonni tugatish</button><button class="ebtn fill" data-act="nextq"'+(i>=n-1?' disabled':'')+'>Keyingi</button></div>';
  h+='</article></div>';
  if(S.modal==='finish'){
    var un=r.ans.filter(function(a){return a===null;}).length;
    h+='<div class="scrim"><div class="modal" role="dialog" aria-modal="true" aria-labelledby="mt"><h2 id="mt">Imtihonni yakunlaysizmi?</h2><p>Javobsiz savollar: <b>'+un+'</b>.</p><p class="muted">Yakunlangandan keyin javoblarni o\'zgartirib bo\'lmaydi.</p><div style="display:flex;gap:10px;flex-wrap:wrap;justify-content:flex-end"><button class="btn" data-act="closeModal">Imtihonga qaytish</button><button class="btn primary" data-act="finish">Yakunlash</button></div></div></div>';
  }
  return h;
}
function startTimer(){
  stopTimer();
  var r=S.run;
  function tick(){
    var left=Math.round((r.endAt-Date.now())/1000);
    var t=document.getElementById('timer');
    if(t){t.textContent=fmt(left);if(left<=300&&t.parentNode)t.parentNode.classList.add('low');}
    if(left<=0){finishRun();}
  }
  S.timer=setInterval(tick,1000);
  if(r.endAt-Date.now()<=0) finishRun();
}

/* ---------- finish + result ---------- */
function finishRun(){
  var r=S.run;if(!r) return;
  stopTimer();
  var n=r.ids.length,correct=0,perG={},topicWrong={},items=[];
  GRADES.forEach(function(g){perG[g]={t:0,c:0};});
  var mis=mistakes();
  if(r.mode==='practice'){
    n=r.ans.filter(function(a){return a!==null;}).length;
    if(!n){S.run=null;go('home');return;}
  }
  r.ids.forEach(function(id,i){
    var q=byId[id],sel=r.ans[i],ok=sel===0;
    if(r.mode==='practice'&&sel===null) return;
    perG[q.g].t++;if(ok){perG[q.g].c++;correct++;}
    else{topicWrong[q.t]=(topicWrong[q.t]||0)+1;}
    if(ok){if(r.mode==='practice'){mis=mis.filter(function(x){return x!==id;});}}
    else if(sel!==null||r.mode==='exam'){if(mis.indexOf(id)<0)mis.push(id);}
    items.push({id:id,sel:sel,perm:r.perms[i]});
  });
  setMistakes(mis);
  var answeredN=r.ans.filter(function(a){return a!==null;}).length;
  var total=r.mode==='practice'?n:n;
  var p=pct(correct,total);
  var seconds=Math.round((Math.min(Date.now(),r.endAt||Date.now())-r.t0)/1000);
  var res={mode:r.mode,name:r.name||'',total:total,correct:correct,pct:p,passed:p>=PASS,perG:perG,topicWrong:topicWrong,items:items,seconds:seconds,answered:answeredN,preset:r.preset,t:Date.now()};
  var hist=history();
  hist.unshift({t:res.t,mode:res.mode,name:res.name,correct:correct,total:total,pct:p,passed:res.passed});
  store.set(K_HIST,hist.slice(0,30));
  if(r.mode==='exam') store.del(K_EXAM);
  S.res=res;S.rev='wrong';S.run=null;
  go('result');
}

function resultHTML(){
  var R=S.res;
  var h='<div class="wrap">';
  h+='<header class="top" style="padding-bottom:10px"><div class="eyebrow">'+(R.mode==='exam'?'Imtihon natijasi':'Mashq natijasi')+(R.name?' · '+esc(R.name):'')+'</div></header>';
  h+='<section class="panel" style="margin-top:0"><div class="score"><div class="big">'+R.pct+'%</div><div class="stack" style="gap:8px"><div><b>'+R.correct+'</b> / '+R.total+' to\'g\'ri javob</div>';
  if(R.mode==='exam'){
    h+='<div><span class="verdict '+(R.passed?'good':'bad')+'">'+(R.passed?'O\'tdi':'O\'tmadi')+'</span></div><div class="muted">O\'tish chegarasi: '+PASS+'% · sarflangan vaqt: '+fmt(R.seconds)+(R.answered<R.total?' · javobsiz: '+(R.total-R.answered):'')+'</div>';
  } else {
    h+='<div class="muted">Sarflangan vaqt: '+fmt(R.seconds)+(R.answered<R.total?' · javobsiz: '+(R.total-R.answered):'')+'</div>';
  }
  h+='</div></div></section>';

  h+='<section class="panel"><h2 class="sec-h">Sinflar bo\'yicha</h2><div class="stack">';
  GRADES.forEach(function(g){
    var x=R.perG[g];if(!x.t) return;
    var p=pct(x.c,x.t);
    h+='<div class="brow"><span>'+g+'-sinf</span><div class="bar"><i class="'+(p<PASS?'low':'')+'" style="width:'+p+'%"></i></div><span class="num">'+x.c+' / '+x.t+'</span></div>';
  });
  h+='</div></section>';

  var tw=Object.keys(R.topicWrong).map(function(t){return [t,R.topicWrong[t]];}).sort(function(a,b){return b[1]-a[1];}).slice(0,6);
  if(tw.length){
    h+='<section class="panel"><h2 class="sec-h">Qaytarish kerak bo\'lgan mavzular</h2><div class="stack">';
    tw.forEach(function(x){h+='<div class="foot-row" style="justify-content:flex-start"><span class="pill bad">'+x[1]+' xato</span><span>'+esc(x[0])+'</span></div>';});
    h+='</div></section>';
  }

  var wrongCount=R.items.filter(function(it){return it.sel!==0;}).length;
  h+='<div class="foot-row" style="margin-top:16px"><div class="grp" style="display:flex;gap:10px;flex-wrap:wrap">';
  if(wrongCount) h+='<button class="btn primary" data-act="practiceWrong">Xatolar ustida mashq ('+wrongCount+')</button>';
  h+='<button class="btn" data-act="again">'+(R.mode==='exam'?'Yangi imtihon':'Qayta mashq')+'</button><button class="btn" data-act="home">Bosh sahifa</button></div></div>';

  h+='<section class="stack" style="margin-top:26px"><div class="foot-row"><h2 class="sec-h">Javoblar tahlili</h2><div class="seg">'
    +'<label><input type="radio" name="rv" data-act="rev" value="wrong"'+(S.rev==='wrong'?' checked':'')+'> Xatolar</label>'
    +'<label><input type="radio" name="rv" data-act="rev" value="all"'+(S.rev==='all'?' checked':'')+'> Hammasi</label></div></div>';
  var shown=0;
  R.items.forEach(function(it,i){
    var q=byId[it.id],ok=it.sel===0;
    if(S.rev==='wrong'&&ok) return;
    shown++;
    h+='<div class="rev '+(ok?'r':'w')+'"><div class="muted" style="font-size:14px">'+(i+1)+'. '+q.g+'-sinf · '+esc(q.t)+'</div><div class="q pre">'+(q.p?'<div class="psg">'+esc(q.p)+'</div>':'')+esc(q.q)+'</div>';
    h+='<div class="a">Sizning javobingiz: '+(it.sel===null?'<span class="no">javob berilmagan</span>':'<b class="'+(ok?'ok':'no')+'">'+esc(q.o[it.sel])+'</b>')+'</div>';
    if(!ok) h+='<div class="a">To\'g\'ri javob: <b class="ok">'+esc(q.o[0])+'</b></div>';
    h+='<p class="e">'+esc(q.e)+'</p></div>';
  });
  if(!shown) h+='<div class="panel" style="margin-top:0">Xato javoblar yo\'q. Barakalla!</div>';
  h+='</section></div>';
  return h;
}

/* ---------- actions ---------- */
function pick(o){
  var r=S.run,i=r.idx;
  if(r.mode==='practice'){
    if(r.ans[i]!==null) return;
    r.ans[i]=o;
    var id=r.ids[i],mis=mistakes();
    if(o===0) mis=mis.filter(function(x){return x!==id;});
    else if(mis.indexOf(id)<0) mis.push(id);
    setMistakes(mis);
    render();
    var nb=document.getElementById('b-next');if(nb) nb.focus({preventScroll:true});
  } else {
    r.ans[i]=o;saveExam();
    updateExamBits();
    // reflect selection on options without full re-render
    var btns=app.querySelectorAll('.opt');
    btns.forEach(function(b){b.setAttribute('aria-checked',String(parseInt(b.dataset.o,10)===o));});
  }
}
function updateExamBits(){
  var r=S.run;
  app.querySelectorAll('.eb').forEach(function(b,k){
    b.classList.toggle('done',r.ans[k]!==null);
    b.classList.toggle('cur',k===r.idx);
  });
}
function gotoQ(i){
  var r=S.run;
  if(i<0||i>=r.ids.length) return;
  r.idx=i;
  if(r.mode==='exam') saveExam();
  render();
  if(r.mode==='exam') window.scrollTo(0,0);
}

var A={
  logout:function(){logout();},
  admin:function(){adminScreen();},
  recheck:function(){enter(ME.id);},
  importq:function(){importQuestions();},
  setappr:function(el){
    var v=el.dataset.v==='1';el.disabled=true;
    sb.rpc('att_set_approved',{p_user:el.dataset.u,p_val:v}).then(function(r){
      if(r.error){ADM.err=errText(r.error);ADM.msg='';renderAdmin();return;}
      ADM.err='';ADM.msg=v?'Tasdiqlandi.':'Ruxsat bekor qilindi.';
      return sb.rpc('att_admin_users').then(function(x){if(!x.error)ADM.rows=x.data||[];renderAdmin();});
    });
  },
  tab:function(el){S.tab=el.dataset.v;render();},
  grade:function(el){
    var g=parseInt(el.dataset.g,10),c=S.cfg,k=c.grades.indexOf(g);
    if(k>-1){if(c.grades.length>1)c.grades.splice(k,1);}else c.grades.push(g);
    if(c.topic&&topicsFor(c.grades).indexOf(c.topic)<0) c.topic='';
    render();
  },
  allgrades:function(){S.cfg.grades=GRADES.slice();render();},
  topic:function(el){S.cfg.topic=el.value;render();},
  count:function(el){S.cfg.count=parseInt(el.value,10);render();},
  order:function(el){S.cfg.order=el.value;},
  dif:function(el){S.cfg.hard=el.value==='1';if(S.cfg.topic&&topicsFor(S.cfg.grades).indexOf(S.cfg.topic)<0)S.cfg.topic='';render();},
  onlymis:function(el){S.cfg.onlyMistakes=el.checked;render();},
  startPractice:startPractice,
  preset:function(el){S.preset=el.value;},
  toIntro:function(){go('intro');},
  home:function(){go('home');},
  name:function(el){S.name=el.value;var b=document.getElementById('b-start');if(b)b.disabled=!(S.agree&&S.name.trim().length>1);},
  agree:function(el){S.agree=el.checked;var b=document.getElementById('b-start');if(b)b.disabled=!(S.agree&&S.name.trim().length>1);},
  startExam:startExam,
  pick:function(el){pick(parseInt(el.dataset.o,10));},
  next:function(){var r=S.run;if(r.idx>=r.ids.length-1)finishRun();else gotoQ(r.idx+1);},
  skip:function(){var r=S.run;if(r.idx>=r.ids.length-1)finishRun();else gotoQ(r.idx+1);},
  quit:function(){
    var r=S.run;
    if(r&&r.ans.some(function(a){return a!==null;})) finishRun(); else {S.run=null;go('home');}
  },
  prev:function(){gotoQ(S.run.idx-1);},
  nextq:function(){gotoQ(S.run.idx+1);},
  goto:function(el){gotoQ(parseInt(el.dataset.i,10));},
  flag:function(){var r=S.run;r.flag[r.idx]=!r.flag[r.idx];saveExam();render();},
  finishAsk:function(){S.modal='finish';render();var b=app.querySelector('.modal .btn.primary');if(b)b.focus();},
  closeModal:function(){S.modal=null;render();},
  finish:function(){finishRun();},
  resume:function(){
    var saved=store.get(K_EXAM,null);
    if(!saved) return;
    S.run=saved;
    if(saved.endAt-Date.now()<=0){finishRun();return;}
    go('exam');
  },
  discard:function(){store.del(K_EXAM);render();},
  clearhist:function(){store.del(K_HIST);render();},
  rev:function(el){S.rev=el.value;render();},
  practiceWrong:function(){
    var R=S.res;
    var items=R.items.filter(function(it){return it.sel!==0;}).map(function(it){return byId[it.id];});
    if(!items.length) return;
    S.run=makeRun('practice',shuffle(items),{});
    go('practice');
  },
  again:function(){
    if(S.res.mode==='exam'){S.tab='exam';go('home');}
    else{S.tab='practice';go('home');}
  }
};

document.addEventListener('click',function(e){
  var el=e.target.closest('[data-act]');
  if(!el||el.disabled) return;
  var t=el.tagName;
  if(t==='SELECT'||t==='INPUT') return;
  var f=A[el.dataset.act];if(f){f(el,e);}
});
document.addEventListener('change',function(e){
  var el=e.target.closest('[data-act]');
  if(!el) return;
  var f=A[el.dataset.act];if(f){f(el,e);}
});
document.addEventListener('input',function(e){
  var el=e.target;
  if(el&&el.matches&&el.matches('input[type=text][data-act]')){var f=A[el.dataset.act];if(f)f(el,e);}
});
document.addEventListener('contextmenu',function(e){
  if(S.view==='exam'&&e.target.closest('.qcard')) e.preventDefault();
});
document.addEventListener('keydown',function(e){
  if(e.ctrlKey||e.metaKey||e.altKey) return;
  var tag=(e.target&&e.target.tagName)||'';
  if(tag==='INPUT'||tag==='SELECT'||tag==='TEXTAREA') return;
  var r=S.run;
  if(!r||(S.view!=='exam'&&S.view!=='practice')||S.modal) return;
  var key=e.key,idx=-1;
  if(/^[1-4]$/.test(key)) idx=parseInt(key,10)-1;
  else if(/^[a-dA-D]$/.test(key)) idx='abcd'.indexOf(key.toLowerCase());
  if(idx>-1){
    var opt=r.perms[r.idx][idx];
    if(opt===undefined){return;}
    if(S.view==='practice'){if(r.ans[r.idx]===null) pick(opt);}
    else pick(opt);
    e.preventDefault();return;
  }
  if(S.view==='exam'){
    if(key==='ArrowRight'){gotoQ(r.idx+1);e.preventDefault();}
    else if(key==='ArrowLeft'){gotoQ(r.idx-1);e.preventDefault();}
  } else if(key==='Enter'&&r.ans[r.idx]!==null&&tag!=='BUTTON'){A.next();e.preventDefault();}
});
})();
</script>
</body>
</html>
