
<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>DARK SNAKE</title>
<style>
*{box-sizing:border-box}body{margin:0;background:#080d18;color:#eaf7ff;font-family:Arial,sans-serif;text-align:center}
main{max-width:560px;margin:auto;padding:16px}h1{color:#39f5ff;letter-spacing:3px;text-shadow:0 0 15px #00d9ff}
.panel{background:#111c2e;border:1px solid #24415e;border-radius:14px;padding:12px;margin:10px 0}
canvas{width:min(92vw,420px);height:min(92vw,420px);background:#050a12;border:2px solid #27dfff;border-radius:10px;display:block;margin:10px auto;touch-action:none}
button{background:#123a55;color:white;border:1px solid #36dff5;border-radius:9px;padding:11px 14px;margin:4px;font-weight:bold}
button:active{background:#087e9b}.stats{display:flex;justify-content:space-around;flex-wrap:wrap;gap:8px}
#msg{min-height:24px;color:#ffe66d}.controls{display:grid;grid-template-columns:repeat(3,60px);justify-content:center;gap:5px}
.controls button{font-size:20px;margin:0;padding:12px}.hide{display:none}
</style></head>
<body><main>
<h1>DARK SNAKE</h1><div class="panel stats"><span>⭐ Level <b id="level">1</b>/20</span><span>🪙 Coins <b id="coins">0</b></span><span>🏆 Best <b id="best">0</b></span></div>
<canvas id="game" width="400" height="400"></canvas><div id="msg">खेल शुरू करने के लिए START दबाओ!</div>
<div><button onclick="start()">▶ START / RESUME</button><button onclick="pause()">Ⅱ PAUSE</button><button onclick="reset()">↻ RESET</button></div>
<div class="controls"><span></span><button onclick="turn(0,-1)">▲</button><span></span><button onclick="turn(-1,0)">◀</button><button onclick="turn(0,1)">▼</button><button onclick="turn(1,0)">▶</button></div>
<div class="panel"><b>POWER-UPS</b><br><button onclick="power('shield')">🛡 Shield (10)</button><button onclick="power('slow')">🐢 Slow (8)</button><button onclick="power('double')">🪙 2X Coins (12)</button></div>
<div class="panel"><b>SKIN SHOP</b><br><button onclick="skin('#39f5ff',0)">Neon Free</button><button onclick="skin('#ff4d9d',15)">Pink 15</button><button onclick="skin('#ffd447',25)">Gold 25</button><button onclick="skin('#8cff65',35)">Lime 35</button></div>
<div class="panel">दीवार या अपने शरीर से टकराने से बचो। खाना खाओ, कॉइन्स कमाओ और 20 लेवल पार करो। मोबाइल पर स्वाइप भी काम करता है।</div>
</main>
<script>
const c=document.getElementById('game'),x=c.getContext('2d'),N=20,S=20;
let snake,dir,food,coin,run=false,timer,score=0,level=1,coins=+(localStorage.dsCoins||0),best=+(localStorage.dsBest||0),color='#39f5ff',shield=0,double=0,slow=0;
const $=id=>document.getElementById(id);
function hud(){$('level').textContent=level;$('coins').textContent=coins;$('best').textContent=best}
function place(){food={x:Math.floor(Math.random()*N),y:Math.floor(Math.random()*N)};coin={x:Math.floor(Math.random()*N),y:Math.floor(Math.random()*N)}}
function init(){snake=[{x:9,y:10},{x:8,y:10},{x:7,y:10}];dir={x:1,y:0};score=0;level=1;place();draw();hud()}
function draw(){x.clearRect(0,0,400,400);x.strokeStyle='#10243a';for(let i=0;i<=400;i+=20){x.beginPath();x.moveTo(i,0);x.lineTo(i,400);x.stroke();x.beginPath();x.moveTo(0,i);x.lineTo(400,i);x.stroke()}
x.fillStyle='#ff526b';x.fillRect(food.x*20+3,food.y*20+3,14,14);x.fillStyle='#ffd447';x.beginPath();x.arc(coin.x*20+10,coin.y*20+10,7,0,7);x.fill();
snake.forEach((p,i)=>{x.fillStyle=i?color:'#fff';x.shadowColor=color;x.shadowBlur=10;x.fillRect(p.x*20+2,p.y*20+2,16,16)});x.shadowBlur=0}
function tick(){if(!run)return;let h={x:snake[0].x+dir.x,y:snake[0].y+dir.y};if(h.x<0||h.y<0||h.x>=N||h.y>=N||snake.some(p=>p.x===h.x&&p.y===h.y)){if(shield){shield--;h={...snake[0]};$('msg').textContent='Shield ने बचा लिया!'}else{run=false;$('msg').textContent='गेम ओवर! START दबाकर फिर खेलो।';return}}
snake.unshift(h);if(h.x===food.x&&h.y===food.y){score+=10;let gain=double?2:1;coins+=gain;place();if(score>=level*50&&level<20){level++;$('msg').textContent='शाबाश! Level '+level+' अनलॉक!'}best=Math.max(best,score);localStorage.dsBest=best;localStorage.dsCoins=coins;hud()}else snake.pop();if(h.x===coin.x&&h.y===coin.y){coins+=double?4:2;localStorage.dsCoins=coins;place();hud()}draw()}
function start(){if(!snake)init();if(run)return;run=true;$('msg').textContent='चलो खेलते हैं!';clearInterval(timer);timer=setInterval(tick,slow?190:125)}
function pause(){run=false;clearInterval(timer);$('msg').textContent='गेम रुका हुआ है।'}
function reset(){pause();init();$('msg').textContent='नया गेम तैयार है!'}
function turn(a,b){if(a===-dir.x&&b===-dir.y)return;dir={x:a,y:b}}
function power(p){let cost=p==='shield'?10:p==='slow'?8:12;if(coins<cost){$('msg').textContent='पर्याप्त कॉइन्स नहीं हैं!';return}coins-=cost;if(p==='shield')shield=1;if(p==='double'){double=1;setTimeout(()=>double=0,12000)}if(p==='slow'){slow=1;clearInterval(timer);if(run)timer=setInterval(tick,190);setTimeout(()=>{slow=0;clearInterval(timer);if(run)timer=setInterval(tick,125)},10000)}localStorage.dsCoins=coins;hud()}
function skin(col,cost){if(coins<cost){$('msg').textContent='इस स्किन के लिए और कॉइन्स चाहिए।';return}coins-=cost;color=col;localStorage.dsCoins=coins;hud();draw()}
document.addEventListener('keydown',e=>{let m={ArrowUp:[0,-1],ArrowDown:[0,1],ArrowLeft:[-1,0],ArrowRight:[1,0]};if(m[e.key])turn(...m[e.key])});
let sx=0,sy=0;c.addEventListener('touchstart',e=>{sx=e.touches[0].clientX;sy=e.touches[0].clientY},{passive:true});c.addEventListener('touchend',e=>{let dx=e.changedTouches[0].clientX-sx,dy=e.changedTouches[0].clientY-sy;if(Math.abs(dx)>Math.abs(dy))turn(dx>0?1:-1,0);else turn(0,dy>0?1:-1)},{passive:true});
init();hud();
</script></body></html>
