
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FocusFlow | Workspace</title>

<style>
:root {
  --bg:#090c16;
  --panel:#111827;
  --panel2:#1b2538;
  --border:#29344a;
  --text:#eef2ff;
  --muted:#8c9ab5;
  --purple:#8978ff;
  --green:#4ce0a2;
  --red:#ff7489;
  --orange:#ffbd69;
}

* { box-sizing:border-box; }

body {
  margin:0;
  padding:24px 16px;
  background:var(--bg);
  color:var(--text);
  font-family:system-ui,-apple-system,sans-serif;
}

main {
  max-width:900px;
  margin:auto;
}

header {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:35px;
}

.logo {
  font-size:25px;
  font-weight:850;
  letter-spacing:-1px;
}

.logo span { color:var(--purple); }

.tag {
  font-size:11px;
  background:#201b40;
  color:#b9adff;
  padding:8px 12px;
  border-radius:20px;
}

h1 {
  font-size:32px;
  letter-spacing:-1px;
  margin:0;
}

.subtitle {
  color:var(--muted);
  margin:8px 0 25px;
}

.stats {
  display:grid;
  grid-template-columns:repeat(3,1fr);
  gap:14px;
}

.card {
  background:var(--panel);
  border:1px solid var(--border);
  border-radius:17px;
  padding:20px;
  margin-bottom:18px;
}

.stat {
  font-size:28px;
  font-weight:800;
  margin:12px 0 5px;
}

.stat-label {
  font-size:12px;
  color:var(--muted);
}

.icon {
  color:var(--purple);
  font-size:20px;
}

h2 {
  font-size:17px;
  margin:0 0 18px;
}

h3 {
  font-size:14px;
  margin:0;
}

.progress {
  height:9px;
  background:var(--panel2);
  border-radius:20px;
  overflow:hidden;
  margin:15px 0;
}

