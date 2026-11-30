<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<title>SHADOW SQUAD · Capítulo 1 — El Despertar de las Sombras</title>
<style>
  html,body{margin:0;padding:0;background:#04050c;height:100%;overflow:hidden;
    font-family:'Courier New',monospace;touch-action:none;}
  #wrap{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;}
  canvas{image-rendering:pixelated;image-rendering:crisp-edges;background:#04050c;}
</style>
</head>
<body>
<div id="wrap"><canvas id="game" width="960" height="540"></canvas></div>
<script>
"use strict";
/* ============================================================
   SHADOW SQUAD · Capítulo 1 · EL DESPERTAR DE LAS SOMBRAS
   Prototipo jugable completo — un solo archivo, sin dependencias
   ============================================================ */

// ---------------- UTILIDADES ----------------
const W=960,H=540,GY0=392,GY1=506;
const cv=document.getElementById('game'),ctx=cv.getContext('2d');
ctx.imageSmoothingEnabled=false;
const clamp=(v,a,b)=>v<a?a:v>b?b:v;
const lerp=(a,b,t)=>a+(b-a)*t;
const rnd=(a=1,b)=>b===undefined?Math.random()*a:a+Math.random()*(b-a);
const ri=(a,b)=>Math.floor(rnd(a,b+1));
const dist=(ax,ay,bx,by)=>Math.hypot(bx-ax,by-ay);
function rng(seed){let s=seed>>>0;return()=>{s=(s*1103515245+12345)&0x7fffffff;return s/0x7fffffff;};}
function txt(g,s,x,y,size,col,align='center',alpha=1){
  g.save();g.globalAlpha*=alpha;g.fillStyle=col;
  g.font=`bold ${size}px "Courier New",monospace`;
  g.textAlign=align;g.textBaseline='middle';g.fillText(s,x,y);g.restore();
}
function txtG(g,s,x,y,size,col,glow,align='center',alpha=1){
  g.save();g.globalAlpha*=alpha;g.shadowColor=glow;g.shadowBlur=size*0.9;
  txt(g,s,x,y,size,col,align,1);g.restore();
}
function rr(g,x,y,w,h,r){g.beginPath();g.moveTo(x+r,y);g.arcTo(x+w,y,x+w,y+h,r);
  g.arcTo(x+w,y+h,x,y+h,r);g.arcTo(x,y+h,x,y,r);g.arcTo(x,y,x+w,y,r);g.closePath();}
function wrapText(g,txtStr,size,maxw){
  g.font=`bold ${size}px "Courier New",monospace`;
  const words=txtStr.split(' '),lines=[];let line='';
  for(const w2 of words){const t=line?line+' '+w2:w2;
    if(g.measureText(t).width>maxw&&line){lines.push(line);line=w2;}else line=t;}
  if(line)lines.push(line);return lines;
}
function resize(){
  const s=Math.min(innerWidth/W,innerHeight/H);
  cv.style.width=(W*s)+'px';cv.style.height=(H*s)+'px';
}
addEventListener('resize',resize);resize();

// ---------------- ENTRADA ----------------
const keys={},pressedSet=new Set();
const pointer={x:0,y:0,down:false,pressed:false,type:'mouse'};
let isTouch=('ontouchstart'in window)||navigator.maxTouchPoints>0;
const stick={active:false,id:-1,bx:0,by:0,dx:0,dy:0};
const tbtns=[
  {k:'VATK',x:W-96,y:H-96,r:46,label:'⚔'},
  {k:'VESP',x:W-186,y:H-64,r:34,label:'✦'},
  {k:'VESQ',x:W-60,y:H-186,r:34,label:'»'},
];
function toGame(e){const r=cv.getBoundingClientRect();
  return {x:(e.clientX-r.left)*W/r.width,y:(e.clientY-r.top)*H/r.height};}
addEventListener('keydown',e=>{
  if(['ArrowUp','ArrowDown','ArrowLeft','ArrowRight','Space'].includes(e.code))e.preventDefault();
  if(!e.repeat){keys[e.code]=true;pressedSet.add(e.code);}
  auInit();
});
addEventListener('keyup',e=>{keys[e.code]=false;});
cv.addEventListener('pointerdown',e=>{
  auInit();isTouch=e.pointerType==='touch'||isTouch;
  const p=toGame(e);pointer.x=p.x;pointer.y=p.y;pointer.down=true;pointer.pressed=true;
  pointer.type=e.pointerType;
  if(state==='play'&&e.pointerType==='touch'&&p.x<W*0.42&&p.y>H*0.35){
    stick.active=true;stick.id=e.pointerId;stick.bx=p.x;stick.by=p.y;stick.dx=0;stick.dy=0;
  }
});
cv.addEventListener('pointermove',e=>{
  const p=toGame(e);pointer.x=p.x;pointer.y=p.y;
  if(stick.active&&e.pointerId===stick.id){
    stick.dx=clamp((p.x-stick.bx)/40,-1,1);stick.dy=clamp((p.y-stick.by)/40,-1,1);
  }
});
function endPointer(e){
  pointer.down=false;
  if(stick.active&&e.pointerId===stick.id){stick.active=false;stick.dx=0;stick.dy=0;}
}
cv.addEventListener('pointerup',endPointer);
cv.addEventListener('pointercancel',endPointer);
cv.addEventListener('contextmenu',e=>e.preventDefault());
const kpressed=(...codes)=>codes.some(c=>pressedSet.has(c));
function consume(codes){codes.forEach(c=>pressedSet.delete(c));}

// ---------------- AUDIO ----------------
const AU={ctx:null,mg:null,sg:null,musicVol:.55,sfxVol:.8,mode:'off',step:0,nextT:0};
function auInit(){
  if(AU.ctx){if(AU.ctx.state==='suspended')AU.ctx.resume();return;}
  const C=window.AudioContext||window.webkitAudioContext;if(!C)return;
  AU.ctx=new C();
  AU.mg=AU.ctx.createGain();AU.mg.connect(AU.ctx.destination);
  AU.sg=AU.ctx.createGain();AU.sg.connect(AU.ctx.destination);
  applyVols();
}
function applyVols(){if(!AU.mg)return;AU.mg.gain.value=AU.musicVol*0.22;AU.sg.gain.value=AU.sfxVol*0.5;}
function music(mode){if(AU.mode!==mode){AU.mode=mode;AU.step=0;if(AU.ctx)AU.nextT=AU.ctx.currentTime+0.06;}}
const MODES={
  menu:{bpm:80,bass:[110,0,0,0,98,0,0,0,87.3,0,0,0,98,0,110,0],
        lead:[220,0,261.6,0,329.6,0,261.6,0,220,0,196,0,174.6,0,196,0],drums:false},
  combat:{bpm:112,bass:[110,110,0,110,0,110,130.8,0,110,110,0,110,146.8,0,98,0],
        lead:[440,0,523.3,0,587.3,523.3,0,440,0,392,0,440,523.3,0,587.3,0],drums:true},
  boss:{bpm:128,bass:[110,110,110,0,110,0,130.8,130.8,110,110,110,0,146.8,146.8,98,98],
        lead:[440,440,0,523.3,0,587.3,0,659.3,587.3,0,523.3,0,440,0,392,392],drums:true},
};
function beep(type,f0,f1,dur,vol,when=0,dest){
  if(!AU.ctx)return;const t=AU.ctx.currentTime+when;
  const o=AU.ctx.createOscillator(),g=AU.ctx.createGain();
  o.type=type;o.frequency.setValueAtTime(f0,t);
  o.frequency.exponentialRampToValueAtTime(Math.max(20,f1),t+dur);
  g.gain.setValueAtTime(0.0001,t);g.gain.linearRampToValueAtTime(vol,t+0.008);
  g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
  o.connect(g);g.connect(dest||AU.sg);o.start(t);o.stop(t+dur+0.05);
}
function nz(dur,vol,f=1200,when=0){
  if(!AU.ctx)return;const t=AU.ctx.currentTime+when;
  const n=Math.floor(AU.ctx.sampleRate*dur),buf=AU.ctx.createBuffer(1,n,AU.ctx.sampleRate),d=buf.getChannelData(0);
  for(let i=0;i<n;i++)d[i]=(Math.random()*2-1)*(1-i/n);
  const src=AU.ctx.createBufferSource();src.buffer=buf;
  const f2=AU.ctx.createBiquadFilter();f2.type='lowpass';f2.frequency.value=f;
  const g=AU.ctx.createGain();g.gain.value=vol;
  src.connect(f2);f2.connect(g);g.connect(AU.sg);src.start(t);
}
function sfx(n){
  if(!AU.ctx)return;
  switch(n){
    case 'sel':beep('square',680,920,.06,.35);break;
    case 'ok':beep('square',520,1040,.1,.4);beep('square',780,1560,.12,.3,.06);break;
    case 'back':beep('square',500,260,.09,.3);break;
    case 'tick':beep('square',1200,1100,.02,.12);break;
    case 'slash':nz(.09,.35,3200);beep('sawtooth',900,300,.08,.15);break;
    case 'hit':beep('square',200,70,.07,.4);nz(.05,.3,900);break;
    case 'hurt':beep('sawtooth',340,110,.18,.4);nz(.12,.3,700);break;
    case 'shoot':beep('square',950,320,.11,.3);break;
    case 'charge':beep('sine',200,900,.35,.25);break;
    case 'slam':nz(.3,.55,400);beep('sine',90,35,.3,.6);break;
    case 'roar':beep('sawtooth',120,45,.7,.55);beep('sawtooth',90,38,.7,.4,.03);nz(.5,.4,300);break;
    case 'special':beep('sawtooth',300,1200,.3,.4);beep('square',600,2400,.25,.2,.05);nz(.2,.3,2500);break;
    case 'dodge':nz(.12,.25,2000);break;
    case 'heal':beep('sine',700,1400,.12,.3);break;
    case 'portal':beep('sine',150,600,.4,.25);break;
    case 'die':nz(.25,.4,800);beep('square',300,60,.25,.35);break;
    case 'victory':[523,659,784,1047].forEach((f,i)=>beep('square',f,f,.16,.35,i*.13));break;
    case 'defeat':[400,300,220,140].forEach((f,i)=>beep('sawtooth',f,f*.8,.22,.3,i*.18));break;
    case 'equip':beep('square',600,1200,.09,.35);beep('square',900,1800,.09,.3,.09);break;
  }
}
function schedStep(i,t,m){
  if(!AU.ctx)return;
  const spb=60/m.bpm/4;
  const b=m.bass[i%m.bass.length];
  if(b){const o=AU.ctx.createOscillator(),g=AU.ctx.createGain(),f=AU.ctx.createBiquadFilter();
    o.type='sawtooth';o.frequency.value=b;f.type='lowpass';f.frequency.value=420;
    g.gain.setValueAtTime(.5,t);g.gain.exponentialRampToValueAtTime(.001,t+spb*1.8);
    o.connect(f);f.connect(g);g.connect(AU.mg);o.start(t);o.stop(t+spb*2);}
  if(i%2===0){const l=m.lead[(i/2)%m.lead.length];
    if(l){const o=AU.ctx.createOscillator(),g=AU.ctx.createGain();
      o.type='square';o.frequency.value=l;
      g.gain.setValueAtTime(.16,t);g.gain.exponentialRampToValueAtTime(.001,t+spb*1.4);
      o.connect(g);g.connect(AU.mg);o.start(t);o.stop(t+spb*1.6);}}
  if(m.drums){
    if(i%8===0){const o=AU.ctx.createOscillator(),g=AU.ctx.createGain();
      o.type='sine';o.frequency.setValueAtTime(120,t);o.frequency.exponentialRampToValueAtTime(40,t+.12);
      g.gain.setValueAtTime(.8,t);g.gain.exponentialRampToValueAtTime(.001,t+.14);
      o.connect(g);g.connect(AU.mg);o.start(t);o.stop(t+.2);}
    if(i%2===1){const n=Math.floor(AU.ctx.sampleRate*.03),buf=AU.ctx.createBuffer(1,n,AU.ctx.sampleRate),d=buf.getChannelData(0);
      for(let j=0;j<n;j++)d[j]=Math.random()*2-1;
      const s=AU.ctx.createBufferSource();s.buffer=buf;
      const f2=AU.ctx.createBiquadFilter();f2.type='highpass';f2.frequency.value=6000;
      const g=AU.ctx.createGain();g.gain.value=.12;
      s.connect(f2);f2.connect(g);g.connect(AU.mg);s.start(t);}
  }
}
function tickMusic(){
  if(!AU.ctx||AU.mode==='off'||!MODES[AU.mode])return;
  const m=MODES[AU.mode],spb=60/m.bpm/4;
  if(AU.nextT<AU.ctx.currentTime)AU.nextT=AU.ctx.currentTime+0.05;
  while(AU.nextT<AU.ctx.currentTime+0.15){schedStep(AU.step,AU.nextT,m);AU.nextT+=spb;AU.step++;}
}

// ---------------- SPRITES PIXEL ART ----------------
const PAL={'.':null,k:'#0d0e1a',K:'#1a1c2e',c:'#24d6ff',C:'#0e9ec4',b:'#2a7fff',B:'#164a9e',
  v:'#8a5cff',V:'#5a2ea6',m:'#ff3ec8',M:'#b01c88',s:'#f2c49b',S:'#c98f66',w:'#e8f4ff',
  g:'#39415f',G:'#232a44',r:'#ff4757',y:'#ffd166',o:'#ff8c42',p:'#2c3350',h:'#141626',
  f:'#7ef2ff',W:'#9ef7ff'};
function makeSprite(rows,pal=PAL){
  const h=rows.length,w=Math.max(...rows.map(r=>r.length));
  const c=document.createElement('canvas');c.width=w;c.height=h;
  const g=c.getContext('2d');
  rows.forEach((row,y)=>{for(let x=0;x<row.length;x++){
    const col=pal[row[x]];if(col){g.fillStyle=col;g.fillRect(x,y,1,1);}}});
  return c;
}
const LEO_BODY=[
"......hhh......",".....hhhhh.....",".....hhhhh.....",".....sWsWs.....","......sss......",
"....jjjjjjj....","...jjjjjjjjj...","...sjjjjjjjs...","...sjjJKjjjs...","....jjjjjjj....",
"....KKKKKKK...."];
const LEO_LEGS_IDLE=["....pp...pp....","....pp...pp....","....pp...pp....","....pp...pp....","....bb...bb....","...bbb...bbb..."];
const LEO_LEGS_A=["...pp....pp....","..pp......pp...","..pp......pp...",".bb........bb..",".bb........bb..","................"];
const LEO_LEGS_B=[".....pp.pp.....","....pp...pp....","....pp..pp.....","....bb..bb.....","................","................"];
const KAI_BODY=[
"......hhhhhh.....",".....hhhhhhhh....",".....ssssssss....",".....sWssssWs....","......ssssss.....",
"...ggggggggggg...","..ggggggggggggg..","..sggvvvvvgggs...","..sggvgggvgggs...","...ggggggggggg...",
"...KKKKKKKKKKK..."];
const KAI_LEGS_IDLE=["....pp....pp.....","....pp....pp.....","....pp....pp.....","....bb....bb.....","...bbb....bbb...."];
const KAI_LEGS_A=["...pp....pp......","..pp......pp.....","..pp......pp.....",".bb........bb....",".................."];
const MAYA_BODY=[
"......vvvv......",".....vvvvvv.....","....vvvvvvvv....","....vssssssv....","....vsWssWsv....",
"....vssssssv....",".....ssssss.....","....VVVVVVV.....","...VVVVVVVVV....","...sVVVVVVVs....",
"...VVVVVVVVV...."];
const MAYA_LEGS_IDLE=["....VVVVVVV.....","...VVVVVVVVV....","....ss...ss.....","....ss...ss.....","....bb...bb....."];
const MAYA_LEGS_A=["....VVVVVVV.....","..VVVVVVVVVVV...","...ss.....ss....","..bb.......bb...","................"];
const MITE_ROWS=["...kkkk...","..kkkkkk..",".kkmkkmkk.",".kkkkkkkk.","..kkkkkk..",".k.k..k.k."];
const STALKER_ROWS=[
"..k..kk..k......","..kkkkkkkkkk....",".kkkkkkkkkkkk...",".kkmkkmkkkkkkk..","kkkkkkkkkkkkkkk.",
".kkkkkkkkkkkkkk.","..kkk..kkk..kkk.","..k.....k.....k."];
const ROBO_ROWS=[
".....cc.....","....wwww....","..wwwwwwww..",".wwccccccww.",".wcWKccWKcw.","..wwwwwwww..",
"...wwwwww...","....c..c...."];
let SPR={};
function buildChar(body,legsSets,pal){
  return {
    idle:makeSprite([...body,...legsSets[0]],pal),
    run:[makeSprite([...body,...legsSets[1]],pal),makeSprite([...body,...legsSets[2]],pal)]
  };
}
function buildPlayerSprites(){
  const palNorm={...PAL,j:'#29adff',J:'#0e7bb0'};
  const palJkt={...PAL,j:'#181a2e',J:'#ff3ec8'};
  SPR.leo=buildChar(LEO_BODY,[LEO_LEGS_IDLE,LEO_LEGS_A,LEO_LEGS_B],palNorm);
  SPR.leoJkt=buildChar(LEO_BODY,[LEO_LEGS_IDLE,LEO_LEGS_A,LEO_LEGS_B],palJkt);
  const palKai={...PAL};
  SPR.kai=buildChar(KAI_BODY,[KAI_LEGS_IDLE,KAI_LEGS_A,KAI_LEGS_A],palKai);
  const palMaya={...PAL};
  SPR.maya=buildChar(MAYA_BODY,[MAYA_LEGS_IDLE,MAYA_LEGS_A,MAYA_LEGS_A],palMaya);
  SPR.mite=makeSprite(MITE_ROWS);
  SPR.stalker=makeSprite(STALKER_ROWS);
  SPR.robo=makeSprite(ROBO_ROWS);
}
function drawSpr(g,spr,x,y,sc,face=1,alpha=1){
  g.save();g.globalAlpha*=alpha;g.translate(x,y);g.scale(face*sc,sc);
  g.drawImage(spr,-spr.width/2,-spr.height);g.restore();
}
// Retratos para diálogos
function drawPortrait(g,who,x,y,s){
  g.save();g.translate(x,y);
  rr(g,0,0,16*s,16*s,3*s);g.fillStyle='#0a0c1c';g.fill();
  g.strokeStyle='rgba(126,242,255,.4)';g.lineWidth=s*0.7;g.stroke();
  const P=(px,py,w,h,c)=>{g.fillStyle=c;g.fillRect(px*s,py*s,w*s,h*s);};
  if(who==='leo'){
    P(4,4.5,8,8,'#f2c49b');P(3,2.5,10,3,'#141626');P(3,5.5,1,3.5,'#141626');P(12,5.5,1,3.5,'#141626');
    P(6,7.5,1.4,1.4,'#24d6ff');P(9,7.5,1.4,1.4,'#24d6ff');P(3,13,10,3,'#29adff');
  }else if(who==='kai'){
    P(3.5,4.5,9,8,'#e0a87e');P(2.5,2,11,3.4,'#141626');P(2.5,5.5,1.2,3,'#141626');P(12.3,5.5,1.2,3,'#141626');
    P(5.4,7.6,1.8,1.2,'#8a5cff');P(9,7.6,1.8,1.2,'#8a5cff');P(2.5,13,11,3,'#39415f');P(6.5,13.4,3,1,'#8a5cff');
  }else if(who==='maya'){
    P(4,4.5,8,8,'#f6cfae');P(2.5,2,11,3,'#8a5cff');P(2.5,5,1.6,7,'#8a5cff');P(11.9,5,1.6,7,'#8a5cff');
    P(6,7.5,1.4,1.4,'#ff3ec8');P(9,7.5,1.4,1.4,'#ff3ec8');P(3,13,10,3,'#5a2ea6');
  }else if(who==='robo'){
    g.fillStyle='#e8f4ff';g.beginPath();g.arc(8*s,8.5*s,4.6*s,0,7);g.fill();
    P(4,7.4,8,2.4,'#24d6ff');P(5.4,7.8,1.2,1.4,'#0a0c1c');P(9.4,7.8,1.2,1.4,'#0a0c1c');
    P(7.4,2.6,1.2,1.8,'#24d6ff');
  }else if(who==='lord'){
    P(3,4,10,9,'#10121f');P(2,1.5,2,4,'#5a2ea6');P(12,1.5,2,4,'#5a2ea6');
    P(5.4,7.4,1.8,1.2,'#ff3ec8');P(9,7.4,1.8,1.2,'#ff3ec8');P(3,13,10,3,'#2a1040');
  }else{
    g.strokeStyle='#7ef2ff';g.lineWidth=s;g.beginPath();
    for(let i=0;i<6;i++){const a=Math.PI/3*i-Math.PI/2;
      const px2=8*s+Math.cos(a)*4.5*s,py2=8*s+Math.sin(a)*4.5*s;
      i?g.lineTo(px2,py2):g.moveTo(px2,py2);}
    g.closePath();g.stroke();
  }
  g.restore();
}

// ---------------- LOGO ----------------
let LOGO=null;
function makeLogo(){
  const c=document.createElement('canvas');c.width=300;c.height=60;
  const g=c.getContext('2d');
  g.font='bold 34px "Courier New",monospace';g.textAlign='center';g.textBaseline='middle';
  g.fillStyle='#ff3ec8';g.fillText('SHADOW SQUAD',152,26);
  g.fillStyle='#24d6ff';g.fillText('SHADOW SQUAD',149,23);
  g.fillStyle='#eafcff';g.fillText('SHADOW SQUAD',150,24);
  g.font='bold 12px "Courier New",monospace';g.fillStyle='#8a5cff';
  g.fillText('· EL DESPERTAR DE LAS SOMBRAS ·',150,50);
  LOGO=c;
}

// ---------------- FONDOS (7 escenarios + extras) ----------------
const BGS={};
function bgCanvas(fn){const c=document.createElement('canvas');c.width=W;c.height=H;fn(c.getContext('2d'));return c;}
function sky(g,c1,c2,c3){const gr=g.createLinearGradient(0,0,0,H);
  gr.addColorStop(0,c1);gr.addColorStop(.6,c2);gr.addColorStop(1,c3||c2);g.fillStyle=gr;g.fillRect(0,0,W,H);}
function stars(g,n,seed,alpha=.8){const R=rng(seed);for(let i=0;i<n;i++){
  g.fillStyle=`rgba(200,230,255,${(0.2+R()*0.6)*alpha})`;
  g.fillRect(R()*W,R()*H*0.55,R()<.85?1:2,R()<.85?1:2);}}
function moon(g,x,y,r,col='#e8ecff'){
  g.save();g.shadowColor=col;g.shadowBlur=40;g.fillStyle=col;
  g.beginPath();g.arc(x,y,r,0,7);g.fill();
  g.shadowBlur=0;g.fillStyle='rgba(160,170,210,.35)';
  g.beginPath();g.arc(x-r*.3,y-r*.2,r*.22,0,7);g.arc(x+r*.25,y+r*.3,r*.15,0,7);g.fill();g.restore();}
function windowsGrid(g,x,y,w,h,seed,litCols){
  const R=rng(seed);
  for(let yy=y;yy<y+h-10;yy+=18)for(let xx=x;xx<x+w-10;xx+=16){
    const r=R();
    if(r<.42){g.fillStyle=litCols[Math.floor(R()*litCols.length)];g.globalAlpha=.25+R()*.6;
      g.fillRect(xx,yy,7,9);g.globalAlpha=1;}
    else{g.fillStyle='rgba(10,12,24,.8)';g.fillRect(xx,yy,7,9);}
  }
}
function skyline(g,yBase,cols,seed,hMin=60,hMax=200,lit=true){
  const R=rng(seed);let x=-20;
  while(x<W+20){
    const bw=40+R()*80,bh=hMin+R()*(hMax-hMin);
    g.fillStyle=cols[Math.floor(R()*cols.length)];
    g.fillRect(x,yBase-bh,bw,bh+60);
    if(lit)windowsGrid(g,x+5,yBase-bh+8,bw-8,bh-14,seed+Math.floor(x),['#ffd166','#7ef2ff','#ff9edb']);
    if(R()<.4){g.fillStyle='#141626';g.fillRect(x+bw*.4,yBase-bh-14,3,14);
      g.fillStyle='#ff4757';g.fillRect(x+bw*.4,yBase-bh-16,3,3);}
    x+=bw+R()*30;
  }
}
function groundBand(g,c1,c2,y=470){const gr=g.createLinearGradient(0,y,0,H);
  gr.addColorStop(0,c1);gr.addColorStop(1,c2);g.fillStyle=gr;g.fillRect(0,y,W,H-y);}
function lamp(g,x,y,glowCol='#7ef2ff'){
  g.fillStyle='#0c0e1c';g.fillRect(x-2,y-90,4,90);g.fillRect(x-14,y-92,28,4);
  g.save();g.shadowColor=glowCol;g.shadowBlur=18;g.fillStyle=glowCol;
  g.fillRect(x-10,y-90,8,3);g.fillRect(x+2,y-90,8,3);g.restore();
  const gr=g.createRadialGradient(x,y-40,4,x,y-40,90);
  gr.addColorStop(0,'rgba(126,242,255,.12)');gr.addColorStop(1,'rgba(126,242,255,0)');
  g.fillStyle=gr;g.fillRect(x-90,y-130,180,180);
}
function paintInstituto(g){
  sky(g,'#141034','#332260','#6a3568');stars(g,70,11);moon(g,800,80,22,'#dfe6ff');
  g.fillStyle='#0c0e22';skyline(g,330,['#0c0e22','#101230'],7,40,120);
  // edificio principal
  g.fillStyle='#101228';g.fillRect(170,205,620,290);
  g.fillStyle='#161a36';g.fillRect(170,205,620,14);
  g.fillStyle='#0a0c18';g.fillRect(400,176,160,30);
  g.strokeStyle='#24d6ff';g.lineWidth=1.5;g.strokeRect(400,176,160,30);
  g.save();g.shadowColor='#24d6ff';g.shadowBlur=10;
  txt(g,'INSTITUTO SOMBRA',480,191,15,'#7ef2ff');g.restore();
  windowsGrid(g,190,236,580,220,23,['#ffd166','#ffb36b','#7ef2ff']);
  g.fillStyle='#0a0c18';g.fillRect(450,410,60,85);
  g.save();g.shadowColor='#8a5cff';g.shadowBlur=16;g.fillStyle='rgba(138,92,255,.5)';
  g.fillRect(452,412,56,81);g.restore();
  groundBand(g,'#0d0f20','#080912');
  for(let x=30;x<W;x+=60){g.fillStyle='#0a0c18';g.fillRect(x,455,4,20);g.fillRect(x,458,4,3);}
  g.fillStyle='#0a0c18';g.fillRect(0,458,W,3);
  lamp(g,110,505);lamp(g,860,505);
}
function paintCallejon(g){
  sky(g,'#0a0818','#191030','#241636');stars(g,30,5,.5);
  // paredes en perspectiva
  g.fillStyle='#12142a';g.beginPath();g.moveTo(0,60);g.lineTo(300,150);g.lineTo(300,540);g.lineTo(0,540);g.closePath();g.fill();
  g.fillStyle='#141630';g.beginPath();g.moveTo(W,60);g.lineTo(660,150);g.lineTo(660,540);g.lineTo(W,540);g.closePath();g.fill();
  g.fillStyle='#0c0e20';g.fillRect(300,150,360,390);
  // neón pared derecha
  g.save();g.shadowColor='#ff3ec8';g.shadowBlur=22;g.fillStyle='#ff3ec8';
  g.fillRect(700,200,14,120);g.fillRect(730,215,14,90);g.restore();
  g.save();g.shadowColor='#24d6ff';g.shadowBlur=16;g.fillStyle='#24d6ff';g.fillRect(676,230,10,70);g.restore();
  // cables
  g.strokeStyle='rgba(60,70,110,.8)';g.lineWidth=2;
  g.beginPath();g.moveTo(60,90);g.quadraticCurveTo(480,190,900,90);g.stroke();
  g.beginPath();g.moveTo(120,70);g.quadraticCurveTo(480,150,840,70);g.stroke();
  // contenedor y cajas
  g.fillStyle='#161a30';g.fillRect(120,400,150,80);g.fillStyle='#0e1022';g.fillRect(120,
