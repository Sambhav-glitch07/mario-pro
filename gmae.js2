// game.js

// ==========================================
// PROCEDURAL AUDIO ENGINE (Web Audio API)
// ==========================================
class SoundManager {
    constructor() {
        this.ctx = null;
    }

    init() {
        if (!this.ctx) {
            this.ctx = new (window.AudioContext || window.webkitAudioContext)();
        }
    }

    playJump() {
        if (!this.ctx) return;
        let osc = this.ctx.createOscillator();
        let gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = 'triangle';
        osc.frequency.setValueAtTime(150, this.ctx.currentTime);
        osc.frequency.exponentialRampToValueAtTime(600, this.ctx.currentTime + 0.15);

        gain.gain.setValueAtTime(0.3, this.ctx.currentTime);
        gain.gain.linearRampToValueAtTime(0, this.ctx.currentTime + 0.15);

        osc.start();
        osc.stop(this.ctx.currentTime + 0.15);
    }

    playCoin() {
        if (!this.ctx) return;
        let osc = this.ctx.createOscillator();
        let gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = 'sine';
        let now = this.ctx.currentTime;
        osc.frequency.setValueAtTime(987.77, now); // B5
        osc.frequency.setValueAtTime(1318.51, now + 0.08); // E6

        gain.gain.setValueAtTime(0.2, now);
        gain.gain.linearRampToValueAtTime(0, now + 0.3);

        osc.start();
        osc.stop(now + 0.3);
    }

    playStomp() {
        if (!this.ctx) return;
        let osc = this.ctx.createOscillator();
        let gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = 'sawtooth';
        let now = this.ctx.currentTime;
        osc.frequency.setValueAtTime(120, now);
        osc.frequency.linearRampToValueAtTime(40, now + 0.1);

        gain.gain.setValueAtTime(0.3, now);
        gain.gain.linearRampToValueAtTime(0, now + 0.1);

        osc.start();
        osc.stop(now + 0.1);
    }

    playDamage() {
        if (!this.ctx) return;
        let osc = this.ctx.createOscillator();
        let gain = this.ctx.createGain();
        osc.connect(gain);
        gain.connect(this.ctx.destination);

        osc.type = 'sawtooth';
        let now = this.ctx.currentTime;
        osc.frequency.setValueAtTime(300, now);
        osc.frequency.linearRampToValueAtTime(60, now + 0.3);

        gain.gain.setValueAtTime(0.4, now);
        gain.gain.linearRampToValueAtTime(0, now + 0.3);

        osc.start();
        osc.stop(now + 0.3);
    }

    playWin() {
        if (!this.ctx) return;
        let now = this.ctx.currentTime;
        let notes = [523.25, 659.25, 783.99, 1046.50]; // C5, E5, G5, C6
        notes.forEach((freq, index) => {
            let osc = this.ctx.createOscillator();
            let gain = this.ctx.createGain();
            osc.connect(gain);
            gain.connect(this.ctx.destination);
            osc.type = 'square';
            osc.frequency.setValueAtTime(freq, now + index * 0.1);
            gain.gain.setValueAtTime(0.15, now + index * 0.1);
            gain.gain.linearRampToValueAtTime(0, now + index * 0.1 + 0.2);
            osc.start(now + index * 0.1);
            osc.stop(now + index * 0.1 + 0.2);
        });
    }
}

const soundManager = new SoundManager();

// ==========================================
// INPUT CONTROLLER SYSTEM
// ==========================================
class InputController {
    constructor() {
        this.keys = {};
        this.touchMovement = 0; // -1 Left, 0 None, 1 Right
        this.touchJump = false;

        window.addEventListener('keydown', e => {
            this.keys[e.key] = true;
            this.keys[e.code] = true;
            if(e.key.toLowerCase() === 'p' && window.gameEngine) {
                window.gameEngine.togglePause();
            }
        });
        window.addEventListener('keyup', e => {
            this.keys[e.key] = false;
            this.keys[e.code] = false;
        });

        this.initTouch();
    }

    initTouch() {
        const setupBtn = (id, startAction, endAction) => {
            const btn = document.getElementById(id);
            if(!btn) return;
            btn.addEventListener('touchstart', (e) => { e.preventDefault(); soundManager.init(); startAction(); });
            btn.addEventListener('touchend', (e) => { e.preventDefault(); endAction(); });
        };

        setupBtn('btn-left', () => this.touchMovement = -1, () => this.touchMovement = (this.touchMovement === -1 ? 0 : this.touchMovement));
        setupBtn('btn-right', () => this.touchMovement = 1, () => this.touchMovement = (this.touchMovement === 1 ? 0 : this.touchMovement));
        setupBtn('btn-jump', () => this.touchJump = true, () => this.touchJump = false);
    }

