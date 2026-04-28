<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Mario: Analog Edition</title>
    <style>
        body { margin: 0; overflow: hidden; background: #5c94fc; touch-action: none; font-family: 'Arial', sans-serif; }
        canvas { display: block; }
        
        /* Digital Analog Sticks */
        .joystick-container {
            position: absolute; bottom: 40px; width: 120px; height: 120px;
            background: rgba(255, 255, 255, 0.2); border-radius: 50%;
            display: flex; align-items: center; justify-content: center;
        }
        #leftJoystick { left: 40px; }
        #rightJoystick { right: 40px; }
        .stick {
            width: 50px; height: 50px; background: rgba(255, 255, 255, 0.6);
            border-radius: 50%; box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            pointer-events: none;
        }
    </style>
</head>
<body>

    <div id="leftJoystick" class="joystick-container"><div id="lStick" class="stick"></div></div>
    <div id="rightJoystick" class="joystick-container"><div id="rStick" class="stick"></div></div>

    <canvas id="game"></canvas>

<script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;

    // --- GAME STATE ---
    const world = { gravity: 0.6, floor: canvas.height - 80 };
    let frame = 0;

    const mario = {
        x: 100, y: 100, vx: 0, vy: 0,
        w: 32, h: 48, jumping: true, dir: 1
    };

    const entities = [
        { type: 'pipe', x: 400, y: world.floor - 80, w: 70, h: 80 },
        { type: 'plant', x: 420, y: world.floor - 80, w: 30, h: 40, offset: 0 },
        { type: 'turtle', x: 700, y: world.floor - 40, w: 40, h: 40, vx: -2 }
    ];

    // --- ANALOG LOGIC ---
    const input = { moveX: 0, jump: false };

    function setupJoystick(containerId, stickId, isJump) {
        const container = document.getElementById(containerId);
        const stick = document.getElementById(stickId);
        let active = false;

        const handleMove = (e) => {
            if (!active) return;
            const touch = e.touches[0];
            const rect = container.getBoundingClientRect();
            const centerX = rect.left + rect.width / 2;
            const centerY = rect.top + rect.height / 2;
            
            let dx = touch.clientX - centerX;
            let dy = touch.clientY - centerY;
            const dist = Math.min(60, Math.hypot(dx, dy));
            const angle = Math.atan2(dy, dx);

            stick.style.transform = `translate(${Math.cos(angle)*dist}px, ${Math.sin(angle)*dist}px)`;
            
            if (!isJump) input.moveX = (Math.cos(angle) * dist) / 60;
            else if (dy < -20) input.jump = true;
        };

        container.addEventListener('touchstart', (e) => { active = true; handleMove(e); });
        container.addEventListener('touchmove', handleMove);
        container.addEventListener('touchend', () => {
            active = false;
            stick.style.transform = `translate(0,0)`;
            if (!isJump) input.moveX = 0;
            else input.jump = false;
        });
    }

    setupJoystick('leftJoystick', 'lStick', false);
    setupJoystick('rightJoystick', 'rStick', true);

    // --- MAIN LOOP ---
    function update() {
        frame++;
        
        // Mario Physics
        mario.vx = input.moveX * 6;
        if (input.jump && !mario.jumping) {
            mario.vy = -14;
            mario.jumping = true;
        }
        
        mario.vy += world.gravity;
        mario.x += mario.vx;
        mario.y += mario.vy;

        if (mario.y > world.floor - mario.h) {
            mario.y = world.floor - mario.h;
            mario.vy = 0;
            mario.jumping = false;
        }

        // Entities AI
        entities.forEach(e => {
            if (e.type === 'turtle') {
                e.x += e.vx;
                if (e.x < 300 || e.x > 800) e.vx *= -1;
            }
            if (e.type === 'plant') {
                e.offset = Math.sin(frame * 0.05) * 40;
            }
        });

        draw();
        requestAnimationFrame(update);
    }

    function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        // Ground
        ctx.fillStyle = '#8b4513';
        ctx.fillRect(0, world.floor, canvas.width, 80);
        ctx.fillStyle = '#22b14c';
        ctx.fillRect(0, world.floor, canvas.width, 10);

        // Draw Entities
        entities.forEach(e => {
            if (e.type === 'pipe') {
                ctx.fillStyle = '#00a800';
                ctx.fillRect(e.x, e.y, e.w, e.h);
                ctx.strokeStyle = '#000'; ctx.strokeRect(e.x, e.y, e.w, e.h);
            }
            if (e.type === 'plant') {
                ctx.fillStyle = 'red';
                ctx.fillRect(e.x, e.y - 20 + e.offset, e.w, e.h);
                ctx.fillStyle = 'white'; // dots
                ctx.fillRect(e.x+5, e.y-10+e.offset, 5, 5);
            }
            if (e.type === 'turtle') {
                ctx.fillStyle = '#32cd32';
                ctx.fillRect(e.x, e.y, e.w, e.h);
                ctx.fillStyle = '#fff'; ctx.fillRect(e.x + (e.vx > 0 ? 30:0), e.y+5, 10, 10);
            }
        });

        // Draw Mario
        ctx.fillStyle = 'red';
        ctx.fillRect(mario.x, mario.y, mario.w, mario.h);
        ctx.fillStyle = '#ffdbac'; // Skin
        ctx.fillRect(mario.x + (mario.vx >= 0 ? 15 : 0), mario.y + 5, 15, 15);
        ctx.fillStyle = 'blue'; // Overalls
        ctx.fillRect(mario.x, mario.y + 30, mario.w, 18);

        // Screen wrap (so he doesn't get lost)
        if (mario.x > canvas.width) mario.x = -mario.w;
        if (mario.x < -mario.w) mario.x = canvas.width;
    }

    update();
</script>
</body>
</html>
