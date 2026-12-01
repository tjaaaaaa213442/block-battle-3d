<!doctype html>
<html lang="sv">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Block Battle 3D</title>
<style>
  html,body{margin:0;height:100%;overflow:hidden;background:#9bd4ef;font-family:system-ui,Arial}
  canvas{display:block}
  #hud{position:fixed;inset:0;pointer-events:none;color:white;text-shadow:0 2px 4px #123;font-weight:700}
  #top{position:absolute;top:14px;left:14px;background:#10243dcc;padding:10px 14px;border-radius:12px;line-height:1.55}
  #help{position:absolute;bottom:14px;left:50%;transform:translateX(-50%);background:#10243dcc;padding:9px 14px;border-radius:12px;text-align:center;white-space:nowrap;font-size:13px}
  #cross{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);font-size:25px}
  #start{position:fixed;inset:0;background:#0b1c2dcc;display:grid;place-items:center;color:white;text-align:center;z-index:3}
  #panel{max-width:520px;padding:28px;background:#183652;border:1px solid #ffffff44;border-radius:20px;box-shadow:0 18px 60px #0006}
  button{font:inherit;font-weight:800;border:0;border-radius:12px;padding:12px 22px;background:#ffd34e;color:#253044;cursor:pointer}
  .small{opacity:.85;font-size:13px;line-height:1.5}
</style>
</head>
<body>
<div id="hud">
 <div id="top">❤️ Hälsa: <span id="hp">100</span><br>🤖 Bots kvar: <span id="bots">5</span><br>🧱 Väggar: <span id="walls">0</span></div>
 <div id="cross">+</div>
 <div id="help">WASD: gå · Mus: titta · Vänsterklick: skjut energikulor · Q: bygg vägg · Mellanslag: hoppa · Esc: pausa</div>
</div>
<div id="start"><div id="panel">
 <h1>BLOCK BATTLE 3D</h1>
 <p>En egen liten 3D-arena med botar och byggande.</p>
 <p class="small">Besegra botarna med energikulor och bygg skyddsväggar med Q. Spelet använder enkla, tecknade effekter.</p>
 <button id="play">SPELA</button>
 <p class="small">Tips: klicka i spelet för att låsa musen. Spelet körs bäst på dator.</p>
 </div></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r152/three.min.js"></script>
<script>
(() => {
 const scene=new THREE.Scene(); scene.background=new THREE.Color(0x9bd4ef); scene.fog=new THREE.Fog(0x9bd4ef,35,90);
 const camera=new THREE.PerspectiveCamera(75,innerWidth/innerHeight,.1,150);
 const renderer=new THREE.WebGLRenderer({antialias:true}); renderer.setSize(innerWidth,innerHeight); renderer.setPixelRatio(Math.min(devicePixelRatio,2)); renderer.shadowMap.enabled=true; document.body.appendChild(renderer.domElement);
 scene.add(new THREE.HemisphereLight(0xffffff,0x557044,2));
 const sun=new THREE.DirectionalLight(0xffffff,2.1); sun.position.set(-15,25,10); sun.castShadow=true; scene.add(sun);
 const mat=(c)=>new THREE.MeshStandardMaterial({color:c,roughness:.8});
 const ground=new THREE.Mesh(new THREE.PlaneGeometry(100,100),mat(0x5ca85b)); ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);
 const grid=new THREE.GridHelper(100,50,0x397d42,0x6bb56a); grid.position.y=.015; scene.add(grid);
 // arena boundaries
 for(let i=0;i<4;i++){let wall=new THREE.Mesh(new THREE.BoxGeometry(i%2?100:1,5,i%2?1:100),mat(0x547b9b));wall.position.set(i===0?0:i===1?0:i===2?-50:50,2.5,i===0?-50:i===1?50:0);scene.add(wall);}
 // trees / cover
 for(let i=0;i<18;i++){let x=(Math.random()-.5)*72,z=(Math.random()-.5)*72;if(Math.hypot(x,z)<9)continue;
  let trunk=new THREE.Mesh(new THREE.CylinderGeometry(.25,.35,2,7),mat(0x79502c));trunk.position.set(x,1,z);trunk.castShadow=true;scene.add(trunk);
  let crown=new THREE.Mesh(new THREE.SphereGeometry(1.35,8,7),mat(0x247a43));crown.position.set(x,2.7,z);crown.castShadow=true;scene.add(crown);
 }
 // player
 const player={pos:new THREE.Vector3(0,1.7,8),vel:new THREE.Vector3(),hp:100,onGround:true};
 camera.position.copy(player.pos);
 let yaw=0,pitch=0,locked=false,keys={},walls=[],shots=[],botShots=[],bots=[];
 const botMat=mat(0xe65d54),botDark=mat(0x863d48);
 function makeBot(x,z){
  const g=new THREE.Group();
  let body=new THREE.Mesh(new THREE.BoxGeometry(.85,1.1,.55),botMat);body.position.y=1.05;body.castShadow=true;g.add(body);
  let head=new THREE.Mesh(new THREE.SphereGeometry(.34,12,10),mat(0xffc49b));head.position.y=1.85;g.add(head);
  let eyeMat=mat(0x202c40);for(let s of [-1,1]){let e=new THREE.Mesh(new THREE.SphereGeometry(.045,8,8),eyeMat);e.position.set(s*.12,1.88,-.29);g.add(e);}
  g.position.set(x,0,z);scene.add(g);bots.push({g,hp:3,cool:1+Math.random()*2,alive:true,phase:Math.random()*6});
 }
 for(let i=0;i<5;i++){let a=i/5*Math.PI*2;makeBot(Math.sin(a)*17,Math.cos(a)*17);}
 const wallMat=mat(0x9aa8b8);
 function buildWall(){if(walls.length>=24)return;let dir=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw));let p=player.pos.clone().add(dir.multiplyScalar(3));p.y=1.5;p.x=Math.round(p.x/2)*2;p.z=Math.round(p.z/2)*2;
  let w=new THREE.Mesh(new THREE.BoxGeometry(4,3,.35),wallMat);w.position.copy(p);w.castShadow=true;w.receiveShadow=true;scene.add(w);walls.push(w);document.getElementById('walls').textContent=walls.length;
 }
 function shoot(){if(!locked)return;let d=new THREE.Vector3(0,0,-1).applyEuler(camera.rotation);let s=new THREE.Mesh(new THREE.SphereGeometry(.13,10,8),mat(0x63f3ff));s.position.copy(camera.position).add(d.clone().multiplyScalar(.8));scene.add(s);shots.push({m:s,v:d.multiplyScalar(34),life:2});}
 function botShoot(b){let d=player.pos.clone().sub(b.g.position.clone().add(new THREE.Vector3(0,1.3,0))).normalize();let s=new THREE.Mesh(new THREE.SphereGeometry(.16,8,8),mat(0xffb44e));s.position.copy(b.g.position).add(new THREE.Vector3(0,1.3,0));scene.add(s);botShots.push({m:s,v:d.multiplyScalar(12),life:3});}
 function updateHud(){document.getElementById('hp').textContent=Math.max(0,Math.ceil(player.hp));document.getElementById('bots').textContent=bots.filter(b=>b.alive).length;}
 document.addEventListener('keydown',e=>{keys[e.code]=true;if(e.code==='KeyQ'&&!e.repeat)buildWall();});
 document.addEventListener('keyup',e=>keys[e.code]=false);
 document.addEventListener('mousemove',e=>{if(!locked)return;yaw-=e.movementX*.0022;pitch-=e.movementY*.0022;pitch=Math.max(-1.35,Math.min(1.35,pitch));camera.rotation.set(pitch,yaw,0,'YXZ');});
 document.addEventListener('mousedown',e=>{if(e.button===0&&locked)shoot();});
 document.addEventListener('pointerlockchange',()=>{locked=document.pointerLockElement===renderer.domElement;if(locked)document.getElementById('start').style.display='none';else if(started)document.getElementById('start').style.display='grid';});
 let started=false;
 document.getElementById('play').onclick=()=>{started=true;renderer.domElement.requestPointerLock();};
 renderer.domElement.addEventListener('click',()=>{if(started&&!locked)renderer.domElement.requestPointerLock();});
 function clampArena(p){p.x=Math.max(-46,Math.min(46,p.x));p.z=Math.max(-46,Math.min(46,p.z));}
 let last=performance.now(),gameOver=false;
 function animate(now){requestAnimationFrame(animate);let dt=Math.min((now-last)/1000,.04);last=now;
  if(locked&&!gameOver){
   let forward=new THREE.Vector3(-Math.sin(yaw),0,-Math.cos(yaw)),right=new THREE.Vector3(Math.cos(yaw),0,-Math.sin(yaw)),move=new THREE.Vector3();
   if(keys.KeyW)move.add(forward);if(keys.KeyS)move.sub(forward);if(keys.KeyD)move.add(right);if(keys.KeyA)move.sub(right);
   if(move.lengthSq())move.normalize().multiplyScalar(9*dt);player.pos.add(move);
   if(keys.Space&&player.onGround){player.vel.y=7;player.onGround=false;}
   player.vel.y-=18*dt;player.pos.y+=player.vel.y*dt;if(player.pos.y<1.7){player.pos.y=1.7;player.vel.y=0;player.onGround=true;}
   clampArena(player.pos);camera.position.copy(player.pos);
   for(let b of bots){if(!b.alive)continue;let delta=player.pos.clone().sub(b.g.position);let dist=delta.length();delta.y=0;
    if(dist>5)b.g.position.add(delta.normalize().multiplyScalar(2.2*dt));else if(dist<3)b.g.position.add(delta.normalize().multiplyScalar(-1.5*dt));
    b.g.lookAt(player.pos.x,0,player.pos.z);b.cool-=dt;if(b.cool<=0&&dist<27){botShoot(b);b.cool=1.7+Math.random()*1.1;}
   }
   for(let arr of [shots,botShots])for(let i=arr.length-1;i>=0;i--){let s=arr[i];s.m.position.addScaledVector(s.v,dt);s.life-=dt;let remove=s.life<=0||Math.abs(s.m.position.x)>50||Math.abs(s.m.position.z)>50;
    if(arr===shots){for(let b of bots){if(b.alive&&s.m.position.distanceTo(b.g.position.clone().add(new THREE.Vector3(0,1,0)))<.9){b.hp--;if(b.hp<=0){b.alive=false;scene.remove(b.g);}remove=true;break;}}}
    else if(s.m.position.distanceTo(player.pos)<.85){player.hp-=12;remove=true;if(player.hp<=0){gameOver=true;document.getElementById('start').style.display='grid';document.querySelector('#panel h1').textContent='SPELET ÄR SLUT';document.querySelector('#panel p').textContent='Tryck på SPELA för att börja om.';}}
    if(remove){scene.remove(s.m);arr.splice(i,1);}
   }
   updateHud();
   if(bots.every(b=>!b.alive)){gameOver=true;document.getElementById('start').style.display='grid';document.querySelector('#panel h1').textContent='DU VANN!';document.querySelector('#panel p').textContent='Alla botar är besegrade. Tryck på SPELA för att spela igen.';}
  }
  renderer.render(scene,camera);
 }
 requestAnimationFrame(animate);
 addEventListener('resize',()=>{camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight);});
})();
</script>
</body></html>
