<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>English Practice Trainer</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #07080f;
    --surface: rgba(255,255,255,0.04);
    --surface-hover: rgba(255,255,255,0.07);
    --border: rgba(255,255,255,0.08);
    --blue: #4f8ef7;
    --violet: #a855f7;
    --green: #22d3a5;
    --red: #f75f5f;
    --text: #e8eaf0;
    --muted: rgba(232,234,240,0.45);
    --font-head: 'Syne', sans-serif;
    --font-body: 'DM Sans', sans-serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: var(--bg); color: var(--text); font-family: var(--font-body); min-height: 100vh; overflow-x: hidden; }
  #bg-canvas { position: fixed; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 0; opacity: 0.5; }
  .screen { position: relative; z-index: 1; min-height: 100vh; display: none; }
  .screen.active { display: flex; flex-direction: column; }

  /* HOME */
  #home { align-items: center; justify-content: center; padding: 40px 20px; text-align: center; }
  .home-badge { display: inline-block; font-size: 11px; font-weight: 500; letter-spacing: 3px; text-transform: uppercase; color: var(--blue); border: 1px solid rgba(79,142,247,0.3); border-radius: 20px; padding: 6px 16px; margin-bottom: 28px; }
  .home-title { font-family: var(--font-head); font-size: clamp(48px,8vw,96px); font-weight: 800; line-height: 0.95; letter-spacing: -2px; margin-bottom: 16px; }
  .home-title span { background: linear-gradient(135deg, var(--blue), var(--violet)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
  .home-sub { font-size: 16px; color: var(--muted); font-weight: 300; margin-bottom: 60px; max-width: 400px; }
  .unit-cards { display: flex; gap: 20px; flex-wrap: wrap; justify-content: center; max-width: 700px; }
  .unit-card { flex: 1; min-width: 260px; max-width: 320px; background: var(--surface); border: 1px solid var(--border); border-radius: 20px; padding: 32px 28px; cursor: pointer; transition: all 0.3s ease; text-align: left; position: relative; overflow: hidden; }
  .unit-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; transition: opacity 0.3s; opacity: 0.6; }
  .unit-card.blue::before { background: linear-gradient(90deg, var(--blue), transparent); }
  .unit-card.violet::before { background: linear-gradient(90deg, var(--violet), transparent); }
  .unit-card:hover { background: var(--surface-hover); transform: translateY(-4px); border-color: rgba(255,255,255,0.14); }
  .unit-card:hover::before { opacity: 1; }
  .card-grade { font-size: 11px; font-weight: 500; letter-spacing: 2px; text-transform: uppercase; margin-bottom: 12px; }
  .unit-card.blue .card-grade { color: var(--blue); }
  .unit-card.violet .card-grade { color: var(--violet); }
  .card-title { font-family: var(--font-head); font-size: 22px; font-weight: 700; margin-bottom: 8px; }
  .card-desc { font-size: 13px; color: var(--muted); line-height: 1.5; margin-bottom: 24px; }
  .card-meta { display: flex; gap: 8px; flex-wrap: wrap; }
  .tag { font-size: 11px; padding: 4px 10px; border-radius: 20px; font-weight: 500; }
  .unit-card.blue .tag { background: rgba(79,142,247,0.12); color: var(--blue); }
  .unit-card.violet .tag { background: rgba(168,85,247,0.12); color: var(--violet); }
  .card-arrow { position: absolute; bottom: 28px; right: 28px; font-size: 20px; opacity: 0.3; transition: all 0.3s; }
  .unit-card:hover .card-arrow { opacity: 1; transform: translate(3px,-3px); }

  /* UNIT SCREEN */
  .unit-header { position: sticky; top: 0; z-index: 100; background: rgba(7,8,15,0.88); backdrop-filter: blur(20px); border-bottom: 1px solid var(--border); padding: 14px 24px; display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
  .back-btn { background: none; border: 1px solid var(--border); color: var(--muted); font-family: var(--font-body); font-size: 13px; padding: 8px 14px; border-radius: 10px; cursor: pointer; transition: all 0.2s; }
  .back-btn:hover { border-color: rgba(255,255,255,0.2); color: var(--text); }
  .unit-title-small { font-family: var(--font-head); font-size: 15px; font-weight: 700; flex: 1; }
  .mode-toggle { display: flex; background: rgba(255,255,255,0.04); border: 1px solid var(--border); border-radius: 10px; overflow: hidden; }
  .mode-btn { background: none; border: none; color: var(--muted); font-family: var(--font-body); font-size: 12px; font-weight: 500; padding: 8px 14px; cursor: pointer; transition: all 0.2s; }
  .mode-btn.active { background: rgba(255,255,255,0.08); color: var(--text); }
  #timer-display { font-family: var(--font-head); font-size: 14px; font-weight: 700; color: var(--red); display: none; min-width: 52px; text-align: center; }
  .progress-bar-wrap { height: 3px; background: rgba(255,255,255,0.05); }
  .progress-bar-fill { height: 100%; background: linear-gradient(90deg, var(--blue), var(--violet)); transition: width 0.5s ease; width: 0%; }
  .unit-content { padding: 32px 24px; max-width: 760px; margin: 0 auto; width: 100%; }
  .section-header { display: flex; align-items: center; gap: 10px; margin: 40px 0 20px; }
  .section-header:first-child { margin-top: 0; }
  .section-label { font-family: var(--font-head); font-size: 12px; font-weight: 700; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); white-space: nowrap; }
  .section-line { flex: 1; height: 1px; background: var(--border); }
  .exercise-card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 24px; margin-bottom: 16px; animation: fadeUp 0.4s ease both; }
  @keyframes fadeUp { from { opacity:0; transform:translateY(16px); } to { opacity:1; transform:translateY(0); } }
  .ex-number { font-size: 11px; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; color: var(--muted); margin-bottom: 8px; }
  .ex-instruction { font-size: 14px; color: var(--muted); margin-bottom: 18px; line-height: 1.6; }
  .word-bank { display: flex; flex-wrap: wrap; gap: 7px; margin-bottom: 18px; padding: 12px; background: rgba(255,255,255,0.02); border-radius: 10px; border: 1px solid var(--border); }
  .word-chip { font-size: 12px; font-weight: 500; padding: 4px 11px; background: rgba(255,255,255,0.05); border-radius: 20px; color: var(--muted); }

  /* Fill */
  .fill-item { margin-bottom: 14px; display: flex; align-items: flex-start; gap: 10px; flex-wrap: wrap; }
  .fill-num { font-size: 12px; font-weight: 600; color: var(--muted); min-width: 18px; padding-top: 10px; }
  .fill-sentence { flex: 1; font-size: 14px; line-height: 2; min-width: 200px; }
  .fill-input { display: inline-block; background: rgba(255,255,255,0.05); border: 1px solid var(--border); border-radius: 6px; padding: 4px 10px; color: var(--text); font-family: var(--font-body); font-size: 13px; width: 150px; outline: none; transition: all 0.2s; vertical-align: middle; }
  .fill-input:focus { border-color: rgba(79,142,247,0.5); background: rgba(79,142,247,0.06); }
  .fill-input.correct { border-color: var(--green); background: rgba(34,211,165,0.08); color: var(--green); }
  .fill-input.wrong { border-color: var(--red); background: rgba(247,95,95,0.08); animation: shake 0.4s; }
  @keyframes shake { 0%,100%{transform:translateX(0);} 25%{transform:translateX(-6px);} 75%{transform:translateX(6px);} }
  .hint-text { font-size: 11px; color: var(--green); margin-top: 3px; display: none; }
  .hint-text.visible { display: block; }

  /* MC */
  .mc-item { margin-bottom: 20px; }
  .mc-question { font-size: 14px; line-height: 1.6; margin-bottom: 10px; }
  .mc-options { display: flex; gap: 8px; flex-wrap: wrap; }
  .mc-btn { background: rgba(255,255,255,0.04); border: 1px solid var(--border); border-radius: 10px; padding: 9px 16px; color: var(--text); font-family: var(--font-body); font-size: 13px; cursor: pointer; transition: all 0.2s; }
  .mc-btn:hover:not(:disabled) { background: rgba(255,255,255,0.08); border-color: rgba(255,255,255,0.16); }
  .mc-btn.correct { background: rgba(34,211,165,0.12); border-color: var(--green); color: var(--green); }
  .mc-btn.wrong { background: rgba(247,95,95,0.12); border-color: var(--red); color: var(--red); animation: shake 0.4s; }
  .mc-btn:disabled { cursor: default; }

  /* Match */
  .match-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .match-col { display: flex; flex-direction: column; gap: 8px; }
  .match-item { background: rgba(255,255,255,0.04); border: 1px solid var(--border); border-radius: 10px; padding: 10px 14px; font-size: 13px; cursor: pointer; transition: all 0.2s; user-select: none; line-height: 1.4; }
  .match-item.selected { border-color: var(--blue); background: rgba(79,142,247,0.1); color: var(--blue); }
  .match-item.matched { border-color: var(--green); background: rgba(34,211,165,0.08); color: var(--green); cursor: default; }
  .match-item.wrong-match { border-color: var(--red); background: rgba(247,95,95,0.08); animation: shake 0.4s; }
  .match-item:hover:not(.matched):not(.selected) { background: rgba(255,255,255,0.07); }

  /* Check btn */
  .check-btn { display: block; margin: 18px 0 0 auto; background: linear-gradient(135deg, var(--blue), var(--violet)); border: none; border-radius: 10px; padding: 11px 24px; color: #fff; font-family: var(--font-head); font-size: 13px; font-weight: 700; letter-spacing: 0.5px; cursor: pointer; transition: all 0.2s; }
  .check-btn:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(79,142,247,0.3); }

  /* Score footer */
  .score-footer { position: sticky; bottom: 0; z-index: 100; background: rgba(7,8,15,0.92); backdrop-filter: blur(20px); border-top: 1px solid var(--border); padding: 14px 24px; display: flex; align-items: center; justify-content: space-between; gap: 16px; }
  .score-info { font-size: 13px; color: var(--muted); }
  .score-info strong { color: var(--text); font-family: var(--font-head); }
  .finish-btn { background: rgba(255,255,255,0.06); border: 1px solid var(--border); border-radius: 10px; padding: 10px 20px; color: var(--text); font-family: var(--font-body); font-size: 13px; cursor: pointer; transition: all 0.2s; }
  .finish-btn:hover { background: rgba(255,255,255,0.1); }

  /* Results */
  #results-screen { align-items: center; justify-content: center; padding: 40px 20px; text-align: center; }
  .result-score-ring { width: 140px; height: 140px; border-radius: 50%; border: 3px solid var(--border); display: flex; align-items: center; justify-content: center; flex-direction: column; margin: 0 auto 32px; position: relative; }
  .result-score-ring svg { position: absolute; top: -3px; left: -3px; width: 146px; height: 146px; transform: rotate(-90deg); }
  .ring-circle { fill: none; stroke-width: 3; stroke-dasharray: 440; stroke-dashoffset: 440; stroke: url(#ringGrad); transition: stroke-dashoffset 1.5s ease; stroke-linecap: round; }
  .result-score-num { font-family: var(--font-head); font-size: 36px; font-weight: 800; position: relative; z-index: 1; }
  .result-score-label { font-size: 11px; color: var(--muted); letter-spacing: 1px; position: relative; z-index: 1; }
  .result-title { font-family: var(--font-head); font-size: 32px; font-weight: 800; margin-bottom: 8px; }
  .result-sub { color: var(--muted); font-size: 14px; margin-bottom: 40px; max-width: 400px; }
  .result-actions { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; }
  .result-btn { padding: 13px 28px; border-radius: 12px; font-family: var(--font-head); font-size: 14px; font-weight: 700; cursor: pointer; transition: all 0.2s; border: none; }
  .result-btn.primary { background: linear-gradient(135deg, var(--blue), var(--violet)); color: #fff; }
  .result-btn.secondary { background: var(--surface); border: 1px solid var(--border); color: var(--text); }
  .result-btn:hover { transform: translateY(-2px); }

  /* Confetti */
  .confetti-piece { position: fixed; width: 8px; height: 8px; pointer-events: none; z-index: 9999; border-radius: 2px; animation: confettiFall 1.2s ease-in forwards; }
  @keyframes confettiFall { 0%{transform:translateY(-10px) rotate(0deg);opacity:1;} 100%{transform:translateY(200px) rotate(720deg);opacity:0;} }

  @media (max-width: 500px) {
    .match-grid { grid-template-columns: 1fr; }
    .unit-header { padding: 12px 16px; }
    .unit-content { padding: 20px 14px; }
    .mc-options { flex-direction: column; }
    .mc-btn { width: 100%; text-align: left; }
  }
</style>
</head>
<body>

<canvas id="bg-canvas"></canvas>

<!-- HOME -->
<div id="home" class="screen active">
  <div class="home-badge">✦ Interactive Trainer</div>
  <h1 class="home-title">English<br><span>Practice</span></h1>
  <p class="home-sub">Master vocabulary and grammar with smart exercises</p>
  <div class="unit-cards">
    <div class="unit-card blue" onclick="startUnit(0)">
      <div class="card-grade">Grade 10</div>
      <div class="card-title">All About Me</div>
      <div class="card-desc">Personality adjectives, descriptions, present simple &amp; continuous, prefixes</div>
      <div class="card-meta">
        <span class="tag">Vocabulary</span>
        <span class="tag">Grammar</span>
        <span class="tag">8 exercises</span>
      </div>
      <div class="card-arrow">↗</div>
    </div>
    <div class="unit-card violet" onclick="startUnit(1)">
      <div class="card-grade">Grade 11</div>
      <div class="card-title">Shopping</div>
      <div class="card-desc">Shopping vocabulary, determiners: any, some, much, many, no, plenty</div>
      <div class="card-meta">
        <span class="tag">Vocabulary</span>
        <span class="tag">Grammar</span>
        <span class="tag">5 exercises</span>
      </div>
      <div class="card-arrow">↗</div>
    </div>
  </div>
</div>

<!-- UNIT SCREEN -->
<div id="unit-screen" class="screen">
  <div class="unit-header">
    <button class="back-btn" onclick="goHome()">← Back</button>
    <div class="unit-title-small" id="unit-title-small"></div>
    <div class="mode-toggle">
      <button class="mode-btn active" id="study-btn" onclick="setMode('study')">🎓 Study</button>
      <button class="mode-btn" id="exam-btn" onclick="setMode('exam')">⏱ Exam</button>
    </div>
    <div id="timer-display">10:00</div>
  </div>
  <div class="progress-bar-wrap">
    <div class="progress-bar-fill" id="progress-fill"></div>
  </div>
  <div class="unit-content" id="unit-content"></div>
  <div class="score-footer">
    <div class="score-info">Score: <strong id="score-display">0</strong> / <strong id="total-display">0</strong></div>
    <button class="finish-btn" onclick="showResults()">Finish &amp; See Results →</button>
  </div>
</div>

<!-- RESULTS -->
<div id="results-screen" class="screen">
  <div class="result-score-ring">
    <svg><defs><linearGradient id="ringGrad" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" stop-color="#4f8ef7"/><stop offset="100%" stop-color="#a855f7"/></linearGradient></defs><circle class="ring-circle" cx="73" cy="73" r="70" id="ring-circle"/></svg>
    <div class="result-score-num" id="result-pct">0%</div>
    <div class="result-score-label">SCORE</div>
  </div>
  <div class="result-title" id="result-title">Well done!</div>
  <div class="result-sub" id="result-sub"></div>
  <div class="result-actions">
    <button class="result-btn primary" onclick="retryUnit()">↺ Try Again</button>
    <button class="result-btn secondary" onclick="goHome()">🏠 Home</button>
  </div>
</div>

<script>
// ANIMATED BG
const canvas = document.getElementById('bg-canvas');
const ctx = canvas.getContext('2d');
let W, H, particles = [];
function resize() { W = canvas.width = window.innerWidth; H = canvas.height = window.innerHeight; }
function initParticles() {
  particles = Array.from({length:55}, () => ({
    x: Math.random()*W, y: Math.random()*H,
    r: Math.random()*1.5+0.3,
    dx: (Math.random()-0.5)*0.3, dy: (Math.random()-0.5)*0.3,
    a: Math.random()*0.4+0.1,
    c: Math.random()>0.5 ? '168,85,247' : '79,142,247'
  }));
}
function drawParticles() {
  ctx.clearRect(0,0,W,H);
  particles.forEach(p => {
    ctx.beginPath(); ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
    ctx.fillStyle = `rgba(${p.c},${p.a})`; ctx.fill();
    p.x+=p.dx; p.y+=p.dy;
    if(p.x<0||p.x>W) p.dx*=-1;
    if(p.y<0||p.y>H) p.dy*=-1;
  });
  requestAnimationFrame(drawParticles);
}
window.addEventListener('resize', ()=>{ resize(); initParticles(); });
resize(); initParticles(); drawParticles();

// DATA
const UNITS = [
  {
    title: "Grade 10 · All About Me", color: "blue",
    sections: [
      {
        label: "📚 Vocabulary",
        exercises: [
          {
            id:"ex1", type:"fill", num:"Exercise 1",
            instruction:"Write the correct adjective for each description.",
            wordBank:["careless","rude","cheerful","unfriendly","shy","miserable","polite","confident"],
            items:[
              {s:"Mark never knows where things are – he loses most of them.", a:"careless", h:"careless"},
              {s:"The woman in the shop said some horrible things.", a:"rude", h:"rude"},
              {s:"What a lovely girl! She's always smiling and so pleasant.", a:"cheerful", h:"cheerful"},
              {s:"Peter's older brother isn't very nice to us when we go to his house.", a:"unfriendly", h:"unfriendly"},
              {s:"Carly never talks to people she doesn't know at parties.", a:"shy", h:"shy"},
              {s:"Emma feels very unhappy because she doesn't like her new school.", a:"miserable", h:"miserable"},
              {s:"Mum likes you because you say 'please' and 'thank you'!", a:"polite", h:"polite"},
              {s:"When I study, I concentrate so I don't make mistakes.", a:"confident", h:"confident"}
            ]
          },
          {
            id:"ex2", type:"mc", num:"Exercise 2",
            instruction:"Choose the correct answer in each sentence.",
            items:[
              {q:"Sarah is always making people laugh. She's really _________.", opts:["serious","funny","unfriendly"], a:1},
              {q:"Lots of people like my dad. He is very _______.", opts:["friendly","shy","careful"], a:0},
              {q:"In class, Louisa is ________. She answers all the questions the teacher asks.", opts:["rude","confident","miserable"], a:1},
              {q:"Ben doesn't like making mistakes. He's very _________.", opts:["careless","careful","polite"], a:1},
              {q:"He never smiles. I think he's a bit too ___________.", opts:["shy","cheerful","serious"], a:2}
            ]
          },
          {
            id:"ex3", type:"fill", num:"Exercise 3",
            instruction:"Choose the correct word to complete the descriptions. Use each word once.",
            wordBank:["attractive","bald","blonde","dark","curly","early twenties","elderly","fair","good-looking","handsome","late thirties","middle-aged","pretty","straight","teenage"],
            items:[
              {s:"Sara is in her _____. She has long dark _____ hair. She's an _____ woman.", a:"late thirties / straight / attractive", h:"late thirties / straight / attractive"},
              {s:"John has curly hair and is _____ and _____.", a:"middle-aged / handsome", h:"middle-aged / handsome"},
              {s:"Anne is _____. She has got short straight hair.", a:"elderly", h:"elderly"},
              {s:"Freddie has got short _____ hair. He's _____.", a:"fair / good-looking", h:"fair / good-looking"},
              {s:"Stefanie is very _____. She has _____ hair and is in her _____.", a:"pretty / blonde / early twenties", h:"pretty / blonde / early twenties"},
              {s:"Nicky is a _____ girl. She's got long _____ hair, which is _____.", a:"teenage / dark / curly", h:"teenage / dark / curly"},
              {s:"Bobbie is in his fifties and is _____.", a:"bald", h:"bald"}
            ]
          },
          {
            id:"ex4", type:"match", num:"Exercise 4",
            instruction:"Match each sentence with the correct word.",
            pairs:[
              {left:"I have enough money to buy it — it's so cheap.", right:"inexpensive"},
              {left:"Our team played better but didn't win.", right:"unfair"},
              {left:"She always wants everything done immediately.", right:"impatient"},
              {left:"He's never nice to me when I see him at school.", right:"unkind"},
              {left:"Smoking is very bad for you.", right:"unhealthy"},
              {left:"The bus driver never says 'hello' or 'goodbye'.", right:"impolite"}
            ]
          },
          {
            id:"ex5", type:"fill", num:"Exercise 5",
            instruction:"Use words from the box to complete the sentences.",
            wordBank:["unhealthy","invisible","impolite","incorrect","unfair","unknown"],
            items:[
              {s:"Sabrina's not at school. Yes, she looks very _____.", a:"unhealthy", h:"unhealthy"},
              {s:"Look at the fog! The house opposite is almost _____!", a:"invisible", h:"invisible"},
              {s:"He always says bad things. I think he's really _____.", a:"impolite", h:"impolite"},
              {s:"The doctor was wrong. Was his advice _____?", a:"incorrect", h:"incorrect"},
              {s:"Carl cheats at games. That's really _____!", a:"unfair", h:"unfair"},
              {s:"Do you think there's life on other planets? That's something _____.", a:"unknown", h:"unknown"}
            ]
          }
        ]
      },
      {
        label: "✏️ Grammar — Present Simple & Continuous",
        exercises: [
          {
            id:"ex6", type:"fill", num:"Exercise 6",
            instruction:"Complete the sentences with the correct form of the verbs in brackets.",
            items:[
              {s:"Julia _____ every day at 7 am. (get up)", a:"gets up", h:"gets up"},
              {s:"Tonight, my parents _____ a TV show on their computer. (watch)", a:"are watching", h:"are watching"},
              {s:"Martin _____ his new trainers. They're really nice! (wear)", a:"is wearing", h:"is wearing"},
              {s:"We _____ our homework in our rooms. (finish)", a:"are finishing", h:"are finishing"},
              {s:"Every day my dad _____ 5 km before work. (run)", a:"runs", h:"runs"}
            ]
          },
          {
            id:"ex7", type:"mc", num:"Exercise 7",
            instruction:"Choose the correct verb form.",
            items:[
              {q:"I _____ it when my bedroom isn't tidy.", opts:["am hating","hate"], a:1},
              {q:"I _____ that robots can do things better than humans.", opts:["don't believe","am not believing"], a:0},
              {q:"I _____ my birthday party at my favourite restaurant.", opts:["am having","have"], a:0},
              {q:"One day I _____ to go to Australia.", opts:["want","am wanting"], a:0},
              {q:"I _____ you this email to give you the flight information.", opts:["send","am sending"], a:1},
              {q:"I _____ what you mean.", opts:["don't understand","am not understanding"], a:0},
              {q:"My mother _____ a computer company.", opts:["is owning","owns"], a:1},
              {q:"I really _____ making pizza.", opts:["am liking","like"], a:1}
            ]
          },
          {
            id:"ex8", type:"fill", num:"Exercise 8",
            instruction:"Complete the sentences with the time expressions from the box.",
            wordBank:["always","every year","later","never","next month","right now","sometimes","this term","tomorrow","tonight"],
            items:[
              {s:"_____ my birthday is on a different day!", a:"every year", h:"every year"},
              {s:"We're learning about plant life in biology _____.", a:"this term", h:"this term"},
              {s:"_____ we're spending two weeks by the sea!", a:"next month", h:"next month"},
              {s:"I can't go to the cinema — we're visiting my aunt _____.", a:"later", h:"later"},
              {s:"My music teacher's classes are _____ a lot of fun!", a:"always", h:"always"},
              {s:"_____ I'm going to a party at my friend's house!", a:"tonight", h:"tonight"},
              {s:"I _____ go to bed before 8.30 pm.", a:"never", h:"never"},
              {s:"I have an exam _____, so I'm going to bed early.", a:"tomorrow", h:"tomorrow"},
              {s:"My sister _____ goes running before school.", a:"sometimes", h:"sometimes"},
              {s:"I'll speak to you later because I'm tired _____.", a:"right now", h:"right now"}
            ]
          }
        ]
      }
    ]
  },
  {
    title: "Grade 11 · Shopping", color: "violet",
    sections: [
      {
        label: "📚 Vocabulary",
        exercises: [
          {
            id:"ex9", type:"mc", num:"Exercise 1",
            instruction:"Choose the correct answer.",
            items:[
              {q:"The _______ is excellent in this shop. They're really helpful to customers.", opts:["customer service","online shopping"], a:0},
              {q:"I saw an advertisement about a 20% _______ on all electrical items.", opts:["refund","discount"], a:1},
              {q:"If the shorts don't fit, you can always _______ them.", opts:["send them back","refund"], a:0},
              {q:"How much did you _______ on that new game?", opts:["shop","spend"], a:1},
              {q:"I've lost the _______, but perhaps you have it on your system.", opts:["refund","receipt"], a:1},
              {q:"You have to do more than just _______ customers.", opts:["serve","charge"], a:0},
              {q:"There are some great _______ at M&F – buy one, get one free!", opts:["exchanges","promotions"], a:1},
              {q:"The watch shop doesn't _______ you if you need a new battery.", opts:["charge","spend"], a:0},
              {q:"I could get a _______ if I brought the jumper back within 30 days.", opts:["receipt","refund"], a:1},
              {q:"You don't always have to pay delivery _______ when you shop online.", opts:["charges","receipts"], a:0}
            ]
          },
          {
            id:"ex10", type:"fill", num:"Exercise 2",
            instruction:"Complete the sentences with the words in the box. Two words are NOT needed.",
            wordBank:["charge","discounts","exchange","online","receipt","refund","served","spends"],
            items:[
              {s:"The shop gave me a _____ when I paid for my T-shirt.", a:"receipt", h:"receipt"},
              {s:"Get to BooksForAll now! We have amazing _____!", a:"discounts", h:"discounts"},
              {s:"Have you ever done any _____ shopping?", a:"online", h:"online"},
              {s:"The boy who _____ us is in Year 12.", a:"served", h:"served"},
              {s:"I'd like to _____ these jeans for these trousers, please.", a:"exchange", h:"exchange"},
              {s:"Monica _____ a lot of money on clothes.", a:"spends", h:"spends"}
            ]
          }
        ]
      },
      {
        label: "✏️ Grammar — Determiners",
        exercises: [
          {
            id:"ex11", type:"mc", num:"Exercise 3",
            instruction:"Choose the correct word.",
            items:[
              {q:"Last week my parents visited ________ shops.", opts:["no","any","several"], a:2},
              {q:"They wanted to buy _______ computer games.", opts:["much","some","plenty"], a:1},
              {q:"There are so _______ games to choose from.", opts:["much","many","a lot of"], a:1},
              {q:"They asked the shop assistant _______ questions.", opts:["any","plenty","a lot of"], a:2},
              {q:"There weren't _________ action games in the shop.", opts:["plenty","any","several"], a:1},
              {q:"There were _________ car race games either.", opts:["much","plenty","no"], a:2},
              {q:"He didn't think it would be _____ fun for me.", opts:["no","much","many"], a:1},
              {q:"They found ______ of games to choose from online.", opts:["plenty","several","some"], a:0}
            ]
          },
          {
            id:"ex12", type:"fill", num:"Exercise 4",
            instruction:"Complete the conversation with words from the box. Use each word once.",
            wordBank:["a lot of","any","many","much","no","plenty","several","some"],
            items:[
              {s:"I'd like _____ information about equipment for my mobile.", a:"some", h:"some"},
              {s:"We have _____ extras here!", a:"several", h:"several"},
              {s:"There are _____ batteries that last a long time.", a:"some", h:"some"},
              {s:"It lasts hardly _____ time at all.", a:"any", h:"any"},
              {s:"_____ battery lasts forever!", a:"no", h:"no"},
              {s:"It gives _____ charges.", a:"a lot of", h:"a lot of"},
              {s:"I've got them in _____ of different colours.", a:"plenty", h:"plenty"},
              {s:"How _____ power does it have?", a:"much", h:"much"},
              {s:"A model that has _____ more charges.", a:"many", h:"many"}
            ]
          },
          {
            id:"ex13", type:"mc", num:"Exercise 5",
            instruction:"Choose the correct answer.",
            items:[
              {q:"I haven't made ________ good for dinner yet.", opts:["anything","any"], a:0},
              {q:"Emily Johnson isn't at our school ________.", opts:["any longer","any good"], a:0},
              {q:"This film isn't ________ – let's watch something different.", opts:["any more","any good"], a:1},
              {q:"Has ________ got a pen?", opts:["anyone","any"], a:0},
              {q:"There isn't ________ in the fridge. Can we go out for dinner?", opts:["anything","anywhere"], a:0},
              {q:"My test results weren't ________ than last term.", opts:["any good","any better"], a:1},
              {q:"Leonardo Di Caprio still hasn't won ________ Oscars.", opts:["anything","any"], a:1},
              {q:"I don't mind where we go – ________ away from here.", opts:["anywhere","anything"], a:0}
            ]
          }
        ]
      }
    ]
  }
];

// STATE
let currentUnit = 0, currentMode = 'study', score = 0, totalQ = 0;
let timer = null, timeLeft = 600;
let matchState = {};

// NAVIGATION
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}
function goHome() { clearInterval(timer); showScreen('home'); }
function startUnit(idx) {
  currentUnit = idx; currentMode = 'study'; score = 0; matchState = {};
  document.getElementById('study-btn').classList.add('active');
  document.getElementById('exam-btn').classList.remove('active');
  document.getElementById('timer-display').style.display = 'none';
  clearInterval(timer);
  renderUnit();
  showScreen('unit-screen');
}
function retryUnit() { startUnit(currentUnit); }

// MODE
function setMode(mode) {
  currentMode = mode;
  clearInterval(timer);
  document.getElementById('study-btn').classList.toggle('active', mode==='study');
  document.getElementById('exam-btn').classList.toggle('active', mode==='exam');
  if (mode === 'exam') {
    timeLeft = 600;
    document.getElementById('timer-display').style.display = 'block';
    updateTimerDisplay();
    timer = setInterval(() => {
      timeLeft--;
      updateTimerDisplay();
      if (timeLeft <= 0) { clearInterval(timer); showResults(); }
    }, 1000);
  } else {
    document.getElementById('timer-display').style.display = 'none';
  }
  document.querySelectorAll('.hint-text').forEach(h => h.classList.toggle('visible', mode==='study'));
}
function updateTimerDisplay() {
  const m = Math.floor(timeLeft/60).toString().padStart(2,'0');
  const s = (timeLeft%60).toString().padStart(2,'0');
  document.getElementById('timer-display').textContent = `${m}:${s}`;
}

// RENDER
function renderUnit() {
  const unit = UNITS[currentUnit];
  document.getElementById('unit-title-small').textContent = unit.title;
  totalQ = 0; score = 0;
  let html = '';

  unit.sections.forEach(section => {
    html += `<div class="section-header"><span class="section-label">${section.label}</span><div class="section-line"></div></div>`;
    section.exercises.forEach((ex, ei) => {
      html += `<div class="exercise-card" style="animation-delay:${ei*0.07}s">`;
      html += `<div class="ex-number">${ex.num}</div>`;
      html += `<div class="ex-instruction">${ex.instruction}</div>`;
      if (ex.wordBank) {
        html += `<div class="word-bank">${ex.wordBank.map(w=>`<span class="word-chip">${w}</span>`).join('')}</div>`;
      }
      if (ex.type === 'fill') {
        ex.items.forEach((item, i) => {
          totalQ++;
          const id = `${ex.id}_${i}`;
          // Replace _____ with input, or if not present append input after sentence
          let sentenceHtml = item.s;
          const inputHtml = `<input class="fill-input" id="${id}" placeholder="your answer…" data-answer="${item.a}" onkeydown="if(event.key==='Enter')checkFill('${id}')">`;
          if (sentenceHtml.includes('_____')) {
            sentenceHtml = sentenceHtml.replace('_____', inputHtml);
          } else {
            sentenceHtml = sentenceHtml + ' ' + inputHtml;
          }
          html += `<div class="fill-item"><span class="fill-num">${i+1}.</span><div class="fill-sentence">${sentenceHtml}<div class="hint-text${currentMode==='study'?' visible':''}" id="hint_${id}">💡 ${item.h}</div></div></div>`;
        });
        html += `<button class="check-btn" onclick="checkAllFills('${ex.id}',${ex.items.length})">Check Answers ✓</button>`;
      }
      if (ex.type === 'mc') {
        ex.items.forEach((item, i) => {
          totalQ++;
          html += `<div class="mc-item"><div class="mc-question">${i+1}. ${item.q}</div><div class="mc-options">`;
          item.opts.forEach((opt, oi) => {
            html += `<button class="mc-btn" id="mc_${ex.id}_${i}_${oi}" onclick="checkMC('${ex.id}',${i},${oi},${item.a},${item.opts.length})">${opt}</button>`;
          });
          html += `</div></div>`;
        });
      }
      if (ex.type === 'match') {
        matchState[ex.id] = { selected: null, prevElemId: null, matched: new Set() };
        totalQ += ex.pairs.length;
        const shuffled = ex.pairs.map((p,i)=>({text:p.right,idx:i})).sort(()=>Math.random()-0.5);
        html += `<div class="match-grid"><div class="match-col">`;
        ex.pairs.forEach((p,i) => {
          html += `<div class="match-item" id="match_${ex.id}_L${i}" onclick="selectMatch('${ex.id}','L',${i})">${p.left}</div>`;
        });
        html += `</div><div class="match-col">`;
        shuffled.forEach(p => {
          html += `<div class="match-item" id="match_${ex.id}_R${p.idx}" onclick="selectMatch('${ex.id}','R',${p.idx})">${p.text}</div>`;
        });
        html += `</div></div>`;
      }
      html += `</div>`;
    });
  });

  document.getElementById('unit-content').innerHTML = html;
  document.getElementById('total-display').textContent = totalQ;
  document.getElementById('score-display').textContent = 0;
  updateProgress();
}

// CHECK FILL
function checkFill(id) {
  const input = document.getElementById(id);
  if (!input || input.classList.contains('correct')) return;
  const val = input.value.trim().toLowerCase();
  const ans = input.dataset.answer.toLowerCase();
  if (val === ans) {
    input.classList.add('correct'); input.disabled = true;
    score++; document.getElementById('score-display').textContent = score;
    spawnConfetti(input); updateProgress();
  } else {
    input.classList.remove('wrong');
    void input.offsetWidth;
    input.classList.add('wrong');
    setTimeout(() => input.classList.remove('wrong'), 500);
  }
}
function checkAllFills(exId, count) {
  for (let i = 0; i < count; i++) checkFill(`${exId}_${i}`);
}

// CHECK MC
function checkMC(exId, itemIdx, chosenIdx, correctIdx, optCount) {
  const prefix = `mc_${exId}_${itemIdx}_`;
  const chosen = document.getElementById(prefix + chosenIdx);
  if (!chosen || chosen.disabled) return;
  for (let i = 0; i < optCount; i++) {
    const b = document.getElementById(prefix + i);
    if (b) b.disabled = true;
  }
  if (chosenIdx === correctIdx) {
    chosen.classList.add('correct');
    score++; document.getElementById('score-display').textContent = score;
    spawnConfetti(chosen);
  } else {
    chosen.classList.add('wrong');
    const correctBtn = document.getElementById(prefix + correctIdx);
    if (correctBtn) correctBtn.classList.add('correct');
  }
  updateProgress();
}

// MATCH
function selectMatch(exId, side, idx) {
  const state = matchState[exId];
  if (!state) return;
  const elemId = `match_${exId}_${side}${idx}`;
  const elem = document.getElementById(elemId);
  if (!elem || elem.classList.contains('matched')) return;

  if (!state.selected) {
    if (state.prevElemId) {
      const prev = document.getElementById(state.prevElemId);
      if (prev) prev.classList.remove('selected');
    }
    state.selected = {side, idx, elemId};
    state.prevElemId = elemId;
    elem.classList.add('selected');
  } else {
    const first = state.selected;
    if (first.side === side) {
      document.getElementById(first.elemId).classList.remove('selected');
      state.selected = {side, idx, elemId};
      state.prevElemId = elemId;
      elem.classList.add('selected');
      return;
    }
    const lIdx = first.side==='L' ? first.idx : idx;
    const rIdx = first.side==='R' ? first.idx : idx;
    document.getElementById(first.elemId).classList.remove('selected');
    elem.classList.remove('selected');
    state.selected = null; state.prevElemId = null;
    if (lIdx === rIdx) {
      const lE = document.getElementById(`match_${exId}_L${lIdx}`);
      const rE = document.getElementById(`match_${exId}_R${rIdx}`);
      lE.classList.add('matched'); rE.classList.add('matched');
      state.matched.add('L'+lIdx); state.matched.add('R'+rIdx);
      score++; document.getElementById('score-display').textContent = score;
      spawnConfetti(lE); updateProgress();
    } else {
      const lE = document.getElementById(`match_${exId}_L${lIdx}`);
      const rE = document.getElementById(`match_${exId}_R${rIdx}`);
      if(lE){lE.classList.add('wrong-match'); setTimeout(()=>lE.classList.remove('wrong-match'),500);}
      if(rE){rE.classList.add('wrong-match'); setTimeout(()=>rE.classList.remove('wrong-match'),500);}
    }
  }
}

// PROGRESS
function updateProgress() {
  const pct = totalQ > 0 ? (score/totalQ)*100 : 0;
  document.getElementById('progress-fill').style.width = pct + '%';
}

// CONFETTI
function spawnConfetti(elem) {
  const rect = elem.getBoundingClientRect();
  const colors = ['#4f8ef7','#a855f7','#22d3a5','#f7c94f','#f75f5f'];
  for (let i = 0; i < 10; i++) {
    const c = document.createElement('div');
    c.className = 'confetti-piece';
    c.style.cssText = `left:${rect.left+rect.width/2+(Math.random()-0.5)*40}px;top:${rect.top}px;background:${colors[Math.floor(Math.random()*colors.length)]};transform:rotate(${Math.random()*360}deg);animation-delay:${Math.random()*0.3}s`;
    document.body.appendChild(c);
    setTimeout(()=>c.remove(), 1500);
  }
}

// RESULTS
function showResults() {
  clearInterval(timer);
  const pct = totalQ > 0 ? Math.round((score/totalQ)*100) : 0;
  document.getElementById('result-pct').textContent = pct + '%';
  setTimeout(() => {
    const offset = 440 - (pct/100)*440;
    document.getElementById('ring-circle').style.strokeDashoffset = offset;
  }, 100);
  let title, sub;
  if (pct >= 90) { title = '🏆 Outstanding!'; sub = `You scored ${score}/${totalQ}. Absolutely brilliant work!`; }
  else if (pct >= 70) { title = '🎉 Well done!'; sub = `You scored ${score}/${totalQ}. Great job — keep pushing for 100%!`; }
  else if (pct >= 50) { title = '💪 Good effort!'; sub = `You scored ${score}/${totalQ}. You're on the right track. Try again!`; }
  else { title = '📚 Keep studying!'; sub = `You scored ${score}/${totalQ}. Review the material and give it another shot.`; }
  document.getElementById('result-title').textContent = title;
  document.getElementById('result-sub').textContent = sub;
  showScreen('results-screen');
}
</script>
</body>
</html>
