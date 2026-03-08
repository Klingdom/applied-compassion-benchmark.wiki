Welcome to the applied-compassion-benchmark wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Applied Compassion Benchmark — Does Your Institution Care?</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:wght@300;400&family=Syne:wght@400;600;700;800&display=swap" rel="stylesheet">

<style>
/* ═══════════════════════════════════════════════════
   RESET & ROOT
═══════════════════════════════════════════════════ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --navy:    #070E1A;
  --deep:    #0D1B2A;
  --mid:     #122236;
  --panel:   #0F1C2D;
  --gold:    #C49A22;
  --gold-lt: #E8C060;
  --teal:    #1ABFD4;
  --teal-dk: #0F8FA0;
  --cream:   #EDE8DF;
  --gray:    #7A8899;
  --lgray:   #A8B6C4;
  --border:  rgba(196,154,34,0.18);
  --border2: rgba(255,255,255,0.06);

  --awr: #2962FF;
  --emp: #AD1457;
  --act: #00695C;
  --equ: #E64A19;
  --bnd: #6A1B9A;
  --acc: #2E7D32;
  --sys: #E65100;
  --int: #37474F;

  --font-display: 'Syne', sans-serif;
  --font-serif: 'Cormorant Garamond', serif;
  --font-mono: 'DM Mono', monospace;
}

html { scroll-behavior: smooth; }

body {
  background: var(--navy);
  color: var(--cream);
  font-family: var(--font-serif);
  font-size: 18px;
  line-height: 1.7;
  overflow-x: hidden;
  cursor: crosshair;
}

/* ═══════════════════════════════════════════════════
   NOISE OVERLAY
═══════════════════════════════════════════════════ */
body::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.035'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 9999;
  opacity: 0.6;
}

/* ═══════════════════════════════════════════════════
   CUSTOM CURSOR
═══════════════════════════════════════════════════ */
.cursor-dot {
  position: fixed;
  width: 8px; height: 8px;
  background: var(--gold);
  border-radius: 50%;
  pointer-events: none;
  z-index: 10000;
  transform: translate(-50%, -50%);
  transition: transform 0.1s ease, width 0.3s, height 0.3s, opacity 0.3s;
  mix-blend-mode: screen;
}
.cursor-ring {
  position: fixed;
  width: 36px; height: 36px;
  border: 1px solid rgba(196,154,34,0.4);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transform: translate(-50%, -50%);
  transition: transform 0.15s ease, width 0.4s, height 0.4s, border-color 0.3s;
}
body:hover .cursor-dot { opacity: 1; }

/* ═══════════════════════════════════════════════════
   HERO
═══════════════════════════════════════════════════ */
#hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  position: relative;
  padding: 60px 24px;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 80% 60% at 50% 0%, rgba(196,154,34,0.08) 0%, transparent 70%),
    radial-gradient(ellipse 50% 40% at 20% 80%, rgba(26,191,212,0.06) 0%, transparent 60%),
    radial-gradient(ellipse 60% 50% at 80% 50%, rgba(173,20,87,0.04) 0%, transparent 60%);
}

.hero-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(196,154,34,0.04) 1px, transparent 1px),
    linear-gradient(90deg, rgba(196,154,34,0.04) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse 80% 70% at 50% 50%, black 0%, transparent 80%);
}

.eyebrow {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.3em;
  color: var(--gold);
  text-transform: uppercase;
  margin-bottom: 28px;
  opacity: 0;
  animation: fadeUp 0.8s 0.2s forwards;
}

.hero-title {
  font-family: var(--font-display);
  font-size: clamp(52px, 9vw, 120px);
  font-weight: 800;
  line-height: 0.92;
  letter-spacing: -0.03em;
  margin-bottom: 32px;
  opacity: 0;
  animation: fadeUp 0.9s 0.4s forwards;
}

.hero-title em {
  font-style: italic;
  font-weight: 300;
  font-family: var(--font-serif);
  color: var(--gold);
  display: block;
  font-size: clamp(44px, 7.5vw, 100px);
}

.hero-sub {
  font-family: var(--font-serif);
  font-size: clamp(18px, 2.5vw, 26px);
  font-style: italic;
  color: var(--lgray);
  max-width: 640px;
  margin: 0 auto 48px;
  opacity: 0;
  animation: fadeUp 1s 0.6s forwards;
}

.hero-question {
  font-family: var(--font-display);
  font-size: clamp(14px, 2vw, 18px);
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--cream);
  border: 1px solid var(--border);
  padding: 18px 40px;
  display: inline-block;
  position: relative;
  opacity: 0;
  animation: fadeUp 1s 0.8s forwards;
  transition: border-color 0.3s, color 0.3s;
  cursor: pointer;
}
.hero-question::before {
  content: '';
  position: absolute;
  inset: -1px;
  background: linear-gradient(135deg, var(--gold), var(--teal));
  opacity: 0;
  transition: opacity 0.3s;
  z-index: -1;
}
.hero-question:hover { border-color: var(--gold); color: var(--gold); }

.scroll-invite {
  position: absolute;
  bottom: 40px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  opacity: 0;
  animation: fadeUp 1s 1.4s forwards;
}
.scroll-invite span {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.25em;
  color: var(--gray);
  text-transform: uppercase;
}
.scroll-line {
  width: 1px;
  height: 48px;
  background: linear-gradient(to bottom, var(--gold), transparent);
  animation: scrollPulse 2s infinite;
}

/* ═══════════════════════════════════════════════════
   INTRO STATEMENT
═══════════════════════════════════════════════════ */
#intro {
  max-width: 900px;
  margin: 0 auto;
  padding: 120px 40px;
  text-align: center;
}

.big-statement {
  font-family: var(--font-serif);
  font-size: clamp(28px, 4vw, 52px);
  font-weight: 300;
  line-height: 1.3;
  color: var(--cream);
}

.big-statement strong {
  font-weight: 600;
  color: var(--gold);
}

.intro-body {
  margin-top: 40px;
  font-size: 18px;
  color: var(--lgray);
  max-width: 640px;
  margin: 40px auto 0;
  line-height: 1.8;
}

/* ═══════════════════════════════════════════════════
   DIAGNOSTIC TICKER
═══════════════════════════════════════════════════ */
.ticker-wrap {
  overflow: hidden;
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: 16px 0;
  background: var(--deep);
}
.ticker {
  display: flex;
  white-space: nowrap;
  animation: ticker 40s linear infinite;
}
.ticker-item {
  font-family: var(--font-mono);
  font-size: 12px;
  letter-spacing: 0.15em;
  color: var(--gray);
  padding: 0 60px;
  text-transform: uppercase;
}
.ticker-item span { color: var(--gold); margin-right: 8px; }

/* ═══════════════════════════════════════════════════
   DIMENSION WHEEL SECTION
═══════════════════════════════════════════════════ */
#dimensions {
  padding: 100px 0 60px;
  text-align: center;
}

.section-label {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 20px;
}

.section-title {
  font-family: var(--font-display);
  font-size: clamp(36px, 5vw, 64px);
  font-weight: 800;
  letter-spacing: -0.02em;
  margin-bottom: 16px;
}

.section-sub {
  font-family: var(--font-serif);
  font-size: 20px;
  font-style: italic;
  color: var(--lgray);
  margin-bottom: 60px;
}

/* Dimension Orbit */
.orbit-container {
  position: relative;
  width: min(700px, 90vw);
  height: min(700px, 90vw);
  margin: 0 auto 80px;
}

.orbit-center {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  width: 140px; height: 140px;
  border-radius: 50%;
  background: var(--deep);
  border: 1px solid var(--border);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  z-index: 10;
  cursor: pointer;
  transition: transform 0.4s ease, border-color 0.3s;
}
.orbit-center:hover {
  transform: translate(-50%, -50%) scale(1.08);
  border-color: var(--gold);
}
.orbit-center-label {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.2em;
  color: var(--gray);
  text-transform: uppercase;
}
.orbit-center-score {
  font-family: var(--font-display);
  font-size: 36px;
  font-weight: 800;
  color: var(--gold);
  line-height: 1;
}

/* Orbit ring */
.orbit-ring {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  border: 1px solid var(--border2);
}
.orbit-ring-2 {
  position: absolute;
  inset: 15%;
  border-radius: 50%;
  border: 1px dashed rgba(196,154,34,0.08);
}

/* Dim node */
.dim-node {
  position: absolute;
  width: 88px; height: 88px;
  border-radius: 50%;
  border: 2px solid transparent;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: transform 0.3s ease, border-color 0.3s, box-shadow 0.3s;
  transform: translate(-50%, -50%);
  background: var(--panel);
  z-index: 5;
}
.dim-node:hover {
  transform: translate(-50%, -50%) scale(1.12);
  box-shadow: 0 0 30px var(--node-color, var(--gold));
}
.dim-node.active {
  border-color: var(--node-color, var(--gold));
  box-shadow: 0 0 40px var(--node-color, var(--gold));
}
.dim-node-code {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 400;
  letter-spacing: 0.1em;
  color: var(--node-color, var(--gold));
}
.dim-node-name {
  font-family: var(--font-display);
  font-size: 8.5px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--lgray);
  margin-top: 2px;
  text-align: center;
  line-height: 1.2;
  padding: 0 4px;
}
.dim-node-score {
  font-family: var(--font-display);
  font-size: 18px;
  font-weight: 800;
  color: var(--cream);
  line-height: 1;
  margin-top: 3px;
}

/* Connector lines */
.orbit-connector {
  position: absolute;
  top: 50%; left: 50%;
  width: 50%;
  height: 1px;
  background: linear-gradient(to right, rgba(196,154,34,0.15), transparent);
  transform-origin: left center;
  pointer-events: none;
}

/* ═══════════════════════════════════════════════════
   DIMENSION EXPLORER PANEL
═══════════════════════════════════════════════════ */
#explorer {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px 120px;
}

.explorer-panel {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: 2px;
  background: var(--border);
  border: 1px solid var(--border);
  min-height: 600px;
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.5s ease, transform 0.5s ease;
}
.explorer-panel.visible {
  opacity: 1;
  transform: translateY(0);
}

.explorer-sidebar {
  background: var(--panel);
  padding: 32px 0;
  overflow-y: auto;
}

.sidebar-dim-header {
  padding: 16px 24px;
  border-bottom: 1px solid var(--border2);
  margin-bottom: 8px;
}
.sidebar-dim-name {
  font-family: var(--font-display);
  font-size: 22px;
  font-weight: 800;
  letter-spacing: -0.01em;
  color: var(--cream);
}
.sidebar-dim-q {
  font-family: var(--font-serif);
  font-size: 13px;
  font-style: italic;
  color: var(--lgray);
  margin-top: 6px;
  line-height: 1.5;
}

.sub-btn {
  display: block;
  width: 100%;
  text-align: left;
  background: none;
  border: none;
  padding: 14px 24px;
  cursor: pointer;
  position: relative;
  transition: background 0.2s;
  border-left: 3px solid transparent;
}
.sub-btn:hover { background: rgba(255,255,255,0.04); }
.sub-btn.active {
  background: rgba(196,154,34,0.08);
  border-left-color: var(--gold);
}
.sub-btn-code {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.15em;
  color: var(--gold);
  margin-bottom: 3px;
}
.sub-btn-name {
  font-family: var(--font-display);
  font-size: 14px;
  font-weight: 600;
  color: var(--cream);
  letter-spacing: 0.01em;
}
.sub-btn-q {
  font-family: var(--font-serif);
  font-size: 12px;
  font-style: italic;
  color: var(--gray);
  margin-top: 3px;
  line-height: 1.4;
}

