# Index.html
Habit Tracker (Offline Version)

A simple and clean Habit Tracker web app built using HTML, CSS, and JavaScript.

## Features
- Add daily tasks
- Mark tasks as completed or missed
- Calendar-based task tracking
- Weekly, monthly, yearly analytics
- Pie chart with completion percentage
- Works offline using local storage

## Tech Stack
- HTML
- CSS
- JavaScript

## Future Improvements
- Login system
- Cloud sync
- Notifications
- Android app version

## Author
S SUNERA


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Habit Tracker</title>

<style>
body {
  font-family: Arial;
  margin: 0;
  background: linear-gradient(135deg,#667eea,#764ba2);
  color: white;
}

header {
  text-align: center;
  padding: 20px;
  font-size: 24px;
}

.container {
  max-width: 900px;
  margin: auto;
  padding: 15px;
}

.card {
  background: rgba(0,0,0,0.4);
  padding: 15px;
  border-radius: 12px;
  margin-top: 15px;
}

input, button, select {
  padding: 10px;
  border-radius: 8px;
  border: none;
  margin: 5px;
}

button {
  background: #00f5a0;
  font-weight: bold;
}

.task {
  display: flex;
  justify-content: space-between;
  margin-top: 10px;
}

.done { color: #00ff88; }
.fail { color: #ff4d6d; }

canvas {
  background: white;
  border-radius: 10px;
  margin-top: 10px;
}

.calendar-grid {
  display: grid;
  grid-template-columns: repeat(7,1fr);
  gap: 5px;
  margin-top: 10px;
}

.day {
  padding: 10px;
  text-align: center;
  background: #1e293b;
  border-radius: 8px;
  cursor: pointer;
}

.active { background: #00f5a0; color: black; }
.hasTask { border: 2px solid yellow; }

</style>
</head>
<body>

<header>📅 Habit Tracker</header>

<div class="container">

<div class="card">
<h3>Add Task</h3>
<input id="taskInput" placeholder="Enter task">
<button onclick="addTask()">Add</button>
</div>

<div class="card">
<h3>Calendar</h3>
<button onclick="changeMonth(-1)">⬅</button>
<span id="monthYear"></span>
<button onclick="changeMonth(1)">➡</button>
<div id="calendar" class="calendar-grid"></div>
</div>

<div class="card">
<h3>Tasks</h3>
<div id="taskList"></div>
</div>

<div class="card">
<h3>Analytics</h3>
<select id="mode" onchange="drawChart()">
<option value="day">Day</option>
<option value="week">Week</option>
<option value="month">Month</option>
<option value="year">Year</option>
</select>
<canvas id="chart" width="300" height="300"></canvas>
</div>

</div>

<script>
let tasks = JSON.parse(localStorage.getItem("tasks")) || [];
let currentDate = new Date();
let selectedDate = new Date().toDateString();

function save() {
  localStorage.setItem("tasks", JSON.stringify(tasks));
}

function addTask() {
  let text = document.getElementById("taskInput").value;
  if (!text) return;

  tasks.push({
    text,
    status: "pending",
    date: selectedDate
  });

  document.getElementById("taskInput").value = "";
  save();
  render();
}

// ✅ NEW DELETE FUNCTION
function deleteTask(index) {
  tasks.splice(index, 1);
  save();
  render();
}

function update(i, status) {
  tasks[i].status = status;
  save();
  render();
}

function render() {
  let list = document.getElementById("taskList");
  list.innerHTML = "";

  tasks.forEach((t, i) => {
    if (t.date !== selectedDate) return;

    let div = document.createElement("div");
    div.className = "task";

    let span = document.createElement("span");
    span.textContent = t.text;

    if (t.status === "done") span.classList.add("done");
    if (t.status === "fail") span.classList.add("fail");

    let btns = document.createElement("div");

    let doneBtn = document.createElement("button");
    doneBtn.textContent = "✔";
    doneBtn.onclick = () => update(i, "done");

    let failBtn = document.createElement("button");
    failBtn.textContent = "✖";
    failBtn.onclick = () => update(i, "fail");

    // ✅ NEW DELETE BUTTON
    let deleteBtn = document.createElement("button");
    deleteBtn.textContent = "🗑";
    deleteBtn.onclick = () => deleteTask(i);

    btns.appendChild(doneBtn);
    btns.appendChild(failBtn);
    btns.appendChild(deleteBtn);

    div.appendChild(span);
    div.appendChild(btns);
    list.appendChild(div);
  });

  drawChart();
}

function createCalendar() {
  const cal = document.getElementById("calendar");
  cal.innerHTML = "";

  const year = currentDate.getFullYear();
  const month = currentDate.getMonth();

  document.getElementById("monthYear").innerText =
    currentDate.toLocaleString("default", { month: "long", year: "numeric" });

  const firstDay = new Date(year, month, 1).getDay();
  const daysInMonth = new Date(year, month + 1, 0).getDate();

  for (let i = 0; i < firstDay; i++) {
    cal.appendChild(document.createElement("div"));
  }

  for (let d = 1; d <= daysInMonth; d++) {
    let date = new Date(year, month, d);
    let div = document.createElement("div");
    div.className = "day";
    div.textContent = d;

    let dateStr = date.toDateString();

    if (tasks.some(t => t.date === dateStr))
      div.classList.add("hasTask");

    if (dateStr === selectedDate)
      div.classList.add("active");

    div.onclick = () => {
      selectedDate = dateStr;
      render();
      createCalendar();
    };

    cal.appendChild(div);
  }
}

function changeMonth(val) {
  currentDate.setMonth(currentDate.getMonth() + val);
  createCalendar();
}

function filterTasks(mode) {
  let now = new Date();

  return tasks.filter(t => {
    let d = new Date(t.date);

    if (mode === "day")
      return d.toDateString() === selectedDate;

    if (mode === "week")
      return (now - d) <= 7 * 86400000;

    if (mode === "month")
      return (now - d) <= 30 * 86400000;

    if (mode === "year")
      return (now - d) <= 365 * 86400000;
  });
}

function drawChart() {
  let ctx = document.getElementById("chart").getContext("2d");
  ctx.clearRect(0, 0, 300, 300);

  let mode = document.getElementById("mode").value;
  let filtered = filterTasks(mode);

  let done = filtered.filter(t => t.status === "done").length;
  let fail = filtered.filter(t => t.status === "fail").length;

  let total = done + fail || 1;
  let angle = (done / total) * 2 * Math.PI;

  ctx.beginPath();
  ctx.moveTo(150,150);
  ctx.arc(150,150,100,0,angle);
  ctx.fillStyle = "green";
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(150,150);
  ctx.arc(150,150,100,angle,2*Math.PI);
  ctx.fillStyle = "red";
  ctx.fill();

  let percent = Math.round((done/total)*100);
  ctx.fillStyle = "black";
  ctx.font = "18px Arial";
  ctx.fillText(percent + "%", 130, 150);
}

createCalendar();
render();
</script>

</body>
</html>
