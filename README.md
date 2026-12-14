
<!DOCTYPE html>
<html lang="ja">
<head><link rel="icon" href="IMG_0466.jpeg">
<link rel="apple-touch-icon" href="IMG_0466.jpeg">
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#fff9c9">
<title>My Daily Planner</title>

<style>
* {
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
}

html {
  min-height: 100%;
  background: #fff9c9;
}

body {
  margin: 0;
  padding:
    max(12px, env(safe-area-inset-top))
    14px
    max(35px, env(safe-area-inset-bottom));
  font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
  color: #514b47;
  background-color: #fff9c9;
  background-image: url("IMG_0465.jpeg");
  background-position: center top;
  background-size: cover;
  background-attachment: scroll;
  background-repeat: no-repeat;
  min-height: 100vh;
  min-height: 100dvh;
}

.container {
  width: 100%;
  max-width: 560px;
  margin: 0 auto;
}

header {
  text-align: center;
  padding: 24px 8px 20px;
}

header h1 {
  font-family: Georgia, serif;
  font-size: clamp(27px, 8vw, 34px);
  font-weight: normal;
  margin: 0 0 8px;
  color: #514b47;
}

header p {
  font-size: 11px;
  letter-spacing: 2px;
  color: #81766d;
  margin: 0;
}

.panel {
  background: rgba(255,255,255,.91);
  border: 1px solid rgba(255,255,255,.95);
  border-radius: 20px;
  padding: 19px 16px;
  margin-bottom: 16px;
  box-shadow: 0 6px 22px rgba(80,60,40,.08);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
}

h2 {
  font-size: 16px;
  margin: 0 0 16px;
}

.inputs {
  display: flex;
  flex-direction: column;
  gap: 11px;
}

input, button {
  font: inherit;
}

.inputs input {
  width: 100%;
  min-width: 0;
  min-height: 49px;
  padding: 12px 13px;
  border: 1px solid #e8dfd8;
  border-radius: 12px;
  background: #fff;
  color: #514b47;
  font-size: 16px;
  appearance: none;
  -webkit-appearance: none;
}

button {
  border: 0;
  border-radius: 13px;
  min-height: 48px;
  padding: 12px 18px;
  background: #9b8878;
  color: white;
  font-weight: 600;
  font-size: 15px;
  cursor: pointer;
  touch-action: manipulation;
}

button:active {
  opacity: .75;
  transform: scale(.99);
}

.add {
  width: 100%;
  margin-top: 13px;
}

.task-group {
  margin-bottom: 19px;
}

.date-title {
  font-size: 14px;
  font-weight: 600;
  padding: 10px 3px;
  border-bottom: 1px solid #e5dcd4;
  margin-bottom: 7px;
}

.task {
  display: flex;
  align-items: center;
  gap: 11px;
  padding: 14px 2px;
  border-bottom: 1px solid #eee9e4;
  min-width: 0;
}

.task input[type=checkbox] {
  width: 23px;
  height: 23px;
  accent-color: #9b8878;
  flex-shrink: 0;
}

.task-info {
  flex: 1;
  min-width: 0;
}

.task-name {
  font-size: 15px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.task-time {
  font-size: 13px;
  color: #9a8d83;
  margin-top: 4px;
}

.task.done .task-name {
  text-decoration: line-through;
  color: #aaa;
}

.delete {
  min-height: 38px;
  padding: 7px 11px;
  background: #f2eeea;
  color: #88796e;
  font-size: 12px;
  flex-shrink: 0;
}

.empty {
  text-align: center;
  color: #a99d93;
  padding: 28px 5px;
  font-size: 14px;
}

.tools {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.tools button {
  width: 100%;
  background: #eee8e2;
  color: #75675c;
  font-size: 14px;
}

#imageInput {
  display: none;
}

.notice {
  font-size: 12px;
  color: #94877d;
  line-height: 1.8;
  margin: 12px 0 0;
}

#notify {
  width: 100%;
}

@media (min-width: 600px) {
  body {
    padding: 25px 20px 50px;
  }

  .panel {
    padding: 22px;
  }

  .inputs {
    display: grid;
    grid-template-columns: 1fr 1.3fr 1fr;
  }

  .tools {
    flex-direction: row;
  }
}

@media (prefers-reduced-motion: no-preference) {
  button {
    transition: opacity .15s, transform .15s;
  }
}
</style>
</head>

<body>
<div class="container">

<header>
  <h1>My Daily Planner</h1>
  <p>MAKE EVERY DAY SPECIAL ♡</p>
</header>

<section class="panel">
  <h2>✎ 今日の予定を追加</h2>

  <div class="inputs">
    <input type="date" id="date">
    <input type="text" id="task" placeholder="やることを入力">
    <input type="time" id="time">
  </div>

  <button class="add" id="add">＋ 予定を追加</button>
  <p class="notice">日付・やること・時間を入力して追加してね。</p>
</section>

<section class="panel">
  <h2>♡ My Schedule</h2>
  <div id="list"></div>
</section>

<section class="panel">
  <h2>✿ 背景をカスタマイズ</h2>

  <div class="tools">
    <button id="chooseBg">画像を選ぶ</button>
    <button id="resetBg">元の背景に戻す</button>
    <input type="file" id="imageInput" accept="image/*">
  </div>

  <p class="notice">
    好きな写真を選んで背景に設定できるよ。
    元の背景は最初に設定した画像だよ。
  </p>
</section>