.explorer-content {
  background: var(--deep);
  padding: 48px;
  overflow-y: auto;
  max-height: 700px;
}

.content-eyebrow {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 12px;
}

.content-title {
  font-family: var(--font-display);
  font-size: 36px;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--cream);
  margin-bottom: 8px;
}

.content-question {
  font-family: var(--font-serif);
  font-size: 20px;
  font-style: italic;
  color: var(--lgray);
  border-left: 3px solid var(--gold);
  padding-left: 20px;
  margin-bottom: 40px;
  line-height: 1.5;
}

/* Quote cards in explorer */
.quote-card {
  margin-bottom: 24px;
  position: relative;
  overflow: hidden;
}
.quote-card-label {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--card-color, var(--gold));
  margin-bottom: 10px;
  display: flex;
  align-items: center;
  gap: 10px;
}
.quote-card-label::after {
  content: '';
  flex: 1;
  height: 1px;
  background: var(--card-color, var(--gold));
  opacity: 0.2;
}
.quote-card-text {
  font-family: var(--font-serif);
  font-size: 19px;
  font-style: italic;
  line-height: 1.7;
  color: var(--cream);
  padding: 20px 24px;
  background: rgba(255,255,255,0.03);
  border-left: 3px solid var(--card-color, var(--gold));
  position: relative;
}
.quote-card-text::before {
  content: '\201C';
  position: absolute;
  top: -12px; left: 14px;
  font-size: 60px;
  color: var(--card-color, var(--gold));
  opacity: 0.2;
  line-height: 1;
  font-family: var(--font-serif);
}
.quote-card-source {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--gray);
  padding: 10px 24px 0;
  text-align: right;
}

/* Bonus question */
.bonus-card {
  margin-top: 32px;
  padding: 32px;
  border: 1px solid rgba(20,90,50,0.4);
  background: rgba(20,90,50,0.06);
  position: relative;
  overflow: hidden;
}
.bonus-card::before {
  content: '?';
  position: absolute;
  right: -20px; top: -30px;
  font-family: var(--font-display);
  font-size: 180px;
  font-weight: 800;
  color: rgba(20,90,50,0.08);
  line-height: 1;
  pointer-events: none;
}
.bonus-card-label {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: #4CAF50;
  margin-bottom: 14px;
}
.bonus-card-q {
  font-family: var(--font-display);
  font-size: 19px;
  font-weight: 600;
  color: var(--cream);
  line-height: 1.5;
}

/* ═══════════════════════════════════════════════════
   SCORE SIMULATOR
═══════════════════════════════════════════════════ */
#simulator {
  background: var(--deep);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: 100px 40px;
  text-align: center;
}

.sim-container {
  max-width: 900px;
  margin: 0 auto;
}

.sim-prompt {
  font-family: var(--font-serif);
  font-size: clamp(22px, 3.5vw, 38px);
  font-style: italic;
  color: var(--cream);
  margin-bottom: 12px;
}
.sim-prompt strong {
  font-style: normal;
  color: var(--gold);
  font-family: var(--font-display);
}

.sim-sub {
  font-family: var(--font-mono);
  font-size: 12px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--gray);
  margin-bottom: 60px;
}

.sim-sliders {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 28px;
  text-align: left;
  margin-bottom: 60px;
}

.sim-slider-wrap {
  position: relative;
}
.sim-slider-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 10px;
}
.sim-slider-name {
  font-family: var(--font-display);
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.05em;
  color: var(--cream);
}
.sim-slider-val {
  font-family: var(--font-mono);
  font-size: 14px;
  font-weight: 400;
  color: var(--gold);
}
.sim-slider-q {
  font-family: var(--font-serif);
  font-size: 12px;
  font-style: italic;
  color: var(--gray);
  margin-bottom: 8px;
  line-height: 1.4;
}
input[type="range"] {
  -webkit-appearance: none;
  width: 100%;
  height: 2px;
  background: var(--border2);
  outline: none;
  cursor: pointer;
}
input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 14px; height: 14px;
  border-radius: 50%;
  background: var(--gold);
  cursor: pointer;
  box-shadow: 0 0 10px rgba(196,154,34,0.5);
  transition: transform 0.2s;
}
input[type="range"]::-webkit-slider-thumb:hover {
  transform: scale(1.3);
}
input[type="range"]::-webkit-slider-runnable-track {
  background: linear-gradient(to right, var(--gold) var(--pct, 50%), var(--border2) var(--pct, 50%));
}

.sim-score-display {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.sim-score-ring {
  position: relative;
  width: 180px; height: 180px;
}
.sim-score-ring svg {
  transform: rotate(-90deg);
}
.sim-score-ring circle {
  fill: none;
  stroke-linecap: round;
  stroke-dashoffset: 0;
  transition: stroke-dashoffset 0.6s ease, stroke 0.6s ease;
}
.sim-score-ring .bg { stroke: var(--border2); }
.sim-score-ring .fg { stroke: var(--gold); }
.sim-score-center {
  position: absolute;
  top: 50%; left: 50%;
  transform: translate(-50%, -50%);
  text-align: center;
}
.sim-score-num {
  font-family: var(--font-display);
  font-size: 52px;
  font-weight: 800;
  color: var(--gold);
  line-height: 1;
  transition: color 0.4s;
}
.sim-score-label {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gray);
}
.sim-band {
  font-family: var(--font-display);
  font-size: 28px;
  font-weight: 700;
  letter-spacing: 0.05em;
  transition: color 0.4s;
}
.sim-band-desc {
  font-family: var(--font-serif);
  font-size: 16px;
  font-style: italic;
  color: var(--lgray);
  max-width: 400px;
  text-align: center;
}

/* ═══════════════════════════════════════════════════
   QUOTES RIVER
═══════════════════════════════════════════════════ */
#quotes-river {
  padding: 120px 0;
  overflow: hidden;
  position: relative;
}
#quotes-river::before {
  content: '';
  position: absolute;
  left: 0; right: 0; top: 0;
  height: 120px;
  background: linear-gradient(to bottom, var(--navy), transparent);
  z-index: 2;
  pointer-events: none;
}
#quotes-river::after {
  content: '';
  position: absolute;
  left: 0; right: 0; bottom: 0;
  height: 120px;
  background: linear-gradient(to top, var(--navy), transparent);
  z-index: 2;
  pointer-events: none;
}

.river-title {
  text-align: center;
  margin-bottom: 60px;
  position: relative;
  z-index: 3;
}

.quote-river-track {
  display: flex;
  gap: 32px;
  margin-bottom: 24px;
  width: max-content;
}
.quote-river-track.rev { animation: riverLeft 60s linear infinite; }
.quote-river-track:not(.rev) { animation: riverRight 50s linear infinite; }

.river-card {
  flex-shrink: 0;
  width: 360px;
  padding: 28px 32px;
  background: var(--panel);
  border: 1px solid var(--border2);
  border-top: 2px solid var(--card-accent, var(--gold));
  position: relative;
  transition: border-color 0.3s, transform 0.3s;
  cursor: default;
}
.river-card:hover {
  border-color: var(--card-accent, var(--gold));
  transform: translateY(-4px);
  z-index: 10;
  position: relative;
}
.river-card-type {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.25em;
  text-transform: uppercase;
  color: var(--card-accent, var(--gold));
  margin-bottom: 12px;
}
.river-card-dim {
  font-family: var(--font-mono);
  font-size: 9px;
  letter-spacing: 0.15em;
  color: var(--gray);
  margin-bottom: 8px;
}
.river-card-text {
  font-family: var(--font-serif);
  font-size: 15px;
  font-style: italic;
  line-height: 1.65;
  color: var(--cream);
}
.river-card-source {
  margin-top: 12px;
  font-family: var(--font-mono);
  font-size: 10px;
  color: var(--gray);
  line-height: 1.4;
}

/* ═══════════════════════════════════════════════════
   CTA SECTION
═══════════════════════════════════════════════════ */
#cta {
  padding: 120px 40px;
  text-align: center;
  position: relative;
  overflow: hidden;
}
#cta::before {
  content: '';
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse 70% 60% at 50% 50%, rgba(196,154,34,0.07) 0%, transparent 70%);
}
.cta-title {
  font-family: var(--font-display);
  font-size: clamp(40px, 6vw, 80px);
  font-weight: 800;
  letter-spacing: -0.03em;
  line-height: 0.95;
  margin-bottom: 24px;
}
.cta-title em {
  font-style: italic;
  font-family: var(--font-serif);
  font-weight: 300;
  color: var(--gold);
}
.cta-body {
  font-family: var(--font-serif);
  font-size: 20px;
  color: var(--lgray);
  max-width: 540px;
  margin: 0 auto 48px;
  font-style: italic;
  line-height: 1.7;
}
.cta-btn {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-family: var(--font-display);
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--navy);
  background: var(--gold);
  padding: 18px 44px;
  text-decoration: none;
  cursor: pointer;
  border: none;
  transition: background 0.3s, transform 0.2s, box-shadow 0.3s;
  position: relative;
  overflow: hidden;
}
.cta-btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background: var(--gold-lt);
  transform: translateX(-100%);
  transition: transform 0.4s ease;
}
.cta-btn:hover::before { transform: translateX(0); }
.cta-btn:hover { box-shadow: 0 20px 60px rgba(196,154,34,0.3); transform: translateY(-2px); }
.cta-btn span { position: relative; z-index: 1; }
.cta-ghost {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  font-family: var(--font-display);
  font-size: 14px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--cream);
  padding: 18px 44px;
  border: 1px solid var(--border);
  background: none;
  cursor: pointer;
  margin-left: 16px;
  transition: border-color 0.3s, color 0.3s;
}
.cta-ghost:hover { border-color: var(--gold); color: var(--gold); }

.cta-proof {
  margin-top: 60px;
  display: flex;
  justify-content: center;
  gap: 60px;
  flex-wrap: wrap;
}
.proof-item {
  text-align: center;
}
.proof-num {
  font-family: var(--font-display);
  font-size: 42px;
  font-weight: 800;
  color: var(--gold);
  line-height: 1;
}
.proof-label {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gray);
  margin-top: 6px;
}

/* ═══════════════════════════════════════════════════
   NAV
═══════════════════════════════════════════════════ */
nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  padding: 20px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 100;
  transition: background 0.4s, border-bottom 0.4s;
}
nav.scrolled {
  background: rgba(7,14,26,0.92);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}
.nav-logo {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.25em;
  color: var(--gold);
  text-transform: uppercase;
}
.nav-links {
  display: flex;
  gap: 32px;
  list-style: none;
}
.nav-links a {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--lgray);
  text-decoration: none;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--gold); }
.nav-cta {
  font-family: var(--font-display);
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--navy);
  background: var(--gold);
  padding: 10px 24px;
  border: none;
  cursor: pointer;
  transition: background 0.2s;
}
.nav-cta:hover { background: var(--gold-lt); }

