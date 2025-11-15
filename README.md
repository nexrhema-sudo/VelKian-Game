<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, orientation=landscape" />
  <title>VelKian Game</title>
  <style>
    body { margin:0; background:#111; color:#fff; font-family:sans-serif; }
    canvas { display:block; margin:0 auto; background:#1b1b1b; }
    .hud { position:fixed; bottom:20px; left:50%; transform:translateX(-50%); display:flex; gap:12px; z-index:10; }
    .btn { background:#444; color:#fff; border:none; border-radius:10px; padding:12px 16px; font-size:16px; }
    .btn:active { background:#666; }
    .topbar { position:fixed; top:10px; left:50%; transform:translateX(-50%); display:flex; gap:18px; align-items:center; z-index:10; }
    .pill { background:#242424; color:#fff; padding:8px 12px; border-radius:999px; font-size:14px; }
    @media screen and (orientation:portrait) {
      body::before {
        content:"Por favor gira tu dispositivo a horizontal";
        position:fixed; top:50%; left:50%; transform:translate(-50%,-50%);
        background:#000; color:#fff; padding:20px; font-size:18px; z-index:999;
      }
      canvas, .hud, .topbar { display:none; }
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="pill" id="levelPill">Nivel 1/50</div>
    <div class="pill" id="keysPill">Llaves: 0</div>
    <div class="pill" id="hpPill">HP: 3</div>
  </div>

  <canvas id="game" width="960" height="540"></canvas>

  <div class="hud">
    <button id="left" class="btn">←</button>
    <button id="right" class="btn">→</button>
    <button id="jump" class="btn">A (Saltar)</button>
    <button id="attack" class="btn">B (Atacar)</button>
  </div>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');

    const gravity = 0.6, moveSpeed = 3.2, jumpForce = 12.0;
    const WORLD_W = 960, WORLD_H = 540;

    const player = { x:120, y:460, w:48, h:48, vx:0, vy:0, onGround:true, facing:1, hp:3, keys:0 };

    const keys = { left:false, right:false };
    document.getElementById('left').addEventListener('touchstart',()=>keys.left=true,{passive:true});
    document.getElementById('left').addEventListener('touchend',()=>keys.left=false,{passive:true});
    document.getElementById('right').addEventListener('touchstart',()=>keys.right=true,{passive:true});
    document.getElementById('right').addEventListener('touchend',()=>keys.right=false,{passive:true});
    document.getElementById('jump').addEventListener('touchstart',()=>jump(),{passive:true});
    document.getElementById('attack').addEventListener('touchstart',()=>attack(),{passive:true});

    window.addEventListener('keydown', e=>{
      if(['ArrowLeft','a','A'].includes(e.key)) { keys.left=true; player.facing=-1; }
      if(['ArrowRight','d','D'].includes(e.key)){ keys.right=true; player.facing=1; }
      if([' ','w','W','ArrowUp'].includes(e.key)) jump();
      if(['j','J','k','K'].includes(e.key)) attack();
    });
    window.addEventListener('keyup', e=>{
      if(['ArrowLeft','a','A'].includes(e.key)) keys.left=false;
      if(['ArrowRight','d','D'].includes(e.key)) keys.right=false;
    });

    function jump(){
      if(player.onGround){
        player.vy = -jumpForce;
        player.onGround = false;
      }
    }
    function attack(){ console.log("¡Ataque!"); }

    let currentLevel = 0;
    const TOTAL_LEVELS = 50;

    function generateLevel(i){
      const baseY = 500;
      const plats = [{x:0,y:baseY,w:WORLD_W,h:40,color:'#333'}];
      const steps = 3 + (i % 4);
      for(let k=0;k<steps;k++){
        const w = 100 + ((i*17 + k*23) % 120);
        const x = 120 + ((i*53 + k*101) % (WORLD_W-200));
        const y = 420 - ((i*29 + k*37) % 240);
        plats.push({x,y,w,h:20,color:'#555'});
      }
      const door = { x:760 + ((i*19) % 160), y:440 - ((i*13) % 240), w:40, h:60, color:'#a67c52' };
      return { platforms: plats, door };
    }
    const levels = Array.from({length:TOTAL_LEVELS}, (_,i)=>generateLevel(i));

    function resetPlayer(){ player.x=60; player.y=420; player.vx=0; player.vy=0; player.onGround=true; }
    function loadLevel(idx){ currentLevel=idx; resetPlayer(); document.getElementById('levelPill').textContent=`Nivel ${idx+1}/${TOTAL_LEVELS}`; }

    loadLevel(0);

    function rectsOverlap(a,b){ return a.x < b.x+b.w && a.x+a.w > b.x && a.y < b.y+b.h && a.y+a.h > b.y; }

    function update(){
      player.vx=0;
      if(keys.left) player.vx=-moveSpeed;
      if(keys.right) player.vx=moveSpeed;
      player.x+=player.vx;
      player.vy+=gravity;
      player.y+=player.vy;
      player.onGround=false;
      for(const p of levels[currentLevel].platforms){
        const px1=player.x, px2=player.x+player.w;
        const py2=player.y+player.h;
        const qx1=p.x, qx2=p.x+p.w, qy1=p.y;
        const overlapX=px2>qx1 && px1<qx2;
        const comingDown=player.vy>=0;
        const feetAbove=py2<=qy1 && py2+player.vy>=qy1;
        if(overlapX && comingDown && feetAbove){
          player.y=qy1-player.h; player.vy=0; player.onGround=true;
        }
      }
      const door=levels[currentLevel].door;
      if(rectsOverlap(player,door)){
        if(currentLevel+1<TOTAL_LEVELS){ loadLevel(currentLevel+1); }
        else { alert("¡Has completado los 50 niveles! 🚀"); loadLevel(0); }
      }
      if(player.y>WORLD_H){ player.hp--; document.getElementById('hpPill').textContent=`HP: ${player.hp}`; resetPlayer(); if(player.hp<=0){ alert("Game Over"); player.hp=3; loadLevel(0);} }
    }

    function drawPlayer(){
      // cuerpo
      ctx.fillStyle="#4fc3f7";
      ctx.fillRect(player.x, player.y, player.w, player.h);
      // cabeza
      ctx.fillStyle="#fff";
      ctx.fillRect(player.x+12, player.y-20, 24, 20);
      // ojos
      ctx.fillStyle="#000";
      ctx.fillRect(player.x+18, player.y-14, 4, 4);
      ctx.fillRect(player.x+26, player.y-14, 4, 4);
      // brazos
      ctx.fillStyle="#4fc3f7";
      ctx.fillRect(player.x-8, player.y+10, 8, 12);
      ctx.fillRect(player.x+player.w, player.y+10, 8, 12);
      // piernas animadas
      ctx.fillStyle="#4fc3f7";
      const legOffset=Math.sin(Date.now()/150)*4;
      ctx.fillRect(player.x+8, player.y+player.h, 8, 12+legOffset);
      ctx.fillRect(player.x+player.w-16, player.y+player.h, 8, 12-legOffset);
    }

    function draw(){
      ctx.fillStyle='#121212'; ctx.fillRect(0,0,WORLD_W,WORLD_H);
      for
