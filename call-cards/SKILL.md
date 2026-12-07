---
name: call-cards
description: Build one-screen, click-to-expand call cards for a live sales call or meeting. Use for call prep, cue cards, talk tracks, or prepping someone else for a call.
---

# Call cards

A widescreen board of numbered cue cards to read during a live call. Cards sit in two rows that fill the screen and scroll inside. Click a card (or press its number) to read it large. A timer highlights the card for the current stretch of the call.

## 1. Gather before writing

Read everything provided: call notes, transcripts, decks, budgets, CRM records, past emails. Pull real facts only.

If these aren't clear from the material, ask in one round of questions:
- Who is on the call, who leads, and who reads the cards
- Date, time, length
- The one goal of the call
- The reader's background numbers and best accounts (for their intro)
- Anything still unknown that a card would otherwise need as a placeholder

Draft while waiting when time is short. List open items in the reply. Never leave brackets on a card unless they're meant to be filled live (like [her stores]).

## 2. The card set: 12 to 17 cards, less is more

Never 60 cards. Fold detail into fewer, richer cards; the click-to-expand view carries the depth.

**Timed cards, in call order** (data-start and data-end in minutes, with the NOW pill):
- 0 Opening or intro: the first 60 to 90 seconds, spoken word for word, ending with a question that hands the floor over. Then "Stop and let them talk. Card 1."
- 1 Ask first: discovery questions, numbered, with a "Listen for" note on what the answer changes
- 2 to 5 The core: what we found, the plan, options or money (only after discovery), proof
- Close: the decisions to lock, a "Close aloud" script, and "Lock before hanging up"

**Reference cards** (no timer, labeled by use):
- If they say / pocket answers: likely objections as a bold question, plain answer (.qa)
- Read the room: a table of signal and what to do (for difficult contacts)
- Do not say (class warn): guardrails, landmines, claims not to make
- Know the numbers: background figures, who's who, never recited
- Context: what happened before, so nothing surprises the reader
- Private notes (class private): forecasts, blind spots, leverage. Add "Don't screen share this page" to the header hint whenever a private card exists
- After the call: the follow-up deliverable and who gets what

Put the most-used cards at 0 to 9 so number keys reach them.

## 3. Writing rules

- Spoken lines go in .say blocks, in the reader's own voice, short enough to say in one breath.
- No em dashes. No jargon.
- Every number comes from a source document. Unconfirmed proposals get a * and a note on the private card.
- No claims you can't back: no guarantees, no results from other clients, no dates for outcomes.
- For difficult contacts: answers agree with the standard, never argue history, and park money or contract topics for the right person.
- Header meta: day, date, time with time zone, who, length. If the timer assumes a length, say so.

## 4. Build

One self-contained HTML page using the template below, unchanged in structure and style. Only the header text and the cards change. Card markup:

```html
<article class="card" tabindex="0" data-start="3" data-end="8">
  <div class="ch"><span class="num">0</span><span class="ct">Title</span><span class="nowpill">NOW</span><span class="time">3-8</span></div>
  <div class="cb">
    <div class="lab">Label</div>
    <div class="say"><p>Spoken line.</p></div>
    <div class="qa"><b>Question?</b>Answer.</div>
    <div class="tw"><table><tr><th>A</th><th>B</th></tr><tr><td>x</td><td class="n">$1</td></tr></table></div>
  </div>
</article>
```
Reference cards drop data-start, data-end and the nowpill. Add class warn or private to the article as needed.

### Template

