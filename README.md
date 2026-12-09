# 6-8th-grade
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тест: Прямая пропорция — 6 класс</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-400-normal.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/fontsource/fonts/inter@latest/latin-700-normal.css">
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'Inter', sans-serif;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    padding: 20px;
    color: #2d3748;
  }
  .container {
    max-width: 780px;
    margin: 0 auto;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 20px 60px rgba(0,0,0,0.2);
    overflow: hidden;
  }
  .header {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #fff;
    padding: 30px 40px;
    text-align: center;
  }
  .header h1 { font-size: 26px; margin-bottom: 8px; }
  .header p { opacity: 0.9; font-size: 15px; }
  .progress-wrap {
    padding: 20px 40px 0;
    background: #f7fafc;
  }
  .progress-info {
    display: flex;
    justify-content: space-between;
    font-size: 13px;
    color: #718096;
    margin-bottom: 8px;
    font-weight: 700;
  }
  .progress-bar {
    height: 8px;
    background: #e2e8f0;
    border-radius: 4px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: linear-gradient(90deg, #667eea, #764ba2);
    width: 0%;
    transition: width 0.4s ease;
  }
  .content { padding: 30px 40px 40px; }
  .question { animation: fadeIn 0.4s ease; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .q-number {
    display: inline-block;
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    font-weight: 700;
    margin-bottom: 14px;
  }
  .q-text {
    font-size: 18px;
    line-height: 1.5;
    margin-bottom: 22px;
    font-weight: 600;
  }
  .q-hint {
    font-size: 13px;
    color: #718096;
    margin-bottom: 16px;
    font-style: italic;
  }
  .options { display: flex; flex-direction: column; gap: 10px; }
  .option {
    background: #f7fafc;
    border: 2px solid #e2e8f0;
    padding: 14px 18px;
    border-radius: 12px;
    cursor: pointer;
    transition: all 0.2s;
    font-size: 15px;
    text-align: left;
    font-family: inherit;
  }
  .option:hover {
    border-color: #667eea;
    background: #edf2ff;
    transform: translateX(4px);
  }
  .option.selected {
    border-color: #667eea;
    background: #edf2ff;
    font-weight: 600;
  }
  .input-answer {
    width: 100%;
    padding: 14px 18px;
    border: 2px solid #e2e8f0;
    border-radius: 12px;
    font-size: 16px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .input-answer:focus {
    outline: none;
    border-color: #667eea;
  }
  .btn-row {
    display: flex;
    gap: 10px;
    margin-top: 24px;
    justify-content: flex-end;
    flex-wrap: wrap;
  }
  .btn {
    padding: 12px 28px;
    border: none;
    border-radius: 10px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: inherit;
  }
  .btn-primary {
    background: linear-gradient(135deg, #667eea, #764ba2);
    color: #fff;
  }
  .btn-primary:hover:not(:disabled) {
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(102,126,234,0.4);
  }
  .btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-secondary { background: #edf2f7; color: #4a5568; }
  .btn-secondary:hover { background: #e2e8f0; }
  .btn-success {
    background: linear-gradient(135deg, #38a169, #2f855a);
    color: #fff;
  }
  .btn-success:hover { transform: translateY(-2px); box-shadow: 0 8px 20px rgba(56,161,105,0.4); }
  .feedback {
    margin-top: 20px;
    padding: 16px 20px;
    border-radius: 12px;
    font-size: 14px;
    line-height: 1.5;
    animation: fadeIn 0.3s;
  }
  .feedback.correct {
    background: #c6f6d5;
    color: #22543d;
    border-left: 4px solid #38a169;
  }
  .feedback.wrong {
    background: #fed7d7;
    color: #742a2a;
    border-left: 4px solid #e53e3e;
  }
  .feedback strong { display: block; margin-bottom: 6px; font-size: 15px; }
  .result { text-align: center; animation: fadeIn 0.5s; }
  .result-emoji { font-size: 72px; margin-bottom: 10px; }
  .result-title {
    font-size: 28px;
    font-weight: 700;
    margin-bottom: 10px;
    background: linear-gradient(135deg, #667eea, #764ba2);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .result-score {
    font-size: 48px;
    font-weight: 700;
    margin: 20px 0;
    color: #2d3748;
  }
  .result-score span { color: #a0aec0; font-size: 24px; }
  .result-message {
    font-size: 16px;
    color: #4a5568;
    margin-bottom: 24px;
    line-height: 1.6;
  }
  .time-info {
    background: #edf2ff;
    padding: 14px 18px;
    border-radius: 12px;
    margin: 16px 0;
    font-size: 14px;
    color: #4a5568;
    text-align: left;
  }
  .time-info div { margin: 4px 0; }
  .time-info strong { color: #2d3748; }
  .result-details {
    background: #f7fafc;
    border-radius: 12px;
    padding: 20px;
    margin: 20px 0;
    text-align: left;
  }
  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #e2e8f0;
    font-size: 14px;
  }
  .result-item:last-child { border-bottom: none; }
  .result-item .status-ok { color: #38a169; font-weight: 700; }
  .result-item .status-no { color: #e53e3e; font-weight: 700; }
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus {
    outline: none;
    border-color: #667eea;
  }
  .form-error {
    color: #e53e3e;
    font-size: 13px;
    margin-top: 6px;
    display: none;
  }
  .form-error.show { display: block; }
  .notice {
    background: #fef5e7;
    border-left: 4px solid #ed8936;
    padding: 12px 16px;
    border-radius: 8px;
    font-size: 13px;
    color: #744210;
    margin-top: 16px;
    text-align: left;
    line-height: 1.5;
  }
  .success-notice {
    background: #c6f6d5;
    border-left: 4px solid #38a169;
    padding: 16px 20px;
    border-radius: 10px;
    font-size: 14px;
    color: #22543d;
    margin-top: 16px;
    text-align: left;
    line-height: 1.6;
  }
  .success-notice strong { display: block; margin-bottom: 6px; }
  .success-notice a { color: #2f855a; font-weight: 700; }
  .timer {
    display: inline-block;
    background: rgba(255,255,255,0.2);
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 13px;
    margin-top: 8px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📐 Прямая пропорциональность</h1>
      <p>Практический тест для 6 класса • 10 вопросов</p>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Вопрос 1 из 10</span>
        <span id="scoreText">Баллы: 0</span>
      </div>
      <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
    </div>
    <div class="content" id="content"></div>
  </div>

<script>
// ============ УТИЛИТЫ ============
function randInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
function gcd(a, b) { return b === 0 ? a : gcd(b, a % b); }
function shuffle(arr) {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}
function uniqueOptions(correct, wrongPool, count = 3) {
  const set = new Set([correct]);
  const shuffled = shuffle(wrongPool);
  for (const w of shuffled) {
    if (set.size >= count + 1) break;
    if (String(w) !== String(correct)) set.add(String(w));
  }
  // если не хватает — добиваем числами
  let extra = 1;
  while (set.size < count + 1) {
    const cand = `${parseInt(correct) + extra * 2}`;
    if (!set.has(cand)) set.add(cand);
    extra++;
  }
  return shuffle([...set]);
}
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}

// ============ ГЕНЕРАТОР ВОПРОСОВ (только прямая пропорция) ============
function generateQuestions() {
  const questions = [];

  // ---------- Q1: Упрости отношение ----------
  const div1 = randInt(3, 9);
  const a1 = randInt(2, 8) * div1;
  const b1 = randInt(2, 8) * div1;
  const g1 = gcd(a1, b1);
  const ans1 = `${a1/g1} : ${b1/g1}`;
  const wrong1 = [
    `${b1/g1} : ${a1/g1}`,
    `${a1/g1+1} : ${b1/g1}`,
    `${a1} : ${b1}`,
    `${a1/g1} : ${b1/g1+1}`
  ];
  questions.push({
    type: 'choice',
    text: `Упрости отношение ${a1} : ${b1}`,
    hint: 'Раздели оба числа на их наибольший общий делитель.',
    options: uniqueOptions(ans1, wrong1, 3),
    correct: ans1,
    explanation: `НОД(${a1}, ${b1}) = ${g1}. Делим: ${a1}÷${g1} = ${a1/g1}, ${b1}÷${g1} = ${b1/g1}. Ответ: ${ans1}.`
  });

  // ---------- Q2: Отношение мальчиков к девочкам ----------
  const boys = randInt(6, 15) * 2;
  const girls = randInt(6, 15) * 2;
  const g2 = gcd(boys, girls);
  const ans2 = `${boys/g2} : ${girls/g2}`;
  const wrong2 = [
    `${boys} : ${girls}`,
    `${girls/g2} : ${boys/g2}`,
    `${boys/g2+1} : ${girls/g2}`,
    `${boys/g2} : ${girls/g2+1}`
  ];
  questions.push({
    type: 'choice',
    text: `В классе ${boys} мальчиков и ${girls} девочек. Чему равно отношение числа мальчиков к числу девочек (в несократимом виде)?`,
    options: uniqueOptions(ans2, wrong2, 3),
    correct: ans2,
    explanation: `${boys} : ${girls} = ${ans2} (сокращаем на ${g2}).`
  });

  // ---------- Q3: Цена ручек (прямая пропорция) ----------
  const count3a = randInt(2, 5);
  const pricePerItem3 = randInt(5, 20);
  const total3a = count3a * pricePerItem3;
  const count3b = randInt(5, 12);
  const ans3 = count3b * pricePerItem3;
  const wrong3 = [
    ans3 + pricePerItem3,
    ans3 - pricePerItem3,
    Math.round(total3a * count3b / count3a) !== ans3 ? Math.round(total3a * count3b / count3a) : ans3 + 5,
    ans3 + randInt(5, 15)
  ];
  questions.push({
    type: 'input',
    text: `${count3a} ручки стоят ${total3a} рублей. Сколько рублей будут стоить ${count3b} таких же ручек?`,
    hint: 'Сначала найди цену одной ручки.',
    correct: String(ans3),
    explanation: `Цена одной ручки: ${total3a} ÷ ${count3a} = ${pricePerItem3} руб. Цена ${count3b} ручек: ${pricePerItem3} × ${count3b} = ${ans3} руб.`
  });

  // ---------- Q4: Найди x в пропорции (прямая пропорция) ----------
  // x / a = b / c, где b = x*k, c = a*k — всё целое
  const x4 = randInt(2, 10);
  const a4 = randInt(2, 8);
  const k4 = randInt(2, 5);
  const b4 = x4 * k4;
  const c4 = a4 * k4;
  // Проверка: x4/a4 = b4/c4 → x4*c4 = x4*a4*k4; a4*b4 = a4*x4*k4 — равны ✓
  const wrong4 = [x4 + 2, x4 - 1 > 0 ? x4 - 1 : x4 + 3, x4 * 2, a4];
  questions.push({
    type: 'input',
    text: `Найди неизвестный член пропорции: x / ${a4} = ${b4} / ${c4}`,
    hint: 'Используй основное свойство пропорции: произведение крайних равно произведению средних.',
    correct: String(x4),
    explanation: `x · ${c4} = ${a4} · ${b4} → ${c4}x = ${a4*b4} → x = ${a4*b4} ÷ ${c4} = ${x4}.`
  });

  // ---------- Q5: Насос (прямая пропорция) ----------
  const rate5 = randInt(10, 30); // литров в час
  const hours5a = randInt(2, 5);
  const liters5a = rate5 * hours5a;
  const hours5b = randInt(5, 10);
  const liters5b = rate5 * hours5b;
  const wrong5 = [liters5b + rate5, liters5b - rate5, rate5 * (hours5b + 1), liters5b + randInt(5, 20)];
  questions.push({
    type: 'input',
    text: `За ${hours5a} часов насос выкачал ${liters5a} литров воды. Сколько литров выкачает этот насос за ${hours5b} часов (при той же производительности)?`,
    hint: 'Найди, сколько литров насос выкачивает за 1 час.',
    correct: String(liters5b),
    explanation: `Производительность: ${liters5a} ÷ ${hours5a} = ${rate5} л/ч. За ${hours5b} часов: ${rate5} × ${hours5b} = ${liters5b} л.`
  });

  // ---------- Q6: Автомобиль (прямая пропорция) ----------
  const speed6 = randInt(3, 12) * 10; // 30..120 км/ч
  const time6a = randInt(2, 5);
  const dist6a = speed6 * time6a;
  const time6b = randInt(5, 9);
  const dist6b = speed6 * time6b;
  const wrong6 = [dist6b + speed6, dist6b - speed6, speed6 * (time6b + 1), dist6b + randInt(10, 50)];
  questions.push({
    type: 'input',
    text: `Автомобиль за ${time6a} часа проехал ${dist6a} км. Сколько километров он проедет за ${time6b} часов с той же скоростью?`,
    hint: 'Сначала найди скорость автомобиля.',
    correct: String(dist6b),
    explanation: `Скорость: ${dist6a} ÷ ${time6a} = ${speed6} км/ч. За ${time6b} часов: ${speed6} × ${time6b} = ${dist6b} км.`
  });

  // ---------- Q7: Компот — ягоды и сахар (прямая пропорция) ----------
  const berriesPart7 = 2;
  const sugarPart7 = randInt(2, 5);
  // Чтобы sugar был целым, berries должен делиться на berriesPart7
  const berriesMult7 = randInt(3, 10);
  const berries7 = berriesPart7 * berriesMult7 * 10; // 60..200, делится на 2
  const sugar7 = berries7 * sugarPart7 / berriesPart7; // целое
  const wrong7 = [sugar7 + berriesMult7 * 10, sugar7 - berriesMult7 * 10, sugar7 + 50, sugar7 - 30].filter(x => x > 0 && x !== sugar7);
  questions.push({
    type: 'input',
    text: `Для приготовления компота ягоды и сахар берут в отношении ${berriesPart7} : ${sugarPart7}. Сколько граммов сахара нужно, если взяли ${berries7} г ягод?`,
    hint: 'Найди массу одной части, затем умножь на число частей сахара.',
    correct: String(sugar7),
    explanation: `Одна часть: ${berries7} ÷ ${berriesPart7} = ${berries7/berriesPart7} г. Сахар: ${berries7/berriesPart7} × ${sugarPart7} = ${sugar7} г.`
  });

  // ---------- Q8: Молоко-сыр (прямая пропорция) ----------
  const milkA8 = randInt(2, 5) * 50;
  const cheeseA8 = randInt(2, 5) * 4;
  const mult8 = randInt(3, 8);
  const milkB8 = milkA8 * mult8;
  const cheeseB8 = cheeseA8 * mult8;
  const wrong8 = [cheeseB8 + cheeseA8, cheeseB8 - cheeseA8, cheeseA8 * (mult8 + 1), cheeseB8 + 10];
  questions.push({
    type: 'input',
    text: `Из ${milkA8} кг молока получают ${cheeseA8} кг сыра. Сколько кг сыра можно получить из ${milkB8} кг молока?`,
    correct: String(cheeseB8),
    explanation: `Прямая пропорция: ${milkA8} кг → ${cheeseA8} кг, ${milkB8} кг → x. x = ${milkB8} × ${cheeseA8} ÷ ${milkA8} = ${cheeseB8} кг.`
  });

  // ---------- Q9: Скорости (прямая пропорция) ----------
  const ratioA9 = randInt(2, 5);
  const ratioB9 = ratioA9 + randInt(1, 4);
  const speedA9 = randInt(3, 10) * ratioA9;
  const speedB9 = (speedA9 / ratioA9) * ratioB9;
  const wrong9 = [speedB9 + ratioB9, speedB9 - ratioA9, speedA9 + ratioB9, speedB9 + 5];
  questions.push({
    type: 'input',
    text: `Отношение двух скоростей равно ${ratioA9} : ${ratioB9}. Первая скорость — ${speedA9} км/ч. Найди вторую скорость (в км/ч).`,
    correct: String(speedB9),
    explanation: `${speedA9} / v = ${ratioA9} / ${ratioB9} → v = ${speedA9} × ${ratioB9} ÷ ${ratioA9} = ${speedB9} км/ч.`
  });

  // ---------- Q10: Проверка пропорции ----------
  const p1 = randInt(2, 6);
  const p2 = randInt(2, 6);
  const mult10 = randInt(2, 8);
  const p3 = p1 * mult10;
  const p4correct = p2 * mult10; // целое: p2 * (p3/p1) = p2 * mult10
  const p4wrong = p4correct + randInt(1, 3) * (Math.random() < 0.5 ? 1 : -1);
  if (p4wrong === p4correct) p4wrong = p4correct + 2;
  const wrongOptions10 = [
    'Верно',
    String(p4wrong + 2),
    String(p4correct + 3)
  ].filter(x => String(x) !== String(p4correct));
  questions.push({
    type: 'choice',
    text: `Пропорция ${p1} : ${p2} = ${p3} : ${p4wrong} — верна ли она? Если нет, какое число должно стоять вместо ${p4wrong}?`,
    options: uniqueOptions(String(p4correct), wrongOptions10, 3),
    correct: String(p4correct),
    explanation: `Проверка: ${p1} × ${p4wrong} = ${p1*p4wrong}, а ${p2} × ${p3} = ${p2*p3} — не равны. Верно: ${p1} : ${p2} = ${p3} : ${p4correct} (${p1}×${p4correct} = ${p2}×${p3} = ${p2*p3}).`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let selectedOption = null;
let answered = false;
let startTime = null;
let endTime = null;
let timerInterval = null;

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function showRegistration() {
  progressWrap.style.display = 'none';
  timerEl.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Регистрация</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом теста
      </p>
      <div class="form-group">
        <label for="lastName">Фамилия *</label>
        <input type="text" id="lastName" placeholder="Иванов" autocomplete="off">
        <div class="form-error" id="lastNameError">Введи фамилию</div>
      </div>
      <div class="form-group">
        <label for="firstName">Имя *</label>
        <input type="text" id="firstName" placeholder="Иван" autocomplete="off">
        <div class="form-error" id="firstNameError">Введи имя</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать тест →</button>
      </div>
      <div class="notice">
        ⚠️ После завершения теста файл с результатами будет <strong>автоматически сформирован и скачан</strong>. Имя файла — твоя фамилия и имя. Тебе останется загрузить его в общую папку Облака Mail.ru.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
  document.getElementById('firstName').addEventListener('keypress', (e) => {
    if (e.key === 'Enter') startTest();
  });
}

function startTest() {
  const lastName = document.getElementById('lastName').value.trim();
  const firstName = document.getElementById('firstName').value.trim();

  let valid = true;
  if (lastName.length < 2) {
    document.getElementById('lastNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('lastNameError').classList.remove('show');
  }
  if (firstName.length < 2) {
    document.getElementById('firstNameError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('firstNameError').classList.remove('show');
  }
  if (!valid) return;

  student = { lastName, firstName };
  questions = generateQuestions();
  current = 0;
  score = 0;
  answers = [];

  startTime = new Date();
  progressWrap.style.display = 'block';
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);

  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Вопрос ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  answered = false;
  selectedOption = null;
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <span class="q-number">Вопрос ${current + 1}</span>
    <div class="q-text">${q.text}</div>`;

  if (q.hint) html += `<div class="q-hint">💡 ${q.hint}</div>`;

  if (q.type === 'choice') {
    html += `<div class="options" id="options">`;
    q.options.forEach((opt) => {
      html += `<button class="option" data-val="${opt}">${opt}</button>`;
    });
    html += `</div>`;
  } else {
    html += `<input type="text" class="input-answer" id="userInput" placeholder="Введи ответ..." autocomplete="off">`;
  }

  html += `<div class="btn-row">
    <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
  </div>
  <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  if (q.type === 'choice') {
    document.querySelectorAll('.option').forEach(btn => {
      btn.addEventListener('click', () => {
        if (answered) return;
        document.querySelectorAll('.option').forEach(b => b.classList.remove('selected'));
        btn.classList.add('selected');
        selectedOption = btn.dataset.val;
        document.getElementById('checkBtn').disabled = false;
      });
    });
  } else {
    const input = document.getElementById('userInput');
    const checkBtn = document.getElementById('checkBtn');
    input.addEventListener('input', () => {
      checkBtn.disabled = input.value.trim() === '';
    });
    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    input.focus();
  }

  document.getElementById('checkBtn').addEventListener('click', checkAnswer);
}

function checkAnswer() {
  if (answered) return;
  answered = true;
  const q = questions[current];
  let isCorrect = false;
  let userAnswer = '';

  if (q.type === 'choice') {
    userAnswer = selectedOption;
    isCorrect = userAnswer === q.correct;
    document.querySelectorAll('.option').forEach((btn) => {
      btn.style.pointerEvents = 'none';
      const val = btn.dataset.val;
      if (val === q.correct) {
        btn.style.background = '#c6f6d5';
        btn.style.borderColor = '#38a169';
      } else if (val === selectedOption && !isCorrect) {
        btn.style.background = '#fed7d7';
        btn.style.borderColor = '#e53e3e';
      }
    });
  } else {
    const input = document.getElementById('userInput');
    userAnswer = input.value.trim();
    input.disabled = true;
    isCorrect = userAnswer === q.correct;
    input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
    input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';
  }

  if (isCorrect) score++;
  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: q.text
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect && q.type === 'input' ? `Твой ответ: ${userAnswer}. Правильный ответ: ${q.correct}.<br>` : ''}
    ${!isCorrect && q.type === 'choice' ? `Правильный ответ: ${q.correct}.<br>` : ''}
    ${q.explanation}`;

  const btnRow = document.querySelector('.btn-row');
  const isLast = current === questions.length - 1;
  btnRow.innerHTML = `<button class="btn btn-primary" id="nextBtn">${isLast ? 'Показать результат' : 'Далее →'}</button>`;
  document.getElementById('nextBtn').addEventListener('click', () => {
    current++;
    if (current < questions.length) renderQuestion();
    else showResult();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function buildFileContent() {
  const elapsedSec = Math.floor((endTime - startTime) / 1000);
  const percent = (score / questions.length) * 100;

  let c = `========================================\n`;
  c += `  СТАТИСТИКА ТЕСТА\n`;
  c += `  Тема: Прямая пропорциональность (6 класс)\n`;
  c += `========================================\n\n`;
  c += `УЧЕНИК\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Начало:       ${formatDateTime(startTime)}\n`;
  c += `  Окончание:    ${formatDateTime(endTime)}\n`;
  c += `  Длительность: ${formatTime(elapsedSec)}\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nВопрос ${i + 1}: ${a.question}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n========================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `========================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_результат.txt`;
  a.href = url;
  a.download = fileName;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  return fileName;
}

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Тест завершён';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все ответы верные! Ты отлично разбираешься в прямой пропорциональности.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые понятия усвоены. Повтори те вопросы, где были ошибки.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем перечитать тему и попробовать ещё раз.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о прямой пропорциональности, затем пройди тест заново.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Вопрос ${i + 1}</span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик:</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Начало теста:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Окончание теста:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Время выполнения:</strong> ${formatTime(elapsedSec)}</div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br><br>
        📌 <strong>Загрузи файл в общую папку Облака Mail.ru:</strong><br>
        1. Открой <a href="https://cloud.mail.ru/public/i5Pb/rSJ6bCG6b" target="_blank">общую папку в Облаке Mail.ru</a><br>
        2. Нажми кнопку «Загрузить» и выбери скачанный файл <strong>${fileName}</strong><br>
        3. Файл будет сохранён в общей папке.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    showRegistration();
  });
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>