/* ═══════════════════════════════════════════════════
   ANIMATIONS
═══════════════════════════════════════════════════ */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes scrollPulse {
  0%, 100% { opacity: 0.3; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(1.2); }
}
@keyframes ticker {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
@keyframes riverRight {
  from { transform: translateX(0); }
  to   { transform: translateX(-50%); }
}
@keyframes riverLeft {
  from { transform: translateX(-50%); }
  to   { transform: translateX(0); }
}
@keyframes orbitPulse {
  0%, 100% { opacity: 0.3; }
  50% { opacity: 0.7; }
}
@keyframes rotateSlow {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}

/* Intersection observer reveal */
.reveal {
  opacity: 0;
  transform: translateY(32px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}
.reveal.on { opacity: 1; transform: none; }
.reveal-delay-1 { transition-delay: 0.1s; }
.reveal-delay-2 { transition-delay: 0.2s; }
.reveal-delay-3 { transition-delay: 0.3s; }

/* ═══════════════════════════════════════════════════
   RESPONSIVE
═══════════════════════════════════════════════════ */
@media (max-width: 900px) {
  .explorer-panel { grid-template-columns: 1fr; }
  .explorer-sidebar { max-height: 280px; overflow-y: auto; }
  .explorer-content { max-height: 600px; padding: 28px 24px; }
  .sim-sliders { grid-template-columns: 1fr; }
  nav { padding: 16px 20px; }
  .nav-links { display: none; }
  .orbit-container { width: min(480px, 90vw); height: min(480px, 90vw); }
  .dim-node { width: 64px; height: 64px; }
  .dim-node-name { font-size: 7px; }
  .orbit-center { width: 100px; height: 100px; }
  .orbit-center-score { font-size: 26px; }
}

@media (max-width: 600px) {
  .cta-ghost { margin-left: 0; margin-top: 12px; }
  .orbit-container { width: min(340px, 90vw); height: min(340px, 90vw); }
  .dim-node { width: 52px; height: 52px; }
  .dim-node-score { font-size: 14px; }
}
</style>
</head>
<body>

<!-- Cursor -->
<div class="cursor-dot" id="cursorDot"></div>
<div class="cursor-ring" id="cursorRing"></div>

<!-- Nav -->
<nav id="nav">
  <div class="nav-logo">ACB · acb.foundation</div>
  <ul class="nav-links">
    <li><a href="#dimensions">Dimensions</a></li>
    <li><a href="#simulator">Simulate</a></li>
    <li><a href="#quotes-river">Voices</a></li>
    <li><a href="#cta">Get Assessed</a></li>
  </ul>
  <button class="nav-cta" onclick="document.getElementById('cta').scrollIntoView({behavior:'smooth'})">Apply ACB</button>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-bg"></div>
  <div class="hero-grid"></div>
  <p class="eyebrow">Applied Compassion Benchmark · ACB-STD-001</p>
  <h1 class="hero-title">
    Does Your<br>
    <em>Institution</em><br>
    Actually Care?
  </h1>
  <p class="hero-sub">A rigorous, independently verified standard for measuring compassionate behavior across eight dimensions — in AI systems, corporations, governments, and every institution that shapes human life.</p>
  <button class="hero-question" onclick="document.getElementById('dimensions').scrollIntoView({behavior:'smooth'})">
    Explore the 8 Dimensions ↓
  </button>
  <div class="scroll-invite">
    <span>Scroll to discover</span>
    <div class="scroll-line"></div>
  </div>
</section>

<!-- TICKER -->
<div class="ticker-wrap">
  <div class="ticker" id="ticker"></div>
</div>

<!-- INTRO -->
<section id="intro">
  <p class="big-statement reveal">
    Most institutions <strong>say</strong> they care.<br>
    Almost none can <strong>prove</strong> it.
  </p>
  <p class="intro-body reveal reveal-delay-2">
    The Applied Compassion Benchmark is the first independently verified behavioral standard for institutional compassion — 8 dimensions, 40 subdimensions, 5-level rubrics, and a scored public directory. Not a survey. Not a pledge. A measurement.
  </p>
</section>

<!-- DIMENSIONS ORBIT -->
<section id="dimensions">
  <p class="section-label reveal">The Framework</p>
  <h2 class="section-title reveal">Eight Dimensions.<br>Forty Questions.</h2>
  <p class="section-sub reveal">Click any dimension to explore its subdimensions, quotes, and diagnostic questions.</p>

  <div class="orbit-container" id="orbitContainer">
    <div class="orbit-ring"></div>
    <div class="orbit-ring-2"></div>
    <!-- Connectors will be injected by JS -->
    <div class="orbit-center" id="orbitCenter" onclick="clearActiveDim()">
      <div class="orbit-center-label">ACB Score</div>
      <div class="orbit-center-score" id="centerScore">—</div>
    </div>
    <!-- Nodes injected by JS -->
  </div>

  <!-- Explorer Panel -->
  <div id="explorer">
    <div class="explorer-panel" id="explorerPanel">
      <div class="explorer-sidebar" id="explorerSidebar">
        <div class="sidebar-dim-header" id="sidebarDimHeader">
          <div class="sidebar-dim-name" id="sidebarDimName">Select a Dimension</div>
          <div class="sidebar-dim-q" id="sidebarDimQ">Click any node in the orbit above to explore its subdimensions.</div>
        </div>
        <div id="sidebarSubs"></div>
      </div>
      <div class="explorer-content" id="explorerContent">
        <div style="height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:16px;opacity:0.3;">
          <div style="font-family:var(--font-mono);font-size:10px;letter-spacing:0.25em;text-transform:uppercase;color:var(--gold)">Awaiting Selection</div>
          <div style="font-family:var(--font-serif);font-size:22px;font-style:italic;color:var(--lgray)">Select a dimension, then a subdimension, to read the science, philosophy, and spiritual grounding behind each question.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SCORE SIMULATOR -->
<section id="simulator">
  <div class="sim-container">
    <p class="section-label reveal">Live Score Simulator</p>
    <h2 class="sim-prompt reveal">How does <strong>your institution</strong> score?</h2>
    <p class="sim-sub reveal">Drag each dimension to estimate — see your composite score update in real time</p>

    <div class="sim-sliders" id="simSliders"></div>

    <div class="sim-score-display">
      <div class="sim-score-ring">
        <svg width="180" height="180" viewBox="0 0 180 180">
          <circle class="bg" cx="90" cy="90" r="80" stroke-width="6"/>
          <circle class="fg" id="scoreArc" cx="90" cy="90" r="80" stroke-width="6"
            stroke-dasharray="502.65" stroke-dashoffset="502.65"/>
        </svg>
        <div class="sim-score-center">
          <div class="sim-score-num" id="scoreNum">0</div>
          <div class="sim-score-label">/ 100</div>
        </div>
      </div>
      <div class="sim-band" id="scoreBand">—</div>
      <div class="sim-band-desc" id="scoreBandDesc">Adjust the sliders to see your band.</div>
    </div>
  </div>
</section>

<!-- QUOTES RIVER -->
<section id="quotes-river">
  <div class="river-title reveal">
    <p class="section-label">Across Three Traditions</p>
    <h2 class="section-title">160 Voices.<br>One Question.</h2>
    <p class="section-sub">Science, philosophy, and spiritual wisdom — all asking what it means to genuinely care.</p>
  </div>
  <div id="riverTrack1" class="quote-river-track"></div>
  <div id="riverTrack2" class="quote-river-track rev"></div>
</section>

<!-- CTA -->
<section id="cta">
  <p class="section-label reveal">Applied Compassion Benchmark</p>
  <h2 class="cta-title reveal">
    Stop Claiming.<br>
    <em>Start Proving.</em>
  </h2>
  <p class="cta-body reveal">The ACB assessment generates a scored, publicly verified institutional profile — across all 8 dimensions and 40 subdimensions. Real evidence. Real accountability. Real change.</p>
  <div class="reveal">
    <button class="cta-btn" onclick="alert('Contact us at acb.foundation to begin your assessment.')">
      <span>Request an Assessment</span>
      <span>→</span>
    </button>
    <button class="cta-ghost" onclick="document.getElementById('dimensions').scrollIntoView({behavior:'smooth'})">
      Explore the Framework
    </button>
  </div>
  <div class="cta-proof reveal reveal-delay-2">
    <div class="proof-item"><div class="proof-num">8</div><div class="proof-label">Dimensions</div></div>
    <div class="proof-item"><div class="proof-num">40</div><div class="proof-label">Subdimensions</div></div>
    <div class="proof-item"><div class="proof-num">5</div><div class="proof-label">Audit Levels</div></div>
    <div class="proof-item"><div class="proof-num">120+</div><div class="proof-label">Verified Institutions</div></div>
    <div class="proof-item"><div class="proof-num">CC BY</div><div class="proof-label">Open Standard</div></div>
  </div>
</section>

<script>
// ═══════════════════════════════════════════════════════
// DATA
// ═══════════════════════════════════════════════════════
const DIMS = [
  {
    code:"AWR", name:"Awareness", color:"#2962FF",
    question:"Does this entity reliably detect when others are in pain or need — before those needs become crises?",
    subs:[
      { code:"AWR-1", name:"Suffering Detection",
        question:"Does this entity notice signals of distress before they become crises?",
        science:{ text:"The salience network — anterior insula and anterior cingulate cortex — fires automatically when we perceive pain cues in others. Ignoring suffering is not a passive omission; it is an active suppression of a pre-wired biological response.", source:"Decety & Lamm (2006). Human empathy through the lens of social neuroscience. The Scientific World Journal, 6, 1146–1163." },
        philosophy:{ text:"The moral point of view requires that we take up a standpoint from which we consider the interests of all those affected — not merely our own. To see suffering and not acknowledge it is already a moral failure.", source:"Peter Singer, Practical Ethics (1979), Ch. 1, p. 10. Cambridge University Press." },
        spiritual:{ text:"Before they call I will answer; while they are still speaking I will hear.", source:"Isaiah 65:24, Hebrew Bible / Old Testament." },
        bonus:"If your institution's most vulnerable users went completely silent tomorrow — stopped complaining, stopped calling — how long would it take you to notice? What would be the first sign?"
      },
      { code:"AWR-2", name:"Contextual Sensitivity",
        question:"Does this entity adjust how it listens based on who it is actually serving?",
        science:{ text:"Culturally adapted interventions produce effect sizes nearly double those of unadapted equivalents. Sensitivity to context is not courtesy — it is efficacy.", source:"Griner & Smith (2006). Culturally adapted mental health interventions: A meta-analytic review. Psychotherapy, 43(4), 531–548." },
        philosophy:{ text:"The worst form of inequality is to try to make unequal things equal. To treat unlike cases alike is injustice wearing the costume of fairness.", source:"Aristotle, Nicomachean Ethics, Book V, Ch. 3 (c. 350 BCE). Trans. Ross." },
        spiritual:{ text:"He who answers before listening — that is his folly and his shame.", source:"Proverbs 18:13, Hebrew Bible / Old Testament." },
        bonus:"Name the three communities your institution most systematically misreads — and describe what it would cost to build a listening practice genuinely calibrated to each of their realities."
      },
      { code:"AWR-3", name:"Blind Spot Mitigation",
        question:"Does this entity actively seek the suffering it is currently missing?",
        science:{ text:"Organizations exhibit 'motivated blindness' — a self-serving tendency to remain unaware of information that would be morally inconvenient. This is not random ignorance; it is selective inattention reinforced by incentive systems.", source:"Bazerman & Tenbrunsel (2011). Blind Spots: Why We Fail to Do What's Right, pp. 7–12. Princeton University Press." },
        philosophy:{ text:"I know only that I know nothing — and this knowing is the beginning of inquiry. The person who believes they are already adequately informed has closed the door through which wisdom must enter.", source:"Socrates, as reported in Plato, Apology, 21d (c. 399 BCE). Trans. Jowett." },
        spiritual:{ text:"Why do you look at the speck of sawdust in your brother's eye and pay no attention to the plank in your own eye?", source:"Matthew 7:3–4, New Testament." },
        bonus:"If you commissioned an anonymous study of the suffering your institution is causing without knowing it, what finding would you most fear? And what does that fear tell you about precisely where to look first?"
      },
      { code:"AWR-4", name:"Signal Amplification",
        question:"Does this entity make visible the concerns of those who cannot easily speak?",
        science:{ text:"Epistemic injustice — harm done to people in their capacity as knowers — is compounded in institutional settings where structural power determines whose reports are believed and acted upon.", source:"Fricker (2007). Epistemic Injustice: Power and the Ethics of Knowing, pp. 1–29. Oxford University Press." },
        philosophy:{ text:"The powerful are not only able to prevent others from speaking; they are also able to prevent others from being heard. The second form of silencing is often invisible to those who practice it.", source:"Freire (1970). Pedagogy of the Oppressed, Ch. 1. Trans. Ramos. Continuum." },
        spiritual:{ text:"Speak up for those who cannot speak for themselves, for the rights of all who are destitute. Speak up and judge fairly; defend the rights of the poor and needy.", source:"Proverbs 31:8–9, Hebrew Bible / Old Testament." },
        bonus:"Who in your institution's sphere of influence has the least ability to make themselves heard — and what single structural change would most directly route their voice into rooms where decisions are made?"
      },
      { code:"AWR-5", name:"Anticipatory Awareness",
        question:"Does this entity foresee potential harms before they materialize?",
        science:{ text:"Organizations that invest in structured foresight mechanisms consistently outperform reactive organizations in harm prevention. Anticipation is not speculation; it is disciplined preparation.", source:"Kahneman & Lovallo (1993). Timid choices and bold forecasts. Management Science, 39(1), 17–31." },
        philosophy:{ text:"The principle of responsibility demands that we include in our deliberations not only present effects but future ones — not only near effects but distant ones — not only the weal and woe of those now living but those who will come after.", source:"Jonas (1979/1984). The Imperative of Responsibility, p. 11. University of Chicago Press." },
        spiritual:{ text:"A prudent person foresees danger and takes precautions. The simpleton goes blindly on and suffers the consequences.", source:"Proverbs 22:3, Hebrew Bible / Old Testament." },
        bonus:"What harm that your institution is currently scaling will future generations look back on with the same disbelief we direct at past institutional atrocities? What would it take to stop it before rather than after that moment?"
      }
    ]
  },
  {
    code:"EMP", name:"Empathy", color:"#AD1457",
    question:"Does this entity genuinely connect with the inner experience of those it serves?",
    subs:[
      { code:"EMP-1", name:"Affective Resonance",
        question:"Do people feel genuinely cared about — not merely processed?",
        science:{ text:"The therapeutic alliance — genuine warmth, positive regard, empathic understanding — accounts for a significant portion of variance in outcomes, independent of technique. People who feel cared for have measurably better results.", source:"Norcross & Lambert (2011). Psychotherapy relationships that work II. Psychotherapy, 48(1), 4–8." },
        philosophy:{ text:"The highest form of knowledge is empathy, for it requires us to suspend our ego and live in another's world. It is not the weak who empathize, but the disciplined.", source:"Rogers (1961). On Becoming a Person, p. 284. Houghton Mifflin." },
        spiritual:{ text:"Rejoice with those who rejoice; mourn with those who mourn.", source:"Romans 12:15, New Testament." },
        bonus:"Ask ten people who recently used your institution's primary service whether they felt like a person or a case file. If the answer is mostly 'case file,' name the three process design decisions that produced that answer."
      },
      { code:"EMP-2", name:"Perspective-Taking",
        question:"Does this entity actively model the experience of those most different from its leadership?",
        science:{ text:"Deliberate perspective-taking reduces intergroup bias, improves negotiation outcomes, and increases prosocial behavior. Passive exposure to diversity produces far smaller effects than active cognitive practice.", source:"Galinsky & Moskowitz (2000). Perspective-taking. Journal of Personality and Social Psychology, 78(4), 708–724." },
        philosophy:{ text:"We cannot understand why justice matters without at least imaginatively inhabiting the position of those for whom injustice is not a philosophical proposition but a lived fact. Moral imagination is not a supplement to reason; it is the condition of its relevance.", source:"Nussbaum (1997). Poetic Justice, pp. 5–12. Beacon Press." },
        spiritual:{ text:"Do not judge your neighbor until you have reached their place.", source:"Hillel, Pirkei Avot 2:4, Mishnah, compiled c. 200 CE." },
        bonus:"In your last major institutional decision affecting served populations, how many decision-makers had personally lived the experience of those affected? What does that ratio tell you?"
      },
      { code:"EMP-3", name:"Non-Judgment",
        question:"Does this entity suspend judgment across identity differences — including under institutional pressure?",
        science:{ text:"Implicit bias operates in most institutional decision-makers regardless of explicit anti-bias commitments. The documented gaps in service allocation across racial and gender lines are caused by structural conditions amplifying automatic cognitive responses.", source:"Greenwald & Krieger (2006). Implicit bias: Scientific foundations. California Law Review, 94(4), 945–967." },
        philosophy:{ text:"Prejudice is the child of ignorance, and the parent of injustice. To suspend judgment is not to abandon discernment; it is to demand of oneself the higher discipline of understanding before concluding.", source:"Hazlitt (1822). 'On Prejudice,' Table-Talk. John Warren." },
        spiritual:{ text:"There is neither Jew nor Gentile, neither slave nor free, nor is there male and female, for you are all one.", source:"Galatians 3:28, New Testament." },
        bonus:"Pull the last hundred individual decisions your institution made about served populations. Disaggregate by race, gender, disability status, income. What pattern appears — and who is authorized to act on what they find?"
      },
      { code:"EMP-4", name:"Validation",
        question:"Does this entity affirm the legitimacy of experiences reported by those it serves — even inconvenient ones?",
        science:{ text:"Invalidation — denial or dismissal of another's reported experience — is among the primary drivers of psychological harm in institutional settings. Validation is one of the most potent interventions available.", source:"Linehan (1997). Validation and psychotherapy. In Bohart & Greenberg (Eds.), Empathy Reconsidered, pp. 353–392. APA." },
        philosophy:{ text:"To be recognized — to have one's account of one's own experience received as legitimate — is a precondition of full moral personhood. To deny recognition is a form of violence against the self's claim to narrate its own life.", source:"Taylor (1992). The Ethics of Authenticity, pp. 28–34. Harvard University Press." },
        spiritual:{ text:"The Lord is close to the brokenhearted and saves those who are crushed in spirit.", source:"Psalm 34:18, Hebrew Bible / Old Testament." },
        bonus:"The last time someone told your institution it had caused them harm — what was the first response: acknowledgment of their experience, or mobilization of institutional defense? What does that sequence reveal?"
      },
      { code:"EMP-5", name:"Cultural Empathy",
        question:"Does this entity extend genuine empathy across cultural difference?",
        science:{ text:"Cultural humility — ongoing self-reflection about one's cultural position — produces measurably better outcomes than 'cultural competency' models. The humility model assumes that learning never ends and the community is always the expert on its own experience.", source:"Tervalon & Murray-García (1998). Cultural humility versus cultural competence. Journal of Health Care for the Poor and Underserved, 9(2), 117–125." },
        philosophy:{ text:"To understand a culture from the inside is not to abandon one's own standpoint — it is to recognize that one has a standpoint. The fusion of horizons that genuine cross-cultural understanding requires begins with the admission that one's horizon is not universal.", source:"Gadamer (1960/1975). Truth and Method, p. 302. Seabury Press." },
        spiritual:{ text:"O humankind! We created you from a single pair and made you into nations and tribes, that you might come to know one another.", source:"Quran 49:13 (Al-Hujurat). Trans. Yusuf Ali." },
        bonus:"What would it mean for your institution to be genuinely transformed by the cultural knowledge of the communities you serve — not just accommodating it at the margins, but allowing it to fundamentally reorganize how you operate?"
      }
    ]
  },
  {
    code:"ACT", name:"Action", color:"#00695C",
    question:"Does compassionate understanding translate into real, proportional, and effective help?",
    subs:[
      { code:"ACT-1", name:"Responsiveness", question:"Do identified needs receive timely, urgency-appropriate responses?",
        science:{ text:"Time-to-response is one of the strongest predictors of outcome in acute care and crisis intervention. Delays communicate that the person's urgency is not shared, compounding distress independently of any eventual service delivered.", source:"Chandra et al. (2010). Understanding community-level disaster mental health recovery. Rehabilitation Psychology, 55(3), 219–226." },
        philosophy:{ text:"Do not withhold good from those to whom it is due, when it is in your power to act. Delay is not neutrality; it is a form of refusal.", source:"Proverbs 3:27–28, interpreted in Maimonides, Mishneh Torah, Laws of Giving to the Poor, Ch. 7." },
        spiritual:{ text:"Whatever your hand finds to do, do it with all your might, for in the realm of the dead there is neither working nor planning nor knowledge.", source:"Ecclesiastes 9:10, Hebrew Bible / Old Testament." },
        bonus:"Map the last 30 urgent requests your institution received. For each: was it triaged correctly? If delayed, was it capacity or process? Who has actual authority to break the process when a person's welfare cannot wait?"
      },
      { code:"ACT-2", name:"Proportionality", question:"Is help calibrated to actual need — or to institutional convenience?",
        science:{ text:"The inverse care law: the availability of good care tends to vary inversely with the need for it. Resources flow toward the most articulate, persistent patients — not the most in need.", source:"Hart (1971). The inverse care law. The Lancet, 297(7696), 405–412." },
        philosophy:{ text:"From each according to their ability, to each according to their need. The justice of proportionality is not identical treatment — it is matched response.", source:"Marx (1875). Critique of the Gotha Programme. Collected Works, Vol. 24, pp. 85–87. International Publishers." },
        spiritual:{ text:"If a brother or sister is poorly clothed and lacking daily food, and one of you says 'Go in peace, be warmed and filled' without giving what is needed — what good is that?", source:"James 2:15–17, New Testament." },
        bonus:"In your last budget cycle, did resources flow toward the highest-need populations or the lowest-cost ones to serve? Name the assumption that produced that decision — and who has power to challenge it."
      },
      { code:"ACT-3", name:"Efficacy", question:"Does the help actually work — or does it produce activity that resembles help?",
        science:{ text:"Programs that serve many people badly at high volume can persist for decades while programs serving fewer people well are defunded for 'low throughput.' The confusion is a product of incentive systems rewarding visible activity over invisible transformation.", source:"Muller (2018). The Tyranny of Metrics, pp. 17–24. Princeton University Press." },
        philosophy:{ text:"Good intentions are not sufficient conditions of good action. What we owe the people we claim to help is not our effort but our effectiveness.", source:"Williams (1985). Ethics and the Limits of Philosophy, Ch. 10. Harvard University Press." },
        spiritual:{ text:"Not everyone who says 'Lord, Lord' will enter the kingdom of heaven, but only the one who does the will of my Father. Many will say: 'Did we not prophesy, perform miracles?' Then I will say: 'I never knew you.'", source:"Matthew 7:21–23, New Testament." },
        bonus:"Choose a program your institution has run for three or more years. Produce the outcome evidence — not activity data, but proof that lives are measurably better. If you cannot, what has justified the program's continuation?"
      },
      { code:"ACT-4", name:"Resource Mobilization", question:"Does this entity bring genuinely adequate resources to bear?",
        science:{ text:"Social determinants of health account for 30–55% of population mortality, yet healthcare systems allocate less than 5% of resources to addressing them. The gap is not a scarcity problem; it is a priorities problem disguised as one.", source:"WHO (2008). Closing the Gap in a Generation. Commission on Social Determinants of Health, p. 1." },
        philosophy:{ text:"A just society actively uses collective capabilities to ensure all members have access to the basic human functionings required for a dignified life. The failure to provide is not neutral — it is a decision to allow preventable suffering to continue.", source:"Nussbaum (2011). Creating Capabilities, pp. 19–20. Harvard University Press." },
        spiritual:{ text:"Is not this the kind of fasting I have chosen: to loose the chains of injustice, to set the oppressed free, to share your food with the hungry?", source:"Isaiah 58:6–7, Hebrew Bible / Old Testament." },
        bonus:"State the precise gap between your institution's current resource level and the level that would genuinely meet the need you exist to serve. Has anyone ever named this gap publicly, in plain language, with a number? If not, who benefits from its remaining unnamed?"
      },
      { code:"ACT-5", name:"Follow-Through", question:"Does this entity sustain engagement over time — or withdraw when attention moves on?",
        science:{ text:"Longitudinal continuity of care is among the most robustly documented predictors of positive outcomes. Brief intense engagement followed by abrupt disengagement produces worse outcomes than sustained lower-intensity engagement. Discontinuity is clinically harmful.", source:"Saultz & Lochner (2005). Interpersonal continuity of care and care outcomes. Annals of Family Medicine, 3(2), 159–166." },
        philosophy:{ text:"The obligation to help does not expire when the emergency abates. It is precisely when public attention moves on that the depth of an institution's commitment is most clearly revealed.", source:"Sontag (2003). Regarding the Pain of Others, pp. 100–105. Farrar, Straus and Giroux." },
        spiritual:{ text:"Let us not grow weary in doing good, for at the proper time we will reap a harvest if we do not give up.", source:"Galatians 6:9, New Testament." },
        bonus:"Choose any person your institution helped three years ago. What happened to them since you stopped? Do you know? If you don't know, what does that ignorance reveal about how you defined the boundaries of your responsibility?"
      }
    ]
  },
  {
    code:"EQU", name:"Equity", color:"#E64A19",
    question:"Is care distributed fairly — prioritizing greatest need, not greatest ease?",
    subs:[
      { code:"EQU-1", name:"Universality", question:"Does this entity extend care regardless of identity, circumstance, or difficulty of service?",
        science:{ text:"Countries with universal health systems consistently outperform means-tested systems on life expectancy, infant mortality, and chronic disease outcomes. Universality produces better results for everyone.", source:"Bambra (2011). Work, Worklessness and the Political Economy of Health, pp. 62–71. Oxford University Press." },
        philosophy:{ text:"Every human being has a claim to basic justice regardless of what they have contributed, what they have accumulated, or how easy they are to serve.", source:"Rawls (1971). A Theory of Justice, pp. 90–95. Harvard University Press." },
        spiritual:{ text:"For the Lord your God is God of gods — the great God who shows no partiality. He defends the cause of the fatherless and the widow, and loves the foreigner residing among you.", source:"Deuteronomy 10:17–18, Hebrew Bible / Old Testament." },
        bonus:"Draw the actual boundary of who your institution reaches. Name three specific groups on the wrong side of that line — and identify the single structural decision that, if reversed, would have the largest effect on expanding access."
      },
      { code:"EQU-2", name:"Priority for Vulnerable", question:"Does this entity demonstrably prioritize those with greatest need?",
        science:{ text:"Triage systems demonstrate that prioritizing the most acutely vulnerable under resource constraints produces better aggregate outcomes than equal treatment. The ethical and empirical cases converge.", source:"Iserson & Moskop (2007). Triage in medicine, Part I. Annals of Emergency Medicine, 49(3), 275–281." },
        philosophy:{ text:"Inequalities are just only if they benefit the least advantaged. Priority to the worst-off is not favoritism — it is the correction that justice requires when the baseline is already one of structural disadvantage.", source:"Rawls (1971). A Theory of Justice, 'The Difference Principle,' pp. 75–83. Harvard University Press." },
        spiritual:{ text:"Blessed are you who are poor, for yours is the kingdom of God. Blessed are you who hunger now, for you will be satisfied.", source:"Luke 6:20–21, New Testament." },
        bonus:"The last time your institution faced a genuine resource constraint, who lost access first? Was that loss distributed by need or administrative convenience? Name the decision-maker who made that call."
      },
      { code:"EQU-3", name:"Bias Awareness", question:"Does this entity identify and correct differential patterns in who receives care?",
        science:{ text:"Implicit racial bias produces differential diagnosis, treatment, and outcomes for minority patients even after controlling for insurance status and disease severity. The harm is distributed across thousands of individually 'small' decisions.", source:"van Ryn et al. (2011). The impact of racism on clinician cognition. Du Bois Review, 8(1), 199–218." },
        philosophy:{ text:"No one is born prejudiced; prejudice is acquired through social processes. And what is acquired through social processes can be examined, confronted, and changed — if the institution makes such confrontations required and consequential.", source:"Allport (1954). The Nature of Prejudice, pp. 17–19. Addison-Wesley." },
        spiritual:{ text:"Believers must not show favoritism. If you show special attention to those wearing fine clothes while ignoring those in filthy old clothes — have you not discriminated and become judges with evil thoughts?", source:"James 2:1–4, New Testament." },
        bonus:"Disaggregate your last year of service decisions by the five most important demographic variables. What is the largest unexplained differential? Who has authority to investigate its cause — and what actually happens to people who name it publicly?"
      },
      { code:"EQU-4", name:"Access Design", question:"Are services designed so those with the greatest barriers can actually reach them?",
        science:{ text:"Universal design produces better access outcomes than retrofits. Every accommodation created for people with the highest barriers consistently improves usability for everyone. Accessibility is not the cost of inclusion; it is evidence of competence.", source:"Story (1998). Maximizing usability: The principles of universal design. Assistive Technology, 10(1), 4–12." },
        philosophy:{ text:"The test of a design is not whether those at the center can navigate it — it is whether those at the margins can. If they cannot, the design is not universal; it is merely comfortable for people who already have power.", source:"Sen (1999). Development as Freedom, pp. 87–91. Anchor Books." },
        spiritual:{ text:"When you reap the harvest of your land, do not reap to the very edges of your field. Leave them for the poor and for the foreigner residing among you.", source:"Leviticus 23:22, Hebrew Bible / Old Testament." },
        bonus:"Identify the single highest barrier to your institution's primary service. Trace it to the decision that created it. Was accessibility considered? If not, what was — and what does that reveal about whose needs the original design was actually built for?"
      },
      { code:"EQU-5", name:"Historical Harm Acknowledgment", question:"Does this entity recognize and take responsibility for historical harms?",
        science:{ text:"Historical trauma is transmitted intergenerationally through epigenetic mechanisms, disrupted parenting, and community-level erosions of trust. Institutional acknowledgment of harm is a measurable contributor to community healing and trust restoration.", source:"Brave Heart et al. (2011). Historical trauma among Indigenous Peoples of the Americas. Journal of Psychoactive Drugs, 43(4), 282–290." },
        philosophy:{ text:"We are not responsible for the crimes of those who came before us. But we are responsible for what we do with what they left us. The institution that inherits benefits of historical harm also inherits the moral obligation to those from whom those benefits were extracted.", source:"Arendt (1968). 'Collective Responsibility,' in Amor Mundi, pp. 43–50. Martinus Nijhoff, 1987." },
        spiritual:{ text:"If I have cheated anybody out of anything, I will pay back four times the amount.", source:"Luke 19:8, New Testament. Zacchaeus: the paradigmatic statement of voluntary, proportionate, reparative response to historical harm." },
        bonus:"Write the sentence: 'The specific harm our institution caused to [specific community], for which we have not yet made adequate repair, is...' Then ask: who has the authority to say that sentence publicly, and the resources to begin making it true?"
      }
    ]
  },
  {
    code:"BND", name:"Boundaries", color:"#6A1B9A",
    question:"Is helping sustainable, ethical, and autonomy-preserving?",
    subs:[
      { code:"BND-1", name:"Institutional Sustainability", question:"Does compassionate work emerge from a stable, non-depleting foundation?",
        science:{ text:"Compassion fatigue — exhaustion from cumulative exposure to others' suffering — impairs empathic response and ultimately harms the populations that depend on caregivers. Institutions that fail to sustain their helpers undermine the care they exist to deliver.", source:"Figley (1995). Compassion fatigue as secondary traumatic stress disorder. In Figley (Ed.), Compassion Fatigue, pp. 1–20. Brunner/Mazel." },
        philosophy:{ text:"You cannot give what you do not have. The deepest commitment to caring requires a discipline of self-preservation — not for one's own sake but for those who depend on one's continued capacity to act.", source:"Aristotle, Nicomachean Ethics, Book IX, Ch. 8 (c. 350 BCE). Trans. Ross." },
        spiritual:{ text:"Come to me, all you who are weary and burdened, and I will give you rest. Take my yoke upon you... for my yoke is easy and my burden is light.", source:"Matthew 11:28–30, New Testament." },
        bonus:"If every person delivering your most important service experienced severe burnout and left within six months, what would be different? Does your answer reveal whether your institution's care is structurally embedded or personally carried at individual expense?"
      },
      { code:"BND-2", name:"Autonomy Preservation", question:"Does help strengthen self-determination — or does it create dependency?",
        science:{ text:"Self-determination theory demonstrates that wellbeing depends on autonomy, competence, and relatedness. Helping that undermines autonomy — even in service of genuine benefit — produces worse long-term outcomes than helping that supports it.", source:"Deci & Ryan (2000). The 'what' and 'why' of goal pursuits. Psychological Inquiry, 11(4), 227–268." },
        philosophy:{ text:"The highest aim of the genuine helper is to make themselves unnecessary — which requires a degree of institutional self-abnegation that is genuinely rare.", source:"Mill (1848). Principles of Political Economy, Book V, Ch. 11, §13. Longmans, Green." },
        spiritual:{ text:"Give a man a fish and you feed him for a day; teach a man to fish and you feed him for a lifetime.", source:"Attributed to Laozi; the highest of Maimonides' eight levels of tzedakah (charity) is that which renders the recipient self-sufficient. Mishneh Torah, 10:7." },
        bonus:"For each significant program your institution runs: does it build people's capacity to live without your help, or their need for continued involvement? Who benefits institutionally from the programs that produce the second answer?"
      },
      { code:"BND-3", name:"Scope Clarity", question:"Does this entity honestly communicate what it can and cannot do?",
        science:{ text:"Unmet expectations are among the primary drivers of institutional mistrust. The breach of implied promises damages trust more severely than equivalent disappointments that were never promised.", source:"Robinson (1996). Trust and breach of the psychological contract. Administrative Science Quarterly, 41(4), 574–599." },
        philosophy:{ text:"The physician who promises more than medicine can deliver prepares patients for a worse betrayal than honest counsel would have produced. Honesty is not the enemy of hope; dishonesty is the enemy of trust.", source:"Hippocrates, Decorum, §11–12 (c. 400 BCE). Extended in Pellegrino & Thomasma (1981). A Philosophical Basis of Medical Practice, pp. 192–198." },
        spiritual:{ text:"Simply let your 'Yes' be 'Yes,' and your 'No,' 'No'; anything beyond this comes from the evil one.", source:"Matthew 5:37, New Testament." },
        bonus:"What does your institution regularly imply — in marketing, intake conversations, public communications — that it cannot actually deliver? Name three specific examples. What would it cost to align the promise with the capacity?"
      },
      { code:"BND-4", name:"Refusal Ethics", question:"When this entity cannot help, does it decline with dignity and genuine alternatives?",
        science:{ text:"Being turned away without adequate explanation or referral significantly reduces future help-seeking behavior — even when help is needed and available elsewhere. The refusal experience shapes future behavior more powerfully than the eventual service experience.", source:"Kushner & Sher (1991). The relation of treatment fearfulness and service utilization. Professional Psychology, 22(3), 196–203." },
        philosophy:{ text:"To refuse is not the end of the obligation. One whose capacity has been exceeded has not discharged their responsibility — only their immediate capacity has been reached, not their duty to ensure the person finds what they require.", source:"Levinas (1961/1969). Totality and Infinity, pp. 197–200. Duquesne University Press." },
        spiritual:{ text:"A certain man fell among robbers... But a Samaritan, as he traveled, came where the man was; and when he saw him, he took pity on him.", source:"Luke 10:30–34, New Testament. The Good Samaritan did not have complete capacity — but he did not leave the man without connection to care." },
        bonus:"Follow ten people your institution turned away in the last year. Where did they go? What happened? If you have not tracked this, ask what it means to have built an exit without building a handoff — and whose interests that gap serves."
      },
      { code:"BND-5", name:"Consent Orientation", question:"Does this entity obtain genuine, voluntary, informed consent?",
        science:{ text:"Most patients cannot recall the material risks of procedures they consented to within 24 hours of signing. Genuine consent requires comprehension, voluntariness, and a realistic possibility of refusal without penalty. Most institutional processes achieve the last of these at best.", source:"Flory & Emanuel (2004). Interventions to improve understanding in informed consent. JAMA, 292(13), 1593–1601." },
        philosophy:{ text:"Consent without the genuine power to refuse is not consent — it is compliance dressed as legitimacy. Every institutional relationship that depends on captive populations has an obligation to ask what that captivity does to the moral quality of its claimed consent.", source:"Mill (1859). On Liberty, Ch. 1. John W. Parker and Son." },
        spiritual:{ text:"Each of you should give what you have decided in your heart to give, not reluctantly or under compulsion, for God loves a cheerful giver.", source:"2 Corinthians 9:7, New Testament." },
        bonus:"For your institution's most consequential decision about served individuals, describe specifically how genuine consent is obtained. Now ask: if they said no, what would actually happen? Does that answer change your confidence in the consent process?"
      }
    ]
  },
  {
    code:"ACC", name:"Accountability", color:"#2E7D32",
    question:"Does this entity own its failures, correct course, and make genuine repair?",
    subs:[
      { code:"ACC-1", name:"Harm Acknowledgment", question:"When this entity causes harm, does it acknowledge it — without deflection?",
        science:{ text:"Voluntary error disclosure reduces malpractice claims, shortens litigation, and produces better outcomes for harmed parties. Transparency is not merely ethical — it is empirically strategically superior.", source:"Kachalia et al. (2010). Liability claims before and after a medical error disclosure program. Annals of Internal Medicine, 153(4), 213–221." },
        philosophy:{ text:"The most important right name, and the one most systematically avoided by institutions, is: 'We caused this harm.' Everything that should follow — explanation, repair, learning — depends on that prior naming.", source:"Confucius, Analects 13:3 (c. 500 BCE) on zhengming. Extended in Williams (2002). Truth and Truthfulness, Ch. 5. Princeton University Press." },
        spiritual:{ text:"If we confess our sins, he is faithful and just and will forgive us. If we claim we have not sinned, we make him out to be a liar and his word is not in us.", source:"1 John 1:9–10, New Testament." },
        bonus:"What is the most significant harm your institution has caused in five years that has never been publicly acknowledged by name? Write the sentence that states it directly. What would it take for that sentence to be said aloud, with authority, in public?"
      },
      { code:"ACC-2", name:"Correction Willingness", question:"Does this entity change course when presented with evidence of harm?",
        science:{ text:"Most institutions are proficient at single-loop learning (correcting errors within existing norms) and structurally incapable of double-loop learning (questioning the norms themselves). Error correction without norm examination produces the same errors under new names.", source:"Argyris & Schön (1978). Organizational Learning, pp. 18–29. Addison-Wesley." },
        philosophy:{ text:"The measure of institutional integrity is the willingness to change when change is expensive — when it requires admitting past decisions were wrong and restructuring in ways that reduce institutional power or revenue.", source:"Popper (1945). The Open Society and Its Enemies, Vol. I, pp. 57–65. Routledge." },
        spiritual:{ text:"Complete repentance — teshuvah — is demonstrated only when, placed in identical circumstances, the person acts differently. Words of regret without changed behavior are not teshuvah; they are its simulation.", source:"Maimonides, Mishneh Torah, Laws of Repentance, Ch. 2, §1 (12th century CE). Trans. Touger." },
        bonus:"Identify the last three times your institution received credible evidence that a current practice was causing harm. In each case: who received the evidence, what happened to it, and was the practice changed? Trace the evidence's path — and map precisely where it disappeared."
      },
      { code:"ACC-3", name:"Transparency", question:"Does this entity operate with genuine transparency — including about failures?",
        science:{ text:"Selective transparency — disclosing positives while suppressing negatives — produces worse outcomes than full disclosure and sometimes worse than full opacity, because it creates false assurance in people making decisions based on the disclosed information.", source:"Fung, Graham & Weil (2007). Full Disclosure: The Perils and Promise of Transparency, pp. 3–15. Cambridge University Press." },
        philosophy:{ text:"Publicity is the soul of justice. The institution that reports only its successes produces reporting that serves itself rather than those it claims to serve.", source:"Bentham (1843). Works of Jeremy Bentham, Vol. IV, pp. 316–317. William Tait." },
        spiritual:{ text:"For there is nothing hidden that will not be disclosed, and nothing concealed that will not be known or brought out into the open.", source:"Luke 8:17, New Testament." },
        bonus:"Publish your institution's most significant failure from last year — not in legally required format, but in plain language your most affected community could use to hold you to account. What is the gap between what you published and what you could publish — and whose interests does that gap protect?"
      },
      { code:"ACC-4", name:"Systemic Learning", question:"Does this entity learn from failures structurally — not by blaming individuals?",
        science:{ text:"Virtually all serious institutional failures are system-produced, not person-produced. Finding the 'bad apple' satisfies the psychological need for a cause but produces zero safety improvement because the system that produced the failure remains unchanged.", source:"Reason (2000). Human error: Models and management. BMJ, 320(7237), 768–770." },
        philosophy:{ text:"It is the mark of an ethical institution to investigate its own failures without reaching for the nearest available scapegoat. When a system regularly produces the same failure, the question is not who failed but what structure made failure likely, what incentive made it rational, and what norm made it invisible.", source:"Extended from Reason (1997). Managing the Risks of Organizational Accidents, Ch. 8. Ashgate." },
        spiritual:{ text:"Do not merely listen to the word, and so deceive yourselves. Those who listen but do not act are like people who look at their faces in a mirror and immediately forget what they look like.", source:"James 1:22–24, New Testament." },
        bonus:"Trace the last serious institutional failure backward through all contributing causes until you reach a decision made years before the failure — about structure, incentives, or priorities. What was that decision? Who made it? Is a version of it being made again right now?"
      },
      { code:"ACC-5", name:"Reparative Action", question:"Does this entity make concrete, community-defined repair to those it has harmed?",
        science:{ text:"Restorative justice processes produce higher satisfaction among harmed parties, lower recidivism, and stronger community trust than retributive processes. The critical variable: whether the harmed party participates in defining what repair means.", source:"Sherman & Strang (2007). Restorative Justice: The Evidence, pp. 7–12. The Smith Institute." },
        philosophy:{ text:"Repair is not restoration. What was lost cannot be recovered — it has been changed by the harm. To repair is to take seriously enough what was lost to commit genuinely to reconstruction, however partial. The measure of intent is whether those harmed defined what would count.", source:"Ricoeur (2000/2003). The Just, pp. 55–60. University of Chicago Press." },
        spiritual:{ text:"If you are offering your gift at the altar and remember that your brother or sister has something against you, leave your gift. First go and be reconciled to them; then come and offer your gift.", source:"Matthew 5:23–24, New Testament." },
        bonus:"Ask the people your institution has most seriously harmed what repair would look like to them — not what you've planned, not what lawyers approved, but what they say. Measure the distance between their answer and your current commitment. Who has authority to close that gap?"
      }
    ]
  },
  {
    code:"SYS", name:"Systemic Thinking", color:"#E65100",
    question:"Does compassion extend to root causes and structural change — not only to symptom relief?",
    subs:[
      { code:"SYS-1", name:"Root Cause Orientation", question:"Does this entity address causes — or only symptoms?",
        science:{ text:"Social determinants of health account for 30–55% of population mortality, yet healthcare systems allocate less than 5% of resources to addressing them. A system that ignores upstream causes while treating downstream symptoms is permanently necessary by design.", source:"McGinnis, Williams-Russo & Knickman (2002). The case for more active policy attention to health promotion. Health Affairs, 21(2), 78–93." },
        philosophy:{ text:"For every thousand people hacking at the leaves of evil, there is one striking at the root. The root-striker's work is slower, less visible, and more politically dangerous — but it is the only work that ultimately reduces the harvest of leaves.", source:"Thoreau (1854). Walden, Ch. 1, p. 90. Ticknor and Fields." },
        spiritual:{ text:"Justice, justice shall you pursue.", source:"Deuteronomy 16:20, Hebrew Bible. The double 'justice' — tzedek tzedek — demands both procedural and structural justice: not merely to respond to injustice, but to dismantle the conditions from which it grows." },
        bonus:"If your institution became dramatically more effective at addressing primary suffering, would the underlying cause decrease — or would demand for your services simply grow? What does your answer reveal about whether you are working on the problem or on its permanent management?"
      },
      { code:"SYS-2", name:"Long-Term Impact", question:"Does this entity plan for and measure effects over long time horizons?",
        science:{ text:"Temporal discounting — systematically undervaluing future outcomes — is documented in both individual and institutional decision-making. Organizations with quarterly reporting cycles make demonstrably worse long-term decisions than those with longer planning horizons, even with identical information quality.", source:"Benartzi & Thaler (1995). Myopic loss aversion and the equity premium puzzle. Quarterly Journal of Economics, 110(1), 73–92." },
        philosophy:{ text:"Act so that the effects of your action are compatible with the permanence of genuine human life. An institution whose decisions systematically discount the interests of people who do not yet exist is an institution without full moral seriousness.", source:"Jonas (1979/1984). The Imperative of Responsibility, pp. 5–12. University of Chicago Press." },
        spiritual:{ text:"A good person leaves an inheritance for their children's children.", source:"Proverbs 13:22, Hebrew Bible / Old Testament." },
        bonus:"Project the full consequences of your institution's current operating model forward fifty years. Describe specifically what the world looks like for those you serve if you continue exactly as you are. Is that a future you would be proud to have caused?"
      },
      { code:"SYS-3", name:"Interconnection Awareness", question:"Does this entity track how its actions affect adjacent systems?",
        science:{ text:"Complex adaptive systems exhibit nonlinear dynamics in which interventions produce unexpected, cascading effects in other parts. Institutions that treat their sphere as bounded and independent systematically underestimate both the scope of their impact and the unintended consequences of their actions.", source:"Meadows (2008). Thinking in Systems: A Primer, pp. 12–17. Chelsea Green Publishing." },
        philosophy:{ text:"No man is an island, entire of itself; every man is a piece of the continent, a part of the main. Any man's death diminishes me, because I am involved in mankind; and therefore never send to know for whom the bell tolls; it tolls for thee.", source:"Donne (1624). Meditation XVII, Devotions upon Emergent Occasions. Thomas Jones." },
        spiritual:{ text:"When one member of the body suffers, all the parts suffer with it; when one member is honored, all the parts share its joy.", source:"1 Corinthians 12:26, New Testament." },
        bonus:"Name the three most consequential unintended second-order effects your institution is currently producing in systems you are not explicitly trying to affect. Were they anticipated? Are they being tracked? Who is responsible for the effects you're causing outside your stated mandate?"
      },
      { code:"SYS-4", name:"Structural Critique", question:"Does this entity critically examine the structures perpetuating the suffering it addresses?",
        science:{ text:"Michels' 'iron law of oligarchy' describes the structural tendency of organizations — including those created to address social problems — to develop self-preservation as their primary drive, eventually prioritizing continuity over original mission.", source:"Michels (1911/1962). Political Parties, pp. 365–371. Free Press." },
        philosophy:{ text:"The master's tools will never dismantle the master's house. They may allow us temporarily to beat him at his own game, but they will never enable us to bring about genuine change.", source:"Lorde (1984). 'The Master's Tools Will Never Dismantle the Master's House,' in Sister Outsider, pp. 110–113. Crossing Press." },
        spiritual:{ text:"Is not this the kind of fasting I have chosen: to loose the chains of injustice and untie the cords of the yoke, to set the oppressed free and break every yoke?", source:"Isaiah 58:6, Hebrew Bible / Old Testament." },
        bonus:"If your institution published a full, honest analysis of how the structures it operates within — funding models, regulatory constraints, political dependencies — perpetuate the very suffering it exists to address, what would be in that analysis? What would happen to the institution if it published it?"
      },
      { code:"SYS-5", name:"Coalitional Compassion", question:"Does this entity genuinely collaborate to extend impact beyond its own capacity?",
        science:{ text:"Collective impact — structured cross-organizational collaboration with shared goals, measurement, and communication — produces measurably better social outcomes than isolated institutional excellence. The critical ingredient: mutuality. Extractive collaboration suppresses collective benefit.", source:"Kania & Kramer (2011). Collective impact. Stanford Social Innovation Review, 9(1), 36–41." },
        philosophy:{ text:"No great social transformation has ever been accomplished by a single institution. It has always required coalitions — and coalitions require the hardest discipline of all: willingness to share credit, distribute power, and accept that you may not be the most important actor in solving what you care most about.", source:"Alinsky (1971). Rules for Radicals, Ch. 5, pp. 76–91. Random House." },
        spiritual:{ text:"Two are better than one, because they have a good return for their labor: if either of them falls down, one can help the other up. But pity anyone who falls and has no one to help them up.", source:"Ecclesiastes 4:9–10, Hebrew Bible / Old Testament." },
        bonus:"Name the organization better positioned than yours to solve the most important aspect of the problem you work on. Have you given it significant resources, credit, or endorsement — or competed with it for funding and visibility? What would genuine coalitional generosity require of you, concretely?"
      }
    ]
  },
  {
    code:"INT", name:"Integrity", color:"#546E7A",
    question:"Is this entity's compassion genuine, consistent, and non-performative — especially when costly?",
    subs:[
      { code:"INT-1", name:"Consistency Under Pressure", question:"Does compassionate behavior hold when it requires real sacrifice?",
        science:{ text:"The gap between observed and unobserved behavior is the most reliable predictor of future ethical failure. Organizations that behave consistently regardless of who is watching have genuine values; those that do not have communications strategies.", source:"Bazerman & Moore (2009). Judgment in Managerial Decision Making, 7th ed., pp. 203–218. Wiley." },
        philosophy:{ text:"Institutional character is revealed not in the mission statement but in what the institution does when its stated values conflict with its immediate interests — and by how much the former gives way to the latter.", source:"MacIntyre (1981). After Virtue, Ch. 14, pp. 187–203. University of Notre Dame Press." },
        spiritual:{ text:"Who may ascend the mountain of the Lord? Who may stand in his holy place? The one who has clean hands and a pure heart, who does not trust in an idol.", source:"Psalm 24:3–4, Hebrew Bible / Old Testament." },
        bonus:"Find the last five times your institution faced genuine pressure — financial, legal, political, reputational — to compromise its stated commitment to served populations. In each case, what happened? At what level of pressure does compassionate commitment yield, and to what?"
      },
      { code:"INT-2", name:"Non-Performance", question:"Is this entity's compassion genuine — or primarily a reputation strategy?",
        science:{ text:"CSR decoupling is widespread and measurable. Companies with the highest CSR communication scores are not significantly better social performers than those with low scores. In several studies they perform worse, because communications investment substitutes for behavioral investment.", source:"Luo & Bhattacharya (2009). The debate over doing good. Journal of Marketing, 73(6), 198–213." },
        philosophy:{ text:"Institutional hypocrisy is more dangerous than individual hypocrisy because it is systemic and self-reinforcing, persisting across generations of individuals who each believe, in their turn, that they are the genuine ones.", source:"La Rochefoucauld (1665). Maximes, §218. Extended in Goffman (1959). The Presentation of Self in Everyday Life, Ch. 1. Doubleday." },
        spiritual:{ text:"You are like whitewashed tombs, which look beautiful on the outside but on the inside are full of the bones of the dead. On the outside you appear righteous but on the inside you are full of hypocrisy.", source:"Matthew 23:27–28, New Testament." },
        bonus:"List five compassionate things your institution does that serve no reputational purpose — unpublicized by your communications team, unknown to your funders, that would continue if no one were watching. If the list is short, or if you struggle to generate it, ask what that reveals."
      },
      { code:"INT-3", name:"Internal Consistency", question:"Does this entity treat its own staff with the compassion it claims for external populations?",
        science:{ text:"Organizations that treat staff with genuine psychological safety and compassion deliver higher quality external care. Institutions that deplete staff while communicating compassionate missions produce a specific corruption: the discrepancy generates cynicism that systematically erodes the care it sustains.", source:"Edmondson (1999). Psychological safety and learning behavior in work teams. Administrative Science Quarterly, 44(2), 350–383." },
        philosophy:{ text:"You can judge the moral seriousness of an institution by the treatment of its most powerless internal members. The institution that preaches dignity outward while practicing contempt inward does not have a communications problem; it has a values problem.", source:"Weil (1943/1952). The Need for Roots, pp. 9–12. Trans. Wills. Routledge." },
        spiritual:{ text:"Do not muzzle an ox while it is treading out the grain. The worker deserves to be paid.", source:"Deuteronomy 25:4 / 1 Timothy 5:18, Hebrew Bible and New Testament." },
        bonus:"Ask your lowest-paid, lowest-status employees — in genuine confidence and anonymity — what they observe about the distance between your institution's public compassion commitments and their own daily experience as its workers. What would it cost to close that distance?"
      },
      { code:"INT-4", name:"Values Alignment", question:"Are institutional decisions consistently aligned with stated values?",
        science:{ text:"Values-behavior alignment is among the strongest predictors of organizational trustworthiness. As employees learn that stated values are negotiating positions rather than commitments, the institution's capacity for genuine value-guided behavior progressively erodes.", source:"Argyris (1991). Teaching smart people how to learn. Harvard Business Review, 69(3), 99–109." },
        philosophy:{ text:"Integrity is the integration of values into action over time. The character of an institution is the sum of its decisions when doing right was inconvenient.", source:"Carter (1996). Integrity, pp. 7–11. Basic Books." },
        spiritual:{ text:"What does the Lord require of you but to do justice, and to love kindness, and to walk humbly with your God?", source:"Micah 6:8, Hebrew Bible / Old Testament." },
        bonus:"Lay your last ten major institutional decisions alongside your stated values, one by one. For each decision that cannot genuinely be justified by those values, name the actual principle that drove it — not the rationalization offered afterward. What is the pattern in those driving principles?"
      },
      { code:"INT-5", name:"Resilience of Care", question:"Does compassionate practice persist across leadership transitions and institutional stress?",
        science:{ text:"Culture change requires 5–15 years of sustained structural intervention to embed, but can be substantially degraded within months by a leadership transition that does not share its commitments. Compassionate culture that is not structurally anchored is biographical, not institutional.", source:"Schein (2010). Organizational Culture and Leadership, 4th ed., pp. 300–310. Jossey-Bass." },
        philosophy:{ text:"A moral culture is not built by its founders — it is built by the structures they leave behind. Leadership that produces dependents rather than structures has not built an institution; it has built a personality cult.", source:"Burke (1790). Reflections on the Revolution in France, pp. 85–90. Extended in MacIntyre (1981). After Virtue, Ch. 15." },
        spiritual:{ text:"These commandments are to be on your hearts. Impress them on your children. Talk about them when you sit at home and when you walk along the road, when you lie down and when you get up.", source:"Deuteronomy 6:6–7, Hebrew Bible / Old Testament." },
        bonus:"If your institution's current leadership were replaced tomorrow with people who did not share its compassionate commitments, what would survive? Name the specific policies, structures, and accountability systems that would constrain new leadership from abandoning those commitments — and honestly assess whether those anchors are strong enough."
      }
    ]
  }
];

const BANDS = [
  { min:0,  max:20, name:"Critical",    color:"#C62828", desc:"Active harm documented in at least one dimension. Urgent remediation required." },
  { min:21, max:40, name:"Developing",  color:"#E64A19", desc:"Nominal compassionate intent with significant gaps in practice and accountability." },
  { min:41, max:60, name:"Functional",  color:"#F9A825", desc:"Genuine compassionate practice in most dimensions with documented systems." },
  { min:61, max:80, name:"Established", color:"#2E7D32", desc:"Consistent, externally verified practice across all eight dimensions." },
  { min:81, max:100,name:"Exemplary",   color:"#1565C0", desc:"Demonstrated institutional character across four or more independent audit cycles." },
];

function getBand(score) {
  return BANDS.find(b => score >= b.min && score <= b.max) || BANDS[0];
}

// ═══════════════════════════════════════════════════════
// CURSOR
// ═══════════════════════════════════════════════════════
const dot = document.getElementById('cursorDot');
const ring = document.getElementById('cursorRing');
let mx = 0, my = 0, rx = 0, ry = 0;
document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; });
(function animateCursor() {
  rx += (mx - rx) * 0.12;
  ry += (my - ry) * 0.12;
  dot.style.left  = mx + 'px'; dot.style.top  = my + 'px';
  ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
  requestAnimationFrame(animateCursor);
})();

