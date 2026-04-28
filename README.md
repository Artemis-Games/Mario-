<!DOCTYPE html>
<html>
<head>
    <title>Mario Analog Clone</title>
    <style>
        body { background: #5c94fc; margin: 0; overflow: hidden; display: flex; justify-content: center; align-items: center; height: 100vh; font-family: monospace; }
        canvas { background: #5c94fc; border: 4px solid #000; box-shadow: 0 0 20px rgba(0,0,0,0.5); }
        #msg { position: absolute; top: 10px; color: white; text-shadow: 2px 2px #000; }
    </style>
</head>
<body>
    <div id="msg">Connect Gamepad and Move Analog Stick! (Arrows for keyboard)</div>
    <canvas id="gameCanvas"></canvas>

<script>
const canvas = document.getElementById('gameCanvas');
const ctx = canvas.getContext('2d');
canvas.width = 800;
canvas.height = 400;

const TILE_SIZE = 40;
const GRAVITY = 0.5;
const FRICTION = 0.8;
const DEADZONE = 0.2;

let player = {
    x: 100, y: 300,
    width: 32, height: 32,
    vx: 0, vy: 0,
    jumping: false,
    speed: 0.8,
    jumpForce: 12
};

let platforms = [
    { x: 0, y: 360, w: 2000, h: 40 }, // Ground
    { x: 300, y: 240, w: 120, h: 40 },
    { x: 500, y: 160, w: 120, h: 40 },
    { x: 700, y: 240, w: 120, h: 40 }
];

let keys = {};
window.addEventListener('keydown', e => keys[e.code] = true);
window.addEventListener('keyup', e => keys[e.code] = false);

function getGamepadInput() {
    const gamepads = navigator.getGamepads();
    if (!gamepads[0]) return { x: 0, jump: false };
    
    const gp = gamepads[0];
    let xAxis = gp.axes[0]; // Left stick horizontal
    if (Math.abs(xAxis) < DEADZONE) xAxis = 0;
    
    return {
        x: xAxis,
        jump: gp.buttons[0].pressed // 'A' Button
    };
}

function update() {
    const gp = getGamepadInput();
    
    // Horizontal Movement
    if (keys['ArrowRight'] || gp.x > 0) player.vx += player.speed * (gp.x || 1);
    if (keys['ArrowLeft'] || gp.x < 0) player.vx -= player.speed * (Math.abs(gp.x) || 1);
    
    // Jump
    if ((keys['ArrowUp'] || gp.jump) && !player.jumping) {
        player.vy = -player.jumpForce;
        player.jumping = true;
    }

    // Physics
    player.vy += GRAVITY;
    player.vx *= FRICTION;
    player.x += player.vx;
    player.y += player.vy;

    // Collision
    player.jumping = true;
    platforms.forEach(p => {
        if (player.x < p.x + p.w && player.x + player.width > p.x &&
            player.y < p.y + p.h && player.y + player.height > p.y) {
            
            // Basic floor collision
            if (player.vy > 0 && player.y + player.height - player.vy <= p.y) {
                player.y = p.y - player.height;
                player.vy = 0;
                player.jumping = false;
            }
        }
    });

    draw();
    requestAnimationFrame(update);
}

function draw() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    
    // Draw Level
    ctx.fillStyle = '#8b4513';
    platforms.forEach(p => ctx.fillRect(p.x, p.y, p.w, p.h));
    
    // Draw Mario
    ctx.fillStyle = '#ff0000';
    ctx.fillRect(player.x, player.y, player.width, player.height);
    
    // Eyes/Details
    ctx.fillStyle = 'white';
    ctx.fillRect(player.x + 20, player.y + 5, 8, 8);
}

update();
</script>
</body>
</html>
