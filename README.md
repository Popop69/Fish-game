# Fish-game
Fish game
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Evolution Fish</title>
<style>
*{box-sizing:border-box}body{margin:0;overflow:hidden;background:#071b33;font-family:system-ui,sans-serif;color:white;touch-action:none}canvas{display:block;width:100vw;height:100vh}#ui{position:fixed;inset:0;pointer-events:none}#stats{position:absolute;top:12px;left:12px;font-weight:800;text-shadow:0 2px 4px #000}#joystick{position:absolute;left:24px;bottom:24px;width:120px;height:120px;border-radius:50%;background:#ffffff22;border:3px solid #ffffff55;pointer-events:auto}#stick{position:absolute;width:56px;height:56px;border-radius:50%;left:32px;top:32px;background:#ffffff88}#dash{position:absolute;right:24px;bottom:38px;width:92px;height:92px;border-radius:50%;border:3px solid #fff8;background:#7ef3dd55;font-size:20px;font-weight:900;color:white;pointer-events:auto}
#menu{position:absolute;inset:0;display:grid;place-content:center;text-align:center;background:#06162bcc}button{border:0;border-radius:14px;padding:14px 24px;font-size:18px;font-weight:900;color:#05243b;background:#78e7d2}
</style>
</head>
<body>
<canvas id="game"></canvas>
<div id="ui"><div id="stats"></div><div id="joystick"><div id="stick"></div></div><button id="dash">DASH</button><div id="menu"><div><h1>Evolution Fish</h1><p>Eat weaker creatures and grow.</p><button id="start">START</button></div></div></div>
<script>
const canvas=document.querySelector('canvas'),ctx=canvas.getContext('2d'),menu=document.querySelector('#menu'),stats=document.querySelector('#stats'),stick=document.querySelector('#stick'),joystick=document.querySelector('#joystick');
let W,H,dpr,playing=false,last=0,score=0;
const player={x:0,y:0,r:14,vx:0,vy:0,inv:0};
const enemies=[];
const kinds=[
{name:'Plankton',r:5,speed:35,color:'#b8ff65'},
{name:'Tiny Fish',r:9,speed:48,color:'#62e6c8'},
{name:'Small Fish',r:14,speed:58,color:'#49afe2'},
{name:'Medium Fish',r:21,speed:65,color:'#b47bd1'},
{name:'Large Fish',r:31,speed:72,color:'#ef9d5a'},
{name:'Shark',r:43,speed:82,color:'#789bb4'},
{name:'Sea Dragon',r:58,speed:74,color:'#f45f78'}
];
function resize(){dpr=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;canvas.width=W*dpr;canvas.height=H*dpr;canvas.style.width=W+'px';canvas.style.height=H+'px';ctx.setTransform(dpr,0,0,dpr,0,0)}
addEventListener('resize',resize);resize();
function spawnEnemy(){
let tier=Math.floor(Math.random()*kinds.length),k=kinds[tier],edge=Math.floor(Math.random()*4),x,y;
if(edge===0){x=-50;y=Math.random()*H}else if(edge===1){x=W+50;y=Math.random()*H}else if(edge===2){x=Math.random()*W;y=-50}else{x=Math.random()*W;y=H+50}
let a=Math.atan2(player.y-y,player.x-x)+(Math.random()-.5)*2;
enemies.push({x,y,r:k.r,speed:k.speed*(.65+Math.random()*.7),color:k.color,name:k.name,tier,vx:Math.cos(a),vy:Math.sin(a),wander:Math.random()*6});
}
for(let i=0;i<30;i++)spawnEnemy();
const keys={};
addEventListener('keydown',e=>keys[e.key.toLowerIdCase()]=true);
addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
let joy={active:false,x:0,y:0,id:null};
joystick.addEventListener('pointerdown',e=>{joy.active=true;joy.id=e.pointerId;joystick.setPointerCapture(e.pointerId);moveJoy(e)});
joystick.addEventListener('pointermove',e=>{if(joy.active&&e.pointerId===joy.id)moveJoy(e)});
joystick.addEventListener('pointerup',()=>resetJoy());
function moveJoy(e){let q=joystick.getBoundingClientRect(),cx=q.left+60,cy=q.top+60,dx=e.clientX-cx,dy=e.clientY-cy,d=Math.hypot(dx,dy)||1,m=Math.min(d,44);joy.x=dx/d*(m/44);joy.y=dy/d*(m/44);stick.style.transform=`translate(${joy.x*32}px,${joy.y*32}px)`}
function resetJoy(){joy.active=false;joy.x=joy.y=0;stick.style.transform=''}
let dashBoost=0;
document.querySelector('#dash').addEventListener('pointerdown',()=>{if(dashBoost<=0&&playing)dashBoost=.18});
document.querySelector('#start').onclick=()=>{menu.style.display='none';playing=true;player.x=W/2;player.y=H/2;player.r=14;score=0;enemies.length=0;for(let i=0;i<30;i++)spawnEnemy();last=performance.now();requestAnimationFrame(loop)};
function loop(t){
let dt=Math.min((t-last)/1000,.033);last=t;
if(playing)update(dt);
draw();requestAnimationFrame(loop);
}
function update(dt){
let x=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0)+joy.x,y=(keys.s||keys.arrowdown?1:0)-(keys.w||keys.arrowup?1:0)+joy.y,d=Math.hypot(x,y);if(d)x/=d,y/=d;if(dashBoost>0){x*=2.8;y*=2.8;dashBoost-=dt}
let sp=150+(player.r-14)*2;player.vx=x*sp;player.vy=y*sp;player.x+=player.vx*dt;player.y+=player.vy*dt;player.x=Math.max(player.r,Math.min(W-player.r,player.x));player.y=Math.max(player.r,Math.min(H-player.r,player.y));
if(player.inv>0)player.inv-=dt;
for(let i=enemies.length-1;i>=0;i--){
let e=enemies[i];e.wander-=dt;if(e.wander<0){e.wander=1+Math.random()*3;let a=Math.random()*Math.PI*2;e.vx=Math.cos(a);e.vy=Math.sin(a)}
let dx=player.x-e.x,dy=player.y-e.y,d2=Math.hypot(dx,dy)||1;
if(e.tier>tier(player.r)){e.vx+=(dx/d2)*.7*dt;e.vy+=(dy/d2)*.7*dt}else if(e.tier<tier(player.r)-1){e.vx-=(dx/d2)*.5*dt;e.vy-=(dy/d2)*.5*dt}
let n=Math.hypot(e.vx,e.vy)||1;e.vx/=n;e.vy/=n;e.x+=e.vx*e.speed*dt;e.y+=e.vy*e.speed*dt;
if(e.x<-80||e.x>W+80||e.y<-80||e.y>H+80){enemies.splice(i,1);spawnEnemy();continue}
let dist=Math.hypot(player.x-e.x,player.y-e.y);
if(dist<player.r+e.r*.8){
let playerTier=tier(player.r);
if(playerTier>=e.tier){score+=1+e.tier*2;player.r=Math.min(68,player.r+.45*(e.tier+1));enemies.splice(i,1);spawnEnemy()}
else if(player.inv<=0){player.r=Math.max(14,player.r-7);player.inv=1.5;if(player.r<=14){playing=false;menu.style.display='grid';menu.querySelector('p').textContent=`You scored ${score}.`;menu.querySelector('button').textContent='TRY AGAIN'}}
}
}
if(enemies.length<30)spawnEnemy();
stats.textContent=`Score ${score}  •  ${kinds[tier(player.r)].name}  •  Size ${Math.round(player.r)}`;
}
function tier(r){return r<8?0:r<12?1:r<18?2:r<27?3:r<38?4:r<51?5:6}
function fish(x,y,r,color,angle=0){
ctx.save();ctx.translate(x,y);ctx.rotate(angle);
ctx.fillStyle=color;ctx.beginPath();ctx.ellipse(0,0,r,r*.64,0,0,Math.PI*2);ctx.fill();
ctx.beginPath();ctx.moveTo(-r*.8,0);ctx.lineTo(-r*1.45,-r*.55);ctx.lineTo(-r*1.35,r*.55);ctx.closePath();ctx.fill();
ctx.fillStyle='#fff';ctx.beginPath();ctx.arc(r*.45,-r*.15,Math.max(1.5,r*.11),0,7);ctx.fill();ctx.fillStyle='#102';ctx.beginPath();ctx.arc(r*.52,-r*.15,Math.max(1,r*.05),0,7);ctx.fill();ctx.restore();
}
function draw(){
ctx.fillStyle='#083d70';ctx.fillRect(0,0,W,H);
ctx.fillStyle='#0d5c94';for(let i=0;i<12;i++){let x=(i*173+performance.now()/40)%W, y=H*.2+(i*97)% (H*.75);ctx.globalAlpha=.12;ctx.beginPath();ctx.arc(x,y,18+(i%4)*8,0,7);ctx.fill()}ctx.globalAlpha=1;
for(const e of enemies){let a=Math.atan2(e.vy,e.vx);fish(e.x,e.y,e.r,e.color,a)}
fish(player.x,player.y,player.r,'#e9f668',Math.atan2(player.vy,player.vx));if(player.inv>0&&Math.floor(player.inv*10)%2)ctx.globalAlpha=.35;ctx.globalAlpha=1;
}
</script>
</body>
</html># Evolution Fish

A mobile-friendly ocean evolution game.

Open `index.html` in a browser or enable GitHub Pages.

## Controls
- WASD / Arrow keys
- Touch joystick
- Dash button