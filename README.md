# Ex09 Event Registration Web Application
# Date:
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TechSpark 2026 Neon App Showcase</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0b0620; --card:#17103a; --line:rgba(150,110,255,.28);
    --pink:#e040fb; --violet:#7c3aed; --text:#fff; --muted:#b9b0d9;
    --grad:linear-gradient(90deg,#7c3aed,#e040fb);
  }
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:Inter,system-ui,sans-serif;background:#f5f5f5;color:var(--text);padding:24px}
  h6.title{color:#999;font-weight:500;font-size:14px;margin-bottom:12px}
  .board{display:flex;gap:16px;flex-wrap:wrap;padding:16px;background:#b9a8ff;border-radius:4px;justify-content:center}
  .phone{width:280px;height:440px;background:radial-gradient(120% 80% at 50% 0%,#2a1366 0%,var(--bg) 60%);
    border-radius:18px;position:relative;overflow:hidden;display:flex;flex-direction:column;padding:14px;border:1px solid var(--line)}
  .bar{display:flex;align-items:center;justify-content:space-between;font-weight:600;font-size:13px;margin-bottom:10px}
  .bar span:first-child,.bar span:last-child{width:24px;font-size:16px}
  .bar span:last-child{text-align:right}
  .btn{display:flex;align-items:center;justify-content:center;gap:6px;background:var(--grad);color:#fff;border:0;
    border-radius:999px;font:700 12px Inter;padding:11px 18px;cursor:pointer;box-shadow:0 0 18px rgba(224,64,251,.45)}
  .btn.full{width:100%}
  .btn.sm{padding:8px 16px;width:max-content}

  /* bottom nav */
  .nav{position:absolute;left:10px;right:10px;bottom:10px;display:flex;justify-content:space-around;
    background:rgba(25,15,60,.92);border:1px solid var(--line);border-radius:16px;padding:8px 4px;font-size:9px;color:var(--muted)}
  .nav div{display:flex;flex-direction:column;align-items:center;gap:2px}
  .nav i{font-style:normal;font-size:15px}
  .nav .on{color:var(--pink)}

  /* screen 1: home */
  .logo{display:flex;align-items:center;gap:8px;font-weight:800;font-size:14px;line-height:1}
  .logo b{font-size:17px;display:block}
  .logo i{font-size:26px;font-style:normal;color:var(--pink)}
  .home-top{display:flex;justify-content:space-between;align-items:center}
  .menu{width:30px;height:30px;border-radius:50%;background:rgba(255,255,255,.1);display:grid;place-items:center}
  .hero{margin-top:34px}
  .hero h1{font-size:25px;line-height:1.05;font-weight:800}
  .hero h1 em{display:block;font-style:italic;color:var(--pink);background:var(--grad);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
  .hero p{font-size:11px;margin:8px 0 12px}
  .crowd{position:absolute;left:0;right:0;top:215px;height:80px;
    background:radial-gradient(60% 100% at 50% 100%,rgba(224,64,251,.55),transparent),
    repeating-linear-gradient(90deg,#0b0620 0 6px,transparent 6px 14px);opacity:.8}
  .sec{display:flex;justify-content:space-between;align-items:baseline;margin-top:auto;margin-bottom:8px}
  .sec b{font-size:13px}.sec small{font-size:9px;color:var(--pink)}
  .mini{display:flex;gap:8px;margin-bottom:62px}
  .mini div{flex:1;background:var(--card);border:1px solid var(--line);border-radius:10px;padding:10px 4px;
    text-align:center;font-size:9px;font-weight:600;line-height:1.3}
  .mini i{display:block;font-style:normal;font-size:20px;color:var(--pink);margin-bottom:4px}
  .mini small{display:block;color:var(--muted);font-weight:400;margin-top:4px}

  /* screen 2: events */
  .intro h2{font-size:19px;font-weight:800}
  .intro p{font-size:10px;color:var(--muted);margin:3px 0 12px}
  .ev{display:flex;gap:10px;align-items:center;background:var(--card);border:1px solid var(--line);
    border-radius:10px;padding:6px;margin-bottom:8px}
  .thumb{width:58px;height:50px;border-radius:8px;display:grid;place-items:center;font-size:22px}
  .ev b{font-size:11px;display:block}.ev small{display:block;font-size:8px;color:var(--muted);margin-top:2px}
  .ev .d{font-size:9px;margin-top:5px}
  .ev .go{margin-left:auto;width:20px;height:20px;border-radius:50%;background:rgba(255,255,255,.14);display:grid;place-items:center;font-size:10px}
  .t1{background:linear-gradient(135deg,#7c3aed,#2563eb)}.t2{background:linear-gradient(135deg,#be185d,#6d28d9)}
  .t3{background:linear-gradient(135deg,#2563eb,#a21caf)}.t4{background:linear-gradient(135deg,#f59e0b,#7c3aed)}

  /* screen 3: event details */
  .banner{height:105px;border-radius:12px;background:radial-gradient(circle at 60% 50%,#6d28d9,#1b0f4d 70%);
    display:grid;place-items:center;font:800 40px/1 Inter;color:#b79cff;text-shadow:0 0 20px #a78bfa;margin-bottom:10px}
  .detail h2{font-size:18px;font-weight:800}
  .detail p.s{font-size:10px;color:var(--muted);margin:3px 0 8px}
  .chips{display:flex;gap:6px;margin-bottom:10px}
  .chips span{font-size:9px;background:var(--card);border:1px solid var(--line);border-radius:8px;padding:6px 8px}
  .detail h3{font-size:11px;margin-bottom:4px}
  .detail .about{font-size:9.5px;color:#d8d2ee;line-height:1.4;margin-bottom:8px}
  .rule{font-size:9px;margin:4px 0;color:#d8d2ee}.rule:before{content:"✔ ";color:#22c55e;font-weight:800}
  .detail .btn{position:absolute;left:14px;right:14px;bottom:14px}

  /* screen 4: registration */
  .reg{background:rgba(255,255,255,.03);border-radius:14px;padding:10px;flex:1;text-align:center}
  .badge{width:44px;height:44px;border-radius:50%;background:var(--violet);margin:0 auto 6px;display:grid;place-items:center;font-size:20px;box-shadow:0 0 18px rgba(124,58,237,.8)}
  .reg h2{font-size:15px;font-weight:800}.reg p{font-size:9px;color:var(--muted);margin:2px 0 10px}
  .field{display:flex;align-items:center;gap:10px;background:rgba(255,255,255,.06);border:1px solid var(--line);
    border-radius:6px;padding:7px 10px;margin-bottom:6px;font-size:9.5px;color:#d8d2ee;text-align:left;width:100%}
  .field span.ic{width:14px;text-align:center}.field span.ch{margin-left:auto;font-size:8px}
  .agree{display:flex;align-items:center;gap:6px;font-size:8.5px;margin:6px 0 10px;text-align:left}
  .agree i{width:13px;height:13px;border-radius:3px;background:var(--pink);display:grid;place-items:center;font-size:9px;font-style:normal}
  .agree a{color:var(--pink)}
</style>
</head>
<body>
<h6 class="title">TechSpark 2026 Neon App Showcase</h6>
<div class="board">

  <!-- 1. HOME -->
  <section class="phone">
    <div class="home-top">
      <div class="logo"><i>⚡</i><div>TECHSPARK<b>2026</b></div></div>
      <div class="menu">☰</div>
    </div>
    <div class="hero">
      <h1>Ignite Ideas.<em>Unleash Talent.</em></h1>
      <p>One Campus. Endless Possibilities.</p>
      <button class="btn sm">Explore Events →</button>
    </div>
    <div class="crowd"></div>
    <div class="sec"><b>Upcoming Events</b><small>See All →</small></div>
    <div class="mini">
      <div><i>&lt;/&gt;</i>Code Sprint<small>Dec 15</small></div>
      <div><i>🎤</i>Battle of Bands<small>Dec 16</small></div>
      <div><i>🎮</i>Gaming Arena<small>Dec 17</small></div>
    </div>
    <nav class="nav"><div class="on"><i>⌂</i>Home</div><div><i>▦</i>Events</div><div><i>🎟</i>Tickets</div><div><i>👤</i>Profile</div></nav>
  </section>

  <!-- 2. EVENTS -->
  <section class="phone">
    <div class="bar"><span>←</span><span>Events</span><span>⌕</span></div>
    <div class="intro"><h2>Our Events</h2><p>Choose your favourite event<br>and be a part of the fest!</p></div>
    <div class="ev"><div class="thumb t1">&lt;/&gt;</div><div><b>Code Sprint</b><small>Code. Compete. Conquer.</small><div class="d">Dec 15, 2026</div></div><span class="go">→</span></div>
    <div class="ev"><div class="thumb t2">🎤</div><div><b>Battle of Bands</b><small>Feel the Music!</small><div class="d">Dec 16, 2026</div></div><span class="go">→</span></div>
    <div class="ev"><div class="thumb t3">🎮</div><div><b>Gaming Arena</b><small>Play. Win. Repeat.</small><div class="d">Dec 17, 2026</div></div><span class="go">→</span></div>
    <div class="ev"><div class="thumb t4">💡</div><div><b>Tech Quiz</b><small>Think. Answer. Win.</small><div class="d">Dec 18, 2026</div></div><span class="go">→</span></div>
    <nav class="nav"><div><i>⌂</i>Home</div><div class="on"><i>▦</i>Events</div><div><i>🎟</i>Tickets</div><div><i>👤</i>Profile</div></nav>
  </section>

  <!-- 3. EVENT DETAILS -->
  <section class="phone detail">
    <div class="bar"><span>←</span><span>Event Details</span><span>⤴</span></div>
    <div class="banner">&lt;/&gt;</div>
    <h2>Code Sprint</h2>
    <p class="s">Code. Compete. Conquer.</p>
    <div class="chips"><span>📅 Dec 15, 2026</span><span>📍 Main Auditorium</span></div>
    <h3>About the Event</h3>
    <p class="about">A thrilling coding competition where innovation meets speed. Solve problems, build solutions and showcase your skills!</p>
    <h3>Rules:</h3>
    <div class="rule">Max 3 members per team</div>
    <div class="rule">Time limit: 2 hours</div>
    <button class="btn full">Register Now →</button>
  </section>

  <!-- 4. REGISTRATION -->
  <section class="phone">
    <div class="bar"><span>←</span><span>Registration</span><span></span></div>
    <div class="reg">
      <div class="badge">📋</div>
      <h2>Event Registration</h2><p>Fill in your details to register</p>
      <div class="field"><span class="ic">👤</span>Full Name</div>
      <div class="field"><span class="ic">✉</span>Email Address</div>
      <div class="field"><span class="ic">🏛</span>Department<span class="ch">⌄</span></div>
      <div class="field"><span class="ic">📞</span>Phone Number</div>
      <div class="field"><span class="ic">📅</span>Year<span class="ch">⌄</span></div>
      <div class="field"><span class="ic">★</span>Select Event<span class="ch">⌄</span></div>
      <div class="agree"><i>✓</i>I agree to the <a href="#">terms &amp; conditions</a></div>
      <button class="btn full">Continue →</button>
    </div>
  </section>

</div>
</body>
</html>
```
# OUTPUT:

<img width="1500" height="894" alt="we" src="https://github.com/user-attachments/assets/5688710a-a799-4ede-853b-e0979c85f1ce" />

# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