.fill {
  height:100%;
  width:0%;
  background:linear-gradient(90deg,#7261ff,#4ce0a2);
  border-radius:20px;
  transition:width .5s ease;
}

.progress-info {
  display:flex;
  justify-content:space-between;
  font-size:12px;
  color:var(--muted);
}

.timer-card {
  text-align:center;
  padding:28px 20px;
}

.modes {
  display:flex;
  justify-content:center;
  gap:8px;
  flex-wrap:wrap;
  margin-bottom:25px;
}

button,select,input {
  font:inherit;
}

button {
  cursor:pointer;
  border:0;
  border-radius:10px;
  padding:11px 16px;
  color:white;
  background:var(--purple);
  font-weight:650;
}

button.secondary {
  background:var(--panel2);
  border:1px solid var(--border);
}

button.active {
  background:#5545b2;
}

.time {
  font-size:clamp(55px,15vw,85px);
  font-weight:850;
  letter-spacing:-4px;
  font-variant-numeric:tabular-nums;
}

.timer-label {
  color:var(--muted);
  font-size:13px;
  margin-bottom:12px;
}

.timer-controls {
  display:flex;
  justify-content:center;
  gap:10px;
  margin-top:20px;
}

.form {
  display:grid;
  grid-template-columns:1fr 130px 120px auto;
  gap:9px;
  margin-bottom:20px;
}

input,select {
  background:var(--panel2);
  border:1px solid var(--border);
  border-radius:10px;
  color:var(--text);
  padding:12px;
  min-width:0;
  width:100%;
}

input:focus,select:focus {
  outline:1px solid var(--purple);
}

.task {
  display:flex;
  align-items:center;
  gap:12px;
  padding:15px 0;
  border-bottom:1px solid var(--border);
  animation:appear .25s ease;
}

@keyframes appear {
  from { opacity:0; transform:translateY(5px); }
  to { opacity:1; transform:translateY(0); }
}

.task:last-child {
  border-bottom:none;
}

.check {
  width:19px;
  height:19px;
  accent-color:var(--green);
  flex-shrink:0;
}

.task-content {
  flex:1;
  min-width:0;
}

.task-title {
  font-size:14px;
  overflow-wrap:anywhere;
}

.task.done .task-title {
  text-decoration:line-through;
  color:var(--muted);
}

.meta {
  display:flex;
  gap:7px;
  flex-wrap:wrap;
  margin-top:7px;
}

.pill {
  font-size:10px;
  padding:4px 8px;
  border-radius:20px;
  background:var(--panel2);
  color:var(--muted);
}

.high { color:var(--red); }
.medium { color:var(--orange); }
.low { color:var(--green); }

.delete {
  background:transparent;
  color:var(--muted);
  padding:8px;
}

.delete:hover { color:var(--red); }

.empty {
  color:var(--muted);
  text-align:center;
  padding:25px;
}

.section-head {
  display:flex;
  justify-content:space-between;
  align-items:center;
  margin-bottom:18px;
}

footer {
  text-align:center;
  color:var(--muted);
  font-size:11px;
  padding:20px;
}

@media(max-width:650px) {
  .stats { gap:8px; }
  .card { padding:16px; }
  .stat { font-size:24px; }
  .form {
    grid-template-columns:1fr 1fr;
  }
  .form input { grid-column:1/-1; }
  .form button { grid-column:1/-1; }
  h1 { font-size:27px; }
}

</style>
</head>

<body>
<main>

<header>
  <div class="logo">Focus<span>Flow.</span></div>
  <div class="tag">PERSONAL WORKSPACE</div>
</header>

<h1>Good to see you.</h1>
<p class="subtitle">Organise your day. Focus on what matters.</p>

<div class="stats">
  <div class="card">
    <div class="icon">◎</div>
    <div class="stat" id="total">0</div>
    <div class="stat-label">Total tasks</div>
  </div>
  <div class="card">
    <div class="icon">✓</div>
    <div class="stat" id="completed">0</div>
    <div class="stat-label">Completed</div>
  </div>
  <div class="card">
    <div class="icon">◷</div>
    <div class="stat" id="sessions">0</div>
    <div class="stat-label">Focus sessions</div>
  </div>
</div>

<section class="card">
  <div class="section-head">
    <h2>Daily progress</h2>
    <span class="pill" id="percent">0%</span>
  </div>

  <div class="progress">
    <div class="fill" id="fill"></div>
  </div>

  <div class="progress-info">
    <span id="progressText">0 of 0 tasks completed</span>
    <span>Keep going!</span>
  </div>
</section>

<section class="card timer-card">
  <h2>Focus timer</h2>

  <div class="modes">
    <button class="active" onclick="setMode(25,this)">Focus · 25m</button>
    <button class="secondary" onclick="setMode(5,this)">Short break · 5m</button>
    <button class="secondary" onclick="setMode(15,this)">Long break · 15m</button>
  </div>

  <div class="timer-label" id="timerLabel">Ready when you are</div>
  <div class="time" id="time">25:00</div>

  <div class="timer-controls">
    <button id="start" onclick="toggleTimer()">Start focus</button>
    <button class="secondary" onclick="resetTimer()">Reset</button>
  </div>
</section>

<section class="card">
  <div class="section-head">
    <h2>My tasks</h2>
    <span class="pill" id="remaining">0 remaining</span>
  </div>

  <form class="form" id="form">
    <input id="taskInput" maxlength="150"
      placeholder="Add a new task..." required>

    <select id="category">
      <option>Study</option>
      <option>Personal</option>
      <option>Work</option>
      <option>Other</option>
    </select>

    <select id="priority">
      <option value="Medium">Medium priority</option>
      <option value="High">High priority</option>
      <option value="Low">Low priority</option>
    </select>

    <button type="submit">+ Add task</button>
  </form>

  <div id="taskList"></div>
</section>

<footer>FocusFlow v2.0 · Made for productivity</footer>

</main>

<script>
const $ = id => document.getElementById(id);

let tasks = [];
let sessions = Number(localStorage.getItem("ff_sessions")) || 0;
let mode = 25;
let seconds = 1500;
let running = false;
let interval = null;

try {
  tasks = JSON.parse(localStorage.getItem("ff_tasks")) || [];
} catch {
  tasks = [];
}

function save() {
  localStorage.setItem("ff_tasks",JSON.stringify(tasks));
}

function render() {
  const list = $("taskList");
  list.innerHTML = "";

  if (!tasks.length) {
    list.innerHTML =
      '<div class="empty">No tasks yet. Add one above to get started.</div>';
  }

  tasks.forEach(task => {
    const row = document.createElement("div");
    row.className = "task" + (task.done ? " done" : "");

    const check = document.createElement("input");
    check.type = "checkbox";
    check.className = "check";
    check.checked = task.done;
    check.setAttribute("aria-label","Complete task");

    check.onchange = () => {
      task.done = check.checked;
      save();
      render();
    };

    const content = document.createElement("div");
    content.className = "task-content";

    const title = document.createElement("div");
    title.className = "task-title";
    title.textContent = task.text;

    const meta = document.createElement("div");
    meta.className = "meta";

    const cat = document.createElement("span");
    cat.className = "pill";
    cat.textContent = task.category;

    const pri = document.createElement("span");
    pri.className = "pill " + task.priority.toLowerCase();
    pri.textContent = task.priority + " priority";

    meta.append(cat,pri);
    content.append(title,meta);

    const del = document.createElement("button");
    del.className = "delete";
    del.textContent = "✕";
    del.setAttribute("aria-label","Delete task");

    del.onclick = () => {
      tasks = tasks.filter(t => t.id !== task.id);
      save();
      render();
    };

    row.append(check,content,del);
    list.appendChild(row);
  });

  const done = tasks.filter(t => t.done).length;
  const percent = tasks.length ? Math.round(done/tasks.length*100) : 0;

  $("total").textContent = tasks.length;
  $("completed").textContent = done;
  $("sessions").textContent = sessions;
  $("percent").textContent = percent + "%";
  $("fill").style.width = percent + "%";
  $("progressText").textContent = done + " of " + tasks.length + " tasks completed";
  $("remaining").textContent = (tasks.length-done) + " remaining";
}

$("form").onsubmit = e => {
  e.preventDefault();

  const text = $("taskInput").value.trim();
  if (!text) return;

  tasks.push({
    id:Date.now(),
    text,
    category:$("category").value,
    priority:$("priority").value,
    done:false
  });

  save();
  render();
  $("taskInput").value = "";
};

function updateTime() {
  const m = Math.floor(seconds/60);
  const s = seconds%60;

  $("time").textContent =
    String(m).padStart(2,"0") + ":" +
    String(s).padStart(2,"0");

  document.title = $("time").textContent + " | FocusFlow";
}

function setMode(minutes,button) {
  stopTimer();
  mode = minutes;
  seconds = minutes*60;

  document.querySelectorAll(".modes button")
    .forEach(b => {
      b.classList.remove("active");
      b.classList.add("secondary");
    });

  button.classList.add("active");
  button.classList.remove("secondary");

  $("timerLabel").textContent =
    minutes === 25 ? "Ready when you are" : "Take a breather";

  updateTime();
}

function toggleTimer() {
  if (running) {
    stopTimer();
    return;
  }

  running = true;
  $("start").textContent = "Pause";

  interval = setInterval(() => {
    seconds--;

    if (seconds <= 0) {
      seconds = 0;
      stopTimer();

      if (mode === 25) {
        sessions++;
        localStorage.setItem("ff_sessions",sessions);
        $("timerLabel").textContent = "Focus session completed!";
      } else {
        $("timerLabel").textContent = "Break finished!";
      }

      render();
      alert("Timer finished! Great work.");
    }

    updateTime();
  },1000);
}

function stopTimer() {
  running = false;
  clearInterval(interval);
  interval = null;
  $("start").textContent = "Start focus";
}

function resetTimer() {
  stopTimer();
  seconds = mode*60;
  updateTime();
}

render();
updateTime();
</script>

</body>
</html>