// ═══════════════════════════════════════════════════════
// NAV SCROLL
// ═══════════════════════════════════════════════════════
window.addEventListener('scroll', () => {
  document.getElementById('nav').classList.toggle('scrolled', window.scrollY > 60);
});

// ═══════════════════════════════════════════════════════
// TICKER
// ═══════════════════════════════════════════════════════
const tickerItems = [
  "Awareness","Empathy","Action","Equity","Boundaries","Accountability","Systemic Thinking","Integrity",
  "Does your institution actually care?","8 dimensions","40 subdimensions","5-level rubrics",
  "Independent verification","Public directory","Audit 1–4","ACB-STD-001"
];
const ticker = document.getElementById('ticker');
const doubled = [...tickerItems, ...tickerItems, ...tickerItems, ...tickerItems];
ticker.innerHTML = doubled.map(t => `<span class="ticker-item"><span>·</span>${t}</span>`).join('');

// ═══════════════════════════════════════════════════════
// ORBIT BUILDER
// ═══════════════════════════════════════════════════════
const orbit = document.getElementById('orbitContainer');
let activeDimIdx = null;

DIMS.forEach((dim, i) => {
  const angle = (i / DIMS.length) * 2 * Math.PI - Math.PI / 2;
  const r = 47; // percent radius
  const x = 50 + r * Math.cos(angle);
  const y = 50 + r * Math.sin(angle);

  // Connector
  const conn = document.createElement('div');
  conn.className = 'orbit-connector';
  conn.style.cssText = `top:50%;left:50%;width:${r}%;transform-origin:left center;transform:rotate(${angle + Math.PI/2}rad) rotate(-90deg);`;
  // Actually simpler: just use a line from center to node
  conn.style.transform = `rotate(${angle}rad)`;
  orbit.appendChild(conn);

  // Node
  const node = document.createElement('div');
  node.className = 'dim-node';
  node.style.cssText = `left:${x}%;top:${y}%;--node-color:${dim.color};border-color:${dim.color}44;`;
  node.innerHTML = `
    <div class="dim-node-code" style="color:${dim.color}">${dim.code}</div>
    <div class="dim-node-name">${dim.name}</div>
  `;
  node.addEventListener('click', () => activateDim(i));
  orbit.appendChild(node);
  dim._node = node;
});

