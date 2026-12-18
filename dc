<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Alpine Rush — Ski Game</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#dcecf5;font-family:system-ui,Arial,sans-serif;color:#17334a}
#game{position:relative;max-width:1100px;margin:18px auto;background:#c8e0ef;border-radius:14px;overflow:hidden;box-shadow:0 8px 30px #183d5830}
#skiCanvas{width:100%;height:min(68vh,620px);min-height:420px;display:block;touch-action:none}
#lockerOpen{position:absolute;right:14px;top:14px;z-index:3;background:#183d58;color:white;border:2px solid white;border-radius:9px;padding:11px 14px;font-weight:900;cursor:pointer}
#lockerPanel{display:none;position:absolute;z-index:5;inset:0;background:#102b40f5;color:white;padding:18px;overflow:auto}
#lockerPanel button{cursor:pointer;border:2px solid white;border-radius:8px;padding:9px 5px;font-weight:900}
.choiceGrid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:7px}
#lockerContent{display:grid;grid-template-columns:minmax(160px,1fr) minmax(180px,1fr);gap:18px;align-items:center;max-width:650px;margin:10px auto}
#skierPreview{width:100%;max-height:340px;background:linear-gradient(#a9d4e9,#edf7fc);border:2px solid #d9edf7;border-radius:12px}
.colorChoice{color:white}
#lockerClose{background:#d94b39;color:white}
#deathOverlay{display:none;position:absolute;inset:0;align-items:center;justify-content:center;flex-direction:column;background:#07182799;color:white;text-align:center;pointer-events:none}
#deathTitle{font-size:clamp(34px,6vw,56px);font-weight:1000;text-shadow:0 3px 10px #000}
#toolbar{padding:10px 14px;background:#eaf3f8;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.action{background:#183d58;color:white;border:0;border-radius:8px;padding:10px 15px;font-weight:bold;cursor:pointer}
#touchControls{display:flex;justify-content:center;gap:12px;padding:10px}
.touch{background:#214e6b;color:white;border:0;border-radius:9px;padding:12px 25px;font-weight:800;touch-action:none}
#stats{padding:0 14px 12px;font-size:13px}
@media(max-width:560px){#lockerContent{grid-template-columns:1fr 1fr;gap:10px}#lockerPanel{padding:12px}.choiceGrid{grid-template-columns:repeat(2,minmax(0,1fr))}#skiCanvas{min-height:390px}}
</style>
</head>
<body>
<main id="game">
<canvas id="skiCanvas"></canvas>
<button id="lockerOpen">🔒 LOCKER ROOM</button>
<section id="lockerPanel">
  <div style="display:flex;justify-content:space-between;align-items:center;gap:10px">
    <strong style="font-size:25px">LOCKER ROOM</strong>
    <button id="lockerClose">CLOSE ✕</button>
  </div>
  <div id="lockerContent">
    <div><strong>YOUR SKIER</strong><canvas id="skierPreview" width="240" height="320"></canvas></div>
    <div>
      <strong>JACKET COLOR</strong>
      <div class="choiceGrid" id="jacketChoices">
        <button class="colorChoice" data-color="red" style="background:#e83d2c">RED</button>
        <button class="colorChoice" data-color="blue" style="background:#2478db">BLUE</button>
        <button class="colorChoice" data-color="green" style="background:#269b59">GREEN</button>
        <button class="colorChoice" data-color="purple" style="background:#8748c7">PURPLE</button>
        <button class="colorChoice" data-color="black" style="background:#222">BLACK</button>
        <button class="colorChoice" data-color="yellow" style="background:#e6bd24;color:#172b3c">YELLOW</button>
      </div>
      <strong style="display:block;margin-top:14px">PANTS COLOR</strong>
      <div class="choiceGrid" id="pantsChoices">
        <button class="colorChoice" data-color="blue" style="background:#2478db">BLUE</button>
        <button class="colorChoice" data-color="red" style="background:#e83d2c">RED</button>
        <button class="colorChoice" data-color="black" style="background:#222">BLACK</button>
        <button class="colorChoice" data-color="white" style="background:#fff;color:#172b3c">WHITE</button>
        <button class="colorChoice" data-color="green" style="background:#269b59">GREEN</button>
        <button class="colorChoice" data-color="purple" style="background:#8748c7">PURPLE</button>
      </div>
    </div>
  </div>
  <div id="lockerStatus" style="text-align:center;font-weight:800">Jacket: Red · Pants: Blue</div>
</section>
<div id="deathOverlay"><div id="deathTitle">WIPEOUT!</div><div id="deathSub">Your run will restart...</div></div>
<div id="toolbar"><span>← → Steer · SPACE Jump · R Restart</span><button class="action" id="restart">Restart</button></div>
<div id="touchControls"><button class="touch" data-key="left">◀</button><button class="touch" data-key="jump">JUMP</button><button class="touch" data-key="right">▶</button></div>
<div id="stats">Score: <b id="score">0</b> · Distance: <b id="distance">0</b> m · Speed: <b id="speed">0</b> · Air time: <b id="airtime">0.0</b> s</div>
</main>
<script>
(()=>{
const root=document.getElementById('game'),canvas=document.getElementById('skiCanvas'),gl=canvas.getContext('webgl',{antialias:true});
if(!gl){document.getElementById('deathTitle').textContent='WebGL is not supported in this browser.';document.getElementById('deathOverlay').style.display='flex';return;}
const V=`attribute vec3 p;attribute vec3 c;uniform mat4 m;varying vec3 v;void main(){gl_Position=m*vec4(p,1.);v=c;}`;
const F=`precision mediump float;varying vec3 v;void main(){gl_FragColor=vec4(v,1.);}`;
function shader(t,s){let q=gl.createShader(t);gl.shaderSource(q,s);gl.compileShader(q);return q;}
let pr=gl.createProgram();gl.attachShader(pr,shader(gl.VERTEX_SHADER,V));gl.attachShader(pr,shader(gl.FRAGMENT_SHADER,F));gl.linkProgram(pr);gl.useProgram(pr);
const bp=gl.createBuffer(),bc=gl.createBuffer(),lp=gl.getAttribLocation(pr,'p'),lc=gl.getAttribLocation(pr,'c'),lm=gl.getUniformLocation(pr,'m');gl.enable(gl.DEPTH_TEST);
const sub=(a,b)=>a.map((v,i)=>v-b[i]),dot=(a,b)=>a.reduce((s,v,i)=>s+v*b[i],0),cross=(a,b)=>[a[1]*b[2]-a[2]*b[1],a[2]*b[0]-a[0]*b[2],a[0]*b[1]-a[1]*b[0]],norm=a=>{let l=Math.hypot(...a)||1;return a.map(v=>v/l)};
function persp(f,a,n,far){let q=1/Math.tan(f/2),nf=1/(n-far);return[q/a,0,0,0,0,q,0,0,0,0,(far+n)*nf,-1,0,0,2*far*n*nf,0];}
function look(e,c,u){let z=norm(sub(e,c)),x=norm(cross(u,z)),y=cross(z,x);return[x[0],y[0],z[0],0,x[1],y[1],z[1],0,x[2],y[2],z[2],0,-dot(x,e),-dot(y,e),-dot(z,e),1];}
function mul(a,b){let o=Array(16);for(let c=0;c<4;c++)for(let r=0;r<4;r++)o[c*4+r]=a[r]*b[c*4]+a[4+r]*b[c*4+1]+a[8+r]*b[c*4+2]+a[12+r]*b[c*4+3];return o;}
let P=[],C=[],jacket=[.92,.25,.08],pants=[.08,.19,.35];
function tri(a,b,c,k){for(let v of[a,b,c]){P.push(...v);C.push(...k);}}
function quad(a,b,c,d,k){tri(a,b,c,k);tri(a,c,d,k);}
function box(x,y,z,w,h,d,k){let a=[x-w/2,y,z-d/2],b=[x+w/2,y,z-d/2],c=[x+w/2,y+h,z-d/2],e=[x-w/2,y+h,z-d/2],f=[x-w/2,y,z+d/2],g=[x+w/2,y,z+d/2],hh=[x+w/2,y+h,z+d/2],i=[x-w/2,y+h,z+d/2];quad(a,b,c,e,k);quad(g,f,i,hh,k);quad(f,a,e,i,k);quad(b,g,hh,c,k);quad(e,c,hh,i,k);quad(f,g,b,a,k);}
let X=0,dist=0,score=0,speed=.3,jump=0,jv=0,air=0,crash=false,keys={},obs=[],restartTimer=null;
function obstacleX(){if(Math.random()<.55)return (Math.random()<.5?-1:1)*(10.2+Math.random()*2.1);return (Math.random()*17)-8.5;}
function reset(){if(restartTimer)clearTimeout(restartTimer);restartTimer=null;X=0;dist=0;score=0;speed=.3;jump=0;jv=0;air=0;crash=false;obs=[];for(let i=0;i<100;i++)obs.push({x:obstacleX(),z:-25-i*5.5,type:i%5===0?'ramp':i%3===0?'rock':'gate',hit:false});document.getElementById('deathOverlay').style.display='none';}
function wipeout(){if(crash)return;crash=true;document.getElementById('deathTitle').textContent='WIPEOUT!';document.getElementById('deathSub').textContent='Your run will restart in a moment...';document.getElementById('deathOverlay').style.display='flex';restartTimer=setTimeout(reset,1500);}
function ground(x,z){return -.12*z+Math.max(0,Math.abs(x)-14)*.08;}
function ramp(x,z){let y=ground(x,z);quad([x-2,y,z+3],[x+2,y,z+3],[x+2,y+1.5,z-3],[x-2,y+1.5,z-3],[.86,.93,.98]);}
function tree(x,z){let y=ground(x,z);box(x,y,z,.35,2,.35,[.34,.22,.13]);for(let j=0;j<3;j++){let w=1.3-j*.3,yy=y+1+j*.6;tri([x-w,yy,z],[x+w,yy,z],[x,yy+2,z],[.12,.34,.27]);}}
function skier(){let x=X,y=ground(x,-12)+jump,z=-12;
box(x-.23,y+.12,z,.25,.38,.36,[.08,.13,.2]);box(x+.23,y+.12,z,.25,.38,.36,[.08,.13,.2]);
box(x-.22,y+.48,z,.24,.7,.28,pants);box(x+.22,y+.48,z,.24,.7,.28,pants);
box(x,y+1.12,z,.78,.78,.42,jacket);box(x,y+1.76,z,.82,.22,.43,jacket);
box(x,y+2.13,z,.42,.43,.4,[.78,.55,.39]);box(x,y+2.38,z,.48,.18,.44,[.97,.75,.08]);box(x,y+2.18,z-.205,.35,.11,.035,[.08,.22,.32]);
box(x-.52,y+1.25,z,.2,.68,.22,jacket);box(x+.52,y+1.25,z,.2,.68,.22,jacket);
box(x-.75,y+.35,z,.045,1.45,.045,[.25,.28,.31]);box(x+.75,y+.35,z,.045,1.45,.045,[.25,.28,.31]);
box(x-.24,y-.01,z-.15,.16,.07,.5,[.94,.16,.08]);box(x+.24,y-.01,z-.15,.16,.07,.5,[.94,.16,.08]);
}
function build(){P=[];C=[];for(let z=35;z>-250;z-=8)for(let x=-100;x<100;x+=8){let a=[x,ground(x,z),z],b=[x+8,ground(x+8,z),z],c=[x+8,ground(x+8,z-8),z-8],d=[x,ground(x,z-8),z-8];quad(a,b,c,d,Math.abs(x)>16?[.69,.81,.88]:[.89,.95,.98]);}
for(let z=35;z>-250;z-=5){let y=ground(0,z)+.03;quad([-14,y,z],[14,y,z],[14,y,z-5],[-14,y,z-5],[.96,.98,1]);}
for(let i=0;i<18;i++){let z=-25-i*13;tree(-18-(i%3)*2,z);tree(18+(i%4)*2,z-5);}
for(let o of obs){if(o.z>30||o.z<-250)continue;let y=ground(o.x,o.z);if(o.type==='ramp')ramp(o.x,o.z);else if(o.type==='rock')box(o.x,y,o.z,1.3,1,1,[.4,.48,.54]);else{box(o.x-1.5,y,o.z,.12,2.3,.12,[.9,.25,.12]);box(o.x+1.5,y,o.z,.12,2.3,.12,[.9,.25,.12]);box(o.x,y+2.2,o.z,3.1,.12,.12,[.95,.75,.2]);}}skier();}
function frame(){let w=canvas.clientWidth,h=canvas.clientHeight,dpr=Math.min(devicePixelRatio||1,1.6);if(canvas.width!==Math.round(w*dpr)||canvas.height!==Math.round(h*dpr)){canvas.width=Math.round(w*dpr);canvas.height=Math.round(h*dpr);}gl.viewport(0,0,canvas.width,canvas.height);gl.clearColor(.62,.79,.9,1);gl.clear(gl.COLOR_BUFFER_BIT|gl.DEPTH_BUFFER_BIT);
if(!crash){if(keys.left)X-=.18;if(keys.right)X+=.18;X=Math.max(-11,Math.min(11,X));speed+=.00012;dist+=speed;score+=speed;if(jump>0){jump+=jv;jv-=.012;air+=1/60;if(jump<=0){jump=0;jv=0;air=0;}}
for(let o of obs){o.z+=speed;if(o.z>30){let farthest=Math.min(...obs.map(q=>q.z));o.z=farthest-(4.5+Math.random()*2.5);o.x=obstacleX();let roll=Math.random();o.type=roll<.22?'ramp':roll<.48?'rock':'gate';o.hit=false;}if(!o.hit&&o.type==='ramp'&&o.z>-13&&o.z<-10&&Math.abs(o.x-X)<2.3){jump=1.2;jv=.25;o.hit=true;air=0;}if(!o.hit&&o.type!=='ramp'&&o.z>-13&&o.z<-10&&Math.abs(o.x-X)<1.2){o.hit=true;if(jump<.8)wipeout();}}
}
build();let eye=[X*.25,5.4,3],target=[X*.22,1.5,-35],m=mul(persp(1,canvas.width/canvas.height,.1,500),look(eye,target,[0,1,0]));gl.uniformMatrix4fv(lm,false,new Float32Array(m));gl.bindBuffer(gl.ARRAY_BUFFER,bp);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(P),gl.DYNAMIC_DRAW);gl.enableVertexAttribArray(lp);gl.vertexAttribPointer(lp,3,gl.FLOAT,false,0,0);gl.bindBuffer(gl.ARRAY_BUFFER,bc);gl.bufferData(gl.ARRAY_BUFFER,new Float32Array(C),gl.DYNAMIC_DRAW);gl.enableVertexAttribArray(lc);gl.vertexAttribPointer(lc,3,gl.FLOAT,false,0,0);gl.drawArrays(gl.TRIANGLES,0,P.length/3);document.getElementById('score').textContent=Math.floor(score);document.getElementById('distance').textContent=Math.floor(dist);document.getElementById('speed').textContent=(speed*100).toFixed(0);document.getElementById('airtime').textContent=air.toFixed(1);requestAnimationFrame(frame);}
function key(e,on){let k=e.key.toLowerCase();if(['arrowleft','arrowright',' '].includes(k))e.preventDefault();if(k==='arrowleft'||k==='a')keys.left=on;if(k==='arrowright'||k==='d')keys.right=on;if(k===' '&&on&&!jump&&!crash){jump=.1;jv=.24;air=0;}if(k==='r'&&on)reset();}
addEventListener('keydown',e=>key(e,true));addEventListener('keyup',e=>key(e,false));
document.getElementById('restart').onclick=reset;
document.querySelectorAll('.touch').forEach(b=>{let k=b.dataset.key;b.addEventListener('pointerdown',e=>{e.preventDefault();if(k==='jump'){if(!jump&&!crash){jump=.1;jv=.24;air=0;}}else keys[k]=true;});['pointerup','pointerleave','pointercancel'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false));});
const panel=document.getElementById('lockerPanel'),preview=document.getElementById('skierPreview'),ctx=preview.getContext('2d');
const palette={red:'#e83d2c',blue:'#2478db',green:'#269b59',purple:'#8748c7',black:'#222222',yellow:'#e6bd24',white:'#ffffff'};
let jacketName='red',pantsName='blue';
function drawPreview(){ctx.clearRect(0,0,240,320);ctx.fillStyle='#d7edf8';ctx.fillRect(0,0,240,320);ctx.fillStyle='#fff';ctx.beginPath();ctx.ellipse(120,285,78,10,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='#263746';ctx.fillRect(78,277,84,6);ctx.fillStyle='#e94b32';ctx.fillRect(80,284,80,5);
ctx.fillStyle=palette[pantsName];ctx.fillRect(91,160,24,95);ctx.fillRect(125,160,24,95);ctx.fillStyle='#1b2633';ctx.fillRect(89,249,29,17);ctx.fillRect(122,249,29,17);
ctx.fillStyle=palette[jacketName];ctx.fillRect(79,85,82,82);ctx.fillRect(60,94,23,70);ctx.fillRect(157,94,23,70);ctx.fillStyle='#c58b63';ctx.fillRect(103,65,34,24);ctx.fillStyle='#f2c328';ctx.beginPath();ctx.arc(120,52,28,Math.PI,0);ctx.lineTo(148,59);ctx.lineTo(92,59);ctx.fill();ctx.fillStyle='#243b4d';ctx.fillRect(103,51,34,8);ctx.strokeStyle='#263746';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(60,157);ctx.lineTo(49,260);ctx.moveTo(180,157);ctx.lineTo(191,260);ctx.stroke();ctx.fillStyle='#263746';ctx.font='bold 12px system-ui';ctx.textAlign='center';ctx.fillText('SKIER PREVIEW',120,310);}
function updateOutfit(){jacket=({red:[.92,.18,.12],blue:[.08,.38,.9],green:[.08,.62,.3],purple:[.48,.18,.75],black:[.08,.08,.1],yellow:[.95,.72,.05]})[jacketName];pants=({red:[.8,.08,.08],blue:[.08,.19,.75],black:[.06,.07,.09],white:[.9,.94,.98],green:[.06,.48,.2],purple:[.35,.12,.65]})[pantsName];document.getElementById('lockerStatus').textContent='Jacket: '+jacketName+' · Pants: '+pantsName;drawPreview();}
document.getElementById('lockerOpen').onclick=()=>{panel.style.display='block';drawPreview();};document.getElementById('lockerClose').onclick=()=>panel.style.display='none';
document.querySelectorAll('#jacketChoices button').forEach(b=>b.onclick=()=>{jacketName=b.dataset.color;updateOutfit();});
document.querySelectorAll('#pantsChoices button').forEach(b=>b.onclick=()=>{pantsName=b.dataset.color;updateOutfit();});
updateOutfit();reset();requestAnimationFrame(frame);
})();
</script>
</body>
</html>
