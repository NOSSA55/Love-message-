# Love-message-
For my princess 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For My Love 💕</title>
    <style>
        :root {
            --rose: #e8a0b4;
            --rose-dark: #d4859b;
            --cream: #fdf6f0;
            --soft-pink: #f9e4e9;
            --text: #5c3d4a;
            --gold: #c9a87c;
            --white: #fffaf7;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Georgia', 'Times New Roman', serif;
            background: var(--cream);
            color: var(--text);
            overflow-x: hidden;
            line-height: 1.7;
            cursor: default;
        }

        /* Floating Hearts Canvas */
        #hearts-canvas {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(255, 250, 247, 0.85);
            backdrop-filter: blur(12px);
            z-index: 1000;
            padding: 14px 0;
            box-shadow: 0 2px 30px rgba(200, 150, 150, 0.12);
            transition: all 0.3s ease;
        }

        nav .nav-inner {
            max-width: 800px;
            margin: 0 auto;
            display: flex;
            justify-content: center;
            gap: 28px;
            flex-wrap: wrap;
        }

        nav a {
            text-decoration: none;
            color: var(--text);
            font-size: 0.95rem;
            letter-spacing: 0.5px;
            transition: color 0.3s;
            position: relative;
            padding: 4px 0;
        }

        nav a::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 1.5px;
            background: var(--rose-dark);
            transition: width 0.3s ease;
        }

        nav a:hover::after,
        nav a.active::after {
            width: 100%;
        }

        nav a:hover {
            color: var(--rose-dark);
        }

        /* Sections */
        section {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 100px 24px 60px;
            text-align: center;
            position: relative;
        }

        .container {
            max-width: 650px;
            width: 100%;
        }

        /* Hero Section */
        #hero {
            background: linear-gradient(180deg, #fdf2f5 0%, #fdf6f0 40%, #fef9f5 100%);
            position: relative;
            overflow: hidden;
        }

        #hero .big-heart {
            font-size: 130px;
            animation: heartbeat 1.2s ease-in-out infinite;
            display: inline-block;
            filter: drop-shadow(0 10px 30px rgba(220, 140, 160, 0.35));
            cursor: pointer;
            user-select: none;
            transition: transform 0.15s;
        }

        #hero .big-heart:active {
            transform: scale(1.25);
        }

        @keyframes heartbeat {
            0%,
            100% {
                transform: scale(1);
            }
            14% {
                transform: scale(1.18);
            }
            28% {
                transform: scale(1);
            }
            42% {
                transform: scale(1.18);
            }
            56% {
                transform: scale(1);
            }
        }

        #hero h1 {
            font-size: 3rem;
            font-weight: normal;
            margin-top: 8px;
            letter-spacing: 1px;
            color: #4a2e3a;
            animation: fadeInUp 1.2s ease forwards;
            opacity: 0;
            animation-delay: 0.3s;
        }

        #hero .subtitle {
            font-size: 1.2rem;
            color: #8a6a75;
            margin-top: 8px;
            animation: fadeInUp 1.2s ease forwards;
            opacity: 0;
            animation-delay: 0.6s;
        }

        #hero .scroll-hint {
            margin-top: 40px;
            font-size: 2rem;
            animation: bounce 2s ease-in-out infinite;
            color: var(--rose-dark);
            opacity: 0.7;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes bounce {
            0%,
            100% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(16px);
            }
        }

        /* Section Headers */
        .section-title {
            font-size: 2.2rem;
            font-weight: normal;
            letter-spacing: 1px;
            margin-bottom: 30px;
            color: #4a2e3a;
            position: relative;
        }

        .section-title::after {
            content: '❤';
            display: block;
            font-size: 0.7rem;
            margin-top: 8px;
            letter-spacing: 0;
            animation: heartbeat 1.2s ease-in-out infinite;
            color: var(--rose-dark);
        }

        /* Gallery */
        #gallery {
            background: var(--white);
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 16px;
            margin-top: 20px;
        }

        .gallery-item {
            aspect-ratio: 1 / 1;
            border-radius: 18px;
            overflow: hidden;
            background: linear-gradient(135deg, #fbe7ec, #f5d6df, #eed5dc);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 3.5rem;
            cursor: pointer;
            transition: transform 0.35s ease, box-shadow 0.35s ease;
            position: relative;
            box-shadow: 0 6px 24px rgba(180, 130, 140, 0.2);
        }

        .gallery-item:hover {
            transform: translateY(-8px) scale(1.04);
            box-shadow: 0 16px 40px rgba(180, 130, 140, 0.35);
        }

        .gallery-item .caption-hint {
            position: absolute;
            bottom: 10px;
            font-size: 0.75rem;
            background: rgba(255, 255, 255, 0.8);
            padding: 3px 12px;
            border-radius: 20px;
            opacity: 0;
            transition: opacity 0.3s;
            pointer-events: none;
        }

        .gallery-item:hover .caption-hint {
            opacity: 1;
        }

        /* Lightbox */
        .lightbox {
            position: fixed;
            inset: 0;
            background: rgba(40, 15, 20, 0.9);
            z-index: 10000;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.4s ease;
        }

        .lightbox.active {
            opacity: 1;
            pointer-events: all;
        }

        .lightbox-content {
            background: var(--white);
            border-radius: 24px;
            padding: 30px 30px 20px;
            text-align: center;
            max-width: 420px;
            width: 90%;
            position: relative;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.4);
            animation: popIn 0.4s ease;
        }

        @keyframes popIn {
            from {
                transform: scale(0.8);
                opacity: 0;
            }
            to {
                transform: scale(1);
                opacity: 1;
            }
        }

        .lightbox-emoji {
            font-size: 6rem;
            display: block;
            margin-bottom: 8px;
        }

        .lightbox-close {
            position: absolute;
            top: 12px;
            right: 18px;
            font-size: 1.6rem;
            cursor: pointer;
            background: none;
            border: none;
            color: #999;
            transition: color 0.3s;
        }
        .lightbox-close:hover {
            color: #333;
        }

        /* Love Notes */
        #notes {
            background: linear-gradient(180deg, #fef9f5 0%, #fdf2f5 100%);
        }

        .note-cards {
            display: flex;
            flex-direction: column;
            gap: 16px;
            margin-top: 10px;
        }

        .note-card {
            background: var(--white);
            border-radius: 20px;
            padding: 22px 24px;
            box-shadow: 0 4px 20px rgba(180, 140, 150, 0.13);
            text-align: left;
            border-left: 4px solid var(--rose);
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: default;
        }

        .note-card:hover {
            transform: translateX(6px);
            box-shadow: 0 8px 30px rgba(180, 140, 150, 0.22);
        }

        .note-card .note-icon {
            font-size: 1.6rem;
            margin-bottom: 6px;
        }

        .note-card p {
            font-style: italic;
            color: #5c3d4a;
        }

        /* Timeline */
        #timeline {
            background: var(--white);
        }

        .timeline-list {
            list-style: none;
            position: relative;
            padding-left: 30px;
            border-left: 2px dashed var(--rose);
            text-align: left;
            margin-top: 16px;
        }

        .timeline-list li {
            margin-bottom: 28px;
            position: relative;
            padding-left: 18px;
            transition: transform 0.3s;
        }

        .timeline-list li:hover {
            transform: translateX(6px);
        }

        .timeline-list li::before {
            content: '';
            position: absolute;
            left: -37px;
            top: 6px;
            width: 12px;
            height: 12px;
            background: var(--rose-dark);
            border-radius: 50%;
            box-shadow: 0 0 0 6px rgba(232, 160, 180, 0.25);
        }

        .timeline-list .date {
            font-size: 0.8rem;
            color: var(--rose-dark);
            font-weight: bold;
            letter-spacing: 0.5px;
        }

        /* Countdown */
        #countdown {
            background: linear-gradient(180deg, #fdf2f5 0%, #fdf6f0 100%);
        }

        .countdown-box {
            display: flex;
            gap: 20px;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 10px;
        }

        .countdown-unit {
            background: var(--white);
            border-radius: 20px;
            padding: 20px 18px;
            min-width: 80px;
            box-shadow: 0 6px 24px rgba(180, 140, 150, 0.15);
            transition: transform 0.3s;
        }

        .countdown-unit:hover {
            transform: translateY(-5px);
        }

        .countdown-unit .number {
            font-size: 2.6rem;
            font-weight: bold;
            color: var(--rose-dark);
            display: block;
            line-height: 1;
        }

        .countdown-unit .label {
            font-size: 0.8rem;
            color: #8a6a75;
            margin-top: 4px;
            letter-spacing: 0.5px;
        }

        /* Footer */
        footer {
            text-align: center;
            padding: 30px;
            font-size: 0.85rem;
            color: #b0979f;
            background: var(--cream);
        }

        /* Responsive */
        @media (max-width: 500px) {
            #hero h1 {
                font-size: 2rem;
            }
            .section-title {
                font-size: 1.6rem;
            }
            nav .nav-inner {
                gap: 14px;
                font-size: 0.8rem;
            }
            nav a {
                font-size: 0.8rem;
            }
            .gallery-grid {
                grid-template-columns: repeat(2, 1fr);
                gap: 10px;
            }
            .countdown-box {
                gap: 10px;
            }
            .countdown-unit {
                min-width: 60px;
                padding: 14px 10px;
            }
            .countdown-unit .number {
                font-size: 1.8rem;
            }
        }

        /* Secret kiss counter */
        .kiss-counter {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--white);
            border-radius: 50px;
            padding: 10px 18px;
            font-size: 0.85rem;
            box-shadow: 0 4px 16px rgba(180, 140, 150, 0.25);
            z-index: 9998;
            cursor: pointer;
            transition: transform 0.2s;
            user-select: none;
        }
        .kiss-counter:hover {
            transform: scale(1.06);
        }
        .kiss-counter:active {
            transform: scale(0.94);
        }
    </style>