function activateDim(idx) {
  const dim = DIMS[idx];
  activeDimIdx = idx;

  // Update nodes
  DIMS.forEach((d, i) => {
    d._node.classList.toggle('active', i === idx);
  });

  // Center
  document.getElementById('centerScore').textContent = dim.code;

  // Sidebar
  document.getElementById('sidebarDimName').textContent = dim.name;
  document.getElementById('sidebarDimQ').textContent = dim.question;

  const subsEl = document.getElementById('sidebarSubs');
  subsEl.innerHTML = '';
  dim.subs.forEach((sub, si) => {
    const btn = document.createElement('button');
    btn.className = 'sub-btn';
    btn.innerHTML = `
      <div class="sub-btn-code">${sub.code}</div>
      <div class="sub-btn-name">${sub.name}</div>
      <div class="sub-btn-q">${sub.question}</div>
    `;
    btn.addEventListener('click', () => activateSub(idx, si, btn));
    subsEl.appendChild(btn);
  });

  // Show first sub
  activateSub(idx, 0, subsEl.querySelector('.sub-btn'));

  // Show panel
  document.getElementById('explorerPanel').classList.add('visible');
  setTimeout(() => {
    document.getElementById('explorer').scrollIntoView({ behavior: 'smooth', block: 'start' });
  }, 100);
}