    isLeft() { return this.keys['ArrowLeft'] || this.keys['KeyA'] || this.touchMovement === -1; }
    isRight() { return this.keys['ArrowRight'] || this.keys['KeyD'] || this.touchMovement === 1; }
    isJump() { return this.keys['Space'] || this.keys['ArrowUp'] || this.keys['KeyW'] || this.touchJump; }
}

// ==========================================
// CAMERA MODULE
// ==========================================
class Camera {
    constructor(width, height) {
        this.x = 0;
        this.y = 0;
        this.width = width;
        this.height = height;
        this.shakeTimer = 0;
        this.shakeIntensity = 0;
    }

    update(target, maxLevelWidth) {
        // Center player smoothly
        let targetX = target.x - this.width / 3;
        this.x += (targetX - this.x) * 0.1;

        // Constraints
        if (this.x < 0) this.x = 0;
        if (this.x > maxLevelWidth - this.width) this.x = maxLevelWidth - this.width;

        // Apply screen shake
        if (this.shakeTimer > 0) {
            this.x += (Math.random() - 0.5) * this.shakeIntensity;
            this.y += (Math.random() - 0.5) * this.shakeIntensity;
            this.shakeTimer--;
        } else {
            this.y = 0;
        }
    }

    shake(duration, intensity) {
        this.shakeTimer = duration;
        this.shakeIntensity = intensity;
    }
}

// ==========================================
// PARTICLE ENGINE SYSTEM
// ==========================================
class ParticleSystem {
    constructor() {
        this.particles = [];
    }

    spawn(x, y, color, count = 8) {
        for (let i = 0; i < count; i++) {
            this.particles.push({
                x: x,
                y: y,
                vx: (Math.random() - 0.5) * 6,
                vy: (Math.random() - 0.5) * 6 - 2,
                radius: Math.random() * 3 + 2,
                color: color,
                alpha: 1,
                decay: Math.random() * 0.03 + 0.02
            });
        }
    }

    update() {
        for (let i = this.particles.length - 1; i >= 0; i--) {
            let p = this.particles[i];
            p.x += p.vx;
            p.y += p.vy;
            p.vy += 0.1; // gravity
            p.alpha -= p.decay;
            if (p.alpha <= 0) {
                this.particles.splice(i, 1);
            }
        }
    }

    draw(ctx, camera) {
        ctx.save();
        for (let p of this.particles) {
            ctx.globalAlpha = p.alpha;
            ctx.fillStyle = p.color;
            ctx.beginPath();
            ctx.arc(p.x - camera.x, p.y - camera.y, p.radius, 0, Math.PI * 2);
            ctx.fill();
        }
        ctx.restore();
    }
}

// ==========================================
// GAME ENTITIES
// ==========================================
class Player {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.width = 24;
        this.height = 36;
        this.vx = 0;
        this.vy = 0;
        this.isGrounded = false;
        this.facingRight = true;
        this.animFrame = 0;
        this.invincibilityFrames = 0;
    }

    update(input, level) {
        const accel = 0.5;
        const friction = 0.85;
        const gravity = 0.6;
        const jumpForce = -12;

        // Apply Horizontal Input
        if (input.isLeft()) {
            this.vx -= accel;
            this.facingRight = false;
        } else if (input.isRight()) {
            this.vx += accel;
            this.facingRight = true;
        } else {
            this.vx *= friction;
        }

        // Max Speed Constraints
        if (this.vx > 4.5) this.vx = 4.5;
        if (this.vx < -4.5) this.vx = -4.5;

        // Gravity
        this.vy += gravity;
        if (this.vy > 12) this.vy = 12;

        // Jump Execution
        if (input.isJump() && this.isGrounded) {
            this.vy = jumpForce;
            this.isGrounded = false;
            soundManager.playJump();
        }

        // Processing movement and environment intersections
        this.x += this.vx;
        level.resolveCollisions(this, false);

        this.y += this.vy;
        this.isGrounded = false;
        level.resolveCollisions(this, true);

        // Update Animations
        if (Math.abs(this.vx) > 0.2 && this.isGrounded) {
            this.animFrame += 0.15;
        } else {
            this.animFrame = 0;
        }

        if (this.invincibilityFrames > 0) {
            this.invincibilityFrames--;
        }
    }

    draw(ctx, camera) {
        if (this.invincibilityFrames % 4 > 2) return; // Flash effect

        ctx.save();
        ctx.translate(this.x - camera.x + this.width / 2, this.y - camera.y + this.height / 2);
        if (!this.facingRight) ctx.scale(-1, 1);

        // Render Red Cap & Overall Costume natively via shapes
        let walkOffset = Math.sin(this.animFrame) * 3;

        // Legs/Shoes
        ctx.fillStyle = '#944400';
        ctx.fillRect(-10, 10 + (walkOffset > 0 ? -2 : 0), 8, 8);
        ctx.fillRect(2, 10 + (walkOffset < 0 ? -2 : 0), 8, 8);

        // Torso / Overalls
        ctx.fillStyle = '#0024f8';
        ctx.fillRect(-10, -4, 20, 15);
        ctx.fillStyle = '#f83800'; // Red shirt parts
        ctx.fillRect(-10, -4, 4, 10);
        ctx.fillRect(6, -4, 4, 10);

        // Head & Face
        ctx.fillStyle = '#f8b800'; // Skin tone
        ctx.fillRect(-7, -14, 14, 10);
        ctx.fillStyle = '#944400'; // Mustache/Eyes
        ctx.fillRect(2, -10, 4, 2);

        // Red Hat
        ctx.fillStyle = '#f83800';
        ctx.fillRect(-9, -17, 16, 4);
        ctx.fillRect(-5, -19, 11, 3);

        ctx.restore();
    }
}