```html
<title>[Name] Call Cards</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@500&display=swap">
<style>
:root{
  --bg:#eef1f4; --card:#ffffff; --fg:#1b2430; --muted:#5b6776; --line:#d6dce3;
  --accent:#1f6fb2; --accent-soft:#e3eefa; --now:#b45309; --now-soft:#fdf0dc;
  --warn:#b42318; --warn-soft:#fdecea; --private:#5b4bb2; --private-soft:#eeebfb;
  --font:"Inter",-apple-system,BlinkMacSystemFont,"Helvetica Neue",Arial,sans-serif;
  --mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace;
}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){
  --bg:#12161b; --card:#1b2129; --fg:#e6ebf1; --muted:#97a3b2; --line:#2c3540;
  --accent:#6aaee8; --accent-soft:#1d2e40; --now:#f0a64a; --now-soft:#3a2a14;
  --warn:#f28b82; --warn-soft:#3a1d1b; --private:#b3a8f0; --private-soft:#29243f; color-scheme:dark}}
:root[data-theme="dark"]{
  --bg:#12161b; --card:#1b2129; --fg:#e6ebf1; --muted:#97a3b2; --line:#2c3540;
  --accent:#6aaee8; --accent-soft:#1d2e40; --now:#f0a64a; --now-soft:#3a2a14;
  --warn:#f28b82; --warn-soft:#3a1d1b; --private:#b3a8f0; --private-soft:#29243f; color-scheme:dark}
*{box-sizing:border-box}
html,body{height:100%}
body{background:var(--bg);color:var(--fg);font-family:var(--font);font-size:14.5px;line-height:1.45;margin:0;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));padding-block:0 16px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:5;background:var(--bg);display:flex;flex-wrap:wrap;align-items:center;gap:10px 18px;padding-block:10px}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);z-index:10;background:var(--bg)}
h1{font-size:17px;margin:0;font-weight:700;letter-spacing:-.01em}
.meta{color:var(--muted);font-size:13px}
.timer{margin-left:auto;display:flex;align-items:center;gap:8px}
.clock{font-family:var(--mono);font-size:20px;font-variant-numeric:tabular-nums;min-width:4.2ch;text-align:right}
button{font:inherit;font-size:13px;font-weight:600;border:1px solid var(--line);background:var(--card);color:var(--fg);border-radius:6px;padding:6px 12px;cursor:pointer}
button:hover{border-color:var(--accent)}
button:focus-visible,.card:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.hint{color:var(--muted);font-size:12px}
.grid{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(340px,1fr));grid-auto-rows:max(420px,calc((100vh - 86px)/2))}
.card{background:var(--card);border:1px solid var(--line);border-radius:8px;display:flex;flex-direction:column;min-width:0;min-height:0;cursor:zoom-in;overflow:hidden}
.card.now{border-color:var(--now);box-shadow:0 0 0 2px var(--now)}
.card.private{border-color:var(--private)}
.card.warn{border-color:var(--warn)}
.ch{display:flex;align-items:baseline;gap:8px;padding:10px 14px 8px;border-bottom:1px solid var(--line)}
.num{font-family:var(--mono);font-size:12px;color:var(--accent);background:var(--accent-soft);border-radius:4px;padding:1px 6px;flex:none}
.private .num{color:var(--private);background:var(--private-soft)}
.warn .num{color:var(--warn);background:var(--warn-soft)}
.ct{font-weight:700;font-size:15px;flex:1;min-width:0;text-wrap:balance}
.time{font-family:var(--mono);font-size:12px;color:var(--muted);flex:none}
.now .time{color:var(--now);font-weight:700}
.nowpill{display:none;font-size:11px;font-weight:700;letter-spacing:.06em;color:var(--now);background:var(--now-soft);border-radius:4px;padding:1px 6px}
.now .nowpill{display:inline}
.cb{padding:10px 14px 14px;overflow:auto;min-height:0;flex:1}
.cb>*:first-child{margin-top:0}
.lab{font-size:11px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--muted);margin:12px 0 4px}
.say{border-left:3px solid var(--accent);padding:2px 0 2px 10px;margin:4px 0}
.say p{margin:0 0 7px}
p{margin:0 0 8px}
ul,ol{margin:0 0 8px;padding-left:20px}
li{margin:2px 0}
table{border-collapse:collapse;width:100%;font-size:13px;margin:4px 0 8px}
th,td{border-bottom:1px solid var(--line);padding:4px 6px 4px 0;text-align:left;vertical-align:top}
th{font-size:11px;letter-spacing:.06em;text-transform:uppercase;color:var(--muted);font-weight:700}
td.n{font-variant-numeric:tabular-nums;white-space:nowrap}
.tw{overflow-x:auto}
.qa{margin:0 0 10px}
.qa b{display:block}
.overlay{position:fixed;inset:0;z-index:20;background:rgba(10,14,20,.55);display:flex;align-items:center;justify-content:center;padding:max(24px,env(safe-area-inset-top,0px)) max(16px,env(safe-area-inset-right,0px)) max(24px,env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-left,0px))}
.overlay .card{width:min(980px,100%);max-height:100%;cursor:default;font-size:18px}
.overlay .ct{font-size:22px}
.overlay table{font-size:16px}
.ov-nav{display:flex;gap:8px;padding:8px 14px;border-top:1px solid var(--line);justify-content:space-between;align-items:center}
@media (max-width:700px){.grid{grid-auto-rows:auto}.card{max-height:none}.cb{overflow:visible}.timer{margin-left:0}}
@media (prefers-reduced-motion:no-preference){.card{transition:border-color .2s,box-shadow .2s}}
</style>

<header>
  <h1>[Name] call cards</h1>
  <span class="meta">[Day Date, Time TZ]. [Who]. [Length].</span>
  <span class="hint">Click a card or press 0 to 9 to read it large. Esc closes. Arrows move.</span>
  <div class="timer"><span class="clock" id="clock">00:00</span><button id="startBtn" type="button">Start</button><button id="resetBtn" type="button">Reset</button></div>
</header>

<main class="grid" id="grid">
  <!-- cards -->
</main>

<script>
(function(){
  const cards=[...document.querySelectorAll('#grid > .card')];
  let startAt=null, elapsed=0, tick=null;
  const clock=document.getElementById('clock'), startBtn=document.getElementById('startBtn'), resetBtn=document.getElementById('resetBtn');
  function secs(){return elapsed+(startAt?(Date.now()-startAt)/1000:0)}
  function render(){
    const s=Math.floor(secs()), m=Math.floor(s/60);
    clock.textContent=String(m).padStart(2,'0')+':'+String(s%60).padStart(2,'0');
    const running=startAt!==null||elapsed>0;
    cards.forEach(c=>{
      const a=c.dataset.start, b=c.dataset.end;
      const on=running&&a!==undefined&&s/60>=+a&&s/60<+b;
      c.classList.toggle('now',on);
    });
  }
  startBtn.addEventListener('click',()=>{
    if(startAt){elapsed=secs();startAt=null;clearInterval(tick);startBtn.textContent='Resume'}
    else{startAt=Date.now();tick=setInterval(render,1000);startBtn.textContent='Pause'}
    render();
  });
  resetBtn.addEventListener('click',()=>{startAt=null;elapsed=0;clearInterval(tick);startBtn.textContent='Start';render()});
  render();
  let overlay=null, idx=-1;
  function open(i){
    close();
    idx=(i+cards.length)%cards.length;
    overlay=document.createElement('div');overlay.className='overlay';
    const copy=cards[idx].cloneNode(true);copy.removeAttribute('tabindex');
    const nav=document.createElement('div');nav.className='ov-nav';
    nav.innerHTML='<button type="button" data-d="-1">Previous</button><span class="hint">Esc to close</span><button type="button" data-d="1">Next</button>';
    copy.appendChild(nav);overlay.appendChild(copy);document.body.appendChild(overlay);
    nav.addEventListener('click',e=>{const d=e.target.dataset.d;if(d)open(idx+(+d))});
    overlay.addEventListener('click',e=>{if(e.target===overlay)close()});
  }
  function close(){if(overlay){overlay.remove();overlay=null}}
  cards.forEach((c,i)=>{
    c.addEventListener('click',()=>open(i));
    c.addEventListener('keydown',e=>{if(e.key==='Enter')open(i)});
  });
  document.addEventListener('keydown',e=>{
    if(e.metaKey||e.ctrlKey||e.altKey)return;
    if(e.key==='Escape'){close();return}
    if(overlay&&e.key==='ArrowRight'){open(idx+1);return}
    if(overlay&&e.key==='ArrowLeft'){open(idx-1);return}
    if(/^[0-9]$/.test(e.key)){open(+e.key)}
  });
})();
</script>
```

## 5. Check, publish, deliver

1. If a browser tool is available, open the page at widescreen size: no script errors, cards fill two rows, press 0 and confirm the large view opens.
2. Publish it as an artifact so it opens from a link in any browser. Later edits republish to the same artifact so the link stays the same.
3. To share with someone else, use the artifact's Share menu. PDFs and emailed HTML attachments don't work for this.
4. Reply in a few lines: what's on which cards, any assumptions (timer length, unconfirmed numbers), and what to confirm before the call.