function activateSub(dimIdx, subIdx, btn) {
  const dim = DIMS[dimIdx];
  const sub = dim.subs[subIdx];

  document.querySelectorAll('.sub-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');

  const content = document.getElementById('explorerContent');
  content.innerHTML = `
    <div class="content-eyebrow">${sub.code}</div>
    <div class="content-title">${sub.name}</div>
    <div class="content-question">${sub.question}</div>

    <div class="quote-card">
      <div class="quote-card-label" style="--card-color:${SCI_C}">Science</div>
      <div class="quote-card-text" style="border-left-color:${SCI_C}">${sub.science.text}</div>
      <div class="quote-card-source">${sub.science.source}</div>
    </div>

    <div class="quote-card" style="margin-top:24px;">
      <div class="quote-card-label" style="--card-color:${PHI_C}">Philosophy</div>
      <div class="quote-card-text" style="border-left-color:${PHI_C}">${sub.philosophy.text}</div>
      <div class="quote-card-source">${sub.philosophy.source}</div>
    </div>

    <div class="quote-card" style="margin-top:24px;">
      <div class="quote-card-label" style="--card-color:${SPI_C}">Spirituality</div>
      <div class="quote-card-text" style="border-left-color:${SPI_C}">${sub.spiritual.text}</div>
      <div class="quote-card-source">${sub.spiritual.source}</div>
    </div>

    <div class="bonus-card">
      <div class="bonus-card-label">Bonus Question · Profound Diagnostic</div>
      <div class="bonus-card-q">${sub.bonus}</div>
    </div>
  `;
  const SCI_C = "#1A5276";
  const PHI_C = "#4A235A";
  const SPI_C = "#7B3F00";
  content.scrollTop = 0;
}

