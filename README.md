<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <title>Game 2D Ragdoll - Máu & Vũ Khí</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
    body {
      background: #1e293b;
      color: #f8fafc;
      font-family: Arial, sans-serif;
      overflow: hidden;
      height: 100vh;
      display: flex;
      flex-direction: column;
    }
    #menu {
      background: #0f172a;
      padding: 10px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
      border-bottom: 2px solid #334155;
      z-index: 10;
    }
    #menu h1 {
      font-size: 16px;
      margin-right: auto;
      color: #38bdf8;
      white-space: nowrap;
    }
    button {
      background: #2563eb;
      color: white;
      border: none;
      padding: 7px 12px;
      border-radius: 6px;
      font-size: 13px;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.15s, transform 0.05s;
    }
    button:hover { background: #1d4ed8; }
    button:active { transform: scale(0.97); }
    button.tool.active {
      background: #f59e0b;
      color: #0f172a;
      box-shadow: 0 0 0 2px #fef08a;
    }
    button.heal { background: #16a34a; }
    button.heal:hover { background: #15803d; }
    button.danger { background: #dc2626; }
    button.danger:hover { background: #b91c1c; }
    button.toggle-off { background: #475569; }
    canvas {
      display: block;
      flex: 1;
      cursor: grab;
    }
    canvas.weapon-cursor { cursor: crosshair; }
    canvas:active { cursor: grabbing; }
  </style>
</head>
<body>

  <div id="menu">
    <h1>2D Ragdoll</h1>
    <button id="btnSpawn">+ Người</button>
    <button id="btnDropItem">+ Hộp máu / Bom</button>
    <button id="btnHeal" class="heal">Hồi máu</button>
    <button class="tool active" data-tool="drag">Tay kéo</button>
    <button class="tool" data-tool="gun">Súng</button>
    <button class="tool" data-tool="bat">Gậy</button>
    <button class="tool" data-tool="bomb">Bom</button>
    <button id="btnGravity">Trọng lực: BẬT</button>
    <button id="btnClear" class="danger">Xoá hết</button>
  </div>

  <canvas id="canvas"></canvas>

  <script>
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');

    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight - document.getElementById('menu').offsetHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    let tool = 'drag';
    let gravityOn = true;
    const GRAVITY = 0.45;
    const FRICTION = 0.99;
    const BOUNCE = 0.55;

    let ragdolls = [];
    let projectiles = [];
    let bombs = [];
    let pickups = [];
    let particles = [];
    let shockwaves = [];

    class Point {
      constructor(x, y, radius = 4) {
        this.x = x;
        this.y = y;
        this.oldX = x;
        this.oldY = y;
        this.radius = radius;
      }
      applyImpulse(ix, iy) {
        this.oldX -= ix;
        this.oldY -= iy;
      }
      update() {
        const vx = (this.x - this.oldX) * FRICTION;
        const vy = (this.y - this.oldY) * FRICTION;
        this.oldX = this.x;
        this.oldY = this.y;
        this.x += vx;
        this.y += vy + (gravityOn ? GRAVITY : 0);
      }
      constrain(owner) {
        let impact = 0;
        if (this.x < this.radius) {
          impact = Math.max(impact, Math.abs(this.x - this.oldX));
          this.x = this.radius;
          this.oldX = this.x + (this.x - this.oldX) * BOUNCE;
        }
        if (this.x > canvas.width - this.radius) {
          impact = Math.max(impact, Math.abs(this.x - this.oldX));
          this.x = canvas.width - this.radius;
          this.oldX = this.x + (this.x - this.oldX) * BOUNCE;
        }
        if (this.y < this.radius) {
          impact = Math.max(impact, Math.abs(this.y - this.oldY));
          this.y = this.radius;
          this.oldY = this.y + (this.y - this.oldY) * BOUNCE;
        }
        if (this.y > canvas.height - this.radius) {
          impact = Math.max(impact, Math.abs(this.y - this.oldY));
          this.y = canvas.height - this.radius;
          this.oldY = this.y + (this.y - this.oldY) * BOUNCE;
        }
        if (owner && impact > 24 && owner.hp > 0) {
          damageRagdoll(owner, (impact - 24) * 0.8);
        }
      }
    }

    class Stick {
      constructor(p1, p2, length, color = '#f1c27d', width = 6) {
        this.p1 = p1;
        this.p2 = p2;
        this.length = length ?? Math.hypot(p2.x - p1.x, p2.y - p1.y);
        this.color = color;
        this.width = width;
      }
      update() {
        const dx = this.p2.x - this.p1.x;
        const dy = this.p2.y - this.p1.y;
        const dist = Math.hypot(dx, dy) || 0.0001;
        const diff = (this.length - dist) / dist * 0.5;
        const offsetX = dx * diff;
        const offsetY = dy * diff;
        this.p1.x -= offsetX;
        this.p1.y -= offsetY;
        this.p2.x += offsetX;
        this.p2.y += offsetY;
      }
      draw(dead) {
        ctx.beginPath();
        ctx.moveTo(this.p1.x, this.p1.y);
        ctx.lineTo(this.p2.x, this.p2.y);
        ctx.strokeStyle = dead ? '#64748b' : this.color;
        ctx.lineWidth = this.width;
        ctx.lineCap = 'round';
        ctx.stroke();
      }
    }

    function createRagdoll(x, y) {
      const skin = '#f1c27d';
      const shirtColors = ['#3b82f6', '#ef4444', '#10b981', '#f59e0b', '#8b5cf6'];
      const shirt = shirtColors[Math.floor(Math.random() * shirtColors.length)];
      const pants = '#1e293b';

      const head = new Point(x, y, 16);
      const neck = new Point(x, y + 22);
      const hip = new Point(x, y + 72);

      const elbowL = new Point(x - 24, y + 36);
      const handL = new Point(x - 44, y + 56);
      const elbowR = new Point(x + 24, y + 36);
      const handR = new Point(x + 44, y + 56);

      const kneeL = new Point(x - 12, y + 106);
      const footL = new Point(x - 14, y + 140);
      const kneeR = new Point(x + 12, y + 106);
      const footR = new Point(x + 14, y + 140);

      const points = [head, neck, hip, elbowL, handL, elbowR, handR, kneeL, footL, kneeR, footR];
      const sticks = [
        new Stick(head, neck, 22, skin, 8),
        new Stick(neck, hip, 50, shirt, 18),
        new Stick(neck, elbowL, 28, shirt, 10),
        new Stick(elbowL, handL, 28, skin, 8),
        new Stick(neck, elbowR, 28, shirt, 10),
        new Stick(elbowR, handR, 28, skin, 8),
        new Stick(hip, kneeL, 36, pants, 12),
        new Stick(kneeL, footL, 34, pants, 10),
        new Stick(hip, kneeR, 36, pants, 12),
        new Stick(kneeR, footR, 34, pants, 10),
        new Stick(head, hip, 72, 'transparent', 1),
        new Stick(elbowL, elbowR, 48, 'transparent', 1)
      ];

      return {
        head, points, sticks, skin,
        hp: 100,
        maxHp: 100,
        hurtTimer: 0
      };
    }

    function damageRagdoll(r, amount) {
      if (amount <= 0) return;
      r.hp = Math.max(0, r.hp - amount);
      r.hurtTimer = 8;
      spawnParticles(r.head.x, r.head.y + 30, '#ef4444', 5);
    }

    function healRagdoll(r, amount) {
      r.hp = Math.min(r.maxHp, r.hp + amount);
      spawnParticles(r.head.x, r.head.y + 20, '#22c55e', 8);
    }

    function spawnParticles(x, y, color, count) {
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const speed = Math.random() * 5 + 1.5;
        particles.push({
          x, y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed - 1.5,
          life: 24 + Math.random() * 14,
          color,
          size: Math.random() * 4 + 2
        });
      }
    }

    function explode(x, y, radius = 140, force = 26, damage = 65) {
      shockwaves.push({ x, y, radius: 10, maxRadius: radius, alpha: 0.9 });
      spawnParticles(x, y, '#f97316', 22);
      spawnParticles(x, y, '#fde047', 12);

      for (const r of ragdolls) {
        let minDist = Infinity;
        for (const p of r.points) {
          const dx = p.x - x;
          const dy = p.y - y;
          const dist = Math.hypot(dx, dy) || 1;
          if (dist < minDist) minDist = dist;
          if (dist < radius) {
            const factor = 1 - dist / radius;
            p.applyImpulse((dx / dist) * force * factor, (dy / dist) * force * factor - 5 * factor);
          }
        }
        if (minDist < radius) {
          const factor = 1 - minDist / radius;
          damageRagdoll(r, damage * factor);
        }
      }
    }

    function spawnRagdoll() {
      const x = Math.random() * (canvas.width - 140) + 70;
      ragdolls.push(createRagdoll(x, 60));
    }

    function spawnPickup() {
      const type = Math.random() < 0.55 ? 'medkit' : 'bomb_box';
      pickups.push({
        type,
        x: Math.random() * (canvas.width - 120) + 60,
        y: 40,
        vx: (Math.random() - 0.5) * 4,
        vy: 0,
        radius: 18
      });
    }

    // Menu events
    document.getElementById('btnSpawn').addEventListener('click', spawnRagdoll);
    document.getElementById('btnDropItem').addEventListener('click', spawnPickup);
    document.getElementById('btnHeal').addEventListener('click', () => {
      for (const r of ragdolls) healRagdoll(r, r.maxHp);
    });
    document.getElementById('btnClear').addEventListener('click', () => {
      ragdolls = [];
      projectiles = [];
      bombs = [];
      pickups = [];
    });

    const btnGravity = document.getElementById('btnGravity');
    btnGravity.addEventListener('click', () => {
      gravityOn = !gravityOn;
      btnGravity.textContent = gravityOn ? 'Trọng lực: BẬT' : 'Trọng lực: TẮT';
      btnGravity.classList.toggle('toggle-off', !gravityOn);
    });

    document.querySelectorAll('button.tool').forEach(btn => {
      btn.addEventListener('click', () => {
        tool = btn.dataset.tool;
        document.querySelectorAll('button.tool').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        canvas.classList.toggle('weapon-cursor', tool !== 'drag');
      });
    });

    // Pointer input
    let draggedPoint = null;
    let draggedPickup = null;
    let mouseX = 0, mouseY = 0;

    function getPointerPos(e) {
      const rect = canvas.getBoundingClientRect();
      const clientX = e.touches ? e.touches[0].clientX : e.clientX;
      const clientY = e.touches ? e.touches[0].clientY : e.clientY;
      return { x: clientX - rect.left, y: clientY - rect.top };
    }

    function useGun(x, y) {
      const startX = canvas.width / 2;
      const startY = canvas.height - 20;
      const angle = Math.atan2(y - startY, x - startX);
      projectiles.push({
        x: startX,
        y: startY,
        vx: Math.cos(angle) * 24,
        vy: Math.sin(angle) * 24,
        damage: 28,
        force: 18
      });
    }

    function useBat(x, y) {
      shockwaves.push({ x, y, radius: 8, maxRadius: 55, alpha: 0.7 });
      for (const r of ragdolls) {
        let hit = false;
        for (const p of r.points) {
          const dx = p.x - x;
          const dy = p.y - y;
          const dist = Math.hypot(dx, dy) || 1;
          if (dist < 65) {
            hit = true;
            p.applyImpulse((dx / dist) * 22, (dy / dist) * 22 - 8);
          }
        }
        if (hit) damageRagdoll(r, 34);
      }
    }

    function onDown(e) {
      const pos = getPointerPos(e);
      mouseX = pos.x;
      mouseY = pos.y;

      if (tool === 'gun') {
        useGun(mouseX, mouseY);
        return;
      }
      if (tool === 'bat') {
        useBat(mouseX, mouseY);
        return;
      }
      if (tool === 'bomb') {
        bombs.push({ x: mouseX, y: mouseY, vx: 0, vy: -2, timer: 90, radius: 12 });
        return;
      }

      // Drag pickup first
      for (const pk of pickups) {
        if (Math.hypot(pk.x - mouseX, pk.y - mouseY) < pk.radius + 14) {
          draggedPickup = pk;
          return;
        }
      }

      // Drag ragdoll point
      let closestDist = 36;
      for (const r of ragdolls) {
        for (const p of r.points) {
          const d = Math.hypot(p.x - mouseX, p.y - mouseY);
          if (d < closestDist) {
            closestDist = d;
            draggedPoint = p;
          }
        }
      }
    }

    function onMove(e) {
      const pos = getPointerPos(e);
      mouseX = pos.x;
      mouseY = pos.y;
    }

    function onUp() {
      draggedPoint = null;
      draggedPickup = null;
    }

    canvas.addEventListener('mousedown', onDown);
    window.addEventListener('mousemove', onMove);
    window.addEventListener('mouseup', onUp);
    canvas.addEventListener('touchstart', onDown);
    window.addEventListener('touchmove', onMove);
    window.addEventListener('touchend', onUp);

    function loop() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // Update ragdolls
      for (const r of ragdolls) {
        if (r.hurtTimer > 0) r.hurtTimer--;
        for (const p of r.points) {
          if (p === draggedPoint) {
            p.x = mouseX;
            p.y = mouseY;
          } else {
            p.update();
          }
        }
        for (let i = 0; i < 5; i++) {
          for (const s of r.sticks) s.update();
          for (const p of r.points) p.constrain(r);
        }
      }

      // Update pickups
      for (let i = pickups.length - 1; i >= 0; i--) {
        const pk = pickups[i];
        if (pk === draggedPickup) {
          pk.vx = (mouseX - pk.x) * 0.4;
          pk.vy = (mouseY - pk.y) * 0.4;
          pk.x = mouseX;
          pk.y = mouseY;
        } else {
          pk.vy += gravityOn ? GRAVITY * 0.8 : 0;
          pk.vx *= 0.99;
          pk.vy *= 0.99;
          pk.x += pk.vx;
          pk.y += pk.vy;
          if (pk.y > canvas.height - pk.radius) {
            pk.y = canvas.height - pk.radius;
            pk.vy *= -BOUNCE;
          }
        }

        // Check collision with ragdolls
        let consumed = false;
        for (const r of ragdolls) {
          for (const p of r.points) {
            if (Math.hypot(p.x - pk.x, p.y - pk.y) < pk.radius + p.radius + 6) {
              if (pk.type === 'medkit' && r.hp < r.maxHp) {
                healRagdoll(r, 50);
                consumed = true;
              } else if (pk.type === 'bomb_box') {
                explode(pk.x, pk.y, 130, 24, 60);
                consumed = true;
              }
              break;
            }
          }
          if (consumed) break;
        }
        if (consumed) pickups.splice(i, 1);
      }

      // Update bombs
      for (let i = bombs.length - 1; i >= 0; i--) {
        const b = bombs[i];
        b.vy += gravityOn ? GRAVITY * 0.7 : 0;
        b.x += b.vx;
        b.y += b.vy;
        if (b.y > canvas.height - b.radius) {
          b.y = canvas.height - b.radius;
          b.vy *= -0.5;
          b.vx *= 0.8;
        }
        b.timer--;
        if (b.timer <= 0) {
          explode(b.x, b.y);
          bombs.splice(i, 1);
        }
      }

      // Update projectiles
      for (let i = projectiles.length - 1; i >= 0; i--) {
        const pr = projectiles[i];
        pr.x += pr.vx;
        pr.y += pr.vy;
        let hit = false;
        for (const r of ragdolls) {
          for (const p of r.points) {
            if (Math.hypot(p.x - pr.x, p.y - pr.y) < p.radius + 14) {
              const len = Math.hypot(pr.vx, pr.vy) || 1;
              p.applyImpulse((pr.vx / len) * pr.force, (pr.vy / len) * pr.force - 4);
              damageRagdoll(r, pr.damage);
              hit = true;
              break;
            }
          }
          if (hit) break;
        }
        if (hit || pr.x < 0 || pr.x > canvas.width || pr.y < 0 || pr.y > canvas.height) {
          spawnParticles(pr.x, pr.y, '#facc15', 5);
          projectiles.splice(i, 1);
        }
      }

      // Draw ragdolls + HP bars
      for (const r of ragdolls) {
        const dead = r.hp <= 0;
        for (const s of r.sticks) {
          if (s.color !== 'transparent') s.draw(dead);
        }

        // Head
        ctx.beginPath();
        ctx.arc(r.head.x, r.head.y, r.head.radius, 0, Math.PI * 2);
        ctx.fillStyle = r.hurtTimer > 0 ? '#fca5a5' : (dead ? '#94a3b8' : r.skin);
        ctx.fill();
        ctx.strokeStyle = '#0f172a';
        ctx.lineWidth = 2;
        ctx.stroke();

        // Eyes
        ctx.strokeStyle = '#0f172a';
        ctx.fillStyle = '#0f172a';
        if (dead) {
          for (const ox of [-5, 5]) {
            ctx.beginPath();
            ctx.moveTo(r.head.x + ox - 3, r.head.y - 5);
            ctx.lineTo(r.head.x + ox + 3, r.head.y + 1);
            ctx.moveTo(r.head.x + ox + 3, r.head.y - 5);
            ctx.lineTo(r.head.x + ox - 3, r.head.y + 1);
            ctx.stroke();
          }
        } else {
          ctx.beginPath();
          ctx.arc(r.head.x - 5, r.head.y - 3, 2, 0, Math.PI * 2);
          ctx.arc(r.head.x + 5, r.head.y - 3, 2, 0, Math.PI * 2);
          ctx.fill();
        }

        // Health bar
        const bw = 44, bh = 6;
        const bx = r.head.x - bw / 2;
        const by = r.head.y - 30;
        ctx.fillStyle = 'rgba(15, 23, 42, 0.8)';
        ctx.fillRect(bx, by, bw, bh);
        const ratio = r.hp / r.maxHp;
        ctx.fillStyle = ratio > 0.5 ? '#22c55e' : (ratio > 0.25 ? '#eab308' : '#ef4444');
        ctx.fillRect(bx, by, bw * ratio, bh);
      }

      // Draw pickups
      for (const pk of pickups) {
        ctx.fillStyle = pk.type === 'medkit' ? '#ffffff' : '#334155';
        ctx.fillRect(pk.x - pk.radius, pk.y - pk.radius, pk.radius * 2, pk.radius * 2);
        ctx.strokeStyle = pk.type === 'medkit' ? '#16a34a' : '#ef4444';
        ctx.lineWidth = 3;
        ctx.strokeRect(pk.x - pk.radius, pk.y - pk.radius, pk.radius * 2, pk.radius * 2);

        ctx.fillStyle = pk.type === 'medkit' ? '#16a34a' : '#f97316';
        ctx.font = 'bold 14px Arial';
        ctx.textAlign = 'center';
        ctx.textBaseline = 'middle';
        ctx.fillText(pk.type === 'medkit' ? '+' : '💣', pk.x, pk.y + 1);
      }

      // Draw bombs
      for (const b of bombs) {
        ctx.beginPath();
        ctx.arc(b.x, b.y, b.radius, 0, Math.PI * 2);
        ctx.fillStyle = b.timer % 16 < 8 ? '#ef4444' : '#0f172a';
        ctx.fill();
        ctx.strokeStyle = '#f97316';
        ctx.lineWidth = 2;
        ctx.stroke();
      }

      // Draw projectiles
      for (const pr of projectiles) {
        ctx.beginPath();
        ctx.arc(pr.x, pr.y, 5, 0, Math.PI * 2);
        ctx.fillStyle = '#fde047';
        ctx.fill();
      }

      // Shockwaves
      for (let i = shockwaves.length - 1; i >= 0; i--) {
        const sw = shockwaves[i];
        sw.radius += 9;
        sw.alpha -= 0.06;
        if (sw.alpha <= 0) {
          shockwaves.splice(i, 1);
          continue;
        }
        ctx.beginPath();
        ctx.arc(sw.x, sw.y, sw.radius, 0, Math.PI * 2);
        ctx.strokeStyle = `rgba(251, 146, 60, ${sw.alpha})`;
        ctx.lineWidth = 4;
        ctx.stroke();
      }

      // Particles
      for (let i = particles.length - 1; i >= 0; i--) {
        const pt = particles[i];
        pt.vy += 0.2;
        pt.x += pt.vx;
        pt.y += pt.vy;
        pt.life--;
        if (pt.life <= 0) {
          particles.splice(i, 1);
          continue;
        }
        ctx.fillStyle = pt.color;
        ctx.fillRect(pt.x, pt.y, pt.size, pt.size);
      }

      requestAnimationFrame(loop);
    }

    spawnRagdoll();
    loop();
  </script>
</body>
</html>
