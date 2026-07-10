/* ============================================================
   CartoonVerse — CSS Art Festival Entry
   Every character hand-drawn with pure HTML & CSS
   ============================================================ */

/* ============================================================
   1. CSS VARIABLES & RESET
   ============================================================ */
:root {
  /* Color ramps */
  --primary: #6c5ce7;
  --primary-light: #a29bfe;
  --primary-dark: #4834d4;
  --secondary: #00cec9;
  --accent: #fd79a8;
  --success: #00b894;
  --warning: #fdcb6e;
  --error: #e17055;

  /* Neutrals */
  --neutral-900: #0a0a0f;
  --neutral-800: #1a1a2e;
  --neutral-700: #2d2d44;
  --neutral-600: #4a4a68;
  --neutral-500: #6b6b8a;
  --neutral-400: #9a9ab8;
  --neutral-300: #c8c8e0;
  --neutral-200: #e0e0f0;
  --neutral-100: #f0f0f8;
  --white: #ffffff;

  /* Glass */
  --glass-bg: rgba(255, 255, 255, 0.12);
  --glass-border: rgba(255, 255, 255, 0.25);
  --glass-blur: blur(16px);

  /* Shadows */
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.1);
  --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.15);
  --shadow-lg: 0 16px 48px rgba(0, 0, 0, 0.2);
  --shadow-glow: 0 0 40px rgba(108, 92, 231, 0.4);

  /* Spacing (8px system) */
  --sp-1: 8px;
  --sp-2: 16px;
  --sp-3: 24px;
  --sp-4: 32px;
  --sp-5: 40px;
  --sp-6: 48px;
  --sp-7: 56px;
  --sp-8: 64px;
  --sp-9: 80px;
  --sp-10: 96px;

  /* Typography */
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", system-ui, sans-serif;
  --font-mono: "SF Mono", "Fira Code", "Cascadia Code", monospace;

  /* Transitions */
  --ease: cubic-bezier(0.4, 0, 0.2, 1);
  --ease-bounce: cubic-bezier(0.34, 1.56, 0.64, 1);
  --t-fast: 0.2s;
  --t-med: 0.4s;
  --t-slow: 0.6s;

  /* Layout */
  --nav-h: 70px;
  --max-w: 1200px;
  --radius: 20px;
  --radius-sm: 12px;
  --radius-lg: 32px;
}

*, *::before, *::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
  scroll-padding-top: var(--nav-h);
}

body {
  font-family: var(--font-sans);
  background: var(--neutral-900);
  color: var(--neutral-100);
  line-height: 1.5;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

a { text-decoration: none; color: inherit; }
ul { list-style: none; }
code {
  font-family: var(--font-mono);
  background: rgba(108, 92, 231, 0.2);
  padding: 2px 8px;
  border-radius: 6px;
  font-size: 0.9em;
  color: var(--primary-light);
}

/* ============================================================
   2. NAVIGATION
   ============================================================ */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: var(--nav-h);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--sp-4);
  z-index: 1000;
  background: rgba(10, 10, 20, 0.55);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  border-bottom: 1px solid var(--glass-border);
}

.nav-logo {
  display: flex;
  align-items: center;
  gap: var(--sp-1);
  font-size: 1.3rem;
  font-weight: 700;
}

.logo-mark {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: conic-gradient(from 0deg, var(--primary), var(--secondary), var(--accent), var(--warning), var(--primary));
  display: inline-block;
  animation: logo-spin 8s linear infinite;
}

@keyframes logo-spin { to { transform: rotate(360deg); } }

.logo-text { color: var(--white); }
.logo-accent {
  background: linear-gradient(135deg, var(--secondary), var(--accent));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.nav-links {
  display: flex;
  gap: var(--sp-3);
  align-items: center;
}

.nav-links a {
  position: relative;
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--neutral-300);
  transition: color var(--t-fast) var(--ease);
  padding: 4px 0;
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: linear-gradient(90deg, var(--secondary), var(--accent));
  border-radius: 2px;
  transition: width var(--t-med) var(--ease);
}

.nav-links a:hover {
  color: var(--white);
}

.nav-links a:hover::after {
  width: 100%;
}

/* Burger menu (CSS-only toggle) */
.nav-toggle { display: none; }
.nav-burger {
  display: none;
  flex-direction: column;
  gap: 5px;
  cursor: pointer;
  padding: 8px;
}
.nav-burger span {
  width: 26px;
  height: 3px;
  background: var(--white);
  border-radius: 3px;
  transition: all var(--t-med) var(--ease);
}

/* ============================================================
   3. HERO SECTION
   ============================================================ */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  overflow: hidden;
  background: linear-gradient(160deg, #0f0c29 0%, #1a1a4e 35%, #2d1b69 65%, #1e3a5f 100%);
}

/* Decorative floating shapes */
.hero-decor { position: absolute; inset: 0; pointer-events: none; }

.float-shape {
  position: absolute;
  border-radius: 50%;
  opacity: 0.15;
  animation: float-drift 20s ease-in-out infinite;
}

.shape-1 { width: 120px; height: 120px; background: var(--primary); top: 15%; left: 10%; animation-delay: 0s; }
.shape-2 { width: 80px; height: 80px; background: var(--secondary); top: 60%; left: 8%; animation-delay: 3s; }
.shape-3 { width: 160px; height: 160px; background: var(--accent); top: 20%; right: 12%; animation-delay: 5s; }
.shape-4 { width: 60px; height: 60px; background: var(--warning); top: 70%; right: 15%; animation-delay: 7s; }
.shape-5 { width: 100px; height: 100px; background: var(--success); bottom: 10%; left: 20%; animation-delay: 2s; }
.shape-6 { width: 70px; height: 70px; background: var(--primary-light); bottom: 25%; right: 25%; animation-delay: 4s; }
.shape-7 { width: 50px; height: 50px; background: var(--secondary); top: 40%; left: 45%; animation-delay: 6s; }
.shape-8 { width: 90px; height: 90px; background: var(--accent); top: 80%; right: 40%; animation-delay: 8s; }

@keyframes float-drift {
  0%, 100% { transform: translate(0, 0) scale(1); }
  25% { transform: translate(30px, -40px) scale(1.1); }
  50% { transform: translate(-20px, 30px) scale(0.9); }
  75% { transform: translate(40px, 20px) scale(1.05); }
}

/* Hero clouds */
.hero-clouds { position: absolute; inset: 0; pointer-events: none; }

.cloud {
  position: absolute;
  background: rgba(255, 255, 255, 0.12);
  border-radius: 100px;
  filter: blur(2px);
}

.cloud::before, .cloud::after {
  content: '';
  position: absolute;
  background: inherit;
  border-radius: 50%;
}

.hero-clouds .cloud-1 { width: 200px; height: 60px; top: 12%; left: -100px; animation: cloud-move 30s linear infinite; }
.hero-clouds .cloud-1::before { width: 80px; height: 80px; top: -30px; left: 30px; }
.hero-clouds .cloud-1::after { width: 60px; height: 60px; top: -20px; left: 100px; }

.hero-clouds .cloud-2 { width: 150px; height: 45px; top: 25%; right: -80px; animation: cloud-move-rev 35s linear infinite; }
.hero-clouds .cloud-2::before { width: 60px; height: 60px; top: -25px; left: 20px; }
.hero-clouds .cloud-2::after { width: 50px; height: 50px; top: -18px; left: 70px; }

.hero-clouds .cloud-3 { width: 180px; height: 55px; top: 50%; left: -120px; animation: cloud-move 40s linear infinite; animation-delay: 5s; }
.hero-clouds .cloud-3::before { width: 70px; height: 70px; top: -28px; left: 25px; }
.hero-clouds .cloud-3::after { width: 55px; height: 55px; top: -18px; left: 90px; }

.hero-clouds .cloud-4 { width: 120px; height: 40px; top: 65%; right: -60px; animation: cloud-move-rev 28s linear infinite; animation-delay: 8s; }
.hero-clouds .cloud-4::before { width: 50px; height: 50px; top: -20px; left: 15px; }
.hero-clouds .cloud-4::after { width: 40px; height: 40px; top: -15px; left: 55px; }

@keyframes cloud-move {
  from { transform: translateX(0); }
  to { transform: translateX(calc(100vw + 250px)); }
}
@keyframes cloud-move-rev {
  from { transform: translateX(0); }
  to { transform: translateX(calc(-100vw - 250px)); }
}

/* Hero stars */
.hero-stars { position: absolute; inset: 0; pointer-events: none; }

.star {
  position: absolute;
  width: 4px;
  height: 4px;
  background: var(--white);
  border-radius: 50%;
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.8);
  animation: star-twinkle 3s ease-in-out infinite;
}

.star-1 { top: 8%; left: 15%; animation-delay: 0s; }
.star-2 { top: 18%; left: 35%; animation-delay: 0.5s; }
.star-3 { top: 5%; left: 55%; animation-delay: 1s; }
.star-4 { top: 22%; left: 75%; animation-delay: 1.5s; }
.star-5 { top: 35%; left: 8%; animation-delay: 0.3s; }
.star-6 { top: 40%; left: 88%; animation-delay: 0.8s; }
.star-7 { top: 55%; left: 25%; animation-delay: 1.2s; }
.star-8 { top: 60%; left: 65%; animation-delay: 0.6s; }
.star-9 { top: 12%; left: 92%; animation-delay: 1.8s; }
.star-10 { top: 48%; left: 50%; animation-delay: 2s; }

@keyframes star-twinkle {
  0%, 100% { opacity: 0.3; transform: scale(1); }
  50% { opacity: 1; transform: scale(1.5); }
}

/* Hero content */
.hero-content {
  position: relative;
  z-index: 10;
  max-width: 800px;
  padding: 0 var(--sp-4);
  animation: hero-fade-in 1.2s var(--ease) both;
}

@keyframes hero-fade-in {
  from { opacity: 0; transform: translateY(40px); }
  to { opacity: 1; transform: translateY(0); }
}