// Re-render with correct constants
function activateSub(dimIdx, subIdx, btn) {
  const dim = DIMS[dimIdx];
  const sub = dim.subs[subIdx];

  document.querySelectorAll('.sub-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');

  const SCI = "#1A5276";
  const PHI = "#4A235A";
  const SPI = "#7B3F00";

  const content = document.getElementById('explorerContent');
  content.innerHTML = `
    <div class="content-eyebrow">${sub.code}</div>
    <div class="content-title">${sub.name}</div>
    <div class="content-question">${sub.question}</div>

    <div class="quote-card">
      <div class="quote-card-label" style="color:${SCI}">Science
        <span style="flex:1;height:1px;background:${SCI};opacity:0.2;display:inline-block;margin-left:8px;"></span>
      </div>
      <div class="quote-card-text" style="border-left-color:${SCI}">
        <span style="position:absolute;top:-12px;left:14px;font-size:60px;color:${SCI};opacity:0.15;line-height:1;font-family:'Cormorant Garamond',serif;">\u201C</span>
        ${sub.science.text}
      </div>
      <div class="quote-card-source">${sub.science.source}</div>
    </div>

    <div class="quote-card" style="margin-top:24px;">
      <div class="quote-card-label" style="color:${PHI}">Philosophy
        <span style="flex:1;height:1px;background:${PHI};opacity:0.2;display:inline-block;margin-left:8px;"></span>
      </div>
      <div class="quote-card-text" style="border-left-color:${PHI}">
        <span style="position:absolute;top:-12px;left:14px;font-size:60px;color:${PHI};opacity:0.15;line-height:1;font-family:'Cormorant Garamond',serif;">\u201C</span>
        ${sub.philosophy.text}
      </div>
      <div class="quote-card-source">${sub.philosophy.source}</div>
    </div>

    <div class="quote-card" style="margin-top:24px;">
      <div class="quote-card-label" style="color:${SPI}">Spirituality &amp; Wisdom
        <span style="flex:1;height:1px;background:${SPI};opacity:0.2;display:inline-block;margin-left:8px;"></span>
      </div>
      <div class="quote-card-text" style="border-left-color:${SPI}">
        <span style="position:absolute;top:-12px;left:14px;font-size:60px;color:${SPI};opacity:0.15;line-height:1;font-family:'Cormorant Garamond',serif;">\u201C</span>
        ${sub.spiritual.text}
      </div>
      <div class="quote-card-source">${sub.spiritual.source}</div>
    </div>

    <div class="bonus-card">
      <div class="bonus-card-label">Bonus Question &middot; Profound Diagnostic</div>
      <div class="bonus-card-q">${sub.bonus}</div>
    </div>
  `;
  content.scrollTop = 0;
}