</head>
<body>

    <!-- Floating Hearts -->
    <canvas id="hearts-canvas"></canvas>

    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-inner">
            <a href="#hero">Home</a>
            <a href="#gallery">Us</a>
            <a href="#notes">Notes</a>
            <a href="#timeline">Timeline</a>
            <a href="#countdown">Countdown</a>
        </div>
    </nav>

    <!-- Kiss Counter -->
    <div class="kiss-counter" id="kissCounter" title="Click to send a kiss! 💋">
        💋 Kisses sent: <span id="kissCount">0</span>
    </div>

    <!-- Hero Section -->
    <section id="hero">
        <div class="container">
            <span class="big-heart" id="bigHeart" title="Click me! 💕">💖</span>
            <h1>To My Everything</h1>
            <p class="subtitle">Every moment with you is a beautiful dream I never want to wake up from.</p>
            <div class="scroll-hint">↓</div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <div class="container">
            <h2 class="section-title">Our Beautiful Memories</h2>
            <p style="margin-bottom:6px;color:#8a6a75;">Click any photo to see the memory ✨</p>
            <div class="gallery-grid">
                <div class="gallery-item" data-memory="The day we first met — my heart knew you were special." data-emoji="👋✨">
                    📸<span class="caption-hint">First Meet</span>
                </div>
                <div class="gallery-item" data-memory="Our first date — I was so nervous but so happy." data-emoji="🌹💫">
                    📸<span class="caption-hint">First Date</span>
                </div>
                <div class="gallery-item" data-memory="That road trip where we sang terribly off-key for hours." data-emoji="🚗🎶">
                    📸<span class="caption-hint">Road Trip</span>
                </div>
                <div class="gallery-item" data-memory="Lazy Sunday mornings with you — my favorite place in the world." data-emoji="☀️🛏️">
                    📸<span class="caption-hint">Lazy Days</span>
                </div>
                <div class="gallery-item" data-memory="The sunset we watched together — I wished time would freeze." data-emoji="🌅💛">
                    📸<span class="caption-hint">Sunsets</span>
                </div>
                <div class="gallery-item" data-memory="Dancing in the kitchen at midnight — just us against the world." data-emoji="💃🕺">
                    📸<span class="caption-hint">Kitchen Dance</span>
                </div>
            </div>
            <p style="margin-top:16px;font-size:0.85rem;color:#b0979f;">💡 Replace these with your real photos!</p>
        </div>
    </section>

    <!-- Lightbox -->
    <div class="lightbox" id="lightbox">
        <div class="lightbox-content">
            <button class="lightbox-close" id="lightboxClose">&times;</button>
            <span class="lightbox-emoji" id="lightboxEmoji">💖</span>
            <p id="lightboxText" style="font-style:italic;color:#5c3d4a;"></p>
        </div>
    </div>

    <!-- Love Notes Section -->
    <section id="notes">
        <div class="container">
            <h2 class="section-title">Reasons I Love You</h2>
            <div class="note-cards">
                <div class="note-card">
                    <span class="note-icon">💫</span>
                    <p>Because the way you laugh makes the whole world brighter — it's my favorite sound.</p>
                </div>
                <div class="note-card">
                    <span class="note-icon">🫶</span>
                    <p>Because you see the best in me even when I can't see it myself.</p>
                </div>
                <div class="note-card">
                    <span class="note-icon">🌸</span>
                    <p>Because your kindness radiates in everything you do, making everyone around you feel special.</p>
                </div>
                <div class="note-card">
                    <span class="note-icon">🔥</span>
                    <p>Because with you, even the most ordinary moments become extraordinary adventures.</p>
                </div>
                <div class="note-card">
                    <span class="note-icon">💕</span>
                    <p>Because you are my home — wherever you are is where I belong.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Timeline Section -->
    <section id="timeline">
        <div class="container">
            <h2 class="section-title">Our Journey Together</h2>
            <ul class="timeline-list">
                <li>
                    <span class="date">✨ THE BEGINNING</span>
                    <p>The day our paths crossed — I had no idea my life was about to change forever.</p>
                </li>
                <li>
                    <span class="date">💘 FIRST "I LOVE YOU"</span>
                    <p>When those three words first left my lips, I knew they belonged only to you.</p>
                </li>
                <li>
                    <span class="date">🌍 OUR BIG ADVENTURE</span>
                    <p>That unforgettable trip where we created stories we'll tell for a lifetime.</p>
                </li>
                <li>
                    <span class="date">🏡 BUILDING OUR WORLD</span>
                    <p>Every small moment, every shared dream — we're building something beautiful.</p>
                </li>
                <li>
                    <span class="date">♾️ FOREVER & ALWAYS</span>
                    <p>And this is just the beginning of our forever. I can't wait for all that's to come.</p>
                </li>
            </ul>
        </div>
    </section>

    <!-- Countdown Section -->
    <section id="countdown">
        <div class="container">
            <h2 class="section-title">Counting Down to Our Next Chapter</h2>
            <p style="color:#8a6a75;margin-bottom:20px;">Something special is coming... 💝</p>
            <div class="countdown-box" id="countdownBox">
                <div class="countdown-unit">
                    <span class="number" id="cd-days">00</span>
                    <span class="label">Days</span>
                </div>
                <div class="countdown-unit">
                    <span class="number" id="cd-hours">00</span>
                    <span class="label">Hours</span>
                </div>
                <div class="countdown-unit">
                    <span class="number" id="cd-mins">00</span>
                    <span class="label">Minutes</span>
                </div>
                <div class="countdown-unit">
                    <span class="number" id="cd-secs">00</span>
                    <span class="label">Seconds</span>
                </div>
            </div>
            <p style="margin-top:18px;font-size:0.85rem;color:#b0979f;">Set this to your anniversary, a surprise date, or any special day!</p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>Made with all my heart, just for you. 💖</p>
        <p style="font-size:0.75rem;margin-top:4px;">Forever yours — [Your Name]</p>
    </footer>

    <script>
        // ============ FLOATING HEARTS ============
        const canvas = document.getElementById('hearts-canvas');
        const ctx = canvas.getContext('2d');
        let hearts = [];
        const maxHearts = 35;

        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);

        function createHeart() {
            return {
                x: Math.random() * canvas.width,
                y: canvas.height + 40,
                size: Math.random() * 22 + 10,
                speed: Math.random() * 1.8 + 0.6,
                opacity: Math.random() * 0.6 + 0.3,
                drift: (Math.random() - 0.5) * 0.7,
                wobbleAmp: Math.random() * 1.5 + 0.5,
                wobbleSpeed: Math.random() * 0.03 + 0.01,
                wobbleOffset: Math.random() * Math.PI * 2,
                hue: Math.random() * 30 + 340, // pink-red range
            };
        }

        function drawHeart(h) {
            ctx.save();
            ctx.globalAlpha = h.opacity;
            ctx.fillStyle = `hsl(${h.hue}, 70%, 68%)`;
            ctx.font = `${h.size}px serif`;
            ctx.fillText('❤', h.x, h.y);
            ctx.restore();
        }

        function animateHearts() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            if (hearts.length < maxHearts && Math.random() < 0.35) {
                hearts.push(createHeart());
            }

            hearts = hearts.filter(h => h.y > -60 && h.opacity > 0.02);

            hearts.forEach(h => {
                h.y -= h.speed;
                h.x += Math.sin(h.wobbleOffset + h.y * h.wobbleSpeed) * h.wobbleAmp + h.drift;
                h.opacity -= 0.00018;
                h.size *= 0.9997;
                drawHeart(h);
            });

            requestAnimationFrame(animateHearts);
        }
        animateHearts();

        // Burst hearts on big heart click
        const bigHeart = document.getElementById('bigHeart');
        bigHeart.addEventListener('click', () => {
            const rect = bigHeart.getBoundingClientRect();
            const cx = rect.left + rect.width / 2;
            const cy = rect.top + rect.height / 2;
            for (let i = 0; i < 22; i++) {
                const angle = (Math.PI * 2 * i) / 22 + Math.random() * 0.4;
                const dist = Math.random() * 140 + 50;
                hearts.push({
                    x: cx,
                    y: cy,
                    size: Math.random() * 20 + 14,
                    speed: Math.random() * 2.5 + 1.2,
                    opacity: 0.9,
                    drift: Math.cos(angle) * 3,
                    wobbleAmp: Math.sin(angle) * 3,
                    wobbleSpeed: 0.02,
                    wobbleOffset: Math.random() * Math.PI * 2,
                    hue: Math.random() * 30 + 340,
                });
            }
        });

        // ============ GALLERY LIGHTBOX ============
        const lightbox = document.getElementById('lightbox');
        const lightboxEmoji = document.getElementById('lightboxEmoji');
        const lightboxText = document.getElementById('lightboxText');
        const lightboxClose = document.getElementById('lightboxClose');
        const galleryItems = document.querySelectorAll('.gallery-item');

        galleryItems.forEach(item => {
            item.addEventListener('click', () => {
                const memory = item.getAttribute('data-memory');
                const emoji = item.getAttribute('data-emoji') || '💖';
                lightboxEmoji.textContent = emoji;
                lightboxText.textContent = memory;
                lightbox.classList.add('active');
            });
        });

        lightboxClose.addEventListener('click', () => {
            lightbox.classList.remove('active');
        });
        lightbox.addEventListener('click', (e) => {
            if (e.target === lightbox) lightbox.classList.remove('active');
        });
        document.addEventListener('keydown', (e) => {
            if (e.key === 'Escape') lightbox.classList.remove('active');
        });

        // ============ KISS COUNTER ============
        let kissCount = parseInt(localStorage.getItem('kissCount') || '0');
        const kissCountEl = document.getElementById('kissCount');
        const kissCounter = document.getElementById('kissCounter');
        kissCountEl.textContent = kissCount;

        kissCounter.addEventListener('click', () => {
            kissCount++;
            kissCountEl.textContent = kissCount;
            localStorage.setItem('kissCount', kissCount);
            // mini burst
            const rect2 = kissCounter.getBoundingClientRect();
            const cx2 = rect2.left + rect2.width / 2;
            const cy2 = rect2.top;
            for (let i = 0; i < 10; i++) {
                hearts.push({
                    x: cx2 + (Math.random() - 0.5) * 80,
                    y: cy2,
                    size: Math.random() * 16 + 8,
                    speed: Math.random() * 2 + 1.5,
                    opacity: 0.8,
                    drift: (Math.random() - 0.5) * 2,
                    wobbleAmp: Math.random() * 1,
                    wobbleSpeed: 0.025,
                    wobbleOffset: Math.random() * Math.PI * 2,
                    hue: 0,
                });
            }
        });

        // ============ COUNTDOWN TIMER ============
        // 🎯 SET YOUR TARGET DATE HERE:
        // Format: new Date(year, month-1, day, hour, minute, second)
        const targetDate = new Date(2027, 1, 14, 0, 0, 0); // Feb 14, 2027 — Valentine's Day
        // Change this to your anniversary or a special upcoming date!

        function updateCountdown() {
            const now = new Date();
            let diff = targetDate - now;
            if (diff < 0) diff = 0;
            const days = Math.floor(diff / (1000 * 60 * 60 * 24));
            const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
            const mins = Math.floor((diff / (1000 * 60)) % 60);
            const secs = Math.floor((diff / 1000) % 60);
            document.getElementById('cd-days').textContent = String(days).padStart(2, '0');
            document.getElementById('cd-hours').textContent = String(hours).padStart(2, '0');
            document.getElementById('cd-mins').textContent = String(mins).padStart(2, '0');
            document.getElementById('cd-secs').textContent = String(secs).padStart(2, '0');
        }
        updateCountdown();
        setInterval(updateCountdown, 1000);

        // ============ NAV ACTIVE STATE ============
        const navLinks = document.querySelectorAll('nav a');
        const sections = document.querySelectorAll('section');
        window.addEventListener('scroll', () => {
            let current = 'hero';
            sections.forEach(sec => {
                const top = sec.offsetTop - 120;
                if (window.scrollY >= top) {
                    current = sec.getAttribute('id');
                }
            });
            navLinks.forEach(link => {
                link.classList.remove('active');
                if (link.getAttribute('href') === '#' + current) {
                    link.classList.add('active');
                }
            });
        });

        console.log('💖 Welcome! This website was made with love.');
        console.log('💡 Tip: Replace the placeholder photo cards in #gallery with real <img> tags!');
        console.log('🎯 Tip: Change targetDate in the script to your special date!');
        console.log('💋 Tip: The kiss counter persists in your browser — cute, right?');
    </script>
</body>
</html>
