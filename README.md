# NEON-RUN-

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>Neon Rush 3D</title>
<meta name="claude:search" content="Jogo 3D de corrida infinita em estilo neon synthwave. Deslize para trocar de pista e pular, desvie dos obstáculos, pegue cristais e escudos. Parecido com um endless runner.">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<style>
:root{color-scheme:dark}
html,body{margin:0;height:100%;overflow:hidden;background:#12062b;color:#fff;font-family:system-ui,sans-serif;user-select:none;-webkit-user-select:none;touch-action:none}
canvas{display:block;position:fixed;inset:0}
#hud{position:fixed;top:12px;left:14px;right:14px;display:flex;justify-content:space-between;align-items:flex-start;pointer-events:none;font-weight:800;text-shadow:0 0 10px #0ff}
#score{font-size:30px}#info{text-align:right;font-size:15px;line-height:1.5}
#snd{position:fixed;bottom:14px;right:14px;background:#0006;border:1px solid #0ff8;color:#fff;border-radius:20px;padding:8px 14px;font-size:13px}
#tela{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:20px;background:#12062baa}
h1{font-size:52px;line-height:1;margin:0 0 14px;font-style:italic;color:#fff;text-shadow:0 0 12px #f0a,0 0 30px #f0a}
p{margin:6px 0;line-height:1.5}
#jogar{margin-top:18px;font-size:22px;font-weight:800;padding:14px 46px;border:0;border-radius:40px;background:linear-gradient(90deg,#f0a,#80f);color:#fff;box-shadow:0 0 24px #f0a}
</style>
</head>
<body>
<div id="hud"><div id="score">0</div><div id="info"></div></div>
<div id="tela">
  <h1 id="titulo">NEON<br>RUSH</h1>
  <p id="msg">⬅️ ➡️ Deslize para trocar de pista<br>⬆️ Deslize para cima (ou toque) para pular<br>⬇️ Deslize para baixo para descer rápido</p>
  <p>Blocos rosa: desvie. Barras amarelas: pule.<br>💎 pontos · 🟢 escudo</p>
  <button id="jogar">JOGAR</button>
</div>
<button id="snd">🔊 Som</button>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id);
const R=new THREE.WebGLRenderer({antialias:true});
R.setPixelRatio(Math.min(devicePixelRatio,2));
document.body.prepend(R.domElement);
const cena=new THREE.Scene();
cena.background=new THREE.Color(0x12062b);
cena.fog=new THREE.Fog(0x12062b,35,110);
const cam=new THREE.PerspectiveCamera(65,1,.1,400);
function tamanho(){
  R.setSize(innerWidth,innerHeight);cam.aspect=innerWidth/innerHeight;
  cam.fov=cam.aspect<1?75:60;cam.updateProjectionMatrix();
}
addEventListener('resize',tamanho);tamanho();
cena.add(new THREE.HemisphereLight(0x99ccff,0x330055,.9));
const sol=new THREE.DirectionalLight(0xffffff,.7);sol.position.set(4,10,6);cena.add(sol);

const PISTA=2.4;
const basico=(c,o={})=>new THREE.MeshBasicMaterial(Object.assign({color:c},o));
const fosco=(c,e)=>new THREE.MeshStandardMaterial({color:c,emissive:e,roughness:.35,metalness:.3});
function caixa(w,h,d,m,x=0,y=0,z=0,pai=cena){
  const o=new THREE.Mesh(new THREE.BoxGeometry(w,h,d),m);o.position.set(x,y,z);pai.add(o);return o;
}
// chão
caixa(PISTA*3+.4,.2,220,fosco(0x1b0b3d,0x0a0420),0,-.11,-90);
for(const x of[-1.5,-.5,.5,1.5]) caixa(.08,.04,220,basico(Math.abs(x)>1?0x00ffff:0x6a3cff),x*PISTA,.01,-90);
const riscos=[];
for(let i=0;i<30;i++) riscos.push(caixa(90,.03,.08,basico(0x7a1fb0),0,-.2,-i*5));
// cidade
const predios=[];
const geoP=new THREE.BoxGeometry(1,1,1),arestas=new THREE.EdgesGeometry(geoP);
for(let i=0;i<60;i++){
  const g=new THREE.Group();
  g.add(new THREE.Mesh(geoP,basico(0x1a0838)));
  g.add(new THREE.LineSegments(arestas,new THREE.LineBasicMaterial({color:i%3?0xff2bd6:0x22e5ff})));
  const h=3+Math.random()*12;g.scale.set(3,h,3);
  g.position.set((i%2?1:-1)*(8+Math.random()*12),h/2-.2,-Math.floor(i/2)*5);
  cena.add(g);predios.push(g);
}
// sol e estrelas
const solM=new THREE.Mesh(new THREE.CircleGeometry(22,48),basico(0xff5c8a,{fog:false}));
solM.position.set(0,9,-150);cena.add(solM);
for(let i=0;i<6;i++) caixa(48,.4+i*.28,.1,basico(0x12062b,{fog:false}),0,12-i*2.6,-149.5);
const pts=[];for(let i=0;i<400;i++)pts.push((Math.random()-.5)*300,15+Math.random()*90,-160);
const gs=new THREE.BufferGeometry();gs.setAttribute('position',new THREE.Float32BufferAttribute(pts,3));
cena.add(new THREE.Points(gs,new THREE.PointsMaterial({color:0xffffff,size:.6,fog:false})));
// nave
const nave=new THREE.Group();cena.add(nave);
const corpo=new THREE.Mesh(new THREE.ConeGeometry(.55,1.7,6),fosco(0x22e5ff,0x0a6c80));
corpo.rotation.x=-Math.PI/2;corpo.scale.z=.55;nave.add(corpo);
caixa(1.7,.08,.5,fosco(0xff2bd6,0x80106a),0,-.05,.45,nave);
caixa(.08,.45,.4,fosco(0xff2bd6,0x80106a),0,.25,.6,nave);
const fogo=new THREE.Mesh(new THREE.ConeGeometry(.22,.9,8),basico(0xffd23f));
fogo.rotation.x=Math.PI/2;fogo.position.z=1.25;nave.add(fogo);
const bolha=new THREE.Mesh(new THREE.SphereGeometry(1.15,16,12),basico(0x3dff8a,{wireframe:true,transparent:true,opacity:.5}));
nave.add(bolha);
const sombra=new THREE.Mesh(new THREE.CircleGeometry(.6,20),basico(0x000000,{transparent:true,opacity:.45}));
sombra.rotation.x=-Math.PI/2;sombra.position.y=.03;cena.add(sombra);

let objs=[],parts=[],estado='menu',pista=0,y=0,vy=0,vel=18,dist=0,pontos=0,cristais=0,escudo=0,invul=0,prox=30,tremor=0,recorde=0;
try{recorde=+localStorage.getItem('neonrush')||0}catch(e){}

// som
let ac,mudo=false;
function bip(f,d=.1,t='square',para=f){
  if(mudo||!ac)return;
  const o=ac.createOscillator(),g=ac.createGain(),n=ac.currentTime;
  o.type=t;o.frequency.setValueAtTime(f,n);o.frequency.exponentialRampToValueAtTime(para,n+d);
  g.gain.setValueAtTime(.07,n);g.gain.exponentialRampToValueAtTime(.001,n+d);
  o.connect(g).connect(ac.destination);o.start(n);o.stop(n+d);
}
$('snd').onclick=()=>{mudo=!mudo;$('snd').textContent=mudo?'🔇 Mudo':'🔊 Som'};

function criar(tipo,p,z){
  let m;
  if(tipo==='bloco'){
    m=caixa(1.8,2.6,1,fosco(0xff2b77,0x8a0b3a),p*PISTA,1.3,z);
    caixa(1.9,.12,1.1,basico(0xffffff),0,1.3,0,m);
  }else if(tipo==='barra'){
    m=caixa(2.1,.7,.5,fosco(0xffd23f,0x8a6500),p*PISTA,.4,z);
  }else if(tipo==='cristal'){
    m=new THREE.Mesh(new THREE.OctahedronGeometry(.42),fosco(0x7df9ff,0x1aa9c0));
    m.position.set(p*PISTA,.8,z);cena.add(m);
  }else{
    m=new THREE.Mesh(new THREE.TorusGeometry(.5,.14,8,20),basico(0x3dff8a));
    m.position.set(p*PISTA,.9,z);cena.add(m);
  }
  objs.push({m,tipo,p});
}
// cada fileira sempre deixa pelo menos uma pista sem bloco
function fileira(z){
  const ordem=[-1,0,1].sort(()=>Math.random()-.5),[livre,a,b]=ordem;
  const dif=Math.min(dist/1200,1);
  criar(Math.random()<.6?'bloco':'barra',a,z);
  if(Math.random()<.3+dif*.5) criar(Math.random()<.55?'bloco':'barra',b,z);
  if(Math.random()<.65) for(let i=0;i<3;i++) criar('cristal',livre,z+2-i*2);
  if(!escudo&&Math.random()<.07) criar('escudo',livre,z-6);
}
function explodir(pos,cor,n){
  for(let i=0;i<n;i++){
    const m=caixa(.14,.14,.14,basico(cor),pos.x,pos.y,pos.z);
    parts.push({m,v:new THREE.Vector3((Math.random()-.5)*9,Math.random()*8,(Math.random()-.5)*9),t:.7});
  }
}
function limpar(){objs.concat(parts).forEach(o=>cena.remove(o.m));objs=[];parts=[]}
function comecar(){
  try{ac=ac||new(window.AudioContext||window.webkitAudioContext)();ac.resume()}catch(e){}
  if(estado!=='pausa'){
    limpar();pista=0;y=vy=dist=pontos=cristais=escudo=invul=tremor=0;vel=18;prox=25;nave.visible=true;nave.position.x=0;
    for(let z=-50;z>-105;z-=18) fileira(z);
  }
  estado='jogo';$('tela').style.display='none';
}
$('jogar').onclick=comecar;
function fim(){
  estado='fim';bip(220,.6,'sawtooth',40);explodir(nave.position,0x22e5ff,40);nave.visible=false;tremor=.6;
  const novo=pontos>recorde;
  if(novo){recorde=Math.floor(pontos);try{localStorage.setItem('neonrush',recorde)}catch(e){}}
  setTimeout(()=>{
    $('titulo').innerHTML=novo?'NOVO<br>RECORDE!':'BATEU!';
    $('msg').innerHTML=`Pontos: <b>${Math.floor(pontos)}</b><br>Cristais: ${cristais}<br>Recorde: ${recorde}`;
    $('jogar').textContent='DE NOVO';$('tela').style.display='flex';
  },800);
}
function pausar(){
  if(estado!=='jogo')return;
  estado='pausa';$('titulo').innerHTML='PAUSA';$('msg').textContent='';$('jogar').textContent='CONTINUAR';$('tela').style.display='flex';
}
document.addEventListener('visibilitychange',()=>{if(document.hidden)pausar()});

function mover(d){if(estado!=='jogo')return;const n=Math.max(-1,Math.min(1,pista+d));if(n!==pista){pista=n;bip(330,.06,'triangle',520)}}
function pular(){if(estado==='jogo'&&y<=.01){vy=11;bip(260,.15,'square',600)}}
function descer(){if(estado==='jogo'&&y>0)vy=-18}
let ini=null;
const c=R.domElement;
c.addEventListener('pointerdown',e=>{ini={x:e.clientX,y:e.clientY};c.setPointerCapture(e.pointerId)});
c.addEventListener('pointermove',e=>{
  if(!ini)return;const dx=e.clientX-ini.x,dy=e.clientY-ini.y;
  if(Math.max(Math.abs(dx),Math.abs(dy))<28)return;
  if(Math.abs(dx)>Math.abs(dy))mover(Math.sign(dx));else if(dy<0)pular();else descer();
  ini=null;
});
c.addEventListener('pointerup',()=>{if(ini)pular();ini=null});
c.addEventListener('pointercancel',()=>ini=null);
addEventListener('keydown',e=>{
  const k=e.key.toLowerCase();
  if(k==='arrowleft'||k==='a')mover(-1);
  else if(k==='arrowright'||k==='d')mover(1);
  else if(k==='arrowup'||k==='w'||k===' ')pular();
  else if(k==='arrowdown'||k==='s')descer();
  else if(k==='p'||k==='escape')pausar();
  if(k.startsWith('arrow')||k===' ')e.preventDefault();
});

let antes=performance.now(),tempo=0;
function loop(agora){
  requestAnimationFrame(loop);
  const dt=Math.min((agora-antes)/1000,.04);antes=agora;
  if(estado==='pausa'){R.render(cena,cam);return}
  tempo+=dt;
  const v=estado==='jogo'?vel:estado==='menu'?8:0;
  for(const r of riscos){r.position.z+=v*dt;if(r.position.z>10)r.position.z-=150}
  for(const p of predios){p.position.z+=v*dt;if(p.position.z>12)p.position.z-=150}
  if(estado==='jogo'){
    vel=Math.min(18+dist/45,38);dist+=vel*dt;pontos+=vel*dt*.5;invul-=dt;
    nave.position.x+=(pista*PISTA-nave.position.x)*Math.min(1,dt*16);
    vy-=32*dt;y=Math.max(0,y+vy*dt);if(y===0)vy=0;
    prox-=vel*dt;
    if(prox<=0){fileira(-105);prox=Math.max(16,vel*.8)+Math.random()*5}
    for(let i=objs.length-1;i>=0;i--){
      const o=objs[i];o.m.position.z+=vel*dt;
      if(o.tipo==='cristal'||o.tipo==='escudo')o.m.rotation.y+=dt*4;
      const dz=Math.abs(o.m.position.z),dx=Math.abs(o.m.position.x-nave.position.x);
      let some=o.m.position.z>10;
      if(dz<.9&&dx<1.3){
        if(o.tipo==='cristal'){some=true;cristais++;pontos+=25;bip(880,.09,'sine',1500);explodir(o.m.position,0x7df9ff,5)}
        else if(o.tipo==='escudo'){some=true;escudo=1;bip(400,.3,'sine',900)}
        else if((o.tipo==='bloco'||y<.75)&&invul<=0){
          if(escudo){escudo=0;invul=1;some=true;tremor=.35;bip(150,.25,'sawtooth',60);explodir(o.m.position,0xff2b77,18)}
          else{fim();break}
        }
      }
      if(some){cena.remove(o.m);objs.splice(i,1)}
    }
  }
  for(let i=parts.length-1;i>=0;i--){
    const p=parts[i];p.t-=dt;p.v.y-=18*dt;p.m.position.addScaledVector(p.v,dt);
    if(p.t<=0){cena.remove(p.m);parts.splice(i,1)}
  }
  nave.position.y=.65+y+Math.sin(tempo*6)*.05;
  nave.rotation.z=(nave.position.x-pista*PISTA)*.18;
  nave.rotation.x=vy*.02;
  fogo.scale.y=.8+Math.random()*.5;
  bolha.visible=escudo>0||(invul>0&&tempo*12%2<1);
  sombra.position.x=nave.position.x;sombra.visible=nave.visible;sombra.scale.setScalar(1-y*.2);
  tremor=Math.max(0,tremor-dt);
  cam.position.set(nave.position.x*.55+(Math.random()-.5)*tremor,4.4+y*.3+(Math.random()-.5)*tremor,7.5);
  cam.lookAt(nave.position.x*.35,1,-8);
  $('score').textContent=Math.floor(pontos);
  $('info').innerHTML=`💎 ${cristais}${escudo?' 🟢':''}<br>🏆 ${recorde}`;
  R.render(cena,cam);
}
requestAnimationFrame(loop);
</script>
</body>
</html>