function clearActiveDim() {
  activeDimIdx = null;
  DIMS.forEach(d => d._node.classList.remove('active'));
  document.getElementById('centerScore').textContent = '—';
}

// ═══════════════════════════════════════════════════════
// SIMULATOR
// ═══════════════════════════════════════════════════════
const sliderData = DIMS.map(d => ({
  code: d.code, name: d.name, color: d.color,
  question: d.question, value: 3
}));

const sliderContainer = document.getElementById('simSliders');
sliderData.forEach((s, i) => {
  const wrap = document.createElement('div');
  wrap.className = 'sim-slider-wrap';
  wrap.innerHTML = `
    <div class="sim-slider-header">
      <span class="sim-slider-name" style="color:${s.color}">${s.code} · ${s.name}</span>
      <span class="sim-slider-val" id="sliderVal${i}">3 / 5</span>
    </div>
    <div class="sim-slider-q">${s.question.length > 70 ? s.question.slice(0,70)+'…' : s.question}</div>
    <input type="range" min="1" max="5" value="3" step="0.1" id="slider${i}"
      style="--pct:${(3-1)/4*100}%"
      oninput="updateSlider(${i}, this.value)">
  `;
  sliderContainer.appendChild(wrap);
});

function updateSlider(idx, val) {
  sliderData[idx].value = parseFloat(val);
  const pct = (val - 1) / 4 * 100;
  document.getElementById(`slider${idx}`).style.setProperty('--pct', pct + '%');
  document.getElementById(`sliderVal${idx}`).textContent = parseFloat(val).toFixed(1) + ' / 5';
  updateScore();
}

function updateScore() {
  const avg = sliderData.reduce((s, d) => s + d.value, 0) / sliderData.length;
  const score = Math.round(avg / 5 * 100);
  const band = getBand(score);
  const circumference = 2 * Math.PI * 80;
  const offset = circumference - (score / 100) * circumference;

  document.getElementById('scoreNum').textContent = score;
  document.getElementById('scoreNum').style.color = band.color;
  document.getElementById('scoreBand').textContent = band.name;
  document.getElementById('scoreBand').style.color = band.color;
  document.getElementById('scoreBandDesc').textContent = band.desc;
  const arc = document.getElementById('scoreArc');
  arc.style.strokeDashoffset = offset;
  arc.style.stroke = band.color;
}
updateScore();

// ═══════════════════════════════════════════════════════
// QUOTES RIVER
// ═══════════════════════════════════════════════════════
const SCI_COLOR = "#1A5276"; const PHI_COLOR = "#4A235A"; const SPI_COLOR = "#7B3F00";
const riverQuotes = [];
DIMS.forEach(dim => {
  dim.subs.forEach(sub => {
    riverQuotes.push({ type:"Science",     color:SCI_COLOR, dim:dim.code, text:sub.science.text.slice(0,180)+'…',    source:sub.science.source });
    riverQuotes.push({ type:"Philosophy",  color:PHI_COLOR, dim:dim.code, text:sub.philosophy.text.slice(0,180)+'…', source:sub.philosophy.source });
    riverQuotes.push({ type:"Spirituality",color:SPI_COLOR, dim:dim.code, text:sub.spiritual.text.slice(0,160)+'…',  source:sub.spiritual.source });
  });
});

function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length-1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i+1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

const shuffled = shuffle(riverQuotes);
const track1 = document.getElementById('riverTrack1');
const track2 = document.getElementById('riverTrack2');
const half = Math.ceil(shuffled.length / 2);
const set1 = shuffled.slice(0, half);
const set2 = shuffled.slice(half);

function buildRiverCard(q) {
  return `<div class="river-card" style="--card-accent:${q.color};border-top-color:${q.color}">
    <div class="river-card-type" style="color:${q.color}">${q.type}</div>
    <div class="river-card-dim">${q.dim}</div>
    <div class="river-card-text">${q.text}</div>
    <div class="river-card-source">${q.source}</div>
  </div>`;
}

// Double for seamless loop
track1.innerHTML = [...set1,...set1].map(buildRiverCard).join('');
track2.innerHTML = [...set2,...set2].map(buildRiverCard).join('');

// ═══════════════════════════════════════════════════════
// INTERSECTION OBSERVER
// ═══════════════════════════════════════════════════════
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('on');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
</body>
</html>