class Enemy {
    constructor(x, y, type = 'patrol') {
        this.x = x;
        this.y = y;
        this.width = 30;
        this.height = 30;
        this.vx = -1.2;
        this.vy = 0;
        this.type = type;
        this.isDead = false;
        this.deathTimer = 0;
    }

    update(level) {
        if (this.isDead) {
            this.deathTimer++;
            return;
        }

        this.vy += 0.6; // Gravity
        this.x += this.vx;

        // Simple edge / wall reversal
        let wallCollided = level.resolveCollisions(this, false);
        if (wallCollided) {
            this.vx *= -1;
        }

        this.y += this.vy;
        level.resolveCollisions(this, true);

        // Patrol perimeter check based on platform edge detection
        let checkX = this.vx > 0 ? this.x + this.width : this.x;
        let tileBelow = level.getTileAt(checkX, this.y + this.height + 2);
        if (tileBelow === 0) {
            this.vx *= -1;
        }
    }

    draw(ctx, camera) {
        ctx.save();
        if (this.isDead) {
            // Squished look
            ctx.fillStyle = '#bd6a00';
            ctx.fillRect(this.x - camera.x, this.y - camera.y + 20, this.width, 10);
        } else {
            // Native block-monster render
            ctx.fillStyle = '#d82800';
            ctx.fillRect(this.x - camera.x, this.y - camera.y, this.width, this.height);
            // Angry Eyes
            ctx.fillStyle = '#fff';
            ctx.fillRect(this.x - camera.x + 4, this.y - camera.y + 6, 6, 6);
            ctx.fillRect(this.x - camera.x + 18, this.y - camera.y + 6, 6, 6);
            ctx.fillStyle = '#000';
            ctx.fillRect(this.x - camera.x + 6, this.y - camera.y + 8, 3, 4);
            ctx.fillRect(this.x - camera.x + 18, this.y - camera.y + 8, 3, 4);
        }
        ctx.restore();
    }
}

class MovingPlatform {
    constructor(x, y, rangeX) {
        this.startX = x;
        this.x = x;
        this.y = y;
        this.width = 64;
        this.height = 16;
        this.rangeX = rangeX;
        this.vx = 1.5;
    }

    update() {
        this.x += this.vx;
        if (Math.abs(this.x - this.startX) > this.rangeX) {
            this.vx *= -1;
        }
    }

    draw(ctx, camera) {
        ctx.fillStyle = '#c84c0c';
        ctx.fillRect(this.x - camera.x, this.y - camera.y, this.width, this.height);
        ctx.strokeStyle = '#fff';
        ctx.strokeRect(this.x - camera.x, this.y - camera.y, this.width, this.height);
    }
}

class Coin {
    constructor(x, y) {
        this.x = x;
        this.y = y;
        this.width = 16;
        this.height = 20;
        this.pulse = 0;
    }

    update() {
        this.pulse += 0.1;
    }

    draw(ctx, camera) {
        ctx.save();
        let scaleX = Math.abs(Math.sin(this.pulse));
        ctx.translate(this.x - camera.x + this.width / 2, this.y - camera.y + this.height / 2);
        ctx.scale(scaleX, 1);
        ctx