.hero-title {
  font-size: clamp(3rem, 10vw, 6rem);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 1.1;
  background: linear-gradient(135deg, #fff 0%, var(--primary-light) 30%, var(--secondary) 60%, var(--accent) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: var(--sp-2);
  text-shadow: 0 0 80px rgba(108, 92, 231, 0.3);
}

.hero-tagline {
  font-size: clamp(1rem, 3vw, 1.4rem);
  color: var(--neutral-300);
  font-weight: 400;
  margin-bottom: var(--sp-5);
  letter-spacing: 0.01em;
}

.hero-cta {
  display: flex;
  gap: var(--sp-3);
  justify-content: center;
  flex-wrap: wrap;
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  padding: 14px 32px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  transition: all var(--t-med) var(--ease-bounce);
  cursor: pointer;
  border: none;
}

.btn-primary {
  background: linear-gradient(135deg, var(--primary), var(--accent));
  color: var(--white);
  box-shadow: 0 8px 32px rgba(108, 92, 231, 0.4);
}

.btn-primary:hover {
  transform: translateY(-3px) scale(1.05);
  box-shadow: 0 12px 40px rgba(108, 92, 231, 0.6), 0 0 60px rgba(253, 121, 168, 0.3);
}

.btn-ghost {
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  color: var(--white);
}

.btn-ghost:hover {
  background: rgba(255, 255, 255, 0.2);
  transform: translateY(-3px);
}

/* Scroll indicator */
.scroll-indicator {
  position: absolute;
  bottom: var(--sp-4);
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--sp-1);
  color: var(--neutral-400);
  font-size: 0.8rem;
  animation: scroll-bounce 2s ease-in-out infinite;
}

.scroll-mouse {
  width: 26px;
  height: 42px;
  border: 2px solid var(--neutral-400);
  border-radius: 14px;
  display: flex;
  justify-content: center;
  padding-top: 6px;
}

.scroll-wheel {
  width: 4px;
  height: 8px;
  background: var(--neutral-400);
  border-radius: 2px;
  animation: scroll-wheel 1.5s ease-in-out infinite;
}

@keyframes scroll-wheel {
  0% { opacity: 1; transform: translateY(0); }
  100% { opacity: 0; transform: translateY(16px); }
}

@keyframes scroll-bounce {
  0%, 100% { transform: translateX(-50%) translateY(0); }
  50% { transform: translateX(-50%) translateY(8px); }
}

/* ============================================================
   4. FEATURED CHARACTERS
   ============================================================ */
.featured {
  padding: var(--sp-10) var(--sp-4);
  background: linear-gradient(180deg, #1e3a5f 0%, #0f0c29 100%);
  position: relative;
}

.section-header {
  text-align: center;
  margin-bottom: var(--sp-8);
}

.section-title {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 700;
  background: linear-gradient(135deg, var(--white), var(--primary-light));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-bottom: var(--sp-2);
}

.section-subtitle {
  font-size: 1.1rem;
  color: var(--neutral-400);
  max-width: 600px;
  margin: 0 auto;
}

.featured-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: var(--sp-4);
  max-width: var(--max-w);
  margin: 0 auto;
}

.featured-card {
  background: var(--glass-bg);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  border: 1px solid var(--glass-border);
  border-radius: var(--radius);
  padding: var(--sp-5) var(--sp-4);
  text-align: center;
  transition: all var(--t-med) var(--ease-bounce);
  position: relative;
  overflow: hidden;
}

.featured-card::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, transparent, rgba(255, 255, 255, 0.05));
  opacity: 0;
  transition: opacity var(--t-med) var(--ease);
}

.featured-card:hover {
  transform: translateY(-10px);
  box-shadow: var(--shadow-lg);
}

.featured-card:hover::before { opacity: 1; }

.card-icon {
  width: 80px;
  height: 80px;
  margin: 0 auto var(--sp-3);
  display: flex;
  align-items: center;
  justify-content: center;
}

.mini-circle {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: block;
  transition: transform var(--t-med) var(--ease-bounce);
}

.featured-card:hover .mini-circle { transform: scale(1.15) rotate(10deg); }

