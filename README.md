[index.html](https://github.com/user-attachments/files/35861746/index.html)
# gylayka
Рассписание для выгула собаки
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" id="metaTheme" content="#F8F4F0">
<title>Гуляйка — умное расписание прогулок</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns=%22http://www.w3.org/2000/svg%22 viewBox=%220 0 100 100%22><text y=%22.9em%22 font-size=%2290%22>🐾</text></svg>">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&family=Manrope:wght@500;700;800&display=swap" rel="stylesheet">
<style>
:root {
  --amber: #FF9F1C; --green: #2EC4B6; --sky: #3A86FF; --coral: #FF5A5F; --violet: #8338EC; --magenta: #FF006E;
  --r: 24px; --pad: 24px; --topbar: 70px;
  --fd: 'Manrope', system-ui, sans-serif;
  --fb: 'Nunito', system-ui, sans-serif;
}
body[data-theme="light"] {
  color-scheme: light;
  --bg: #F8F4F0; --bg2: #FFFFFF; --surface: #FFFFFF; --surface2: #F3EFEA;
  --ink: #1A1612; --dim: #8A8175; --line: #E8E0D6;
  --scrim: rgba(26, 22, 18, 0.4); 
  --shadow: 0 8px 32px rgba(120, 90, 40, 0.08);
  --shadow-hover: 0 12px 40px rgba(120, 90, 40, 0.12);
}
body[data-theme="dark"] {
  color-scheme: dark;
  --bg: #12100E; --bg2: #1E1A16; --surface: #25201C; --surface2: #2E2822;
  --ink: #F6F0E8; --dim: #9C9184; --line: #3D352C;
  --scrim: rgba(0, 0, 0, 0.7);
  --shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
  --shadow-hover: 0 12px 40px rgba(0, 0, 0, 0.4);
}
body[data-bgcolor="default"] { --bg-base: var(--bg); }
body[data-bgcolor="warm"] { --bg: #FFF8F0; --bg2: #FFFFFF; --surface: #FFFFFF; --surface2: #FFF0E0; }
body[data-bgcolor="cool"] { --bg: #F0F6FA; --bg2: #FFFFFF; --surface: #FFFFFF; --surface2: #E6F0F8; }
body[data-bgcolor="mint"] { --bg: #F0FAF4; --bg2: #FFFFFF; --surface: #FFFFFF; --surface2: #E6F8EE; }
body[data-accent="amber"]  { --accent: #FF9F1C; --on-accent: #3A2400; --deep: #CC7A00; --accent-soft: rgba(255, 159, 28, 0.12); --accent-line: rgba(255, 159, 28, 0.3); }
body[data-accent="green"]  { --accent: #2EC4B6; --on-accent: #002824; --deep: #1A968A; --accent-soft: rgba(46, 196, 182, 0.12); --accent-line: rgba(46, 196, 182, 0.3); }
body[data-accent="sky"]    { --accent: #3A86FF; --on-accent: #001A40; --deep: #0056D2; --accent-soft: rgba(58, 134, 255, 0.12); --accent-line: rgba(58, 134, 255, 0.3); }
body[data-accent="coral"]  { --accent: #FF5A5F; --on-accent: #40060A; --deep: #D32F38; --accent-soft: rgba(255, 90, 95, 0.12); --accent-line: rgba(255, 90, 95, 0.3); }
body[data-accent="violet"] { --accent: #8338EC; --on-accent: #1A0A45; --deep: #5A1DB8; --accent-soft: rgba(131, 56, 236, 0.12); --accent-line: rgba(131, 56, 236, 0.3); }
body {
  --fb: 'Nunito', system-ui, sans-serif;
  margin: 0; padding: 0; box-sizing: border-box;
  font-family: var(--fb); background: var(--bg); color: var(--ink);
  min-height: 100vh; overflow-x: hidden; line-height: 1.5;
  transition: background 0.4s ease, color 0.4s ease;
  -webkit-tap-highlight-color: transparent;
}
body.lock { overflow: hidden; }
* { box-sizing: border-box; }
::selection { background: var(--accent); color: var(--on-accent); }
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--line); border-radius: 99px; }
::-webkit-scrollbar-thumb:hover { background: var(--dim); }
#bgAurora { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
.blob { position: absolute; border-radius: 50%; filter: blur(80px); opacity: 0.4; }
.b1 { width: 60vw; height: 60vw; left: -10vw; top: -10vw; background: var(--accent-soft); animation: drift1 30s ease-in-out infinite alternate; }
.b2 { width: 50vw; height: 50vw; right: -10vw; top: 30vh; background: color-mix(in srgb, var(--green) 20%, transparent); animation: drift2 35s ease-in-out infinite alternate; }
.b3 { width: 45vw; height: 45vw; left: 20vw; bottom: -10vw; background: color-mix(in srgb, var(--sky) 20%, transparent); animation: drift3 40s ease-in-out infinite alternate; }
@keyframes drift1 { to { transform: translate(5vw, 5vh) scale(1.1); } }
@keyframes drift2 { to { transform: translate(-5vw, -5vh) scale(0.9); } }
@keyframes drift3 { to { transform: translate(5vw, -5vh) scale(1.05); } }
.hide { display: none !important; }
.view { display: none; position: relative; z-index: 1; }
.view.on { display: block; animation: fadeIn 0.4s ease; }
@keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
svg.ic { width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; flex: none; }
svg.ic.fill { fill: currentColor; stroke: none; }
.card {
  background: var(--surface); border: 1px solid var(--line); border-radius: var(--r);
  box-shadow: var(--shadow); padding: var(--pad); transition: transform 0.2s, box-shadow 0.2s;
}
h1, h2, h3, .fd { font-family: var(--fd); font-weight: 800; letter-spacing: -0.02em; }
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: 8px;
  font-family: var(--fd); font-weight: 700; font-size: 0.95rem;
  padding: 14px 20px; border-radius: 16px; border: none; cursor: pointer;
  transition: all 0.2s cubic-bezier(0.2, 0.8, 0.2, 1); color: var(--ink); background: var(--surface2);
}
.btn:active { transform: scale(0.96); }
.btn.primary { background: var(--accent); color: var(--on-accent); box-shadow: 0 4px 16px var(--accent-soft); }
.btn.primary:hover { transform: translateY(-2px); box-shadow: 0 8px 24px var(--accent-soft); }
.btn.ghost { background: transparent; border: 1px solid var(--line); color: var(--dim); }
.btn.ghost:hover { border-color: var(--accent); color: var(--accent); background: var(--accent-soft); }
.btn.danger { background: var(--coral); color: white; }
.btn.danger-ghost { background: transparent; border: 1px solid color-mix(in srgb, var(--coral) 30%, var(--line)); color: var(--coral); }
.btn.danger-ghost:hover { background: color-mix(in srgb, var(--coral) 10%, transparent); }
.btn.block { width: 100%; }
.btn.small { padding: 10px 14px; font-size: 0.85rem; border-radius: 12px; }
.icon-btn {
  width: 44px; height: 44px; display: inline-flex; align-items: center; justify-content: center;
  border-radius: 14px; border: 1px solid var(--line); background: var(--surface);
  color: var(--ink); cursor: pointer; transition: all 0.2s;
}
.icon-btn:hover { background: var(--accent-soft); border-color: var(--accent-line); color: var(--accent); }
.icon-btn:active { transform: scale(0.92); }
.icon-btn.mini { width: 36px; height: 36px; border-radius: 10px; }
input, select {
  font-family: var(--fb); font-size: 1rem; font-weight: 600; color: var(--ink);
  background: var(--surface2); border: 2px solid transparent; border-radius: 16px;
  padding: 14px 16px; width: 100%; transition: all 0.2s; outline: none;
}
input:focus, select:focus { border-color: var(--accent); background: var(--surface); box-shadow: 0 0 0 4px var(--accent-soft); }
input::placeholder { color: var(--dim); font-weight: 600; }
label.f-label {
  display: block; font-size: 0.75rem; font-weight: 800; letter-spacing: 0.08em;
  text-transform: uppercase; color: var(--dim); margin: 16px 0 8px;
}
.chip {
  display: inline-flex; align-items: center; gap: 6px; padding: 8px 16px; border-radius: 99px;
  border: 1px solid var(--line); background: var(--surface2); font-size: 0.85rem;
  font-weight: 700; color: var(--dim); cursor: pointer; transition: all 0.2s;
}
.chip:hover { border-color: var(--accent-line); color: var(--ink); }
.chip.on { background: var(--accent); border-color: var(--accent); color: var(--on-accent); }
.chip .cnt { font-size: 0.7rem; background: rgba(255,255,255,0.3); padding: 2px 8px; border-radius: 99px; }
#viewLogin.on { display: flex; align-items: center; justify-content: center; min-height: 100vh; padding: 20px; }
.login-card { width: 100%; max-width: 420px; text-align: center; animation: popIn 0.5s cubic-bezier(0.2, 0.8, 0.2, 1); }
@keyframes popIn { from { opacity: 0; transform: scale(0.95) translateY(20px); } }
.brand-logo { display: inline-flex; align-items: center; gap: 12px; font-family: var(--fd); font-weight: 900; font-size: 1.5rem; margin-bottom: 8px; }
.logo-badge {
  width: 52px; height: 52px; border-radius: 18px; background: var(--accent); color: var(--on-accent);
  display: flex; align-items: center; justify-content: center; box-shadow: 0 8px 24px var(--accent-soft);
}
.login-card h2 { font-size: 1.5rem; margin: 16px 0 8px; }
.login-card .hint { color: var(--dim); font-size: 0.95rem; margin-bottom: 24px; }
.acc-chips { display: flex; flex-wrap: wrap; gap: 10px; justify-content: center; margin-bottom: 24px; }
.acc-chip {
  display: inline-flex; align-items: center; gap: 10px; padding: 8px 16px 8px 8px;
  border-radius: 99px; border: 1px solid var(--line); background: var(--surface);
  cursor: pointer; font-weight: 700; font-size: 0.9rem; color: var(--ink); transition: all 0.2s;
}
.acc-chip:hover { border-color: var(--accent); background: var(--accent-soft); transform: translateY(-2px); }
.acc-chip .mini-av { width: 32px; height: 32px; border-radius: 50%; overflow: hidden; background: var(--surface2); flex: none; }
.pass-wrap { position: relative; margin-bottom: 8px; }
.pass-wrap input { padding-right: 50px; }
.pass-wrap .icon-btn { position: absolute; right: 8px; top: 50%; transform: translateY(-50%); border: none; width: 38px; height: 38px; background: transparent; }
#loginError { color: var(--coral); font-size: 0.85rem; font-weight: 700; min-height: 24px; margin: 8px 0; }
.login-foot { margin-top: 20px; }
.link-btn {
  background: none; border: none; color: var(--dim); font-weight: 700; font-size: 0.85rem;
  cursor: pointer; display: inline-flex; align-items: center; gap: 6px; font-family: var(--fb); padding: 8px;
}
.link-btn:hover { color: var(--accent); }
#topbar {
  position: fixed; top: 0; left: 0; right: 0; height: var(--topbar); z-index: 50;
  display: flex; align-items: center; gap: 12px; padding: 0 clamp(16px, 4vw, 32px);
  background: color-mix(in srgb, var(--surface) 85%, transparent);
  backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--line);
}
#topbar .brand-logo { font-size: 1.1rem; margin: 0; }
#topbar .logo-badge { width: 40px; height: 40px; border-radius: 14px; }
.tb-spacer { flex: 1; }
.user-chip {
  display: flex; align-items: center; gap: 10px; background: var(--surface2);
  border: 1px solid var(--line); border-radius: 99px; padding: 6px 16px 6px 6px;
  font-weight: 700; font-size: 0.9rem;
}
.user-chip .u-av {
  width: 32px; height: 32px; border-radius: 50%; background: var(--accent); color: var(--on-accent);
  display: flex; align-items: center; justify-content: center; font-size: 0.85rem; font-weight: 900;
}
#viewApp { padding-top: var(--topbar); padding-bottom: 40px; }
.shell { max-width: 1100px; margin: 0 auto; padding: clamp(16px, 3vw, 32px); display: grid; grid-template-columns: 380px 1fr; gap: 28px; align-items: start; }
.hero { padding: 0; overflow: hidden; position: relative; }
.hero-cover { position: relative; height: 180px; background: var(--surface2); }
.hero-cover img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
#heroScene { position: absolute; inset: 0; }
#heroScene svg { width: 100%; height: 100%; display: block; }
.hero-body { padding: 0 var(--pad) var(--pad); position: relative; }
.hero-id { display: flex; align-items: flex-end; gap: 16px; margin-top: -48px; position: relative; z-index: 2; }
.hero-avatar {
  width: 96px; height: 96px; border-radius: 50%; border: 5px solid var(--surface);
  overflow: hidden; background: var(--surface2); flex: none; cursor: pointer;
  box-shadow: var(--shadow); transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.hero-avatar:hover { transform: scale(1.05) rotate(-3deg); }
.hero-avatar img, .hero-avatar svg { width: 100%; height: 100%; object-fit: cover; display: block; }
.hero-names { flex: 1; min-width: 0; padding-bottom: 6px; }
.hero-names h1 { font-size: 1.6rem; line-height: 1.1; margin-bottom: 6px; }
.breed-chip {
  display: inline-flex; align-items: center; gap: 6px; font-size: 0.8rem; font-weight: 700;
  color: var(--deep); background: var(--accent-soft); border: 1px solid var(--accent-line);
  padding: 6px 14px; border-radius: 99px;
}
.hero-foot { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 24px; }
.ring-wrap {
  background: var(--surface2); border-radius: 20px; padding: 16px;
  display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 8px;
  border: 1px solid var(--line); position: relative;
}
.ring-wrap svg { width: 80px; height: 80px; transform: rotate(-90deg); position: absolute; top: 16px; }
.ring-track { fill: none; stroke: var(--line); stroke-width: 6; }
.ring-fg { fill: none; stroke: var(--green); stroke-width: 6; stroke-linecap: round; stroke-dasharray: 163.4; transition: stroke-dashoffset 0.8s cubic-bezier(0.4, 0, 0.2, 1); }
.ring-txt { font-family: var(--fd); font-weight: 900; font-size: 1.1rem; z-index: 1; margin-top: 28px; }
.ring-txt small { display: block; font-size: 0.65rem; font-weight: 700; color: var(--dim); letter-spacing: 0.05em; margin-top: 2px; }
.next-walk {
  background: var(--accent-soft); border: 1px solid var(--accent-line); border-radius: 20px;
  padding: 16px; display: flex; flex-direction: column; justify-content: center;
}
.next-walk .nw-label { font-size: 0.7rem; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; color: var(--deep); margin-bottom: 4px; }
.next-walk .nw-time { font-family: var(--fd); font-weight: 800; font-size: 1.4rem; line-height: 1.1; color: var(--ink); }
.next-walk .nw-in { font-size: 0.85rem; font-weight: 600; color: var(--dim); margin-top: 4px; }
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-top: 20px; }
.stat {
  background: var(--surface2); border: 1px solid var(--line); border-radius: 20px;
  padding: 16px; text-align: center; transition: transform 0.2s;
}
.stat:hover { transform: translateY(-2px); }
.stat b { font-family: var(--fd); font-weight: 800; font-size: 1.3rem; display: block; line-height: 1.1; color: var(--accent); }
.stat span { font-size: 0.7rem; font-weight: 700; color: var(--dim); letter-spacing: 0.02em; margin-top: 4px; display: block; }
.sched-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 20px; flex-wrap: wrap; }
#dayStrip {
  display: grid; grid-template-columns: repeat(7, 1fr); gap: 8px; margin-bottom: 24px;
  overflow-x: auto; padding-bottom: 8px; scrollbar-width: none;
}
#dayStrip::-webkit-scrollbar { display: none; }
.day-btn {
  display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 12px 4px;
  border-radius: 18px; border: 1px solid var(--line); background: var(--surface);
  cursor: pointer; font-family: var(--fb); color: var(--ink); transition: all 0.2s; position: relative;
}
.day-btn:hover { border-color: var(--accent-line); background: var(--accent-soft); }
.day-btn .d-w { font-size: 0.65rem; font-weight: 800; letter-spacing: 0.05em; text-transform: uppercase; color: var(--dim); }
.day-btn .d-n { font-family: var(--fd); font-weight: 800; font-size: 1.1rem; line-height: 1; }
.day-btn .d-c { font-size: 0.6rem; font-weight: 800; color: var(--dim); min-height: 12px; }
.day-btn.on { background: var(--accent); border-color: var(--accent); box-shadow: 0 6px 20px var(--accent-soft); }
.day-btn.on .d-w, .day-btn.on .d-n, .day-btn.on .d-c { color: var(--on-accent); }
.sched-controls { display: grid; grid-template-columns: 1fr auto; gap: 12px; margin-bottom: 16px; }
.search-box { position: relative; }
.search-box svg { position: absolute; left: 16px; top: 50%; transform: translateY(-50%); width: 18px; height: 18px; color: var(--dim); }
.search-box input { padding-left: 44px; padding-right: 44px; }
.search-box .clear-q { position: absolute; right: 8px; top: 50%; transform: translateY(-50%); border: none; width: 32px; height: 32px; background: transparent; }
#sortSelect { width: auto; min-width: 160px; padding: 14px 36px 14px 16px; appearance: none; background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='%238A8175' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E"); background-repeat: no-repeat; background-position: right 12px center; }
.filter-row { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
#walkList { display: flex; flex-direction: column; gap: 12px; min-height: 120px; }
.walk {
  display: grid; grid-template-columns: 52px 1fr auto; gap: 16px; align-items: center;
  background: var(--surface); border: 1px solid var(--line); border-radius: 20px;
  padding: 16px; transition: all 0.2s; position: relative;
}
.walk:hover { border-color: var(--accent-line); box-shadow: var(--shadow-hover); transform: translateY(-2px); }
.walk.done { opacity: 0.6; }
.walk.done .w-note { text-decoration: line-through; text-decoration-color: var(--dim); }
.walk.missed { border-left: 4px solid var(--coral); }
.walk.next { border-color: var(--accent); background: var(--accent-soft); }
.done-btn {
  width: 44px; height: 44px; border-radius: 50%; border: 2px solid var(--line); background: var(--surface2);
  cursor: pointer; display: flex; align-items: center; justify-content: center; color: var(--dim);
  transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.done-btn svg { width: 20px; height: 20px; }
.done-btn:hover { border-color: var(--green); color: var(--green); background: var(--green); color: white; transform: scale(1.1); }
.done-btn.is-done { background: var(--green); border-color: var(--green); color: white; }
.w-main { min-width: 0; }
.w-time { display: flex; align-items: baseline; gap: 8px; margin-bottom: 6px; }
.w-time b { font-family: var(--fd); font-weight: 800; font-size: 1.15rem; color: var(--ink); }
.w-time span { font-size: 0.8rem; font-weight: 700; color: var(--dim); background: var(--surface2); padding: 2px 8px; border-radius: 6px; }
.w-type {
  display: inline-flex; align-items: center; gap: 6px; font-size: 0.75rem; font-weight: 800;
  padding: 4px 10px; border-radius: 8px; background: var(--surface2); color: var(--dim); margin-bottom: 6px;
}
.w-type i { width: 8px; height: 8px; border-radius: 50%; background: var(--tc); }
.w-note { font-size: 0.95rem; font-weight: 600; color: var(--ink); line-height: 1.4; }
.w-acts { display: flex; gap: 8px; }
.w-acts .icon-btn { width: 40px; height: 40px; border-radius: 12px; }
.empty { display: flex; flex-direction: column; align-items: center; gap: 12px; padding: 40px 16px; text-align: center; color: var(--dim); }
.empty .e-paw { width: 72px; height: 72px; border-radius: 50%; background: var(--surface2); display: flex; align-items: center; justify-content: center; color: var(--accent); margin-bottom: 8px; }
.empty .e-paw svg { width: 36px; height: 36px; }
.empty b { color: var(--ink); font-size: 1.1rem; }
.add-form { margin-top: 28px; padding-top: 28px; border-top: 2px dashed var(--line); }
.add-form .af-head { display: flex; align-items: baseline; justify-content: space-between; gap: 10px; margin-bottom: 16px; }
.add-form .af-head b { font-family: var(--fd); font-weight: 800; font-size: 1.1rem; }
.af-row { display: grid; grid-template-columns: 1.2fr 0.8fr; gap: 12px; margin-bottom: 16px; }
.type-chips { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; }
.type-chip {
  display: inline-flex; align-items: center; gap: 8px; padding: 10px 16px; border-radius: 14px;
  border: 2px solid var(--line); background: var(--surface); font-size: 0.85rem;
  font-weight: 700; color: var(--dim); cursor: pointer; transition: all 0.2s;
}
.type-chip i { width: 10px; height: 10px; border-radius: 50%; background: var(--tc); }
.type-chip:hover { border-color: color-mix(in srgb, var(--tc) 50%, var(--line)); }
.type-chip.on { background: color-mix(in srgb, var(--tc) 15%, var(--surface)); border-color: var(--tc); color: var(--ink); }
.ov { position: fixed; inset: 0; z-index: 100; display: none; background: var(--scrim); backdrop-filter: blur(8px); -webkit-backdrop-filter: blur(8px); }
.ov.on { display: flex; }
.drawer { margin-left: auto; height: 100%; width: min(480px, 100%); background: var(--surface); border-left: 1px solid var(--line); overflow-y: auto; padding: 28px; animation: slideIn 0.35s cubic-bezier(0.2, 0.8, 0.2, 1); }
@keyframes slideIn { from { transform: translateX(40px); opacity: 0; } }
.drawer-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 8px; }
.drawer-head h3 { font-size: 1.2rem; display: flex; align-items: center; gap: 10px; }
.d-sub { color: var(--dim); font-size: 0.9rem; font-weight: 600; margin-bottom: 20px; }
.modal { margin: auto; width: min(440px, calc(100% - 32px)); background: var(--surface); border: 1px solid var(--line); border-radius: var(--r); padding: 28px; box-shadow: var(--shadow-hover); animation: popIn 0.3s cubic-bezier(0.2, 0.8, 0.2, 1); }
.modal h3 { font-size: 1.2rem; display: flex; align-items: center; gap: 10px; margin-bottom: 12px; }
.modal p { color: var(--dim); font-size: 0.95rem; font-weight: 600; margin-bottom: 20px; line-height: 1.5; }
.modal .m-acts { display: flex; gap: 12px; justify-content: flex-end; margin-top: 24px; }
.seg { display: flex; background: var(--surface2); border: 1px solid var(--line); border-radius: 16px; padding: 4px; gap: 4px; margin-bottom: 8px; }
.seg button { flex: 1; padding: 10px; border-radius: 12px; border: 1px solid transparent; background: transparent; font-family: var(--fb); font-weight: 700; font-size: 0.85rem; color: var(--dim); cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 6px; transition: all 0.2s; }
.seg button.on { background: var(--surface); border-color: var(--line); color: var(--ink); box-shadow: 0 2px 8px rgba(0,0,0,0.05); }
.swatches { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 8px; }
.swatch { width: 40px; height: 40px; border-radius: 50%; border: 3px solid var(--surface); cursor: pointer; display: flex; align-items: center; justify-content: center; color: rgba(0,0,0,0.5); transition: transform 0.2s, box-shadow 0.2s; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.swatch svg { width: 18px; height: 18px; opacity: 0; transition: opacity 0.2s; }
.swatch:hover { transform: scale(1.1); }
.swatch.on { box-shadow: 0 0 0 2px var(--surface), 0 0 0 4px var(--ink); }
.swatch.on svg { opacity: 1; }
.range-row { display: flex; align-items: center; gap: 16px; margin-bottom: 8px; }
.range-row input[type=range] { flex: 1; accent-color: var(--accent); height: 24px; padding: 0; border: none; background: transparent; }
.range-row .r-val { font-weight: 800; font-size: 0.9rem; min-width: 50px; text-align: right; color: var(--deep); }
.switch-row { display: flex; align-items: center; justify-content: space-between; gap: 12px; padding: 14px 0; border-bottom: 1px dashed var(--line); }
.switch-row:last-child { border-bottom: none; }
.switch-row .sw-txt b { font-size: 0.95rem; font-weight: 700; display: block; }
.switch-row .sw-txt span { font-size: 0.8rem; font-weight: 600; color: var(--dim); }
.switch { position: relative; width: 50px; height: 28px; flex: none; cursor: pointer; }
.switch input { position: absolute; opacity: 0; width: 100%; height: 100%; margin: 0; cursor: pointer; }
.switch .knob { position: absolute; inset: 0; border-radius: 99px; background: var(--surface2); border: 1px solid var(--line); transition: background 0.2s, border-color 0.2s; }
.switch .knob::after { content: ""; position: absolute; left: 3px; top: 3px; width: 20px; height: 20px; border-radius: 50%; background: white; box-shadow: 0 2px 6px rgba(0,0,0,0.2); transition: transform 0.2s; }
.switch input:checked + .knob { background: var(--accent); border-color: var(--accent); }
.switch input:checked + .knob::after { transform: translateX(22px); }
#ovAdmin { overflow-y: auto; padding: clamp(16px, 4vw, 40px); }
.admin-panel { width: min(1000px, 100%); margin: auto; background: var(--surface); border: 1px solid var(--line); border-top: 4px solid var(--coral); border-radius: var(--r); padding: clamp(20px, 4vw, 36px); box-shadow: var(--shadow-hover); animation: popIn 0.3s; }
.admin-head { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; margin-bottom: 28px; flex-wrap: wrap; }
.admin-badge { display: inline-flex; align-items: center; gap: 6px; background: var(--coral); color: white; font-size: 0.7rem; font-weight: 900; letter-spacing: 0.1em; padding: 6px 14px; border-radius: 99px; margin-bottom: 12px; }
.admin-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 16px; margin-bottom: 28px; }
.a-stat { background: var(--surface2); border: 1px solid var(--line); border-radius: 20px; padding: 20px; text-align: center; }
.a-stat b { font-family: var(--fd); font-weight: 800; font-size: 1.8rem; display: block; color: var(--accent); }
.a-stat span { font-size: 0.75rem; font-weight: 700; color: var(--dim); text-transform: uppercase; letter-spacing: 0.05em; }
.admin-users { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 16px; }
.a-user { background: var(--surface2); border: 1px solid var(--line); border-radius: 20px; padding: 20px; display: flex; flex-direction: column; gap: 12px; }
.au-top { display: flex; align-items: center; gap: 14px; }
.au-av { width: 52px; height: 52px; border-radius: 50%; overflow: hidden; background: var(--accent-soft); flex: none; border: 2px solid var(--surface); }
.au-av img, .au-av svg { width: 100%; height: 100%; object-fit: cover; display: block; }
.au-top b { font-size: 1.1rem; font-weight: 800; display: block; }
.au-top span { font-size: 0.8rem; font-weight: 600; color: var(--dim); }
.au-counts { display: flex; gap: 8px; flex-wrap: wrap; }
.au-counts i { font-style: normal; font-size: 0.75rem; font-weight: 700; padding: 6px 12px; border-radius: 99px; background: var(--surface); border: 1px solid var(--line); color: var(--dim); }
.penalty-box { margin-top: 8px; padding: 14px; background: color-mix(in srgb, var(--coral) 8%, var(--surface)); border: 1px dashed color-mix(in srgb, var(--coral) 40%, var(--line)); border-radius: 16px; }
.penalty-row { display: flex; justify-content: space-between; font-size: 0.85rem; margin-bottom: 6px; font-weight: 600; }
.penalty-total { font-weight: 900; color: var(--coral); font-size: 1rem; margin-top: 8px; padding-top: 8px; border-top: 1px solid color-mix(in srgb, var(--coral) 20%, var(--line)); }
.au-acts { display: flex; gap: 8px; margin-top: 8px; flex-wrap: wrap; }
.au-acts .btn { flex: 1; min-width: 120px; }
#toasts { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%); z-index: 200; display: flex; flex-direction: column; gap: 12px; align-items: center; width: max-content; max-width: 90vw; }
.toast { display: flex; align-items: center; gap: 12px; background: var(--ink); color: var(--surface); padding: 14px 20px; border-radius: 16px; box-shadow: 0 12px 40px rgba(0,0,0,0.3); font-weight: 700; font-size: 0.9rem; animation: toastIn 0.3s cubic-bezier(0.2, 0.8, 0.2, 1); max-width: 90vw; }
.toast.out { animation: toastOut 0.25s forwards; }
@keyframes toastIn { from { transform: translateY(20px); opacity: 0; } }
@keyframes toastOut { to { transform: translateY(14px); opacity: 0; } }
.toast svg { width: 20px; height: 20px; flex: none; }
.toast.t-ok svg { color: var(--green); }
.toast.t-info svg { color: var(--amber); }
.toast.t-err svg { color: var(--coral); }
.toast.t-warn svg { color: var(--amber); }
.toast .t-act { background: var(--accent); color: var(--on-accent); border: none; border-radius: 10px; padding: 8px 14px; font-weight: 800; font-size: 0.8rem; cursor: pointer; font-family: var(--fb); flex: none; }
.toast .t-msg { min-width: 0; }
@media (max-width: 900px) {
  .shell { grid-template-columns: 1fr; }
  .hero-foot { grid-template-columns: 1fr; }
  .ring-wrap { flex-direction: row; justify-content: flex-start; gap: 16px; padding: 20px; }
  .ring-wrap svg { position: relative; top: 0; }
  .ring-txt { margin-top: 0; text-align: left; }
}
@media (max-width: 640px) {
  :root { --pad: 20px; --r: 20px; }
  #topbar .tb-label { display: none; }
  .user-chip .u-name { display: none; }
  .user-chip { padding: 6px; }
  .sched-controls { grid-template-columns: 1fr; }
  #sortSelect { width: 100%; }
  .walk { grid-template-columns: 48px 1fr; gap: 12px; }
  .w-acts { grid-column: 2; justify-content: flex-end; margin-top: 8px; }
  .af-row { grid-template-columns: 1fr; }
  .stats { grid-template-columns: 1fr; gap: 10px; }
  .stat { display: flex; align-items: center; gap: 16px; text-align: left; padding: 16px; }
  .stat b { font-size: 1.1rem; }
  .drawer { width: 100%; border-left: none; border-top: 1px solid var(--line); }
}
</style>
</head>
<body data-theme="light" data-accent="amber" data-bgcolor="default">

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <symbol id="i-paw" viewBox="0 0 24 24"><g fill="currentColor" stroke="none"><circle cx="5.3" cy="10" r="2.2"/><circle cx="9" cy="5.6" r="2.3"/><circle cx="15" cy="5.6" r="2.3"/><circle cx="18.7" cy="10" r="2.2"/><path d="M12 10.5c-4 0-6.5 3-6.5 5.7 0 2.2 1.8 3.4 3.7 2.8 1-.3 1.8-.5 2.8-.5s1.8.2 2.8.5c1.9.6 3.7-.6 3.7-2.8 0-2.7-2.5-5.7-6.5-5.7z"/></g></symbol>
    <symbol id="i-clock" viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></symbol>
    <symbol id="i-cal" viewBox="0 0 24 24"><rect x="3.5" y="5" width="17" height="15.5" rx="3"/><path d="M3.5 10h17M8 3v4M16 3v4"/></symbol>
    <symbol id="i-plus" viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></symbol>
    <symbol id="i-trash" viewBox="0 0 24 24"><path d="M4 7h16M9 7V5a1.5 1.5 0 0 1 1.5-1.5h3A1.5 1.5 0 0 1 15 5v2M6.5 7l1 12a2 2 0 0 0 2 1.8h5a2 2 0 0 0 2-1.8l1-12M10 11v6M14 11v6"/></symbol>
    <symbol id="i-edit" viewBox="0 0 24 24"><path d="M4 20l1-4L16.5 4.5a2.12 2.12 0 0 1 3 3L8 19l-4 1zM13.5 6.5l3 3"/></symbol>
    <symbol id="i-search" viewBox="0 0 24 24"><circle cx="11" cy="11" r="6.5"/><path d="M16 16l4.5 4.5"/></symbol>
    <symbol id="i-x" viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18"/></symbol>
    <symbol id="i-check" viewBox="0 0 24 24"><path d="M5 12.5l4.5 4.5L19 7"/></symbol>
    <symbol id="i-sun" viewBox="0 0 24 24"><circle cx="12" cy="12" r="4"/><path d="M12 2.5v2.5M12 19v2.5M2.5 12H5M19 12h2.5M4.9 4.9l1.8 1.8M17.3 17.3l1.8 1.8M19.1 4.9l-1.8 1.8M6.7 17.3l-1.8 1.8"/></symbol>
    <symbol id="i-moon" viewBox="0 0 24 24"><path d="M20 13.5A8 8 0 1 1 10.5 4a6.5 6.5 0 0 0 9.5 9.5z"/></symbol>
    <symbol id="i-palette" viewBox="0 0 24 24"><path d="M12 3a9 9 0 1 0 0 18c1.5 0 2-1 1.4-2.1-.6-1.2.2-2.4 1.6-2.4H17a4.3 4.3 0 0 0 4-4.3C21 7 17 3 12 3z"/><g fill="currentColor" stroke="none"><circle cx="7.6" cy="11" r="1.3"/><circle cx="10" cy="7.3" r="1.3"/><circle cx="14.4" cy="7.3" r="1.3"/><circle cx="17" cy="10.6" r="1.3"/></g></symbol>
    <symbol id="i-shield" viewBox="0 0 24 24"><path d="M12 3l7 3v5c0 4.8-3 8.4-7 10-4-1.6-7-5.2-7-10V6l7-3z"/><path d="M9 11.5l2 2 4-4"/></symbol>
    <symbol id="i-out" viewBox="0 0 24 24"><path d="M9 4H6a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h3M15 8l4 4-4 4M19 12H9"/></symbol>
    <symbol id="i-cam" viewBox="0 0 24 24"><rect x="3" y="7" width="18" height="13" rx="3"/><circle cx="12" cy="13" r="4"/><path d="M9 7l1.5-2.5h3L15 7"/></symbol>
    <symbol id="i-vol" viewBox="0 0 24 24"><path d="M4 10v4h3l4.5 4V6L7 10H4z" fill="currentColor" stroke="none"/><path d="M15.5 9a4.2 4.2 0 0 1 0 6M18 6.5a8 8 0 0 1 0 11"/></symbol>
    <symbol id="i-mute" viewBox="0 0 24 24"><path d="M4 10v4h3l4.5 4V6L7 10H4z" fill="currentColor" stroke="none"/><path d="M16 9.5l5 5M21 9.5l-5 5"/></symbol>
    <symbol id="i-alert" viewBox="0 0 24 24"><path d="M12 4L21.5 19.5H2.5L12 4zM12 10.5v4M12 17.4v.1"/></symbol>
    <symbol id="i-money" viewBox="0 0 24 24"><rect x="2" y="6" width="20" height="12" rx="2"/><circle cx="12" cy="12" r="3"/><path d="M6 12h-2M20 12h-2"/></symbol>
  </defs>
</svg>

<div id="bgAurora"><div class="blob b1"></div><div class="blob b2"></div><div class="blob b3"></div></div>

<section id="viewLogin" class="view on">
  <div class="card login-card">
    <div class="brand-logo">
      <span class="logo-badge"><svg class="ic fill"><use href="#i-paw"/></svg></span>
      Гуляйка
    </div>
    <h2>Добро пожаловать!</h2>
    <p class="hint">Выбери свой профиль, чтобы продолжить</p>
    <div class="acc-chips" id="accChips"></div>
    <form id="loginForm" autocomplete="on">
      <label class="f-label" for="loginUser" style="text-align:left">Логин</label>
      <input id="loginUser" type="text" placeholder="Например, Makar" autocomplete="username" maxlength="20" style="text-align:center; font-size:1.1rem;">
      <label class="f-label" for="loginPass" style="text-align:left">Пароль</label>
      <div class="pass-wrap">
        <input id="loginPass" type="password" placeholder="••••••••" autocomplete="current-password" maxlength="30" style="text-align:center; font-size:1.1rem; letter-spacing:2px;">
        <button type="button" class="icon-btn" id="btnEye" aria-label="Показать пароль"><svg class="ic"><use href="#i-moon"/></svg></button>
      </div>
      <div id="loginError" role="alert"></div>
      <button type="submit" class="btn primary block" style="margin-top:16px; padding:16px; font-size:1.05rem;">
        <svg class="ic"><use href="#i-paw"/></svg> Войти в Гуляйку
      </button>
    </form>
    <div class="login-foot">
      <button type="button" class="link-btn" id="btnPromoLogin">
        <svg class="ic" style="width:16px;height:16px"><use href="#i-shield"/></svg>
        Вход для администратора
      </button>
    </div>
  </div>
</section>

<section id="viewApp" class="view">
  <header id="topbar">
    <div class="brand-logo">
      <span class="logo-badge"><svg class="ic fill"><use href="#i-paw"/></svg></span>
      <span class="tb-label">Гуляйка</span>
    </div>
    <div class="tb-spacer"></div>
    <button type="button" class="icon-btn" id="btnSound" aria-label="Звук"><svg class="ic" id="icVol"><use href="#i-vol"/></svg><svg class="ic hide" id="icMute"><use href="#i-mute"/></svg></button>
    <button type="button" class="icon-btn" id="btnTheme" aria-label="Сменить тему"><svg class="ic" id="icToDark"><use href="#i-moon"/></svg><svg class="ic hide" id="icToLight"><use href="#i-sun"/></svg></button>
    <button type="button" class="icon-btn" id="btnDesign" aria-label="Настройки"><svg class="ic"><use href="#i-palette"/></svg></button>
    <button type="button" class="icon-btn" id="btnAdmin" aria-label="Админ-панель"><svg class="ic"><use href="#i-shield"/></svg></button>
    <div class="user-chip">
      <span class="u-av" id="userInitial">M</span>
      <span class="u-name" id="userName">Makar</span>
    </div>
    <button type="button" class="icon-btn" id="btnLogout" aria-label="Выйти" style="color:var(--coral); border-color:color-mix(in srgb, var(--coral) 30%, var(--line))"><svg class="ic"><use href="#i-out"/></svg></button>
  </header>
  <main class="shell">
    <div class="col-left">
      <article class="card hero">
        <div class="hero-cover">
          <div id="heroScene"></div>
          <img id="heroPhoto" class="hide" alt="Фото питомца">
        </div>
        <div class="hero-body">
          <div class="hero-id">
            <div class="hero-avatar" id="heroAvatar" title="Открыть профиль"></div>
            <div class="hero-names">
              <h1 id="dogName">Рекс</h1>
              <span class="breed-chip">🐶 <span id="dogBreed">Порода</span></span>
            </div>
          </div>
          <div class="hero-foot">
            <div class="ring-wrap">
              <svg viewBox="0 0 66 66"><circle class="ring-track" cx="33" cy="33" r="26"/><circle class="ring-fg" id="ringFg" cx="33" cy="33" r="26"/></svg>
              <div class="ring-txt"><span id="ringPct">0%</span><small>СЕГОДНЯ</small></div>
            </div>
            <div class="next-walk">
              <div class="nw-label">Следующая прогулка</div>
              <div class="nw-time" id="nextWalkTime">—</div>
              <div class="nw-in" id="nextWalkIn">План пуст</div>
            </div>
          </div>
        </div>
      </article>
      <article class="card" style="padding:16px;">
        <div class="stats">
          <div class="stat"><b id="statToday">0/0</b><span>Сегодня</span></div>
          <div class="stat"><b id="statWeek">0</b><span>За неделю</span></div>
          <div class="stat"><b id="statMins">0м</b><span>Активность</span></div>
        </div>
      </article>
    </div>
    <div class="col-right">
      <article class="card">
        <div class="sched-head">
          <h3 style="font-size:1.15rem; display:flex; align-items:center; gap:8px;">
            <svg class="ic" style="color:var(--accent)"><use href="#i-cal"/></svg>
            Расписание
          </h3>
        </div>
        <div id="dayStrip"></div>
        <div class="sched-controls">
          <div class="search-box">
            <svg class="ic"><use href="#i-search"/></svg>
            <input id="searchInput" type="text" placeholder="Поиск по заметкам..." maxlength="40">
            <button type="button" class="icon-btn clear-q hide" id="btnClearSearch" aria-label="Очистить"><svg class="ic" style="width:16px;height:16px"><use href="#i-x"/></svg></button>
          </div>
          <select id="sortSelect" aria-label="Сортировка">
            <option value="time-asc">Сначала ранние</option>
            <option value="time-desc">Сначала поздние</option>
            <option value="dur-desc">Сначала долгие</option>
          </select>
        </div>
        <div class="filter-row" id="filterRow">
          <button type="button" class="chip on" data-status="all">Все <span class="cnt" data-cnt="all">0</span></button>
          <button type="button" class="chip" data-status="active">Впереди <span class="cnt" data-cnt="active">0</span></button>
          <button type="button" class="chip" data-status="done">Готово <span class="cnt" data-cnt="done">0</span></button>
          <button type="button" class="chip" data-status="missed">Просрочено <span class="cnt" data-cnt="missed">0</span></button>
        </div>
        <div id="walkList"></div>
        <form class="add-form" id="addForm">
          <div class="af-head">
            <b>Новая прогулка</b>
            <span id="addDateLabel" style="color:var(--dim); font-weight:600; font-size:0.9rem;">на сегодня</span>
          </div>
          <div class="af-row">
            <input type="time" id="addTime" required aria-label="Время прогулки" style="font-size:1.1rem; font-weight:700;">
            <select id="addDur" aria-label="Длительность" style="font-weight:700;">
              <option value="15">15 минут</option>
              <option value="30" selected>30 минут</option>
              <option value="45">45 минут</option>
              <option value="60">1 час</option>
              <option value="90">1.5 часа</option>
            </select>
          </div>
          <label class="f-label">Тип активности</label>
          <div class="type-chips" id="addTypes" data-value="walk"></div>
          <input id="addNote" type="text" placeholder="Заметка: куда идём, что взять..." maxlength="60" style="margin-bottom:16px;">
          <button type="submit" class="btn primary block" style="padding:16px; font-size:1rem;">
            <svg class="ic"><use href="#i-plus"/></svg> Добавить в план
          </button>
        </form>
      </article>
    </div>
  </main>
</section>

<div class="ov" id="ovProfile" role="dialog" aria-label="Профиль собаки">
  <div class="drawer">
    <div class="drawer-head">
      <h3><svg class="ic" style="color:var(--accent)"><use href="#i-paw"/></svg> Профиль питомца</h3>
      <button type="button" class="icon-btn" data-close aria-label="Закрыть"><svg class="ic"><use href="#i-x"/></svg></button>
    </div>
    <p class="d-sub">Обнови информацию о своём лучшем друге.</p>
    <div style="position:relative; height:160px; border-radius:20px; overflow:hidden; background:var(--surface2); border:2px dashed var(--line); margin-bottom:16px; cursor:pointer;" id="heroPhotoZone">
      <div class="pz-svg" id="pfPreviewSvg" style="position:absolute;inset:0;display:flex;align-items:center;justify-content:center;"></div>
      <img id="pfPreview" class="hide" alt="Превью фото" style="position:absolute;inset:0;width:100%;height:100%;object-fit:cover;">
      <div style="position:absolute;bottom:12px;right:12px;background:var(--surface);padding:8px;border-radius:12px;box-shadow:var(--shadow);font-size:0.8rem;font-weight:700;display:flex;align-items:center;gap:6px;">
        <svg class="ic"><use href="#i-cam"/></svg> Изменить фото
      </div>
    </div>
    <button type="button" class="btn danger-ghost small block hide" id="btnPfRemove" style="margin-top:-8px;margin-bottom:16px;">
      <svg class="ic"><use href="#i-trash"/></svg> Убрать фото
    </button>
    <div id="penaltiesBlock" class="hide" style="margin-bottom:20px;">
       <label class="f-label" style="color:var(--coral)">Уведомления от админа</label>
       <div class="penalty-box">
         <div id="penaltiesList" style="font-size:0.85rem;font-weight:600;color:var(--ink);margin-bottom:8px;"></div>
         <div class="penalty-total" id="totalFine"></div>
       </div>
    </div>
    <form id="profileForm">
      <label class="f-label" for="pfName">Имя собаки</label>
      <input id="pfName" type="text" placeholder="Как зовут питомца?" maxlength="24" required>
      <label class="f-label" for="pfBreed">Порода</label>
      <select id="pfBreed"></select>
      <div id="pfCustomWrap" class="hide" style="margin-top:12px;">
        <input id="pfCustomBreed" type="text" placeholder="Впиши свою породу" maxlength="30">
      </div>
      <button type="submit" class="btn primary block" style="margin-top:24px; padding:16px;">
        <svg class="ic"><use href="#i-check"/></svg> Сохранить изменения
      </button>
    </form>
  </div>
</div>

<div class="ov" id="ovWalk" role="dialog" aria-label="Редактирование прогулки">
  <div class="drawer">
    <div class="drawer-head">
      <h3><svg class="ic" style="color:var(--accent)"><use href="#i-edit"/></svg> Прогулка</h3>
      <button type="button" class="icon-btn" data-close aria-label="Закрыть"><svg class="ic"><use href="#i-x"/></svg></button>
    </div>
    <p class="d-sub">Измени детали этой прогулки.</p>
    <form id="walkForm">
      <label class="f-label" for="wfDate">День</label>
      <select id="wfDate"></select>
      <label class="f-label" for="wfTime">Время</label>
      <input type="time" id="wfTime" required style="font-size:1.1rem;font-weight:700;">
      <label class="f-label" for="wfDur">Длительность</label>
      <select id="wfDur">
        <option value="15">15 минут</option><option value="30">30 минут</option>
        <option value="45">45 минут</option><option value="60">1 час</option><option value="90">1.5 часа</option>
      </select>
      <label class="f-label">Тип</label>
      <div class="type-chips" id="wfTypes" data-value="walk" style="margin-bottom:16px;"></div>
      <label class="f-label" for="wfNote">Заметка</label>
      <input id="wfNote" type="text" placeholder="Заметка к прогулке" maxlength="60">
      <button type="submit" class="btn primary block" style="margin-top:24px; padding:16px;">
        <svg class="ic"><use href="#i-check"/></svg> Сохранить
      </button>
      <button type="button" class="btn danger-ghost block" id="wfDelete" style="margin-top:12px; padding:16px;">
        <svg class="ic"><use href="#i-trash"/></svg> Удалить прогулку
      </button>
    </form>
  </div>
</div>

<div class="ov" id="ovDesign" role="dialog" aria-label="Настройки дизайна">
  <div class="drawer">
    <div class="drawer-head">
      <h3><svg class="ic" style="color:var(--accent)"><use href="#i-palette"/></svg> Внешний вид</h3>
      <button type="button" class="icon-btn" data-close aria-label="Закрыть"><svg class="ic"><use href="#i-x"/></svg></button>
    </div>
    <p class="d-sub">Настрой приложение под себя. Изменения применяются мгновенно.</p>
    <label class="f-label">Тема оформления</label>
    <div class="seg" id="segTheme">
      <button type="button" data-set-theme="light"><svg class="ic"><use href="#i-sun"/></svg> Светлая</button>
      <button type="button" data-set-theme="dark"><svg class="ic"><use href="#i-moon"/></svg> Тёмная</button>
    </div>
    <label class="f-label">Главный цвет</label>
    <div class="swatches" id="swatches">
      <button type="button" class="swatch" data-accent="amber" style="background:#FF9F1C" aria-label="Янтарь"><svg class="ic"><use href="#i-check"/></svg></button>
      <button type="button" class="swatch" data-accent="green" style="background:#2EC4B6" aria-label="Бирюза"><svg class="ic"><use href="#i-check"/></svg></button>
      <button type="button" class="swatch" data-accent="sky" style="background:#3A86FF" aria-label="Небо"><svg class="ic"><use href="#i-check"/></svg></button>
      <button type="button" class="swatch" data-accent="coral" style="background:#FF5A5F" aria-label="Коралл"><svg class="ic"><use href="#i-check"/></svg></button>
      <button type="button" class="swatch" data-accent="violet" style="background:#8338EC" aria-label="Фиолетовый"><svg class="ic"><use href="#i-check"/></svg></button>
    </div>
    <label class="f-label">Оттенок фона</label>
    <div class="seg" id="segBgColor">
      <button type="button" data-set-bg="default">Стандарт</button>
      <button type="button" data-set-bg="warm">Тёплый</button>
      <button type="button" data-set-bg="cool">Холодный</button>
      <button type="button" data-set-bg="mint">Мятный</button>
    </div>
    <label class="f-label">Скругление углов</label>
    <div class="range-row">
      <input type="range" id="rngRadius" min="12" max="32" step="2">
      <span class="r-val" id="valRadius">24px</span>
    </div>
    <div style="margin-top:20px;">
      <div class="switch-row">
        <div class="sw-txt"><b>Анимации</b><span>Плавные переходы и эффекты</span></div>
        <label class="switch"><input type="checkbox" id="swMotion"><span class="knob"></span></label>
      </div>
      <div class="switch-row">
        <div class="sw-txt"><b>Живой фон</b><span>Цветные градиенты на заднем плане</span></div>
        <label class="switch"><input type="checkbox" id="swBg" checked><span class="knob"></span></label>
      </div>
      <div class="switch-row">
        <div class="sw-txt"><b>Звуки</b><span>Приятный отклик на действия</span></div>
        <label class="switch"><input type="checkbox" id="swSound" checked><span class="knob"></span></label>
      </div>
    </div>
    <button type="button" class="btn ghost block" id="btnDesignReset" style="margin-top:24px;">
      <svg class="ic"><use href="#i-x"/></svg> Сбросить настройки
    </button>
  </div>
</div>

<div class="ov" id="ovAdmin" role="dialog" aria-label="Панель администратора">
  <div class="admin-panel">
    <div class="admin-head">
      <div>
        <span class="admin-badge"><svg class="ic" style="width:14px;height:14px"><use href="#i-shield"/></svg> ADMIN MODE</span>
        <h2 style="font-size:1.5rem;">Панель управления</h2>
        <p class="d-sub" style="margin-top:8px; margin-bottom:0;">Управление всеми аккаунтами Гуляйки.</p>
      </div>
      <button type="button" class="icon-btn" id="btnAdminClose" aria-label="Закрыть панель"><svg class="ic"><use href="#i-x"/></svg></button>
    </div>
    <div class="admin-stats">
      <div class="a-stat"><b id="aStatUsers">4</b><span>Аккаунтов</span></div>
      <div class="a-stat"><b id="aStatWalks">0</b><span>Прогулок всего</span></div>
      <div class="a-stat"><b id="aStatDone">0%</b><span>Выполнено</span></div>
      <div class="a-stat"><b id="aStatSize">0</b><span>КБ данных</span></div>
    </div>
    <h3 style="margin-bottom:16px; font-size:1.1rem;">Пользователи</h3>
    <div class="admin-users" id="adminUsers"></div>
  </div>
</div>

<div class="ov" id="ovPromo" role="dialog" aria-label="Админ-доступ">
  <div class="modal">
    <h3><svg class="ic" style="color:var(--accent)"><use href="#i-shield"/></svg> Вход для админа</h3>
    <p>Введите служебный промокод для доступа к панели управления всеми аккаунтами.</p>
    <form id="promoForm">
      <input id="promoInput" type="text" placeholder="Промокод" maxlength="20" autocomplete="off" style="text-align:center; font-size:1.1rem; letter-spacing:1px;">
      <div id="promoError" style="color:var(--coral); font-size:0.85rem; font-weight:700; min-height:24px; margin-top:8px; text-align:center;"></div>
      <div class="m-acts">
        <button type="button" class="btn ghost" data-close>Отмена</button>
        <button type="submit" class="btn primary">Открыть панель</button>
      </div>
    </form>
  </div>
</div>

<div class="ov" id="ovPenalty" role="dialog" aria-label="Выписать штраф или предупреждение">
  <div class="modal">
    <h3><svg class="ic" style="color:var(--coral)"><use href="#i-alert"/></svg> <span id="penaltyTitle">Действие</span></h3>
    <p id="penaltyDesc">Введите причину.</p>
    <form id="penaltyForm">
      <label class="f-label" for="penaltyReason">Причина</label>
      <input id="penaltyReason" type="text" placeholder="Например: не убрано за собакой" maxlength="100" required style="margin-bottom:12px;">
      <div id="penaltyAmountWrap" class="hide">
        <label class="f-label" for="penaltyAmount">Сумма штрафа (₽)</label>
        <input id="penaltyAmount" type="number" min="1" placeholder="500" style="margin-bottom:12px;">
      </div>
      <div class="m-acts">
        <button type="button" class="btn ghost" id="btnCancelPenalty">Отмена</button>
        <button type="submit" class="btn primary" id="btnSubmitPenalty">Выписать</button>
      </div>
    </form>
  </div>
</div>

<div class="ov" id="ovConfirm" role="dialog" aria-label="Подтверждение">
  <div class="modal">
    <h3><svg class="ic" style="color:var(--coral)"><use href="#i-alert"/></svg> <span id="cfTitle">Подтвердить</span></h3>
    <p id="cfMsg"></p>
    <div class="m-acts">
      <button type="button" class="btn ghost" id="cfCancel">Отмена</button>
      <button type="button" class="btn danger" id="cfOk">Подтвердить</button>
    </div>
  </div>
</div>

<div id="toasts" aria-live="polite"></div>
<input type="file" id="photoInput" accept="image/*" class="hide" aria-hidden="true">

<script>
(function(){
'use strict';
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=> (crypto.randomUUID?crypto.randomUUID():'id-'+Date.now()+'-'+Math.random().toString(36).slice(2,8));
const pad2=n=>String(n).padStart(2,'0');
const iso=d=>d.getFullYear()+'-'+pad2(d.getMonth()+1)+'-'+pad2(d.getDate());
const addDays=(d,n)=>{const x=new Date(d);x.setDate(x.getDate()+n);return x;};
const dtOf=w=>new Date(w.date+'T'+w.time+':00');
const WD=['Вс','Пн','Вт','Ср','Чт','Пт','Сб'], MO=['янв','фев','мар','апр','мая','июн','июл','авг','сен','окт','ноя','дек'];
function dayLabel(s){const t=iso(new Date());if(s===t)return'Сегодня';if(s===iso(addDays(new Date(),1)))return'Завтра';const d=new Date(s+'T12:00:00');return WD[d.getDay()]+', '+d.getDate()+' '+MO[d.getMonth()];}
function fmtMins(m){const h=Math.floor(m/60),mm=m%60;return h?(h+' ч'+(mm?' '+mm+' м':'')):(mm+' м');}
function relTime(ms){const m=Math.round(ms/60000);if(m<1)return'меньше минуты';if(m<60)return m+' мин';const h=Math.floor(m/60);if(h<24)return h+' ч '+(m%60)+' мин';return Math.floor(h/24)+' дн '+h%24+' ч';}

// ============ NPOINT КОНФИГУРАЦИЯ ============
// ВАЖНО: Замените на ваш ID с сайта npoint.io!
const NPOINT_ID = 'ВСТАВЬТЕ_СЮДА_ID';
const NPOINT_URL = `https://api.npoint.io/${NPOINT_ID}`;

const KEY='gulyalka.v2';
const TYPES={
  walk:{label:'Прогулка',hue:'var(--amber)',icon:'🐾'},
  park:{label:'Парк',hue:'var(--green)',icon:'🌳'},
  play:{label:'Игры',hue:'var(--sky)',icon:'🎾'},
  train:{label:'Тренировка',hue:'var(--violet)',icon:'🎯'}
};
const BREEDS=['Лабрадор','Золотистый ретривер','Немецкая овчарка','Хаски','Корги','Джек-рассел','Бигль','Такса','Шпиц','Чихуахуа','Йорк','Мопс','Французский бульдог','Боксёр','Доберман','Метис'];
const ACCOUNTS=[
 {login:'Makar',pass:'dmdd56',dog:{name:'Рекс',breed:'Немецкая овчарка',av:{fur:'#C98F52',ear:'#8F5B2B',muz:'#EFD3A6',shape:'pointy',patch:true,tongue:false}},
  seed:[[0,'07:30',30,'walk','Утренний круг у дома'],[0,'13:00',20,'play','Мяч на площадке'],[0,'19:30',45,'park','Большой парк, взять воду'],[1,'07:45',30,'walk','Утро вдоль реки'],[1,'20:00',40,'park','Вечерний парк'],[2,'08:00',30,'walk','Круг у дома'],[2,'18:30',60,'train','Команды и выдержка'],[3,'07:30',30,'walk','Утренняя прогулка'],[3,'19:00',45,'park','Парк, взять фонарик'],[4,'08:00',30,'walk','Утро перед работой'],[5,'10:00',90,'park','Длинная прогулка в лесу'],[6,'09:00',45,'play','Игры с мячом']],
  views:[]},
 {login:'Sofa',pass:'mnnk1v9',dog:{name:'Белла',breed:'Корги',av:{fur:'#F4A961',ear:'#D97F2F',muz:'#FFF1DC',shape:'big',patch:false,tongue:true}},
  seed:[[0,'07:45',20,'walk','Утро у подъезда'],[0,'12:30',15,'play','Мячик во дворе'],[0,'18:45',30,'park','Сквер у фонтана'],[1,'08:00',20,'walk','Утренняя прогулка'],[1,'19:15',30,'park','Сквер, взять лакомства'],[2,'08:15',20,'walk','Короткий круг'],[2,'17:30',25,'train','Новые команды'],[3,'08:00',20,'walk','Утро'],[4,'12:00',15,'play','Игры дома и во дворе'],[4,'19:00',30,'park','Вечерний сквер'],[5,'11:00',45,'park','Большая субботняя прогулка'],[6,'10:30',30,'walk','Неспешное утро']],
  views:[]},
 {login:'Vika',pass:'mart98',dog:{name:'Луна',breed:'Хаски',av:{fur:'#A9BFD1',ear:'#71879B',muz:'#F4F8FB',shape:'pointy',patch:true,tongue:false,eye:'#1E2A36'}},
  seed:[[0,'06:50',40,'walk','Пробежка с Луной'],[0,'14:00',20,'play','Апорт на площадке'],[0,'20:00',60,'park','Хаски нужен бег!'],[1,'07:00',40,'walk','Утренняя пробежка'],[1,'20:30',50,'park','Парк у реки'],[2,'07:15',35,'walk','Круг по району'],[2,'18:00',60,'train','Каникросс-тренировка'],[3,'07:00',40,'walk','Пробежка'],[3,'20:00',55,'park','Вечерний забег'],[4,'08:00',35,'walk','Утро'],[5,'09:30',90,'park','Поход в лесопарк'],[6,'10:00',45,'play','Игры и бег']],
  views:[]},
 {login:'Ura',pass:'rem1mart',dog:{name:'Барни',breed:'Лабрадор',av:{fur:'#E9BE6E',ear:'#C2913F',muz:'#F8E3B4',shape:'floppy',patch:false,tongue:true}},
  seed:[[0,'08:15',30,'walk','Утро у дома'],[0,'14:00',25,'play','Апорт у пруда'],[0,'20:15',35,'walk','Вечерний круг'],[1,'08:00',30,'walk','Утренняя прогулка'],[1,'19:45',40,'park','Парк, не забыть поводок'],[2,'08:30',25,'walk','Короткий круг'],[2,'18:15',45,'train','Послушание у площадки'],[3,'08:00',30,'walk','Утро'],[3,'20:00',40,'park','Вечерний парк'],[4,'09:00',30,'walk','Утро выходного'],[5,'10:30',75,'park','Пруд и утки — любимое!'],[6,'11:00',40,'play','Мяч до упаду']],
  views:[]}
];

function makeWalks(acc){const now=Date.now(),today=new Date();
  return acc.seed.map(s=>{const date=iso(addDays(today,s[0]));const w={id:uid(),date,time:s[1],dur:s[2],type:s[3],note:s[4],done:false,doneAt:null};
    if(dtOf(w).getTime()<now){w.done=true;w.doneAt=dtOf(w).getTime();}return w;});}
function freshUser(acc){return{login:acc.login,pass:acc.pass,dog:{name:acc.dog.name,breed:acc.dog.breed,photo:null,av:acc.dog.av},walks:makeWalks(acc),views:[],auto:true,lastLogin:null,hinted:false,fines:[]};}
function defaults(){const users={};ACCOUNTS.forEach(a=>users[a.login]=freshUser(a));
  return{v:2,design:{theme:'light',accent:'amber',radius:24,density:'cozy',motion:!matchMedia('(prefers-reduced-motion: reduce)').matches,bg:true,bgcolor:'default'},sound:true,session:null,users};}

let db;

async function loadFromCloud() {
  if (NPOINT_ID === 'ВСТАВЬТЕ_СЮДА_ID') {
    console.warn('nPoint не настроен, используем localStorage');
    try {
      const raw = localStorage.getItem(KEY);
      db = raw ? JSON.parse(raw) : null;
    } catch(e) { db = null; }
    if (!db || db.v !== 2 || !db.users) db = defaults();
    ACCOUNTS.forEach(a => { if (!db.users[a.login]) db.users[a.login] = freshUser(a); if (db.users[a.login].auto) db.users[a.login].walks = makeWalks(a); });
    return;
  }
  try {
    const response = await fetch(NPOINT_URL);
    const data = await response.json();
    if (data && data.v === 2) {
      db = data;
      ACCOUNTS.forEach(a => {
        if (!db.users[a.login]) db.users[a.login] = freshUser(a);
        if (db.users[a.login].auto) db.users[a.login].walks = makeWalks(a);
      });
    } else {
      db = defaults();
      ACCOUNTS.forEach(a => {
        if (!db.users[a.login]) db.users[a.login] = freshUser(a);
      });
      await save();
    }
  } catch (err) {
    console.error('Ошибка загрузки:', err);
    try {
      const raw = localStorage.getItem(KEY);
      db = raw ? JSON.parse(raw) : defaults();
    } catch(e) { db = defaults(); }
  }
}

async function save() {
  try { localStorage.setItem(KEY, JSON.stringify(db)); } catch(e) {}
  if (NPOINT_ID === 'ВСТАВЬТЕ_СЮДА_ID') return;
  try {
    await fetch(NPOINT_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(db)
    });
  } catch (err) {
    console.error('Ошибка сохранения:', err);
  }
}

setInterval(async () => {
  if (!db || !db.session || NPOINT_ID === 'ed4b9ef78307bfe931f5') return;
  try {
    const response = await fetch(NPOINT_URL);
    const data = await response.json();
    if (data && data.v === 2) {
      const oldSession = db.session;
      db = data;
      db.session = oldSession;
      if ($('#viewApp') && $('#viewApp').classList.contains('on')) {
        renderAll();
      }
    }
  } catch (err) {
    console.error('Ошибка синхронизации:', err);
  }
}, 5000);

const U=()=>db.users[db.session];
const accOf=login=>ACCOUNTS.find(a=>a.login===login);

let DAYS=[];
const ui={day:null,status:'all',sort:'time-asc',q:'',editingId:null,flash:null,admin:false};
const notified=new Set();
function buildDays(){const t=new Date();DAYS=[...Array(7)].map((_,i)=>iso(addDays(t,i)));if(!ui.day||!DAYS.includes(ui.day))ui.day=DAYS[0];}

function applyDesign(){const d=db.design;
  document.body.dataset.theme=d.theme;document.body.dataset.accent=d.accent;document.body.dataset.bgcolor=d.bgcolor;
  document.body.classList.toggle('no-motion',!d.motion);document.body.classList.toggle('no-bg',!d.bg);
  document.documentElement.style.setProperty('--r',d.radius+'px');
  $('#metaTheme').content=d.theme==='dark'?'#12100E':'#F8F4F0';
  $('#icToDark').classList.toggle('hide',d.theme==='dark');$('#icToLight').classList.toggle('hide',d.theme!=='dark');
  $('#icVol').classList.toggle('hide',!db.sound);$('#icMute').classList.toggle('hide',db.sound);
  syncDesignPanel();}
function syncDesignPanel(){const d=db.design;
  $$('#segTheme [data-set-theme]').forEach(b=>b.classList.toggle('on',b.dataset.setTheme===d.theme));
  $$('#segBgColor [data-set-bg]').forEach(b=>b.classList.toggle('on',b.dataset.setBg===d.bgcolor));
  $$('#swatches .swatch').forEach(b=>b.classList.toggle('on',b.dataset.accent===d.accent));
  $('#rngRadius').value=d.radius;$('#valRadius').textContent=d.radius+'px';
  $('#swMotion').checked=d.motion;$('#swBg').checked=d.bg;$('#swSound').checked=db.sound;}

let AC=null;
function initAudio(){if(!AC){try{AC=new (window.AudioContext||window.webkitAudioContext)();}catch(e){}}if(AC&&AC.state==='suspended')AC.resume();}
document.addEventListener('pointerdown',initAudio,{once:true});
function tone(f,t0,dur,type,vol,slide){if(!AC)return;const o=AC.createOscillator(),g=AC.createGain(),t=AC.currentTime+t0;
  o.type=type;o.frequency.setValueAtTime(f,t);if(slide)o.frequency.linearRampToValueAtTime(slide,t+dur);
  g.gain.setValueAtTime(0.0001,t);g.gain.linearRampToValueAtTime(0.13*vol,t+0.012);g.gain.exponentialRampToValueAtTime(0.0001,t+dur);
  o.connect(g).connect(AC.destination);o.start(t);o.stop(t+dur+0.05);}
function play(kind){if(!db.sound||!AC)return;
  if(kind==='pop')tone(520,0,.12,'triangle',.9,700);
  else if(kind==='ok'){tone(660,0,.1,'sine',.9);tone(880,.09,.14,'sine',.9);}
  else if(kind==='del')tone(300,0,.15,'sawtooth',.45,170);
  else if(kind==='err'){tone(190,0,.11,'square',.4);tone(150,.12,.14,'square',.4);}
  else if(kind==='bell'){tone(880,0,.4,'sine',.7);tone(1320,0,.3,'sine',.25);}}

function dogInner(av){const eye=av.eye||'#2A2014';let ears='';
  if(av.shape==='floppy')ears=`<rect x="18" y="36" width="18" height="40" rx="9" fill="${av.ear}" transform="rotate(14 27 40)"/><rect x="84" y="36" width="18" height="40" rx="9" fill="${av.ear}" transform="rotate(-14 93 40)"/>`;
  else if(av.shape==='big')ears=`<path d="M20 50L30 6L56 38Z" fill="${av.ear}"/><path d="M100 50L90 6L64 38Z" fill="${av.ear}"/><path d="M28 42L33 18L46 34Z" fill="${av.muz}" opacity=".55"/><path d="M92 42L87 18L74 34Z" fill="${av.muz}" opacity=".55"/>`;
  else ears=`<path d="M26 46L36 10L54 40Z" fill="${av.ear}"/><path d="M94 46L84 10L66 40Z" fill="${av.ear}"/><path d="M33 40L38 20L47 36Z" fill="${av.muz}" opacity=".55"/><path d="M87 40L82 20L73 36Z" fill="${av.muz}" opacity=".55"/>`;
  return ears+`<circle cx="60" cy="66" r="33" fill="${av.fur}"/>`+
    (av.patch?`<circle cx="46" cy="60" r="12" fill="${av.ear}" opacity=".9"/>`:'')+
    `<ellipse cx="60" cy="80" rx="17" ry="13" fill="${av.muz}"/><circle cx="38" cy="74" r="4" fill="#FF9D9D" opacity=".38"/><circle cx="82" cy="74" r="4" fill="#FF9D9D" opacity=".38"/><circle cx="46" cy="61" r="4.2" fill="${eye}"/><circle cx="74" cy="61" r="4.2" fill="${eye}"/><circle cx="47.4" cy="59.6" r="1.4" fill="#fff"/><circle cx="75.4" cy="59.6" r="1.4" fill="#fff"/><ellipse cx="60" cy="75" rx="6.2" ry="4.6" fill="#241A12"/><path d="M60 79Q60 86 52.5 87M60 79Q60 86 67.5 87" stroke="${eye}" stroke-width="2.4" fill="none" stroke-linecap="round"/>`+
    (av.tongue?`<rect x="55" y="86" width="10" height="9" rx="5" fill="#FF7B9C"/>`:'');}
const dogSVG=av=>`<svg viewBox="0 0 120 120" aria-hidden="true">${dogInner(av)}</svg>`;
function sceneSVG(av){return`<svg viewBox="0 0 600 240" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
  <defs><linearGradient id="hsky" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="var(--sky)" stop-opacity=".4"/><stop offset="1" stop-color="var(--accent)" stop-opacity=".2"/></linearGradient></defs>
  <rect width="600" height="240" fill="url(#hsky)"/><circle cx="500" cy="52" r="38" fill="var(--amber)" opacity=".26"/><circle cx="500" cy="52" r="24" fill="var(--amber)"/>
  <g opacity=".6" fill="#fff"><ellipse cx="130" cy="46" rx="40" ry="13"/><ellipse cx="158" cy="37" rx="25" ry="11"/></g>
  <ellipse cx="130" cy="256" rx="290" ry="86" fill="#2E9E57"/><ellipse cx="470" cy="266" rx="320" ry="100" fill="var(--green)"/>
  <g transform="translate(340,52) scale(1.45)">${dogInner(av)}</g>
  <circle cx="306" cy="200" r="11" fill="var(--sky)"/><path d="M296 197q10 -7 20 1" stroke="#fff" stroke-width="2.2" fill="none" opacity=".8"/></svg>`;}

function statusOf(w){if(w.done)return'done';return dtOf(w).getTime()<Date.now()?'missed':'active';}
function nextWalk(){const now=Date.now();let best=null;
  for(const w of U().walks){if(w.done)continue;const t=dtOf(w).getTime();if(t>now&&(!best||t<best.t))best={w,t};}return best;}

function renderHero(){const u=U(),d=u.dog;
  $('#dogName').textContent=d.name;$('#dogBreed').textContent=d.breed;
  const has=!!d.photo;
  $('#heroPhoto').classList.toggle('hide',!has);$('#heroScene').classList.toggle('hide',has);
  if(has)$('#heroPhoto').src=d.photo;else $('#heroScene').innerHTML=sceneSVG(d.av);
  $('#heroAvatar').innerHTML=has?`<img src="${d.photo}" alt="${esc(d.name)}">`:dogSVG(d.av);
  const today=DAYS[0],tw=u.walks.filter(w=>w.date===today),dn=tw.filter(w=>w.done).length;
  const pct=tw.length?Math.round(dn/tw.length*100):0;
  $('#ringFg').style.strokeDashoffset=163.4*(1-pct/100);$('#ringPct').textContent=tw.length?pct+'%':'—';}

function updateNext(){const b=nextWalk(),tEl=$('#nextWalkTime'),iEl=$('#nextWalkIn');
  if(b){tEl.textContent=b.w.time;const dl=dayLabel(b.w.date);
    iEl.textContent='через '+relTime(b.t-Date.now())+' · '+(dl==='Сегодня'?'':dl+' · ')+TYPES[b.w.type].label;}
  else{const tw=U().walks.filter(w=>w.date===DAYS[0]);
    if(tw.length&&tw.every(w=>w.done)){tEl.textContent='🎉';iEl.textContent='На сегодня всё готово!';}
    else{tEl.textContent='—';iEl.textContent='Запланируй прогулку ниже';}}}

function renderStats(){const u=U(),today=DAYS[0];
  const tw=u.walks.filter(w=>w.date===today);
  $('#statToday').textContent=tw.filter(w=>w.done).length+'/'+tw.length;
  const wk=u.walks.filter(w=>DAYS.includes(w.date));
  $('#statWeek').textContent=wk.length;
  $('#statMins').textContent=fmtMins(wk.reduce((s,w)=>s+w.dur,0));}

function renderDays(){const u=U();
  $('#dayStrip').innerHTML=DAYS.map((d,i)=>{const date=new Date(d+'T12:00:00'),n=u.walks.filter(w=>w.date===d).length;
    const w=i===0?'Сег':i===1?'Зав':WD[date.getDay()];
    return`<button type="button" class="day-btn${d===ui.day?' on':''}" data-day="${d}"><span class="d-w">${w}</span><span class="d-n">${date.getDate()}</span><span class="d-c">${n?n+' 🐾':''}</span></button>`;}).join('');}

function filtered(){const u=U();let list=u.walks.filter(w=>w.date===ui.day);
  const counts={all:list.length,active:0,done:0,missed:0};
  list.forEach(w=>counts[statusOf(w)]++);
  $$('#filterRow .cnt').forEach(el=>el.textContent=counts[el.dataset.cnt]);
  if(ui.status!=='all')list=list.filter(w=>statusOf(w)===ui.status);
  if(ui.q){const q=ui.q.toLowerCase();list=list.filter(w=>(w.note||'').toLowerCase().includes(q)||TYPES[w.type].label.toLowerCase().includes(q)||w.time.includes(q));}
  list=[...list];
  if(ui.sort==='time-asc')list.sort((a,b)=>a.time.localeCompare(b.time));
  else if(ui.sort==='time-desc')list.sort((a,b)=>b.time.localeCompare(a.time));
  else list.sort((a,b)=>b.dur-a.dur||a.time.localeCompare(b.time));
  return list;}

function renderList(){const list=filtered(),box=$('#walkList'),nb=nextWalk();
  if(!list.length){const anyDay=U().walks.some(w=>w.date===ui.day);
    box.innerHTML=`<div class="empty"><span class="e-paw"><svg class="ic fill"><use href="#i-paw"/></svg></span><b>${anyDay?'Ничего не найдено':'В этот день прогулок нет'}</b><p>${anyDay?'Попробуй сбросить фильтры.':'Самое время запланировать первую прогулку!'}</p><button type="button" class="btn ghost small" data-empty="${anyDay?'reset':'add'}">${anyDay?'Сбросить фильтры':'Запланировать прогулку'}</button></div>`;
  }else{
    box.innerHTML=list.map(w=>{const st=statusOf(w),t=TYPES[w.type],isNext=nb&&nb.w.id===w.id;
      return`<div class="walk ${st}${isNext?' next':''}${ui.flash===w.id?' flash':''}" data-id="${w.id}">
        <button type="button" class="done-btn${w.done?' is-done':''}" data-act="done" aria-label="${w.done?'Снять отметку':'Отметить выполненной'}"><svg class="ic"><use href="#i-check"/></svg></button>
        <div class="w-main">
          <div class="w-time"><b>${w.time}</b><span>${w.dur} мин</span></div>
          <span class="w-type" style="--tc:${t.hue}"><i></i>${t.icon} ${t.label}</span>
          <p class="w-note">${esc(w.note)||t.label}</p>
        </div>
        <div class="w-acts">
          <button type="button" class="icon-btn mini" data-act="edit" aria-label="Редактировать"><svg class="ic"><use href="#i-edit"/></svg></button>
          <button type="button" class="icon-btn mini" data-act="del" aria-label="Удалить" style="color:var(--coral)"><svg class="ic"><use href="#i-trash"/></svg></button>
        </div>
      </div>`;}).join('');}
  ui.flash=null;}

function renderSchedule(){renderDays();renderList();}
function renderAll(){renderHero();renderStats();renderSchedule();updateNext();}
function renderTypeChips(box,val){box.dataset.value=val;
  box.innerHTML=Object.keys(TYPES).map(k=>`<button type="button" class="type-chip${k===val?' on':''}" data-type="${k}" style="--tc:${TYPES[k].hue}"><i></i>${TYPES[k].icon} ${TYPES[k].label}</button>`).join('');}
function defaultTime(){if(ui.day!==DAYS[0])return'09:00';const n=new Date();n.setMinutes(n.getMinutes()+30);
  const m=n.getMinutes()<30?30:60;n.setMinutes(m,0,0);if(n.getDate()!==new Date().getDate())return'23:30';return pad2(n.getHours())+':'+pad2(n.getMinutes());}

function toast(msg,kind='info',action){const box=$('#toasts');
  while(box.children.length>=3)box.firstChild.remove();
  const ic=kind==='ok'?'i-check':kind==='err'?'i-x':kind==='warn'?'i-alert':'i-paw';
  const el=document.createElement('div');el.className='toast t-'+kind;
  el.innerHTML=`<svg class="ic${kind==='info'?' fill':''}"><use href="#${ic}"/></svg><span class="t-msg">${esc(msg)}</span>`;
  if(action){const b=document.createElement('button');b.type='button';b.className='t-act';b.textContent=action.label;
    b.onclick=()=>{action.fn();kill();};el.appendChild(b);}
  box.appendChild(el);
  const kill=()=>{el.classList.add('out');setTimeout(()=>el.remove(),240);};
  setTimeout(kill,action?5200:3600);}

let cfResolve=null;
function confirmDlg(title,msg,ok='Да, сделать'){return new Promise(res=>{
  if(cfResolve){cfResolve(false);cfResolve=null;}
  $('#cfTitle').textContent=title;$('#cfMsg').textContent=msg;$('#cfOk').textContent=ok;
  cfResolve=res;openOv('ovConfirm');});}
function settleConfirm(v){if(cfResolve){const r=cfResolve;cfResolve=null;r(v);}closeOv('ovConfirm');}

function openOv(id){$('#'+id).classList.add('on');document.body.classList.add('lock');
  const f=$('#'+id).querySelector('input:not([type=file]):not([type=checkbox]),select');if(f)setTimeout(()=>f.focus(),80);}
function closeOv(id){$('#'+id).classList.remove('on');
  if(!$$('.ov.on').length)document.body.classList.remove('lock');
  if(id==='ovAdmin')ui.admin=false;}
$$('.ov').forEach(ov=>ov.addEventListener('click',e=>{
  if(e.target===ov){if(ov.id==='ovConfirm')settleConfirm(false);else closeOv(ov.id);}
  const c=e.target.closest('[data-close]');if(c){if(ov.id==='ovConfirm')settleConfirm(false);else closeOv(ov.id);}}));
document.addEventListener('keydown',e=>{if(e.key!=='Escape')return;
  if($('#ovConfirm').classList.contains('on'))settleConfirm(false);
  else if($('#ovPromo').classList.contains('on'))closeOv('ovPromo');
  else if($('#ovPenalty').classList.contains('on'))closeOv('ovPenalty');
  else{const dr=['ovProfile','ovWalk','ovDesign'].find(id=>$('#'+id).classList.contains('on'));
    if(dr)closeOv(dr);else if($('#ovAdmin').classList.contains('on'))closeOv('ovAdmin');}});

document.addEventListener('click', () => {
  if ("Notification" in window && Notification.permission === "default") {
    Notification.requestPermission();
  }
}, { once: true });

function checkUnseenFines() {
  const u = U();
  if (!u || !u.fines) return;
  const unseen = u.fines.filter(f => !f.seen);
  if (unseen.length > 0) {
    unseen.forEach(f => {
      f.seen = true;
      play('err');
      if (f.type === 'fine') {
        toast(`⚠️ Вам выписан штраф: ${f.reason} (${f.amount}₽)`, 'warn');
      } else {
        toast(`⚠️ Предупреждение от админа: ${f.reason}`, 'warn');
      }
    });
    save();
    if ($('#ovProfile').classList.contains('on')) {
      openProfile();
    }
  }
}

function showApp(){buildDays();ui.status='all';ui.sort='time-asc';ui.q='';
  $('#viewLogin').classList.remove('on');$('#viewApp').classList.add('on');
  $('#userName').textContent=db.session;$('#userInitial').textContent=db.session[0].toUpperCase();
  $('#addTime').value=defaultTime();renderTypeChips($('#addTypes'),'walk');
  renderAll();window.scrollTo(0,0);
  const u=U();if(u.auto&&!u.hinted){u.hinted=true;save();
    setTimeout(()=>toast('Настрой имя, породу и фото питомца 🐾','info',{label:'Открыть профиль',fn:openProfile}),600);}
  checkUnseenFines();}
function showLogin(){$('#viewApp').classList.remove('on');$('#viewLogin').classList.add('on');
  $('#loginPass').value='';$('#loginError').textContent='';window.scrollTo(0,0);}

$('#loginForm').addEventListener('submit',e=>{e.preventDefault();
  const l=$('#loginUser').value.trim(),p=$('#loginPass').value;
  const acc=ACCOUNTS.find(a=>a.login.toLowerCase()===l.toLowerCase()&&a.pass===p);
  if(!acc){$('#loginError').textContent='Неверный логин или пароль';play('err');return;}
  db.session=acc.login;db.users[acc.login].lastLogin=new Date().toISOString();save();play('ok');showApp();});
$('#btnEye').addEventListener('click',()=>{const i=$('#loginPass');const show=i.type==='password';i.type=show?'text':'password';
  $('#btnEye').innerHTML=`<svg class="ic"><use href="#${show?'i-moon':'i-sun'}"/></svg>`;i.focus();});
$('#btnLogout').addEventListener('click',()=>{db.session=null;save();play('del');showLogin();toast('Вы вышли из аккаунта','info');});

function renderAccChips(){$('#accChips').innerHTML=ACCOUNTS.map(a=>
  `<button type="button" class="acc-chip" data-login="${a.login}"><span class="mini-av">${dogSVG(a.dog.av)}</span>${a.login}</button>`).join('');}
$('#accChips').addEventListener('click',e=>{const b=e.target.closest('[data-login]');if(!b)return;
  $('#loginUser').value=b.dataset.login;$('#loginError').textContent='';$('#loginPass').focus();play('pop');});

function askPromo(){$('#promoInput').value='';$('#promoError').textContent='';openOv('ovPromo');}
$('#btnPromoLogin').addEventListener('click',askPromo);
$('#btnAdmin').addEventListener('click',askPromo);
$('#promoForm').addEventListener('submit',e=>{e.preventDefault();
  if($('#promoInput').value.trim()==='remmart'){closeOv('ovPromo');ui.admin=true;renderAdmin();openOv('ovAdmin');play('ok');toast('Режим администратора активирован','ok');}
  else{$('#promoError').textContent='Неверный промокод';play('err');}});
$('#btnAdminClose').addEventListener('click',()=>closeOv('ovAdmin'));

let currentPenaltyTarget = { login: '', type: '' };

function openPenaltyModal(login, type) {
  currentPenaltyTarget = { login, type };
  const isFine = type === 'fine';
  $('#penaltyTitle').textContent = isFine ? 'Выписать штраф' : 'Выписать предупреждение';
  $('#penaltyDesc').textContent = isFine 
    ? `Укажите причину и сумму штрафа для пользователя ${login}.` 
    : `Укажите причину предупреждения для пользователя ${login}.`;
  $('#penaltyReason').value = '';
  $('#penaltyAmount').value = '';
  if (isFine) {
    $('#penaltyAmountWrap').classList.remove('hide');
    $('#penaltyAmount').required = true;
  } else {
    $('#penaltyAmountWrap').classList.add('hide');
    $('#penaltyAmount').required = false;
  }
  openOv('ovPenalty');
  setTimeout(() => $('#penaltyReason').focus(), 80);
}
window.openPenaltyModal = openPenaltyModal;

$('#penaltyForm').addEventListener('submit', e => {
  e.preventDefault();
  const reason = $('#penaltyReason').value.trim();
  if (!reason) { toast('Укажите причину', 'err'); return; }
  const { login, type } = currentPenaltyTarget;
  let amount = 0;
  if (type === 'fine') {
    amount = parseInt($('#penaltyAmount').value, 10);
    if (!amount || amount <= 0) { toast('Укажите корректную сумму штрафа', 'err'); return; }
  }
  const penalty = { id: uid(), date: new Date().toISOString(), type: type, reason: reason, amount: amount, seen: false };
  if (!db.users[login].fines) db.users[login].fines = [];
  db.users[login].fines.push(penalty);
  save(); renderAdmin(); closeOv('ovPenalty');
  play(type === 'fine' ? 'del' : 'bell');
  toast(type === 'fine' ? `Штраф ${amount}₽ выписан: ${reason}` : `Предупреждение отправлено: ${reason}`, 'ok');
});

$('#btnCancelPenalty').addEventListener('click', () => closeOv('ovPenalty'));

function renderAdmin(){const us=Object.values(db.users);
  const all=us.flatMap(u=>u.walks),done=all.filter(w=>w.done).length;
  $('#aStatUsers').textContent=us.length;$('#aStatWalks').textContent=all.length;
  $('#aStatDone').textContent=all.length?Math.round(done/all.length*100)+'%':'0%';
  $('#aStatSize').textContent=(new Blob([JSON.stringify(db)]).size/1024).toFixed(1);
  $('#adminUsers').innerHTML=us.map(u=>{const dn=u.walks.filter(w=>w.done).length;
    const last=u.lastLogin?new Date(u.lastLogin).toLocaleString('ru-RU',{day:'numeric',month:'short',hour:'2-digit',minute:'2-digit'}):'ещё не входил';
    let finesHtml = '';
    if(u.fines && u.fines.length){
        let total = u.fines.filter(f=>f.type==='fine').reduce((s,f)=>s+f.amount,0);
        finesHtml = `<div class="penalty-box">
            <div class="penalty-total">Штрафы: ${total} ₽</div>
            ${u.fines.slice(-3).map(f=>`<div class="penalty-row"><span>${f.type==='fine'?'💸':'⚠️'} ${esc(f.reason)}</span><span>${new Date(f.date).toLocaleDateString()}</span></div>`).join('')}
        </div>`;
    }
    return`<div class="a-user">
      <div class="au-top"><span class="au-av">${u.dog.photo?`<img src="${u.dog.photo}" alt="">`:dogSVG(u.dog.av)}</span><div><b>${esc(u.login)}</b><span>Вход: ${last}</span></div></div>
      <div style="font-size:0.95rem;font-weight:600;">🐶 <span style="color:var(--deep)">${esc(u.dog.name)}</span> · ${esc(u.dog.breed)}</div>
      <div class="au-counts"><i>${u.walks.length} прогулок</i><i style="background:var(--green);color:white;border-color:var(--green)">${dn} выполнено</i></div>
      ${finesHtml}
      <div class="au-acts">
        <button type="button" class="btn small danger-ghost" onclick="openPenaltyModal('${u.login}','fine')"><svg class="ic" style="width:14px;height:14px"><use href="#i-money"/></svg>Штраф</button>
        <button type="button" class="btn small ghost" onclick="openPenaltyModal('${u.login}','warning')"><svg class="ic" style="width:14px;height:14px"><use href="#i-alert"/></svg>Предупредить</button>
        <button type="button" class="btn small primary" style="margin-left:auto" data-act="enter" data-login="${u.login}">Войти</button>
      </div>
    </div>`;}).join('');}

$('#adminUsers').addEventListener('click',async e=>{const b=e.target.closest('[data-act]');if(!b)return;
  const login=b.dataset.login;
  db.session=login;db.users[login].lastLogin=new Date().toISOString();save();
  closeOv('ovAdmin');showApp();play('ok');toast('Вы вошли как '+login,'ok');});

function fillBreedSelect(sel){sel.innerHTML=BREEDS.map(b=>`<option value="${esc(b)}">${esc(b)}</option>`).join('')+'<option value="__custom">✏️ Другая…</option>';}
function openProfile(){const d=U().dog;
  $('#pfName').value=d.name;fillBreedSelect($('#pfBreed'));
  if(BREEDS.includes(d.breed)){$('#pfBreed').value=d.breed;$('#pfCustomWrap').classList.add('hide');}
  else{$('#pfBreed').value='__custom';$('#pfCustomWrap').classList.remove('hide');$('#pfCustomBreed').value=d.breed;}
  syncPhotoPreview();
  const fines = U().fines || [];
  const pBlock = $('#penaltiesBlock');
  if(fines.length){
      pBlock.classList.remove('hide');
      $('#penaltiesList').innerHTML = fines.map(f => 
        `<div style="margin-bottom:6px;display:flex;justify-content:space-between;border-bottom:1px dashed var(--line);padding-bottom:4px">
           <span>${f.type==='fine'?'💸 Штраф':'⚠️ Предупреждение'}: ${esc(f.reason)}</span>
           <span style="color:var(--dim);font-size:0.8rem">${new Date(f.date).toLocaleDateString()}</span>
         </div>`
      ).join('');
      const total = fines.filter(f=>f.type==='fine').reduce((s,f)=>s+f.amount,0);
      $('#totalFine').textContent = `Итого к оплате: ${total} ₽`;
  } else { pBlock.classList.add('hide'); }
  openOv('ovProfile');}

function syncPhotoPreview(){const d=U().dog,has=!!d.photo;
  $('#pfPreview').classList.toggle('hide',!has);$('#pfPreviewSvg').classList.toggle('hide',has);
  if(has)$('#pfPreview').src=d.photo;else $('#pfPreviewSvg').innerHTML=dogSVG(d.av);
  $('#btnPfRemove').classList.toggle('hide',!has);}

$('#heroAvatar').addEventListener('click',openProfile);
$('#heroPhotoZone').addEventListener('click',()=>$('photoInput').click());
$('#pfBreed').addEventListener('change',()=>$('#pfCustomWrap').classList.toggle('hide',$('#pfBreed').value!=='__custom'));
$('#profileForm').addEventListener('submit',e=>{e.preventDefault();
  const name=$('#pfName').value.trim();if(!name){toast('Впиши имя собаки','err');return;}
  let breed=$('#pfBreed').value;if(breed==='__custom')breed=$('#pfCustomBreed').value.trim()||'Метис';
  const u=U();u.dog.name=name;u.dog.breed=breed;u.auto=false;save();closeOv('ovProfile');renderHero();play('pop');toast('Профиль обновлён 🐶','ok');});
$('#btnPfRemove').addEventListener('click',()=>{U().dog.photo=null;U().auto=false;save();renderHero();syncPhotoPreview();play('del');toast('Фото убрано','info');});
$('#photoInput').addEventListener('change',e=>{const file=e.target.files[0];e.target.value='';if(!file)return;
  if(!file.type.startsWith('image/')){toast('Это не изображение','err');return;}
  const rd=new FileReader();
  rd.onload=()=>{const img=new Image();
    img.onload=()=>{try{const max=800,k=Math.min(1,max/Math.max(img.width,img.height));
      const cv=document.createElement('canvas');cv.width=Math.round(img.width*k);cv.height=Math.round(img.height*k);
      const cx=cv.getContext('2d');cx.fillStyle='#fff';cx.fillRect(0,0,cv.width,cv.height);cx.drawImage(img,0,0,cv.width,cv.height);
      U().dog.photo=cv.toDataURL('image/jpeg',.8);U().auto=false;save();renderHero();
      if($('#ovProfile').classList.contains('on'))syncPhotoPreview();
      play('ok');toast('Фото обновлено 📸','ok');}catch(err){toast('Ошибка обработки','err');}};
    img.src=rd.result;};rd.readAsDataURL(file);});

function touch(){U().auto=false;save();}
function setDay(d){ui.day=d;$('#addTime').value=defaultTime();renderSchedule();}
$('#dayStrip').addEventListener('click',e=>{const b=e.target.closest('[data-day]');if(b){setDay(b.dataset.day);play('pop');}});
$('#searchInput').addEventListener('input',e=>{ui.q=e.target.value;renderList();});
$('#btnClearSearch').addEventListener('click',()=>{ui.q='';renderList();$('#searchInput').focus();});
$('#sortSelect').addEventListener('change',e=>{ui.sort=e.target.value;renderList();});
$('#filterRow').addEventListener('click',e=>{const c=e.target.closest('[data-status]');if(!c)return;
  ui.status=c.dataset.status;renderList();play('pop');});
$$('.type-chips').forEach(box=>box.addEventListener('click',e=>{const b=e.target.closest('[data-type]');if(!b)return;
  renderTypeChips(box,b.dataset.type);play('pop');}));

$('#addForm').addEventListener('submit',e=>{e.preventDefault();
  const time=$('#addTime').value;if(!time){toast('Укажи время','err');return;}
  const w={id:uid(),date:ui.day,time,dur:parseInt($('#addDur').value,10),type:$('#addTypes').dataset.value,note:$('#addNote').value.trim(),done:false,doneAt:null};
  U().walks.push(w);touch();ui.flash=w.id;$('#addNote').value='';$('#addTime').value=defaultTime();
  renderAll();play('pop');toast('Прогулка добавлена','ok');});

function findWalk(id){return U().walks.find(w=>w.id===id);}
function undoRestore(items){const u=U();items.forEach(w=>{if(!u.walks.some(x=>x.id===w.id))u.walks.push(w);});
  touch();renderAll();toast('Восстановлено','ok');play('ok');}
function deleteWalks(ids){const u=U();const removed=u.walks.filter(w=>ids.includes(w.id));
  u.walks=u.walks.filter(w=>!ids.includes(w.id));touch();renderAll();play('del');
  toast('Прогулка удалена','warn',{label:'Отменить',fn:()=>undoRestore(removed)});}

$('#walkList').addEventListener('click',e=>{
  const empty=e.target.closest('[data-empty]');
  if(empty){if(empty.dataset.empty==='reset'){ui.q='';ui.status='all';ui.sort='time-asc';renderSchedule();}
    else $('#addTime').focus();return;}
  const row=e.target.closest('.walk');if(!row)return;const id=row.dataset.id;
  const actBtn=e.target.closest('[data-act]');const act=actBtn?actBtn.dataset.act:null;
  if(act==='done'){const w=findWalk(id);if(!w)return;
    w.done=!w.done;w.doneAt=w.done?Date.now():null;touch();
    if(w.done)play('ok');else play('pop');
    renderAll();}
  else if(act==='edit'){openWalkEdit(id);}
  else if(act==='del'){deleteWalks([id]);}});

function openWalkEdit(id){const w=findWalk(id);if(!w)return;ui.editingId=id;
  $('#wfDate').innerHTML=DAYS.map(d=>`<option value="${d}"${d===w.date?' selected':''}>${dayLabel(d)}</option>`).join('');
  $('#wfTime').value=w.time;$('#wfDur').value=String(w.dur);$('#wfNote').value=w.note;
  renderTypeChips($('#wfTypes'),w.type);openOv('ovWalk');}
$('#walkForm').addEventListener('submit',e=>{e.preventDefault();const w=findWalk(ui.editingId);if(!w){closeOv('ovWalk');return;}
  const time=$('#wfTime').value;if(!time){toast('Укажи время','err');return;}
  w.date=$('#wfDate').value;w.time=time;w.dur=parseInt($('#wfDur').value,10);w.type=$('#wfTypes').dataset.value;w.note=$('#wfNote').value.trim();
  touch();ui.flash=w.id;closeOv('ovWalk');renderAll();play('pop');toast('Прогулка обновлена','ok');});
$('#wfDelete').addEventListener('click',()=>{const id=ui.editingId;closeOv('ovWalk');deleteWalks([id]);});

$('#btnDesign').addEventListener('click',()=>{syncDesignPanel();openOv('ovDesign');});
$('#btnTheme').addEventListener('click',()=>{db.design.theme=db.design.theme==='light'?'dark':'light';save();applyDesign();play('pop');});
$('#btnSound').addEventListener('click',()=>{db.sound=!db.sound;save();applyDesign();if(db.sound)play('ok');});
$('#segTheme').addEventListener('click',e=>{const b=e.target.closest('[data-set-theme]');if(!b)return;
  db.design.theme=b.dataset.setTheme;save();applyDesign();play('pop');});
$('#segBgColor').addEventListener('click',e=>{const b=e.target.closest('[data-set-bg]');if(!b)return;
  db.design.bgcolor=b.dataset.setBg;save();applyDesign();play('pop');});
$('#swatches').addEventListener('click',e=>{const b=e.target.closest('[data-accent]');if(!b)return;
  db.design.accent=b.dataset.accent;save();applyDesign();play('pop');});
$('#rngRadius').addEventListener('input',e=>{db.design.radius=+e.target.value;save();applyDesign();});
$('#swMotion').addEventListener('change',e=>{db.design.motion=e.target.checked;save();applyDesign();});
$('#swBg').addEventListener('change',e=>{db.design.bg=e.target.checked;save();applyDesign();});
$('#swSound').addEventListener('change',e=>{db.sound=e.target.checked;save();applyDesign();if(db.sound)play('ok');});
$('#btnDesignReset').addEventListener('click',()=>{db.design=defaults().design;db.sound=true;save();applyDesign();play('pop');toast('Настройки сброшены','ok');});

$('#cfOk').addEventListener('click',()=>settleConfirm(true));
$('#cfCancel').addEventListener('click',()=>settleConfirm(false));

let lastMin=new Date().getMinutes();
setInterval(()=>{
  if(!db.session || !$('#viewApp').classList.contains('on')) return;
  updateNext();
  const now=new Date();
  if(iso(now)!==DAYS[0]){buildDays();if(U().auto)U().walks=makeWalks(accOf(db.session));renderAll();}
  if(now.getMinutes()!==lastMin){
    lastMin=now.getMinutes();
    renderList();
    renderStats();
    checkUnseenFines();
  }
  const t=Date.now();
  for(const w of U().walks){
    if(w.done||w.date!==DAYS[0]||notified.has(w.id))continue;
    const d=t-dtOf(w).getTime();
    if(d>=0&&d<90000){
      notified.add(w.id);
      play('bell');
      const msg = '🐾 ' + U().dog.name + ' ждёт на прогулку! «' + (w.note || TYPES[w.type].label) + '»';
      toast(msg, 'info');
      if ("Notification" in window && Notification.permission === "granted") {
        new Notification("Гуляйка: Пора на прогулку! 🐾", {
          body: U().dog.name + ' ждёт: ' + (w.note || TYPES[w.type].label),
          icon: "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🐾</text></svg>"
        });
      }
    }
  }
},1000);

(async function() {
  await loadFromCloud();
  db.design=Object.assign(defaults().design,db.design||{});
  if(!db.design.bgcolor) db.design.bgcolor='default';
  renderAccChips();
  applyDesign();
  if (db.session && db.users[db.session]) showApp();
  else showLogin();
})();
})();
</script>
</body>
</html>
