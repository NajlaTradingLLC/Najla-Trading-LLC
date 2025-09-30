<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>NajlaTradingLLC — Site Status</title>
  <style>
    :root{--bg:#0b0f14;--accent:#ff4d4f;--muted:#99a0a6;--glass:rgba(255,255,255,0.04)}
    html,body{height:100%;margin:0;font-family:Inter,ui-sans-serif,system-ui,'Helvetica Neue',Arial}
    body{background:linear-gradient(160deg,#071022 0%, #0b0f14 35%, #071022 100%);color:#e6eef6;display:flex;align-items:center;justify-content:center}
    .container{width:100%;max-width:980px;padding:36px;box-sizing:border-box}

    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:14px;padding:32px;box-shadow:0 10px 30px rgba(2,6,23,0.6);backdrop-filter: blur(6px);border:1px solid rgba(255,255,255,0.03)}

    .logo-row{display:flex;align-items:center;gap:14px}
    .logo{width:64px;height:64px;border-radius:10px;background:linear-gradient(135deg,#1b6fff,#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px;letter-spacing:0.6px}
    h1{margin:6px 0 0;font-size:22px}
    p.lead{margin:10px 0 22px;color:var(--muted)}

    .status{display:flex;gap:18px;align-items:center}
    .status .badge{padding:8px 12px;border-radius:999px;font-weight:700;background:rgba(255,255,255,0.04);color:var(--accent);border:1px solid rgba(255,77,79,0.12)}

    .glitch-wrap{position:relative;margin-top:18px}
    .glitch{font-weight:900;font-size:48px;line-height:1;letter-spacing:-1px}
    .glitch::before,.glitch::after{content:attr(data-text);position:absolute;left:0;top:0;width:100%;overflow:hidden}
    .glitch::before{clip-path: inset(0 0 66% 0);transform:translate(2px,-2px);color:#ffb3b3;opacity:0.9}
    .glitch::after{clip-path: inset(66% 0 0 0);transform:translate(-2px,2px);color:#b3e6ff;opacity:0.85}
    @keyframes shake{0%{transform:translateX(0)}20%{transform:translateX(-4px)}40%{transform:translateX(3px)}60%{transform:translateX(-2px)}80%{transform:translateX(1px)}100%{transform:translateX(0)}}
    .glitch.animate{animation:shake 1.2s linear infinite}

    .console{background:linear-gradient(180deg, rgba(0,0,0,0.32), rgba(255,255,255,0.02));padding:16px;border-radius:8px;font-family:Consolas,monospace;font-size:13px;color:#cfe9ff;height:140px;overflow:auto;border:1px solid rgba(255,255,255,0.02)}
    .console p{margin:6px 0}
    .muted{color:var(--muted)}

    .actions{display:flex;gap:10px;margin-top:18px}
    .btn{padding:10px 14px;border-radius:8px;border:0;background:var(--glass);color:inherit;font-weight:700;cursor:pointer}
    .btn.primary{background:linear-gradient(90deg,#2b90ff44,#7c3aed33);border:1px solid rgba(255,255,255,0.04)}

    .progress-wrap{margin-top:18px}
    .progress{height:12px;background:rgba(255,255,255,0.03);border-radius:999px;overflow:hidden;border:1px solid rgba(255,255,255,0.02)}
    .bar{height:100%;width:0%;background:linear-gradient(90deg,#ff5f6d,#ffc371);box-shadow:0 6px 18px rgba(255,99,92,0.12)}

    footer{margin-top:20px;color:var(--muted);font-size:13px}

    /* mobile tweaks */
    @media (max-width:600px){.glitch{font-size:34px}.container{padding:20px}}
  </style>
</head>
<body>
  <div class="container">
    <div class="card" role="main" aria-labelledby="status-title">
      <div class="logo-row">
        <div class="logo" aria-hidden>NT</div>
        <div>
          <h1 id="status-title">NajlaTradingLLC — Site status</h1>
          <p class="lead">We’re experiencing an unexpected outage. Engineers have been notified — please bear with us while we investigate.</p>
          <div class="status">
            <div class="badge">503 — Service Unavailable</div>
            <div class="muted">Last checked: <span id="time">—</span></div>
          </div>
        </div>
      </div>

      <div class="glitch-wrap">
        <div class="glitch animate" data-text="SYSTEM FAILURE">SYSTEM FAILURE</div>
      </div>

      <div style="display:flex;gap:20px;margin-top:18px;flex-wrap:wrap">
        <div style="flex:1;min-width:260px">
          <div class="console" id="console" aria-live="polite">
            <p>🚨 <strong>Alert:</strong> Unexpected error in deploy pipeline.</p>
            <p class="muted">[init] Checking services...</p>
            <p class="muted">[db] Connection: <span id="db-status">—</span></p>
            <p class="muted">[cdn] Cache flush: <span id="cdn-status">—</span></p>
            <p class="muted">[ops] Ticket: #<span id="ticket">—</span></p>
          </div>

          <div class="progress-wrap">
            <div class="muted">Repair progress</div>
            <div class="progress" role="progressbar" aria-valuemin="0" aria-valuemax="100">
              <div class="bar" id="bar"></div>
            </div>
          </div>
        </div>

        <div style="width:320px;min-width:220px">
          <div style="background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:14px;border-radius:8px;border:1px solid rgba(255,255,255,0.02)">
            <h3 style="margin:0 0 8px 0">What you can do</h3>
            <p class="muted" style="margin:0 0 10px">Try the following while we work on a fix:</p>
            <ul class="muted" style="padding-left:18px;margin:0 0 10px">
              <li>Refresh after a few minutes</li>
              <li>Try accessing cached pages</li>
              <li>Contact <a href="mailto:support@najlatradingllc.com" style="color:inherit;text-decoration:underline">support@najlatradingllc.com</a></li>
            </ul>
            <div class="actions">
              <button class="btn primary" id="refresh">Try reconnect</button>
              <button class="btn" id="report">Report issue</button>
            </div>
          </div>

          <footer>
            This is a temporary status page. If this page appears in production unintentionally, please contact the site administrator.
          </footer>
        </div>
      </div>

    </div>
  </div>

  <script>
    // Friendly fake status updater for the "crash" look
    function fmtTime(d){return d.toLocaleString()}
    document.getElementById('time').textContent = fmtTime(new Date());

    const db = document.getElementById('db-status');
    const cdn = document.getElementById('cdn-status');
    const ticket = document.getElementById('ticket');
    const bar = document.getElementById('bar');
    const consoleEl = document.getElementById('console');

    let progress=6;
    let ticketId = Math.floor(Math.random()*90000)+10000;
    ticket.textContent = ticketId;

    function appendLine(text, muted){
      const p = document.createElement('p');
      p.textContent = text;
      if(muted) p.className='muted';
      consoleEl.appendChild(p);
      consoleEl.scrollTop = consoleEl.scrollHeight;
    }

    // staged fake checks
    setTimeout(()=>{db.textContent='FAILED';appendLine('[db] heartbeat lost', true)},800);
    setTimeout(()=>{cdn.textContent='OK (degraded)';appendLine('[cdn] partial response from edge', true)},1600);
    setTimeout(()=>{appendLine('[ops] rolling back last deploy', true);bar.style.width = '18%';progress=18},2300);
    setTimeout(()=>{appendLine('[ops] attaching debug logs to ticket', true);bar.style.width='35%';progress=35},3600);
    setTimeout(()=>{appendLine('[ops] contacting vendor for fix', true);bar.style.width='56%';progress=56},5200);
    setTimeout(()=>{appendLine('[ops] applying hotpatch', true);bar.style.width='78%';progress=78},7600);
    setTimeout(()=>{appendLine('[ops] verifying systems', true);bar.style.width='92%';progress=92},10500);
    setTimeout(()=>{appendLine('✅ Minimal services restored. Monitoring...', false);bar.style.width='100%';progress=100;document.querySelector('.glitch').classList.remove('animate')},14000);

    // buttons
    document.getElementById('refresh').addEventListener('click',()=>{
      appendLine('[user] manual reconnect requested', true);
      document.getElementById('time').textContent = fmtTime(new Date());
      // flash
      document.querySelector('.card').style.boxShadow = '0 0 0 4px rgba(124,58,237,0.06)';
      setTimeout(()=>document.querySelector('.card').style.boxShadow='0 10px 30px rgba(2,6,23,0.6)',400);
    });
    document.getElementById('report').addEventListener('click',()=>{
      appendLine('[user] opened support form (mock)', true);
      alert('This mock status page does not submit real reports. Contact support@najlatradingllc.com.');
    });

    // make page keyboard accessible quick keys
    window.addEventListener('keydown', e=>{
      if(e.key==='r') document.getElementById('refresh').click();
      if(e.key==='p') alert('Preview: repair logs attached to ticket');
    });
  </script>
</body>
</html>