.mini-blue { background: radial-gradient(circle at 35% 30%, #7dd3fc, #0ea5e9); box-shadow: 0 4px 20px rgba(14, 165, 233, 0.4); }
.mini-yellow { background: radial-gradient(circle at 35% 30%, #fde047, #facc15); box-shadow: 0 4px 20px rgba(250, 204, 21, 0.4); }
.mini-red { background: radial-gradient(circle at 35% 30%, #fca5a5, #ef4444); box-shadow: 0 4px 20px rgba(239, 68, 68, 0.4); }
.mini-navy { background: radial-gradient(circle at 35% 30%, #6366f1, #312e81); box-shadow: 0 4px 20px rgba(49, 46, 129, 0.4); }
.mini-orange { background: radial-gradient(circle at 35% 30%, #fdba74, #f97316); box-shadow: 0 4px 20px rgba(249, 115, 22, 0.4); }
.mini-teal { background: radial-gradient(circle at 35% 30%, #5eead4, #14b8a6); box-shadow: 0 4px 20px rgba(20, 184, 166, 0.4); }
.mini-green { background: radial-gradient(circle at 35% 30%, #86efac, #22c55e); box-shadow: 0 4px 20px rgba(34, 197, 94, 0.4); }

.featured-card h3 {
  font-size: 1.3rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: var(--sp-1);
}

.featured-card p {
  font-size: 0.9rem;
  color: var(--neutral-400);
}

/* ============================================================
   5. CHARACTER SECTION BASE
   ============================================================ */
.character-section {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: var(--sp-10) var(--sp-4);
}

.character-content {
  position: relative;
  z-index: 10;
  display: flex;
  align-items: center;
  gap: var(--sp-8);
  max-width: var(--max-w);
  width: 100%;
}

.pikachu-reverse .character-content { flex-direction: row-reverse; }

.character-info {
  flex: 1;
  max-width: 500px;
}

.character-name {
  font-size: clamp(2.5rem, 6vw, 4rem);
  font-weight: 800;
  margin-bottom: var(--sp-3);
  letter-spacing: -0.02em;
}

.character-desc {
  font-size: 1.1rem;
  line-height: 1.7;
  color: var(--neutral-200);
  margin-bottom: var(--sp-4);
}

.character-traits {
  display: flex;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.character-traits li {
  padding: 8px 20px;
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  border-radius: 50px;
  font-size: 0.85rem;
  font-weight: 500;
  color: var(--white);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
}

.char-art {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  min-width: 300px;
  animation: char-breathe 4s ease-in-out infinite;
}

@keyframes char-breathe {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.02); }
}

/* ============================================================
   6. DORAEMON SECTION
   ============================================================ */
.doraemon-section {
  background: linear-gradient(180deg, #87ceeb 0%, #b3e0ff 40%, #d4f1ff 100%);
}

.bg-sky { position: absolute; inset: 0; }

.doraemon-section .bg-clouds { position: absolute; inset: 0; pointer-events: none; }
.doraemon-section .cloud-1 { width: 180px; height: 55px; top: 15%; left: -100px; animation: cloud-move 35s linear infinite; }
.doraemon-section .cloud-1::before { width: 70px; height: 70px; top: -28px; left: 25px; }
.doraemon-section .cloud-1::after { width: 55px; height: 55px; top: -18px; left: 85px; }

.doraemon-section .cloud-2 { width: 140px; height: 45px; top: 30%; right: -80px; animation: cloud-move-rev 40s linear infinite; }
.doraemon-section .cloud-2::before { width: 55px; height: 55px; top: -22px; left: 20px; }
.doraemon-section .cloud-2::after { width: 45px; height: 45px; top: -15px; left: 65px; }

.doraemon-section .cloud-3 { width: 160px; height: 50px; top: 55%; left: -120px; animation: cloud-move 45s linear infinite; animation-delay: 10s; }
.doraemon-section .cloud-3::before { width: 65px; height: 65px; top: -25px; left: 22px; }
.doraemon-section .cloud-3::after { width: 50px; height: 50px; top: -18px; left: 80px; }

/* Bubbles */
.bg-bubbles { position: absolute; inset: 0; pointer-events: none; }

.bubble {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, rgba(255,255,255,0.6), rgba(173,216,230,0.2));
  border: 1px solid rgba(255,255,255,0.3);
  animation: bubble-float 8s ease-in-out infinite;
}

.bubble-1 { width: 40px; height: 40px; bottom: 0; left: 10%; animation-delay: 0s; }
.bubble-2 { width: 25px; height: 25px; bottom: 0; left: 25%; animation-delay: 1.5s; }
.bubble-3 { width: 50px; height: 50px; bottom: 0; left: 40%; animation-delay: 3s; }
.bubble-4 { width: 30px; height: 30px; bottom: 0; left: 55%; animation-delay: 0.8s; }
.bubble-5 { width: 35px; height: 35px; bottom: 0; left: 70%; animation-delay: 2.2s; }
.bubble-6 { width: 20px; height: 20px; bottom: 0; left: 85%; animation-delay: 4s; }
.bubble-7 { width: 45px; height: 45px; bottom: 0; left: 15%; animation-delay: 5s; }
.bubble-8 { width: 28px; height: 28px; bottom: 0; left: 60%; animation-delay: 6s; }

@keyframes bubble-float {
  0% { transform: translateY(0) scale(0.8); opacity: 0; }
  10% { opacity: 0.8; }
  90% { opacity: 0.6; }
  100% { transform: translateY(-100vh) scale(1.2); opacity: 0; }
}

/* Doraemon Art */
.doraemon-section .character-name {
  color: #1e3a5f;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
}
.doraemon-section .character-desc { color: #2d4a6f; }
.doraemon-section .character-traits li {
  background: rgba(30, 58, 95, 0.1);
  border-color: rgba(30, 58, 95, 0.2);
  color: #1e3a5f;
}

.doraemon-art { position: relative; width: 320px; height: 400px; }

.doraemon-body { position: relative; width: 100%; height: 100%; }

.doraemon-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 260px;
  height: 260px;
  background: radial-gradient(circle at 35% 30%, #a8d8ff, #4a9fd8 70%, #2d7fb8);
  border-radius: 50%;
  border: 3px solid #1a5c8a;
  box-shadow: inset -10px -10px 30px rgba(0,0,0,0.1), 0 10px 40px rgba(0,0,0,0.15);
  z-index: 2;
}

.doraemon-face {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 220px;
  height: 180px;
  background: radial-gradient(ellipse at center, #ffffff 60%, #f0f8ff);
  border-radius: 50%;
  border: 2px solid #e0eef5;
}

.doraemon-eyes {
  position: absolute;
  top: 30px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 0;
}

.eye {
  width: 55px;
  height: 65px;
  background: #fff;
  border: 3px solid #1a1a1a;
  border-radius: 50%;
  position: relative;
  margin: 0 -5px;
}

.eye-left { z-index: 2; }
.eye-right { z-index: 1; }

.eye-white {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  position: relative;
  overflow: hidden;
}

.pupil {
  position: absolute;
  top: 40%;
  left: 30%;
  width: 12px;
  height: 12px;
  background: #1a1a1a;
  border-radius: 50%;
  animation: doraemon-blink 4s infinite;
}

.eye-right .pupil { left: 50%; }

@keyframes doraemon-blink {
  0%, 90%, 100% { height: 12px; }
  93% { height: 2px; }
}

.doraemon-nose {
  position: absolute;
  top: 75px;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 30px;
  background: radial-gradient(circle at 35% 30%, #ff6b6b, #c92a2a);
  border-radius: 50%;
  border: 2px solid #a02020;
  z-index: 3;
}

.nose-shine {
  position: absolute;
  top: 5px;
  left: 6px;
  width: 8px;
  height: 8px;
  background: rgba(255,255,255,0.6);
  border-radius: 50%;
}

.whiskers {
  position: absolute;
  top: 85px;
  width: 60px;
  height: 40px;
}

.whiskers-left { left: 10px; }
.whiskers-right { right: 10px; }

.whisker {
  position: absolute;
  width: 50px;
  height: 2px;
  background: #555;
  border-radius: 2px;
}

.whiskers-left .w1 { top: 0; left: 0; transform: rotate(-15deg); }
.whiskers-left .w2 { top: 15px; left: 0; }
.whiskers-left .w3 { top: 30px; left: 0; transform: rotate(15deg); }

.whiskers-right .w1 { top: 0; right: 0; transform: rotate(15deg); }
.whiskers-right .w2 { top: 15px; right: 0; }
.whiskers-right .w3 { top: 30px; right: 0; transform: rotate(-15deg); }

.doraemon-mouth {
  position: absolute;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;
  height: 40px;
}

.mouth-line {
  width: 60px;
  height: 30px;
  border: 3px solid #1a1a1a;
  border-top: none;
  border-radius: 0 0 40px 40px;
  margin: 0 auto;
}

.doraemon-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 160px;
  background: radial-gradient(circle at 35% 30%, #a8d8ff, #4a9fd8 70%, #2d7fb8);
  border-radius: 50% 50% 30% 30%;
  border: 3px solid #1a5c8a;
  box-shadow: inset -8px -8px 20px rgba(0,0,0,0.1);
  z-index: 1;
}

.doraemon-pocket {
  position: absolute;
  top: 40px;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 60px;
  background: #fff;
  border: 3px solid #1a5c8a;
  border-radius: 0 0 50px 50px;
}

.doraemon-bell {
  position: absolute;
  top: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 40px;
  background: radial-gradient(circle at 35% 30%, #ffd700, #daa520);
  border-radius: 50%;
  border: 2px solid #b8860b;
  z-index: 3;
}

.bell-line {
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 2px;
  background: #b8860b;
}

.bell-dot {
  position: absolute;
  bottom: 6px;
  left: 50%;
  transform: translateX(-50%);
  width: 8px;
  height: 8px;
  background: #b8860b;
  border-radius: 50%;
}

/* ============================================================
   7. PIKACHU SECTION
   ============================================================ */
.pikachu-section {
  background: linear-gradient(180deg, #fef9e7 0%, #fde68a 30%, #fcd34d 60%, #fbbf24 100%);
}

.bg-meadow { position: absolute; inset: 0; }

.bg-sun {
  position: absolute;
  top: 8%;
  right: 10%;
  width: 120px;
  height: 120px;
  background: radial-gradient(circle, #fff8dc, #fbbf24 60%, transparent);
  border-radius: 50%;
  box-shadow: 0 0 80px rgba(251, 191, 36, 0.5);
  animation: sun-pulse 4s ease-in-out infinite;
}

@keyframes sun-pulse {
  0%, 100% { transform: scale(1); box-shadow: 0 0 80px rgba(251, 191, 36, 0.5); }
  50% { transform: scale(1.1); box-shadow: 0 0 120px rgba(251, 191, 36, 0.7); }
}

.bg-flowers { position: absolute; inset: 0; pointer-events: none; }

.flower {
  position: absolute;
  width: 30px;
  height: 30px;
  animation: flower-sway 3s ease-in-out infinite;
}

.flower::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(circle, var(--accent) 30%, transparent 30%),
              radial-gradient(circle at 50% 20%, #ff6b9d 20%, transparent 20%),
              radial-gradient(circle at 80% 50%, #ff6b9d 20%, transparent 20%),
              radial-gradient(circle at 50% 80%, #ff6b9d 20%, transparent 20%),
              radial-gradient(circle at 20% 50%, #ff6b9d 20%, transparent 20%);
  border-radius: 50%;
}

.flower-1 { bottom: 15%; left: 8%; animation-delay: 0s; }
.flower-2 { bottom: 25%; left: 18%; animation-delay: 0.5s; }
.flower-3 { bottom: 12%; right: 12%; animation-delay: 1s; }
.flower-4 { bottom: 30%; right: 20%; animation-delay: 1.5s; }
.flower-5 { bottom: 18%; left: 35%; animation-delay: 0.8s; }
.flower-6 { bottom: 22%; right: 35%; animation-delay: 1.2s; }
.flower-7 { bottom: 8%; left: 50%; animation-delay: 0.3s; }
.flower-8 { bottom: 28%; left: 65%; animation-delay: 2s; }

@keyframes flower-sway {
  0%, 100% { transform: rotate(-5deg); }
  50% { transform: rotate(5deg); }
}

.bg-grass {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 100px;
  background: linear-gradient(180deg, transparent, #65a30d 50%, #4d7c0f);
  clip-path: polygon(0 40%, 5% 35%, 10% 45%, 15% 30%, 20% 40%, 25% 35%, 30% 45%, 35% 30%, 40% 40%, 45% 35%, 50% 45%, 55% 30%, 60% 40%, 65% 35%, 70% 45%, 75% 30%, 80% 40%, 85% 35%, 90% 45%, 95% 30%, 100% 40%, 100% 100%, 0 100%);
}

.pikachu-section .character-name { color: #78350f; text-shadow: 2px 2px 4px rgba(0,0,0,0.1); }
.pikachu-section .character-desc { color: #92400e; }
.pikachu-section .character-traits li {
  background: rgba(120, 53, 15, 0.1);
  border-color: rgba(120, 53, 15, 0.2);
  color: #78350f;
}

/* Pikachu Art */
.pikachu-art { position: relative; width: 300px; height: 380px; }

.pikachu-body { position: relative; width: 100%; height: 100%; }

.pikachu-ears {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 100px;
  z-index: 1;
}

.ear {
  position: absolute;
  width: 50px;
  height: 110px;
  background: linear-gradient(180deg, #fbbf24, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 50% 50% 30% 30%;
}

.ear-left {
  left: 20px;
  top: 0;
  transform: rotate(-25deg);
  transform-origin: bottom center;
  animation: ear-twitch-left 5s ease-in-out infinite;
}

.ear-right {
  right: 20px;
  top: 0;
  transform: rotate(25deg);
  transform-origin: bottom center;
  animation: ear-twitch-right 5s ease-in-out infinite;
}

@keyframes ear-twitch-left {
  0%, 90%, 100% { transform: rotate(-25deg); }
  93%, 96% { transform: rotate(-15deg); }
}
@keyframes ear-twitch-right {
  0%, 85%, 100% { transform: rotate(25deg); }
  88%, 91% { transform: rotate(15deg); }
}

.ear-tip {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 40px;
  background: #1a1a1a;
  border-radius: 50% 50% 30% 30%;
}

.pikachu-head {
  position: absolute;
  top: 70px;
  left: 50%;
  transform: translateX(-50%);
  width: 180px;
  height: 160px;
  background: radial-gradient(circle at 35% 30%, #fde047, #fbbf24 70%, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 50%;
  z-index: 2;
  box-shadow: inset -5px -5px 15px rgba(0,0,0,0.1);
}

.pikachu-eyes {
  position: absolute;
  top: 50px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 50px;
}

.pk-eye {
  width: 20px;
  height: 20px;
  background: #1a1a1a;
  border-radius: 50%;
  position: relative;
  animation: pk-blink 3.5s infinite;
}

.pk-eye::after {
  content: '';
  position: absolute;
  top: 3px;
  right: 3px;
  width: 6px;
  height: 6px;
  background: #fff;
  border-radius: 50%;
}

@keyframes pk-blink {
  0%, 90%, 100% { height: 20px; }
  93% { height: 3px; }
}

.pk-cheek {
  position: absolute;
  width: 35px;
  height: 35px;
  background: radial-gradient(circle, #ef4444, #dc2626);
  border-radius: 50%;
  top: 85px;
  box-shadow: 0 0 10px rgba(239, 68, 68, 0.4);
  animation: cheek-spark 2s ease-in-out infinite;
}

.pk-cheek-left { left: 10px; }
.pk-cheek-right { right: 10px; }

@keyframes cheek-spark {
  0%, 100% { box-shadow: 0 0 10px rgba(239, 68, 68, 0.4); }
  50% { box-shadow: 0 0 20px rgba(239, 68, 68, 0.8); }
}

.pk-nose {
  position: absolute;
  top: 80px;
  left: 50%;
  transform: translateX(-50%);
  width: 10px;
  height: 6px;
  background: #1a1a1a;
  border-radius: 50%;
}

.pk-mouth {
  position: absolute;
  top: 95px;
  left: 50%;
  transform: translateX(-50%);
  width: 50px;
  height: 25px;
  display: flex;
  justify-content: center;
}

.pk-smile-left, .pk-smile-right {
  width: 20px;
  height: 20px;
  border: 3px solid #1a1a1a;
  border-top: none;
  border-right: none;
  border-radius: 0 0 0 50%;
}

.pk-smile-right {
  border-right: none;
  border-left: none;
  border-radius: 0 0 50% 0;
}

.pikachu-torso {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 140px;
  height: 120px;
  background: radial-gradient(circle at 35% 30%, #fde047, #fbbf24 70%, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 50% 50% 40% 40%;
  z-index: 1;
}

.pk-arm {
  position: absolute;
  width: 35px;
  height: 50px;
  background: linear-gradient(180deg, #fbbf24, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 50%;
  top: 10px;
}

.pk-arm-left { left: -15px; transform: rotate(-20deg); animation: pk-wave-left 4s ease-in-out infinite; }
.pk-arm-right { right: -15px; transform: rotate(20deg); }

@keyframes pk-wave-left {
  0%, 80%, 100% { transform: rotate(-20deg); }
  85%, 90% { transform: rotate(-40deg); }
}

.pk-feet {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 20px;
}

.pk-foot {
  width: 40px;
  height: 25px;
  background: linear-gradient(180deg, #fbbf24, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 50%;
}

.pikachu-tail {
  position: absolute;
  bottom: 60px;
  right: -60px;
  width: 80px;
  height: 100px;
  z-index: 0;
}

.tail-base {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 30px;
  height: 40px;
  background: linear-gradient(135deg, #fbbf24, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 10px;
  transform: rotate(30deg);
}

.tail-mid {
  position: absolute;
  bottom: 30px;
  left: 10px;
  width: 45px;
  height: 50px;
  background: linear-gradient(135deg, #fbbf24, #f59e0b);
  border: 3px solid #78350f;
  border-radius: 10px;
  transform: rotate(45deg);
}

.tail-tip {
  position: absolute;
  bottom: 65px;
  left: 25px;
  width: 50px;
  height: 55px;
  background: linear-gradient(135deg, #fde047, #fbbf24);
  border: 3px solid #78350f;
  border-radius: 10px;
  transform: rotate(55deg);
  animation: tail-wag 2s ease-in-out infinite;
}

@keyframes tail-wag {
  0%, 100% { transform: rotate(55deg); }
  50% { transform: rotate(65deg); }
}

/* ============================================================
   8. SHINCHAN SECTION
   ============================================================ */
.shinchan-section {
  background: linear-gradient(180deg, #c7e9f5 0%, #e8f4fd 30%, #f0f8ff 60%, #e8dcc8 100%);
}

.bg-suburb-sky { position: absolute; inset: 0; }

.bg-suburb-clouds { position: absolute; inset: 0; pointer-events: none; }
.shinchan-section .cloud-1 { width: 160px; height: 50px; top: 10%; left: -80px; animation: cloud-move 38s linear infinite; background: rgba(255,255,255,0.7); }
.shinchan-section .cloud-1::before { width: 60px; height: 60px; top: -25px; left: 20px; }
.shinchan-section .cloud-1::after { width: 50px; height: 50px; top: -18px; left: 75px; }

.shinchan-section .cloud-2 { width: 130px; height: 40px; top: 20%; right: -70px; animation: cloud-move-rev 42s linear infinite; background: rgba(255,255,255,0.7); }
.shinchan-section .cloud-2::before { width: 50px; height: 50px; top: -20px; left: 15px; }
.shinchan-section .cloud-2::after { width: 40px; height: 40px; top: -15px; left: 60px; }

.shinchan-section .cloud-3 { width: 140px; height: 45px; top: 35%; left: -90px; animation: cloud-move 50s linear infinite; animation-delay: 8s; background: rgba(255,255,255,0.7); }
.shinchan-section .cloud-3::before { width: 55px; height: 55px; top: -22px; left: 18px; }
.shinchan-section .cloud-3::after { width: 45px; height: 45px; top: -16px; left: 70px; }

/* Houses */
.bg-houses {
  position: absolute;
  bottom: 80px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  align-items: flex-end;
  padding: 0 5%;
  pointer-events: none;
}

.house { position: relative; }

.house-1 { width: 130px; height: 140px; }
.house-2 { width: 110px; height: 120px; }
.house-3 { width: 140px; height: 130px; }

.house-roof {
  width: 100%;
  height: 50px;
  background: linear-gradient(135deg, #8b6f47, #6d5a3f);
  clip-path: polygon(0 100%, 50% 0, 100% 100%);
}

.house-body {
  width: 100%;
  height: 90px;
  background: linear-gradient(180deg, #f5e6d3, #e8d5b8);
  border: 2px solid #c4a87a;
}

.house-window {
  position: absolute;
  top: 65px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 35px;
  background: linear-gradient(135deg, #87ceeb, #b3e0ff);
  border: 3px solid #8b6f47;
  border-radius: 4px;
}

.house-door {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 35px;
  height: 50px;
  background: linear-gradient(180deg, #8b6f47, #6d5a3f);
  border-radius: 20px 20px 0 0;
}

/* Trees */
.bg-trees {
  position: absolute;
  bottom: 80px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 3%;
  pointer-events: none;
}

.tree { position: relative; }
.tree-1 { width: 80px; height: 120px; }
.tree-2 { width: 70px; height: 100px; }

.tree-trunk {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 50px;
  background: linear-gradient(180deg, #8b6f47, #6d5a3f);
  border-radius: 4px;
}

.tree-crown {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;
  height: 80px;
  background: radial-gradient(circle, #4ade80, #22c55e 70%, #16a34a);
  border-radius: 50%;
}

.bg-ground-suburb {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 80px;
  background: linear-gradient(180deg, #86efac, #4ade80 50%, #22c55e);
}

.shinchan-section .character-name { color: #8b4513; text-shadow: 2px 2px 4px rgba(0,0,0,0.1); }
.shinchan-section .character-desc { color: #6b3410; }
.shinchan-section .character-traits li {
  background: rgba(139, 69, 19, 0.1);
  border-color: rgba(139, 69, 19, 0.2);
  color: #8b4513;
}

/* Shinchan Art */
.shinchan-art { position: relative; width: 250px; height: 380px; }

.shinchan-body { position: relative; width: 100%; height: 100%; }

.shinchan-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 200px;
  height: 180px;
  background: radial-gradient(circle at 35% 30%, #ffeed5, #ffd9a0);
  border: 3px solid #d4a070;
  border-radius: 50% 50% 45% 45%;
  z-index: 2;
  box-shadow: inset -5px -5px 15px rgba(0,0,0,0.05);
}

.shinchan-hair {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 180px;
  height: 50px;
}

.hair-blob {
  position: absolute;
  background: linear-gradient(180deg, #1a1a1a, #2d2d2d);
  border-radius: 50%;
}

.h1 { width: 50px; height: 35px; top: 0; left: 20px; }
.h2 { width: 60px; height: 40px; top: -5px; left: 55px; }
.h3 { width: 45px; height: 35px; top: 0; left: 105px; }
.h4 { width: 35px; height: 30px; top: 5px; left: 0; }
.h5 { width: 35px; height: 30px; top: 5px; left: 140px; }

.shinchan-brows {
  position: absolute;
  top: 70px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 60px;
}

.sc-brow {
  width: 35px;
  height: 5px;
  background: #1a1a1a;
  border-radius: 3px;
}

.sc-brow-left { transform: rotate(-10deg); }
.sc-brow-right { transform: rotate(10deg); }

.shinchan-eyes {
  position: absolute;
  top: 85px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 50px;
}

.sc-eye {
  width: 18px;
  height: 18px;
  background: #1a1a1a;
  border-radius: 50%;
  animation: sc-blink 4s infinite;
}

@keyframes sc-blink {
  0%, 90%, 100% { height: 18px; }
  93% { height: 2px; }
}

.sc-cheek {
  position: absolute;
  width: 25px;
  height: 15px;
  background: rgba(255, 105, 120, 0.4);
  border-radius: 50%;
  top: 120px;
}

.sc-cheek-left { left: 25px; }
.sc-cheek-right { right: 25px; }

.sc-mouth {
  position: absolute;
  bottom: 25px;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 15px;
  border: 3px solid #c44545;
  border-top: none;
  border-radius: 0 0 30px 30px;
  background: #ff6b6b;
}

.shinchan-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 130px;
  height: 180px;
  background: linear-gradient(180deg, #ef4444, #dc2626);
  border: 3px solid #991b1b;
  border-radius: 30% 30% 20% 20%;
  z-index: 1;
}

.sc-arm {
  position: absolute;
  width: 30px;
  height: 60px;
  background: linear-gradient(180deg, #ef4444, #dc2626);
  border: 3px solid #991b1b;
  border-radius: 20px;
  top: 10px;
}

.sc-arm-left { left: -20px; transform: rotate(-15deg); animation: sc-wave 3s ease-in-out infinite; }
.sc-arm-right { right: -20px; transform: rotate(15deg); }

@keyframes sc-wave {
  0%, 80%, 100% { transform: rotate(-15deg); }
  85%, 90% { transform: rotate(-35deg); }
}

.sc-legs {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 15px;
}

.sc-leg {
  width: 30px;
  height: 50px;
  background: linear-gradient(180deg, #ffd9a0, #d4a070);
  border: 3px solid #b8860b;
  border-radius: 10px 10px 5px 5px;
}

/* ============================================================
   9. NINJA HATTORI SECTION
   ============================================================ */
.hattori-section {
  background: linear-gradient(180deg, #0a0a2e 0%, #1a1a4e 40%, #16213e 70%, #0f3460 100%);
}

.bg-night-sky { position: absolute; inset: 0; }

.bg-moon {
  position: absolute;
  top: 10%;
  right: 12%;
  width: 100px;
  height: 100px;
  background: radial-gradient(circle at 35% 30%, #fffacd, #f0e68c 60%, #d4c85e);
  border-radius: 50%;
  box-shadow: 0 0 60px rgba(255, 250, 205, 0.4), 0 0 100px rgba(255, 250, 205, 0.2);
  animation: moon-glow 5s ease-in-out infinite;
}

@keyframes moon-glow {
  0%, 100% { box-shadow: 0 0 60px rgba(255, 250, 205, 0.4), 0 0 100px rgba(255, 250, 205, 0.2); }
  50% { box-shadow: 0 0 80px rgba(255, 250, 205, 0.6), 0 0 140px rgba(255, 250, 205, 0.3); }
}

.moon-crater {
  position: absolute;
  background: rgba(200, 190, 120, 0.3);
  border-radius: 50%;
}

.crater-1 { width: 20px; height: 20px; top: 30px; left: 25px; }
.crater-2 { width: 15px; height: 15px; top: 55px; left: 60px; }
.crater-3 { width: 10px; height: 10px; top: 20px; left: 65px; }

/* Night stars */
.bg-night-stars { position: absolute; inset: 0; pointer-events: none; }

.night-star {
  position: absolute;
  width: 3px;
  height: 3px;
  background: #fff;
  border-radius: 50%;
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.8);
  animation: star-twinkle 2.5s ease-in-out infinite;
}

.ns-1 { top: 5%; left: 10%; animation-delay: 0s; }
.ns-2 { top: 15%; left: 25%; animation-delay: 0.3s; }
.ns-3 { top: 8%; left: 45%; animation-delay: 0.6s; }
.ns-4 { top: 20%; left: 65%; animation-delay: 0.9s; }
.ns-5 { top: 12%; left: 80%; animation-delay: 1.2s; }
.ns-6 { top: 30%; left: 15%; animation-delay: 0.5s; }
.ns-7 { top: 25%; left: 50%; animation-delay: 0.8s; }
.ns-8 { top: 35%; left: 70%; animation-delay: 1.1s; }
.ns-9 { top: 40%; left: 30%; animation-delay: 1.4s; }
.ns-10 { top: 18%; left: 5%; animation-delay: 0.2s; }
.ns-11 { top: 45%; left: 85%; animation-delay: 1.6s; }
.ns-12 { top: 50%; left: 10%; animation-delay: 0.7s; }

/* Rooftops */
.bg-rooftops {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 200px;
  pointer-events: none;
}

.rooftop {
  position: absolute;
  bottom: 0;
  background: linear-gradient(180deg, #2d2d44, #1a1a2e);
  border-top: 3px solid #3d3d5c;
}

.roof-1 { left: 0; width: 35%; height: 120px; clip-path: polygon(0 30%, 50% 0, 100% 30%, 100% 100%, 0 100%); }
.roof-2 { right: 0; width: 30%; height: 100px; clip-path: polygon(0 30%, 50% 0, 100% 30%, 100% 100%, 0 100%); }
.roof-3 { left: 35%; right: 30%; width: 35%; height: 140px; clip-path: polygon(0 20%, 50% 0, 100% 20%, 100% 100%, 0 100%); }

/* Lanterns */
.bg-lanterns { position: absolute; inset: 0; pointer-events: none; }

.lantern {
  position: absolute;
  width: 30px;
  height: 40px;
  background: linear-gradient(180deg, #ff6b6b, #c92a2a);
  border-radius: 50% 50% 30% 30%;
  border: 2px solid #8b2020;
  animation: lantern-sway 4s ease-in-out infinite;
  transform-origin: top center;
}

.lantern-1 { top: 35%; left: 20%; animation-delay: 0s; }
.lantern-2 { top: 30%; right: 25%; animation-delay: 1.5s; }

.lantern-glow {
  position: absolute;
  inset: -20px;
  background: radial-gradient(circle, rgba(255, 107, 107, 0.3), transparent 70%);
  border-radius: 50%;
  animation: lantern-glow-pulse 2s ease-in-out infinite;
}

@keyframes lantern-sway {
  0%, 100% { transform: rotate(-3deg); }
  50% { transform: rotate(3deg); }
}

@keyframes lantern-glow-pulse {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 1; }
}

/* Bamboo */
.bg-bamboo {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  pointer-events: none;
  display: flex;
  justify-content: space-between;
  padding: 0 5%;
  align-items: flex-end;
  height: 60%;
}

.bamboo-stalk {
  position: relative;
  width: 12px;
  height: 100%;
  background: linear-gradient(90deg, #2d6a4f, #52b788, #2d6a4f);
  border-radius: 4px;
}

.stalk-1 { height: 80%; }
.stalk-2 { height: 60%; }

.bamboo-joint {
  position: absolute;
  left: -3px;
  right: -3px;
  height: 6px;
  background: #1b4332;
  border-radius: 3px;
}

.stalk-1 .j1 { top: 20%; }
.stalk-1 .j2 { top: 50%; }
.stalk-1 .j3 { top: 80%; }
.stalk-2 .j1 { top: 30%; }
.stalk-2 .j2 { top: 65%; }

.bamboo-leaf {
  position: absolute;
  width: 30px;
  height: 8px;
  background: linear-gradient(90deg, #52b788, #2d6a4f);
  border-radius: 50%;
}

.stalk-1 .leaf-1 { top: 15%; left: 12px; transform: rotate(-30deg); }
.stalk-1 .leaf-2 { top: 45%; left: -25px; transform: rotate(30deg); }
.stalk-2 .leaf-1 { top: 25%; left: 12px; transform: rotate(-20deg); }

.hattori-section .character-name { color: #e0e0f0; text-shadow: 0 0 20px rgba(99, 102, 241, 0.5); }
.hattori-section .character-desc { color: #c8c8e0; }
.hattori-section .character-traits li {
  background: rgba(99, 102, 241, 0.15);
  border-color: rgba(99, 102, 241, 0.3);
  color: #e0e0f0;
}

/* Ninja Hattori Art */
.hattori-art { position: relative; width: 280px; height: 400px; }

.hattori-body { position: relative; width: 100%; height: 100%; }

.hattori-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 140px;
  height: 150px;
  z-index: 2;
}

.hattori-hat {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 50px;
  background: linear-gradient(180deg, #312e81, #1e1b4b);
  border: 3px solid #0f0a3e;
  border-radius: 50% 50% 10% 10% / 60% 60% 10% 10%;
  z-index: 3;
}

.hattori-mask {
  position: absolute;
  top: 35px;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 110px;
  background: linear-gradient(180deg, #4c1d95, #2d1b69);
  border: 3px solid #1a0f4e;
  border-radius: 50% 50% 40% 40%;
  overflow: hidden;
}

.hattori-eyes {
  position: absolute;
  top: 25px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 30px;
}

.ht-eye {
  width: 30px;
  height: 30px;
  background: #fff;
  border: 2px solid #1a1a1a;
  border-radius: 50%;
  position: relative;
  animation: ht-blink 3s infinite;
}

.ht-pupil {
  position: absolute;
  top: 35%;
  left: 35%;
  width: 10px;
  height: 10px;
  background: #1a1a1a;
  border-radius: 50%;
}

@keyframes ht-blink {
  0%, 88%, 100% { height: 30px; }
  91% { height: 4px; }
}

.hattori-mask-opening {
  position: absolute;
  bottom: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 25px;
  background: radial-gradient(ellipse, #ffd9a0, #d4a070);
  border-radius: 50% 50% 40% 40%;
  border: 2px solid #1a0f4e;
}

.hattori-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 140px;
  height: 220px;
  background: linear-gradient(180deg, #4c1d95, #2d1b69);
  border: 3px solid #1a0f4e;
  border-radius: 40% 40% 20% 20%;
  z-index: 1;
}

.hattori-belt {
  position: absolute;
  top: 70px;
  left: 0;
  right: 0;
  height: 20px;
  background: linear-gradient(180deg, #fbbf24, #d97706);
  border-top: 2px solid #92400e;
  border-bottom: 2px solid #92400e;
}

.belt-knot {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 25px;
  height: 30px;
  background: linear-gradient(180deg, #fbbf24, #d97706);
  border: 2px solid #92400e;
  border-radius: 40% 40% 10% 10%;
}

.ht-arm {
  position: absolute;
  top: 20px;
  width: 35px;
  height: 80px;
  z-index: 0;
}

.ht-arm-left { left: -25px; }
.ht-arm-right { right: -25px; }

.ht-sleeve {
  width: 100%;
  height: 100%;
  background: linear-gradient(180deg, #4c1d95, #2d1b69);
  border: 3px solid #1a0f4e;
  border-radius: 50% 50% 30% 30%;
}

.ht-arm-left .ht-sleeve {
  animation: ht-arm-wave 3s ease-in-out infinite;
  transform-origin: top center;
}

@keyframes ht-arm-wave {
  0%, 80%, 100% { transform: rotate(0deg); }
  85%, 90% { transform: rotate(-30deg); }
}

.ht-shuriken {
  position: absolute;
  top: -25px;
  right: -10px;
  width: 30px;
  height: 30px;
  background: #c0c0c0;
  clip-path: polygon(50% 0%, 60% 35%, 100% 50%, 60% 65%, 50% 100%, 40% 65%, 0% 50%, 40% 35%);
  animation: shuriken-spin 2s linear infinite;
  filter: drop-shadow(0 0 6px rgba(192, 192, 192, 0.5));
}

@keyframes shuriken-spin {
  to { transform: rotate(360deg); }
}

.ht-legs {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 15px;
}

.ht-leg {
  width: 35px;
  height: 60px;
  background: linear-gradient(180deg, #2d1b69, #1a0f4e);
  border: 3px solid #0f0a3e;
  border-radius: 10px 10px 5px 5px;
}

/* ============================================================
   10. CHHOTA BHEEM SECTION
   ============================================================ */
.bheem-section {
  background: linear-gradient(180deg, #fef3c7 0%, #fde68a 30%, #fcd34d 60%, #d9f99d 100%);
}

.bg-bheem-sky { position: absolute; inset: 0; }

.bg-bheem-clouds { position: absolute; inset: 0; pointer-events: none; }
.bheem-section .cloud-1 { width: 160px; height: 50px; top: 12%; left: -80px; animation: cloud-move 35s linear infinite; background: rgba(255,255,255,0.6); }
.bheem-section .cloud-1::before { width: 60px; height: 60px; top: -25px; left: 20px; }
.bheem-section .cloud-1::after { width: 50px; height: 50px; top: -18px; left: 75px; }

.bheem-section .cloud-2 { width: 130px; height: 40px; top: 22%; right: -70px; animation: cloud-move-rev 40s linear infinite; background: rgba(255,255,255,0.6); }
.bheem-section .cloud-2::before { width: 50px; height: 50px; top: -20px; left: 15px; }
.bheem-section .cloud-2::after { width: 40px; height: 40px; top: -15px; left: 60px; }

.bheem-section .cloud-3 { width: 140px; height: 45px; top: 40%; left: -90px; animation: cloud-move 45s linear infinite; animation-delay: 5s; background: rgba(255,255,255,0.6); }
.bheem-section .cloud-3::before { width: 55px; height: 55px; top: -22px; left: 18px; }
.bheem-section .cloud-3::after { width: 45px; height: 45px; top: -16px; left: 70px; }

.bg-bheem-sun {
  position: absolute;
  top: 8%;
  left: 10%;
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, #fff8dc, #fbbf24 60%, transparent);
  border-radius: 50%;
  box-shadow: 0 0 60px rgba(251, 191, 36, 0.4);
  animation: sun-pulse 5s ease-in-out infinite;
}

/* Palace */
.bg-palace {
  position: absolute;
  bottom: 100px;
  left: 50%;
  transform: translateX(-50%);
  width: 400px;
  height: 180px;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  gap: 10px;
  pointer-events: none;
  opacity: 0.7;
}

.palace-base {
  position: absolute;
  bottom: 0;
  width: 100%;
  height: 80px;
  background: linear-gradient(180deg, #d4a017, #b8860b);
  border: 2px solid #8b6914;
  border-radius: 8px;
}

.palace-tower {
  position: relative;
  width: 80px;
  height: 120px;
  background: linear-gradient(180deg, #d4a017, #b8860b);
  border: 2px solid #8b6914;
  border-radius: 8px 8px 0 0;
}

.palace-tower-center { height: 150px; width: 100px; }

.tower-dome {
  position: absolute;
  top: -30px;
  left: 50%;
  transform: translateX(-50%);
  width: 50px;
  height: 35px;
  background: radial-gradient(ellipse, #e63946, #c92a2a);
  border-radius: 50% 50% 10% 10%;
  border: 2px solid #8b2020;
}

.palace-tower-center .tower-dome { width: 60px; height: 40px; }

.tower-flag {
  position: absolute;
  top: -50px;
  left: 50%;
  transform: translateX(-50%);
  width: 3px;
  height: 20px;
  background: #8b6914;
}

.tower-flag::after {
  content: '';
  position: absolute;
  top: 0;
  left: 3px;
  width: 20px;
  height: 12px;
  background: #e63946;
  animation: flag-wave 2s ease-in-out infinite;
  transform-origin: left center;
}

@keyframes flag-wave {
  0%, 100% { transform: rotate(0deg); }
  50% { transform: rotate(10deg); }
}

/* Hills */
.bg-hills {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 120px;
  pointer-events: none;
}

.hill {
  position: absolute;
  bottom: 0;
  border-radius: 50% 50% 0 0;
}

.hill-1 { left: -50px; width: 300px; height: 100px; background: linear-gradient(180deg, #4ade80, #22c55e); }
.hill-2 { right: -50px; width: 250px; height: 80px; background: linear-gradient(180deg, #4ade80, #16a34a); }
.hill-3 { left: 30%; width: 350px; height: 110px; background: linear-gradient(180deg, #86efac, #22c55e); }

.bheem-section .character-name { color: #92400e; text-shadow: 2px 2px 4px rgba(0,0,0,0.1); }
.bheem-section .character-desc { color: #78350f; }
.bheem-section .character-traits li {
  background: rgba(146, 64, 14, 0.1);
  border-color: rgba(146, 64, 14, 0.2);
  color: #92400e;
}

/* Chhota Bheem Art */
.bheem-art { position: relative; width: 260px; height: 400px; }

.bheem-body { position: relative; width: 100%; height: 100%; }

.bheem-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 160px;
  height: 150px;
  background: radial-gradient(circle at 35% 30%, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 50% 50% 45% 45%;
  z-index: 2;
}

.bheem-hair {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 140px;
  height: 40px;
}

.bh-hair {
  position: absolute;
  background: linear-gradient(180deg, #1a1a1a, #2d2d2d);
  border-radius: 50%;
}

.h1 { width: 60px; height: 35px; top: 0; left: 35px; }
.h2 { width: 40px; height: 30px; top: 5px; left: 10px; }
.h3 { width: 40px; height: 30px; top: 5px; left: 90px; }

.bheem-eyes {
  position: absolute;
  top: 60px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 35px;
}

.bh-eye {
  width: 28px;
  height: 28px;
  background: #fff;
  border: 2px solid #1a1a1a;
  border-radius: 50%;
  position: relative;
  animation: bh-blink 4s infinite;
}

.bh-pupil {
  position: absolute;
  top: 35%;
  left: 40%;
  width: 10px;
  height: 10px;
  background: #1a1a1a;
  border-radius: 50%;
}

@keyframes bh-blink {
  0%, 90%, 100% { height: 28px; }
  93% { height: 3px; }
}

.bheem-brows {
  position: absolute;
  top: 48px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 40px;
}

.bh-brow {
  width: 30px;
  height: 5px;
  background: #1a1a1a;
  border-radius: 3px;
}

.bh-brow-left { transform: rotate(-5deg); }
.bh-brow-right { transform: rotate(5deg); }

.bh-nose {
  position: absolute;
  top: 95px;
  left: 50%;
  transform: translateX(-50%);
  width: 12px;
  height: 8px;
  background: #b8860b;
  border-radius: 50%;
}

.bh-mouth {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 20px;
  border: 3px solid #1a1a1a;
  border-top: none;
  border-radius: 0 0 40px 40px;
  background: #fff;
}

.bheem-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 130px;
  height: 220px;
  z-index: 1;
}

.bh-dhoti {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 120px;
  background: linear-gradient(180deg, #f97316, #ea580c);
  border: 3px solid #c2410c;
  border-radius: 20% 20% 10% 10%;
}

.bh-arm {
  position: absolute;
  width: 30px;
  height: 70px;
  background: linear-gradient(180deg, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 20px;
  top: 0;
}

.bh-arm-left { left: -20px; transform: rotate(-15deg); animation: bh-wave 3s ease-in-out infinite; }
.bh-arm-right { right: -20px; transform: rotate(15deg); }

@keyframes bh-wave {
  0%, 80%, 100% { transform: rotate(-15deg); }
  85%, 90% { transform: rotate(-40deg); }
}

.bh-legs {
  position: absolute;
  bottom: -5px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
}

.bh-leg {
  width: 28px;
  height: 50px;
  background: linear-gradient(180deg, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 10px 10px 5px 5px;
}

/* ============================================================
   11. DORA SECTION
   ============================================================ */
.dora-section {
  background: linear-gradient(180deg, #c7f0fc 0%, #a8e6f0 25%, #b5e8b8 55%, #8fd98f 100%);
}

.bg-jungle-sky { position: absolute; inset: 0; }

/* Rainbow */
.bg-rainbow {
  position: absolute;
  top: 10%;
  left: 50%;
  transform: translateX(-50%);
  width: 600px;
  height: 300px;
  pointer-events: none;
  opacity: 0.5;
}

.rainbow-arc {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  border-style: solid;
  border-bottom: none;
  border-radius: 50% 50% 0 0;
  border-width: 12px;
}

.arc-1 { width: 580px; height: 290px; border-color: #ef4444; }
.arc-2 { width: 556px; height: 278px; border-color: #f97316; }
.arc-3 { width: 532px; height: 266px; border-color: #facc15; }
.arc-4 { width: 508px; height: 254px; border-color: #22c55e; }
.arc-5 { width: 484px; height: 242px; border-color: #3b82f6; }

/* Mountains */
.bg-mountains {
  position: absolute;
  bottom: 100px;
  left: 0;
  right: 0;
  height: 200px;
  pointer-events: none;
}

.mountain {
  position: absolute;
  bottom: 0;
  border-radius: 50% 50% 0 0;
}

.mountain-1 { left: -30px; width: 250px; height: 180px; background: linear-gradient(180deg, #94a3b8, #64748b); clip-path: polygon(0 100%, 50% 0, 100% 100%); border-radius: 0; }
.mountain-2 { left: 30%; width: 300px; height: 220px; background: linear-gradient(180deg, #78716c, #57534e); clip-path: polygon(0 100%, 50% 0, 100% 100%); border-radius: 0; }
.mountain-3 { right: -30px; width: 220px; height: 160px; background: linear-gradient(180deg, #94a3b8, #64748b); clip-path: polygon(0 100%, 50% 0, 100% 100%); border-radius: 0; }

/* River */
.bg-river {
  position: absolute;
  bottom: 60px;
  left: 0;
  right: 0;
  height: 50px;
  background: linear-gradient(180deg, #38bdf8, #0ea5e9 50%, #0284c7);
  border-radius: 50% 50% 0 0 / 20px 20px 0 0;
  opacity: 0.8;
}

/* Jungle trees */
.bg-jungle-trees {
  position: absolute;
  bottom: 100px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 5%;
  pointer-events: none;
}

.jungle-tree { position: relative; }
.jt-1 { width: 90px; height: 150px; }
.jt-2 { width: 80px; height: 130px; }
.jt-3 { width: 70px; height: 120px; }

.jt-trunk {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 60px;
  background: linear-gradient(180deg, #8b6f47, #6d5a3f);
  border-radius: 4px;
}

.jt-crown {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 90px;
  height: 100px;
  background: radial-gradient(circle, #4ade80, #22c55e 70%, #16a34a);
  border-radius: 50%;
  animation: tree-sway 5s ease-in-out infinite;
  transform-origin: bottom center;
}

@keyframes tree-sway {
  0%, 100% { transform: translateX(-50%) rotate(-2deg); }
  50% { transform: translateX(-50%) rotate(2deg); }
}

.dora-section .character-name { color: #166534; text-shadow: 2px 2px 4px rgba(0,0,0,0.1); }
.dora-section .character-desc { color: #14532d; }
.dora-section .character-traits li {
  background: rgba(22, 101, 52, 0.1);
  border-color: rgba(22, 101, 52, 0.2);
  color: #166534;
}

/* Dora Art */
.dora-art { position: relative; width: 260px; height: 400px; }

.dora-body { position: relative; width: 100%; height: 100%; }

.dora-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 160px;
  height: 160px;
  background: radial-gradient(circle at 35% 30%, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 50% 50% 45% 45%;
  z-index: 2;
}

.dora-hair {
  position: absolute;
  top: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 170px;
  height: 60px;
}

.dora-hair-top {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 150px;
  height: 50px;
  background: linear-gradient(180deg, #8b4513, #652f0d);
  border-radius: 50% 50% 30% 30%;
}

.dora-hair-left {
  position: absolute;
  top: 20px;
  left: -5px;
  width: 40px;
  height: 80px;
  background: linear-gradient(180deg, #8b4513, #652f0d);
  border-radius: 50% 30% 30% 50%;
}

.dora-hair-right {
  position: absolute;
  top: 20px;
  right: -5px;
  width: 40px;
  height: 80px;
  background: linear-gradient(180deg, #8b4513, #652f0d);
  border-radius: 30% 50% 50% 30%;
}

.dora-eyes {
  position: absolute;
  top: 65px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 35px;
}

.do-eye {
  width: 30px;
  height: 35px;
  background: #fff;
  border: 2px solid #1a1a1a;
  border-radius: 50%;
  position: relative;
  animation: do-blink 4s infinite;
}

.do-pupil {
  position: absolute;
  top: 35%;
  left: 35%;
  width: 12px;
  height: 12px;
  background: #3b82f6;
  border-radius: 50%;
}

.do-pupil::after {
  content: '';
  position: absolute;
  top: 2px;
  right: 2px;
  width: 4px;
  height: 4px;
  background: #fff;
  border-radius: 50%;
}

@keyframes do-blink {
  0%, 90%, 100% { height: 35px; }
  93% { height: 4px; }
}

.do-nose {
  position: absolute;
  top: 105px;
  left: 50%;
  transform: translateX(-50%);
  width: 10px;
  height: 8px;
  background: #d4a070;
  border-radius: 50%;
}

.do-mouth {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  width: 35px;
  height: 18px;
  border: 3px solid #c44545;
  border-top: none;
  border-radius: 0 0 35px 35px;
  background: #ff6b6b;
}

.dora-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 140px;
  height: 220px;
  background: linear-gradient(180deg, #c026d3, #a21caf);
  border: 3px solid #86198f;
  border-radius: 40% 40% 20% 20%;
  z-index: 1;
}

.do-backpack {
  position: absolute;
  top: -15px;
  left: 50%;
  transform: translateX(-50%);
  width: 60px;
  height: 50px;
  background: linear-gradient(180deg, #facc15, #eab308);
  border: 3px solid #a16207;
  border-radius: 15px;
  z-index: 3;
}

.do-backpack::after {
  content: '';
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 20px;
  border: 2px solid #a16207;
  border-radius: 8px;
}

.do-arm {
  position: absolute;
  width: 30px;
  height: 65px;
  background: linear-gradient(180deg, #c026d3, #a21caf);
  border: 3px solid #86198f;
  border-radius: 20px;
  top: 20px;
}

.do-arm-left { left: -20px; transform: rotate(-15deg); animation: do-wave 3s ease-in-out infinite; }
.do-arm-right { right: -20px; transform: rotate(15deg); }

@keyframes do-wave {
  0%, 80%, 100% { transform: rotate(-15deg); }
  85%, 90% { transform: rotate(-35deg); }
}

.do-legs {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 12px;
}

.do-leg {
  width: 30px;
  height: 55px;
  background: linear-gradient(180deg, #facc15, #eab308);
  border: 3px solid #a16207;
  border-radius: 10px 10px 5px 5px;
}

/* ============================================================
   12. MOTU & PATLU SECTION
   ============================================================ */
.motu-patlu-section {
  background: linear-gradient(180deg, #fef3c7 0%, #fde68a 30%, #fbbf24 60%, #f59e0b 100%);
}

.bg-town-sky { position: absolute; inset: 0; }

.bg-town-clouds { position: absolute; inset: 0; pointer-events: none; }
.motu-patlu-section .cloud-1 { width: 150px; height: 45px; top: 12%; left: -80px; animation: cloud-move 35s linear infinite; background: rgba(255,255,255,0.6); }
.motu-patlu-section .cloud-1::before { width: 55px; height: 55px; top: -22px; left: 18px; }
.motu-patlu-section .cloud-1::after { width: 45px; height: 45px; top: -16px; left: 70px; }

.motu-patlu-section .cloud-2 { width: 130px; height: 40px; top: 25%; right: -70px; animation: cloud-move-rev 40s linear infinite; background: rgba(255,255,255,0.6); }
.motu-patlu-section .cloud-2::before { width: 50px; height: 50px; top: -20px; left: 15px; }
.motu-patlu-section .cloud-2::after { width: 40px; height: 40px; top: -15px; left: 60px; }

/* Buildings */
.bg-buildings {
  position: absolute;
  bottom: 80px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-around;
  align-items: flex-end;
  padding: 0 5%;
  pointer-events: none;
}

.town-building { position: relative; }

.tb-1 { width: 120px; height: 160px; }
.tb-2 { width: 100px; height: 130px; }
.tb-3 { width: 130px; height: 150px; }

.tb-roof {
  width: 100%;
  height: 30px;
  background: linear-gradient(135deg, #b45309, #92400e);
  clip-path: polygon(0 100%, 50% 0, 100% 100%);
}

.town-building .tb-windows {
  position: absolute;
  top: 35px;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;
  height: 100px;
  background:
    linear-gradient(135deg, #87ceeb 25%, transparent 25%) 0 0 / 35px 35px,
    linear-gradient(225deg, #87ceeb 25%, transparent 25%) 35px 0 / 35px 35px,
    linear-gradient(315deg, #87ceeb 25%, transparent 25%) 0 35px / 35px 35px,
    linear-gradient(45deg, #87ceeb 25%, transparent 25%) 35px 35px / 35px 35px;
  background-color: #d4a017;
  border: 2px solid #92400e;
  border-radius: 4px;
}

.bg-road {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 80px;
  background: linear-gradient(180deg, #4b5563, #374151);
}

.bg-road::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  right: 0;
  height: 4px;
  background: repeating-linear-gradient(90deg, #fbbf24 0, #fbbf24 30px, transparent 30px, transparent 60px);
  transform: translateY(-50%);
}

.bg-town-trees {
  position: absolute;
  bottom: 80px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 2%;
  pointer-events: none;
}

.motu-patlu-section .character-name { color: #78350f; text-shadow: 2px 2px 4px rgba(0,0,0,0.1); }
.motu-patlu-section .character-desc { color: #92400e; }
.motu-patlu-section .character-traits li {
  background: rgba(120, 53, 15, 0.1);
  border-color: rgba(120, 53, 15, 0.2);
  color: #78350f;
}

/* Motu & Patlu Art */
.motu-patlu-art {
  position: relative;
  width: 400px;
  height: 380px;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  gap: 30px;
}

/* Motu (fat, left) */
.motu-body {
  position: relative;
  width: 170px;
  height: 320px;
  animation: motu-breathe 3s ease-in-out infinite;
}

@keyframes motu-breathe {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.03); }
}

.motu-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 130px;
  height: 120px;
  background: radial-gradient(circle at 35% 30%, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 50%;
  z-index: 2;
}

.motu-hair {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 120px;
  height: 30px;
}

.mp-hair {
  position: absolute;
  background: linear-gradient(180deg, #1a1a1a, #2d2d2d);
  border-radius: 50%;
}

.motu-hair .h1 { width: 60px; height: 25px; top: 0; left: 30px; }
.motu-hair .h2 { width: 35px; height: 22px; top: 5px; left: 5px; }

.motu-eyes {
  position: absolute;
  top: 45px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 30px;
}

.mp-eye {
  width: 15px;
  height: 15px;
  background: #1a1a1a;
  border-radius: 50%;
  animation: mp-blink 4s infinite;
}

@keyframes mp-blink {
  0%, 90%, 100% { height: 15px; }
  93% { height: 2px; }
}

.motu-nose {
  position: absolute;
  top: 65px;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 15px;
  background: #d4a070;
  border-radius: 50%;
}

.motu-mustache {
  position: absolute;
  top: 75px;
  left: 50%;
  transform: translateX(-50%);
  width: 70px;
  height: 15px;
  background: #1a1a1a;
  border-radius: 50%;
}

.motu-mouth {
  position: absolute;
  bottom: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: 25px;
  height: 12px;
  border: 3px solid #c44545;
  border-top: none;
  border-radius: 0 0 25px 25px;
  background: #ff6b6b;
}

.motu-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 150px;
  height: 200px;
  background: linear-gradient(180deg, #dc2626, #b91c1c);
  border: 3px solid #991b1b;
  border-radius: 40% 40% 25% 25%;
  z-index: 1;
}

.mp-arm {
  position: absolute;
  width: 35px;
  height: 70px;
  background: linear-gradient(180deg, #dc2626, #b91c1c);
  border: 3px solid #991b1b;
  border-radius: 25px;
  top: 15px;
}

.mp-arm-left { left: -25px; transform: rotate(-15deg); }
.mp-arm-right { right: -25px; transform: rotate(15deg); animation: mp-wave 3s ease-in-out infinite; }

@keyframes mp-wave {
  0%, 80%, 100% { transform: rotate(15deg); }
  85%, 90% { transform: rotate(35deg); }
}

.mp-legs {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 15px;
}

.mp-leg {
  width: 35px;
  height: 50px;
  background: linear-gradient(180deg, #4d7c0f, #3f6212);
  border: 3px solid #365314;
  border-radius: 10px 10px 5px 5px;
}

/* Patlu (thin, right) */
.patlu-body {
  position: relative;
  width: 130px;
  height: 340px;
  animation: patlu-breathe 3.5s ease-in-out infinite;
}

@keyframes patlu-breathe {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.02); }
}

.patlu-head {
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 110px;
  background: radial-gradient(circle at 35% 30%, #f4d4a8, #e0b87a);
  border: 3px solid #b8860b;
  border-radius: 50% 50% 45% 45%;
  z-index: 2;
}

.patlu-hair {
  position: absolute;
  top: -5px;
  left: 50%;
  transform: translateX(-50%);
  width: 90px;
  height: 25px;
}

.pl-hair {
  position: absolute;
  background: linear-gradient(180deg, #1a1a1a, #2d2d2d);
  border-radius: 50%;
}

.pl-hair .h1 { width: 45px; height: 22px; top: 0; left: 22px; }
.pl-hair .h2 { width: 25px; height: 18px; top: 3px; left: 0; }
.pl-hair .h3 { width: 25px; height: 18px; top: 3px; left: 65px; }

.patlu-glasses {
  position: absolute;
  top: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 5px;
}

.pl-glass {
  width: 30px;
  height: 25px;
  background: rgba(255, 255, 255, 0.3);
  border: 3px solid #1a1a1a;
  border-radius: 50%;
}

.pl-glass-bridge {
  width: 8px;
  height: 3px;
  background: #1a1a1a;
  align-self: center;
}

.patlu-nose {
  position: absolute;
  top: 70px;
  left: 50%;
  transform: translateX(-50%);
  width: 8px;
  height: 6px;
  background: #d4a070;
  border-radius: 50%;
}

.patlu-mouth {
  position: absolute;
  bottom: 15px;
  left: 50%;
  transform: translateX(-50%);
  width: 20px;
  height: 10px;
  border: 2px solid #c44545;
  border-top: none;
  border-radius: 0 0 20px 20px;
}

.patlu-torso {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 100px;
  height: 220px;
  background: linear-gradient(180deg, #facc15, #eab308);
  border: 3px solid #a16207;
  border-radius: 35% 35% 20% 20%;
  z-index: 1;
}

.pl-arm {
  position: absolute;
  width: 25px;
  height: 80px;
  background: linear-gradient(180deg, #facc15, #eab308);
  border: 3px solid #a16207;
  border-radius: 20px;
  top: 10px;
}

.pl-arm-left { left: -18px; transform: rotate(-10deg); animation: pl-wave 3s ease-in-out infinite; }
.pl-arm-right { right: -18px; transform: rotate(10deg); }

@keyframes pl-wave {
  0%, 80%, 100% { transform: rotate(-10deg); }
  85%, 90% { transform: rotate(-30deg); }
}

.pl-legs {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 10px;
}

.pl-leg {
  width: 25px;
  height: 55px;
  background: linear-gradient(180deg, #1e3a5f, #16213e);
  border: 3px solid #0f1a35;
  border-radius: 10px 10px 5px 5px;
}

/* ============================================================
   13. ABOUT SECTION
   ============================================================ */
.about-section {
  padding: var(--sp-10) var(--sp-4);
  background: linear-gradient(180deg, #0f0c29 0%, #1a1a4e 50%, #16213e 100%);
  position: relative;
  overflow: hidden;
}

.about-section::before {
  content: '';
  position: absolute;
  top: -100px;
  left: 50%;
  transform: translateX(-50%);
  width: 600px;
  height: 200px;
  background: radial-gradient(ellipse, rgba(108, 92, 231, 0.15), transparent 70%);
  pointer-events: none;
}

.about-content {
  max-width: var(--max-w);
  margin: 0 auto;
  text-align: center;
  position: relative;
  z-index: 1;
}

.about-section .section-title {
  margin-bottom: var(--sp-4);
}

.about-text {
  font-size: 1.15rem;
  line-height: 1.8;
  color: var(--neutral-300);
  max-width: 800px;
  margin: 0 auto var(--sp-8);
}

.about-features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: var(--sp-4);
  margin-bottom: var(--sp-8);
}

.feature-card {
  padding: var(--sp-5) var(--sp-3);
  border-radius: var(--radius);
  background: var(--glass-bg);
  border: 1px solid var(--glass-border);
  backdrop-filter: var(--glass-blur);
  -webkit-backdrop-filter: var(--glass-blur);
  transition: all var(--t-med) var(--ease-bounce);
}

.feature-card:hover {
  transform: translateY(-8px);
  box-shadow: var(--shadow-lg);
}

.feature-icon {
  width: 60px;
  height: 60px;
  margin: 0 auto var(--sp-2);
  border-radius: 50%;
}

.icon-html { background: linear-gradient(135deg, #e34c26, #f06529); box-shadow: 0 4px 20px rgba(230, 76, 38, 0.4); }
.icon-css { background: linear-gradient(135deg, #264de4, #2965f1); box-shadow: 0 4px 20px rgba(41, 101, 241, 0.4); }
.icon-nojs { background: linear-gradient(135deg, #f7df1e, #e6c300); box-shadow: 0 4px 20px rgba(247, 223, 30, 0.4); }
.icon-responsive { background: linear-gradient(135deg, #00cec9, #098b8b); box-shadow: 0 4px 20px rgba(0, 206, 201, 0.4); }

.feature-card h3 {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: var(--sp-1);
}

.feature-card p {
  font-size: 0.9rem;
  color: var(--neutral-400);
}

.about-tech h3 {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--white);
  margin-bottom: var(--sp-4);
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--sp-2);
  justify-content: center;
}

.tech-tag {
  padding: 8px 20px;
  background: linear-gradient(135deg, rgba(108, 92, 231, 0.2), rgba(0, 206, 201, 0.2));
  border: 1px solid rgba(108, 92, 231, 0.3);
  border-radius: 50px;
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--primary-light);
  transition: all var(--t-fast) var(--ease);
}

.tech-tag:hover {
  transform: translateY(-3px);
  background: linear-gradient(135deg, rgba(108, 92, 231, 0.4), rgba(0, 206, 201, 0.4));
  color: var(--white);
}

/* ============================================================
   14. FOOTER
   ============================================================ */
.footer {
  padding: var(--sp-8) var(--sp-4) var(--sp-5);
  background: linear-gradient(180deg, #16213e 0%, #0a0a1f 100%);
  border-top: 1px solid var(--glass-border);
  text-align: center;
}

.footer-content {
  max-width: var(--max-w);
  margin: 0 auto;
}

.footer-brand {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--sp-1);
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: var(--sp-2);
}

.footer-tagline {
  color: var(--neutral-400);
  font-size: 1rem;
  margin-bottom: var(--sp-4);
}

.footer-links {
  display: flex;
  justify-content: center;
  gap: var(--sp-4);
  margin-bottom: var(--sp-4);
}

.footer-links a {
  color: var(--neutral-300);
  font-size: 0.95rem;
  transition: color var(--t-fast) var(--ease);
}

.footer-links a:hover { color: var(--white); }

.footer-credit {
  font-size: 0.85rem;
  color: var(--neutral-500);
  padding-top: var(--sp-3);
  border-top: 1px solid rgba(255, 255, 255, 0.05);
}

/* ============================================================
   15. RESPONSIVE DESIGN
   ============================================================ */

/* Tablet */
@media (max-width: 1024px) {
  .character-content {
    flex-direction: column;
    text-align: center;
    gap: var(--sp-5);
  }

  .pikachu-reverse .character-content {
    flex-direction: column;
  }

  .character-info {
    max-width: 600px;
  }

  .character-traits { justify-content: center; }

  .char-art { min-width: 250px; }

  .nav-links { gap: var(--sp-2); }
  .nav-links a { font-size: 0.85rem; }
}

/* Mobile */
@media (max-width: 768px) {
  :root {
    --nav-h: 60px;
  }

  .nav-burger { display: flex; }

  .nav-links {
    position: fixed;
    top: var(--nav-h);
    left: 0;
    right: 0;
    flex-direction: column;
    background: rgba(10, 10, 20, 0.95);
    backdrop-filter: var(--glass-blur);
    -webkit-backdrop-filter: var(--glass-blur);
    padding: var(--sp-4);
    gap: var(--sp-3);
    transform: translateY(-150%);
    transition: transform var(--t-med) var(--ease);
    border-bottom: 1px solid var(--glass-border);
  }

  .nav-toggle:checked ~ .nav-links {
    transform: translateY(0);
  }

  .nav-toggle:checked ~ .nav-burger span:nth-child(1) {
    transform: rotate(45deg) translate(6px, 6px);
  }
  .nav-toggle:checked ~ .nav-burger span:nth-child(2) {
    opacity: 0;
  }
  .nav-toggle:checked ~ .nav-burger span:nth-child(3) {
    transform: rotate(-45deg) translate(6px, -6px);
  }

  .hero-cta { flex-direction: column; align-items: center; }

  .featured-grid {
    grid-template-columns: 1fr 1fr;
  }

  .character-section { padding: var(--sp-8) var(--sp-3); }

  .char-art { transform: scale(0.8); }

  .motu-patlu-art { gap: 10px; transform: scale(0.85); }

  .bg-palace { width: 300px; }

  .bg-rainbow { width: 400px; }

  .bg-houses, .bg-buildings { flex-wrap: wrap; }
}

/* Small mobile */
@media (max-width: 480px) {
  .hero-title { font-size: 2.5rem; }

  .featured-grid { grid-template-columns: 1fr; }

  .char-art { transform: scale(0.65); }

  .motu-patlu-art { transform: scale(0.6); gap: 5px; }

  .bg-rainbow { width: 300px; }

  .bg-palace { width: 250px; }

  .about-features { grid-template-columns: 1fr; }

  .footer-links { flex-wrap: wrap; gap: var(--sp-2); }

  .section-title { font-size: 1.8rem; }
  .character-name { font-size: 2rem; }
}

/* Large desktop scaling */
@media (min-width: 1600px) {
  .char-art { transform: scale(1.15); }
}