<section class="panel">
  <h2>♡ リマインダー通知</h2>
  <button id="notify">通知を許可する</button>
  <p class="notice">
    通知を許可すると、予定の時間にお知らせするよ。
    通知を受け取るにはアプリの画面を開いておいてね。
  </p>
</section>

</div>

<script>
const $ = id => document.getElementById(id);
const defaultBackground = "IMG_0465.jpeg";

function localDate(d) {
  const y = d.getFullYear();
  const m = String(d.getMonth()+1).padStart(2,"0");
  const day = String(d.getDate()).padStart(2,"0");
  return `${y}-${m}-${day}`;
}

$("date").value = localDate(new Date());

let tasks = [];

try {
  tasks = JSON.parse(localStorage.getItem("plannerTasks") || "[]");
  if (!Array.isArray(tasks)) tasks = [];
} catch(e) {
  tasks = [];
}

function save() {
  localStorage.setItem("plannerTasks", JSON.stringify(tasks));
}

function setBackground(data) {
  document.body.style.backgroundImage = `url("${data}")`;
}

function setDefaultBackground() {
  document.body.style.backgroundImage = `url("${defaultBackground}")`;
}

function render() {
  const list = $("list");
  list.innerHTML = "";

  if (tasks.length === 0) {
    list.innerHTML = '<div class="empty">まだ予定はありません ♡</div>';
    return;
  }

  const dates = [...new Set(tasks.map(t => t.date))].sort();

  dates.forEach(date => {
    const group = document.createElement("div");
    group.className = "task-group";

    const heading = document.createElement("div");
    heading.className = "date-title";
    heading.textContent = date;
    group.appendChild(heading);

    tasks.filter(t => t.date === date)
      .sort((a,b) => a.time.localeCompare(b.time))
      .forEach(t => {
        const row = document.createElement("div");
        row.className = "task" + (t.done ? " done" : "");

        const check = document.createElement("input");
        check.type = "checkbox";
        check.checked = t.done;
        check.setAttribute("aria-label", "完了");

        check.addEventListener("change", () => {
          t.done = check.checked;
          save();
          render();
        });

        const info = document.createElement("div");
        info.className = "task-info";

        const name = document.createElement("div");
        name.className = "task-name";
        name.textContent = t.name;

        const time = document.createElement("div");
        time.className = "task-time";
        time.textContent = "⏰ " + t.time;

        info.append(name, time);

        const del = document.createElement("button");
        del.className = "delete";
        del.textContent = "削除";

        del.addEventListener("click", () => {
          if (confirm("この予定を削除する？")) {
            tasks = tasks.filter(x => x.id !== t.id);
            save();
            render();
          }
        });

        row.append(check, info, del);
        group.appendChild(row);
      });

    list.appendChild(group);
  });
}

$("add").addEventListener("click", () => {
  const date = $("date").value;
  const name = $("task").value.trim();
  const time = $("time").value;

  if (!date || !name || !time) {
    alert("日付・やること・時間を入力してね。");
    return;
  }

  tasks.push({
    id: Date.now() + Math.random(),
    date,
    name,
    time,
    done: false
  });

  save();
  render();
  $("task").value = "";
});

$("chooseBg").addEventListener("click", () => {
  $("imageInput").click();
});

$("imageInput").addEventListener("change", e => {
  const file = e.target.files[0];
  if (!file) return;

  if (!file.type.startsWith("image/")) {
    alert("画像ファイルを選んでね。");
    return;
  }

  const reader = new FileReader();

  reader.onload = () => {
    const img = new Image();

    img.onload = () => {
      const canvas = document.createElement("canvas");
      const scale = Math.min(1, 1400 / img.width);

      canvas.width = img.width * scale;
      canvas.height = img.height * scale;

      canvas.getContext("2d").drawImage(
        img, 0, 0, canvas.width, canvas.height
      );

      const data = canvas.toDataURL("image/jpeg", 0.78);

      try {
        localStorage.setItem("plannerBg", data);
        setBackground(data);
      } catch(err) {
        alert("画像が大きすぎるみたい。別の画像を試してね。");
      }
    };

    img.src = reader.result;
  };

  reader.readAsDataURL(file);
});

try {
  const bg = localStorage.getItem("plannerBg");
  if (bg) setBackground(bg);
  else setDefaultBackground();
} catch(e) {
  setDefaultBackground();
}

$("resetBg").addEventListener("click", () => {
  try {
    localStorage.removeItem("plannerBg");
  } catch(e) {}

  setDefaultBackground();
  $("imageInput").value = "";
});

$("notify").addEventListener("click", async () => {
  if (!("Notification" in window)) {
    alert("この環境では通知に対応していません。");
    return;
  }

  const result = await Notification.requestPermission();

  if (result === "granted") {
    alert("通知を許可しました！");
    checkReminders();
  } else {
    alert("端末の設定で通知を許可してください。");
  }
});

const notified = new Set();

function checkReminders() {
  if (!("Notification" in window) ||
      Notification.permission !== "granted") return;

  const now = new Date();
  const date = localDate(now);
  const time =
    String(now.getHours()).padStart(2,"0") + ":" +
    String(now.getMinutes()).padStart(2,"0");

  tasks.forEach(t => {
    const key = String(t.id);

    if (!t.done && t.date === date && t.time === time &&
        !notified.has(key)) {
      new Notification("My Daily Planner ♡", {
        body: "予定の時間だよ！ " + t.name
      });

      notified.add(key);
    }
  });
}

setInterval(checkReminders, 15000);
render();
</script>
</body>
</html>
