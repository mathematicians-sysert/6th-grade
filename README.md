# 6-8th-grade
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Тест: Отношения и пропорции — 6 класс</title>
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
  /* Регистрация */
  .reg-form { max-width: 500px; margin: 0 auto; }
  .form-group { margin-bottom: 18px; text-align: left; }
  .form-group label {
    display: block;
    font-size: 14px;
    font-weight: 700;
    margin-bottom: 6px;
    color: #4a5568;
  }
  .form-group input, .form-group select {
    width: 100%;
    padding: 12px 16px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 15px;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .form-group input:focus, .form-group select:focus {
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
      <h1>📐 Отношения и пропорции</h1>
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
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}

// ============ ГЕНЕРАТОР ВОПРОСОВ ============
function generateQuestions() {
  const questions = [];

  // Q1: Упрости отношение
  const div1 = randInt(3, 9);
  const a1 = randInt(2, 8) * div1;
  const b1 = randInt(2, 8) * div1;
  const g1 = gcd(a1, b1);
  const ans1 = `${a1/g1} : ${b1/g1}`;
  const wrong1 = [
    `${b1/g1} : ${a1/g1}`,
    `${a1/g1+1} : ${b1/g1}`,
    `${a1} : ${b1}`
  ];
  questions.push({
    type: 'choice',
    text: `Упрости отношение ${a1} : ${b1}`,
    hint: 'Раздели оба числа на их наибольший общий делитель.',
    options: shuffle([ans1, ...wrong1]),
    correct: ans1,
    explanation: `НОД(${a1}, ${b1}) = ${g1}. Делим: ${a1}÷${g1} = ${a1/g1}, ${b1}÷${g1} = ${b1/g1}. Ответ: ${ans1}.`
  });

  // Q2: Отношение мальчиков к девочкам
  const boys = randInt(6, 15) * 2;
  const girls = randInt(6, 15) * 2;
  const g2 = gcd(boys, girls);
  const ans2 = `${boys/g2} : ${girls/g2}`;
  const wrong2 = [
    `${boys} : ${girls}`,
    `${girls/g2} : ${boys/g2}`,
    `${boys/g2+1} : ${girls/g2}`
  ];
  questions.push({
    type: 'choice',
    text: `В классе ${boys} мальчиков и ${girls} девочек. Чему равно отношение числа мальчиков к числу девочек (в несократимом виде)?`,
    options: shuffle([ans2, ...wrong2]),
    correct: ans2,
    explanation: `${boys} : ${girls} = ${ans2} (сокращаем на ${g2}).`
  });

  // Q3: Цена ручек
  const count3a = randInt(2, 5);
  const pricePerItem3 = randInt(5, 20);
  const total3a = count3a * pricePerItem3;
  const count3b = randInt(5, 12);
  const ans3 = count3b * pricePerItem3;
  questions.push({
    type: 'input',
    text: `${count3a} ручки стоят ${total3a} рублей. Сколько рублей будут стоить ${count3b} таких же ручек?`,
    hint: 'Сначала найди цену одной ручки.',
    correct: String(ans3),
    explanation: `Цена одной ручки: ${total3a} ÷ ${count3a} = ${pricePerItem3} руб. Цена ${count3b} ручек: ${pricePerItem3} × ${count3b} = ${ans3} руб.`
  });

  // Q4: Пропорция x/a = b/c
  const a4 = randInt(3, 8);
  const x4 = randInt(2, 10);
  const c4 = randInt(3, 10);
  const b4 = (x4 * c4) / a4;
  // Чтобы b было целым, подберём
  let a4f = a4, c4f = c4, b4f, x4f = x4;
  // Сделаем так: x/a = b/c => b = x*c/a. Подбираем чтобы делилось.
  // Упростим: возьмём a и c кратные одному числу
  const k4 = randInt(2, 5);
  a4f = k4 * randInt(1, 3);
  c4f = k4 * randInt(2, 4);
  x4f = randInt(2, 8) * k4;
  b4f = (x4f * c4f) / a4f;
  if (!Number.isInteger(b4f)) {
    // fallback
    a4f = 5; c4f = 15; x4f = 4; b4f = 12;
  }
  questions.push({
    type: 'input',
    text: `Найди неизвестный член пропорции: x / ${a4f} = ${b4f} / ${c4f}`,
    hint: 'Используй основное свойство пропорции: произведение крайних равно произведению средних.',
    correct: String(x4f),
    explanation: `x · ${c4f} = ${a4f} · ${b4f} → ${c4f}x = ${a4f*b4f} → x = ${x4f}.`
  });

  // Q5: Рабочие и дни (обратная пропорция)
  const workers5a = randInt(3, 6);
  const days5a = randInt(6, 15);
  const workers5b = randInt(workers5a + 1, workers5a + 4);
  const totalWork5 = workers5a * days5a;
  // Подбираем чтобы делилось
  let w5a = workers5a, d5a = days5a, w5b = workers5b, d5b;
  d5b = totalWork5 / w5b;
  if (!Number.isInteger(d5b)) {
    // подберем workers5b
    for (let w = w5a + 1; w <= w5a + 6; w++) {
      if (totalWork5 % w === 0) { w5b = w; d5b = totalWork5 / w; break; }
    }
  }
  if (!Number.isInteger(d5b)) { w5a = 4; d5a = 12; w5b = 6; d5b = 8; }
  const wrong5 = [d5b + 2, d5b - 1, Math.round(totalWork5 / w5a * w5b / w5a)].filter(x => x !== d5b && x > 0);
  questions.push({
    type: 'choice',
    text: `${w5a} рабочих выполняют работу за ${d5a} дней. За сколько дней выполнят эту же работу ${w5b} рабочих (при той же производительности)?`,
    hint: 'Это обратная пропорциональность: больше рабочих — меньше дней.',
    options: shuffle([`${d5b} дней`, ...wrong5.slice(0,3).map(x => `${x} дней`)]),
    correct: `${d5b} дней`,
    explanation: `Обратная пропорция: ${w5a} · ${d5a} = ${w5b} · x → x = ${w5a*d5a} ÷ ${w5b} = ${d5b} дней.`
  });

  // Q6: Масштаб
  const cm6 = randInt(2, 8);
  const m6 = randInt(5, 50) * 5;
  const realCm6 = m6 * 100;
  const scale6 = realCm6 / cm6;
  const ans6 = `1 : ${scale6}`;
  const wrong6 = [`1 : ${scale6/10}`, `1 : ${scale6*10}`, `1 : ${scale6/2}`].map(s => s.replace('.0',''));
  questions.push({
    type: 'choice',
    text: `На плане участок имеет длину ${cm6} см. В действительности это ${m6} м. Какой масштаб плана?`,
    hint: 'Приведи обе величины к одним единицам (сантиметрам).',
    options: shuffle([ans6, ...wrong6]),
    correct: ans6,
    explanation: `${m6} м = ${realCm6} см. Масштаб: ${cm6} : ${realCm6} = ${ans6}.`
  });

  // Q7: Раствор соли
  const saltParts = randInt(2, 4);
  const waterParts = randInt(5, 9);
  const totalParts7 = saltParts + waterParts;
  const partMass7 = randInt(10, 30);
  const totalMass7 = totalParts7 * partMass7;
  const saltMass7 = saltParts * partMass7;
  questions.push({
    type: 'input',
    text: `В растворе ${saltParts} части соли и ${waterParts} частей воды. Всего масса раствора — ${totalMass7} г. Сколько граммов соли в растворе?`,
    hint: 'Сначала найди массу одной части.',
    correct: String(saltMass7),
    explanation: `Всего частей: ${saltParts} + ${waterParts} = ${totalParts7}. Масса одной части: ${totalMass7} ÷ ${totalParts7} = ${partMass7} г. Соль: ${saltParts} · ${partMass7} = ${saltMass7} г.`
  });

  // Q8: Молоко-сыр
  const milkA = randInt(2, 5) * 50;
  const cheeseA = randInt(2, 5) * 4;
  const milkB = milkA * randInt(3, 8);
  const cheeseB = (milkB / milkA) * cheeseA;
  questions.push({
    type: 'input',
    text: `Из ${milkA} кг молока получают ${cheeseA} кг сыра. Сколько кг сыра можно получить из ${milkB} кг молока?`,
    correct: String(cheeseB),
    explanation: `Прямая пропорция: ${milkA}/${cheeseA} = ${milkB}/x → x = ${milkB} · ${cheeseA} ÷ ${milkA} = ${cheeseB} кг.`
  });

  // Q9: Скорости
  const ratioA = randInt(2, 5);
  const ratioB = ratioA + randInt(1, 4);
  const speedA = randInt(3, 10) * ratioA;
  const speedB = (speedA / ratioA) * ratioB;
  questions.push({
    type: 'input',
    text: `Отношение двух скоростей равно ${ratioA} : ${ratioB}. Первая скорость — ${speedA} км/ч. Найди вторую скорость (в км/ч).`,
    correct: String(speedB),
    explanation: `${speedA} / v = ${ratioA} / ${ratioB} → v = ${speedA} · ${ratioB} ÷ ${ratioA} = ${speedB} км/ч.`
  });

  // Q10: Проверка пропорции
  const p1 = randInt(2, 6);
  const p2 = randInt(2, 6);
  const p3 = randInt(2, 8) * p1;
  const p4correct = (p2 * p3) / p1;
  const p4wrong = p4correct + randInt(1, 3) * (Math.random() < 0.5 ? 1 : -1);
  questions.push({
    type: 'choice',
    text: `Пропорция ${p1} : ${p2} = ${p3} : ${Math.round(p4wrong)} — верна ли она? Если нет, какое число должно стоять вместо ${Math.round(p4wrong)}?`,
    options: shuffle([String(Math.round(p4correct)), 'Верно', String(Math.round(p4wrong) + 2), String(Math.round(p4correct) + 3)]),
    correct: String(Math.round(p4correct)),
    explanation: `Проверка: ${p1} · ${Math.round(p4wrong)} = ${p1*p4wrong}, а ${p2} · ${p3} = ${p2*p3} — не равны. Верно: ${p1} : ${p2} = ${p3} : ${Math.round(p4correct)} (${p1}·${Math.round(p4correct)} = ${p2}·${p3} = ${p2*p3}).`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { fio: '', grade: '', school: '' };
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
        Заполни данные перед началом теста
      </p>
      <div class="form-group">
        <label for="fio">ФИО ученика *</label>
        <input type="text" id="fio" placeholder="Иванов Иван Иванович" autocomplete="off">
        <div class="form-error" id="fioError">Введи ФИО полностью</div>
      </div>
      <div class="form-group">
        <label for="school">Школа</label>
        <input type="text" id="school" placeholder="МБОУ СОШ № 1" autocomplete="off">
      </div>
      <div class="form-group">
        <label for="grade">Класс *</label>
        <select id="grade">
          <option value="">— выбери —</option>
          <option value="6А">6А</option>
          <option value="6Б">6Б</option>
          <option value="6В">6В</option>
          <option value="6Г">6Г</option>
          <option value="6Д">6Д</option>
        </select>
        <div class="form-error" id="gradeError">Выбери класс</div>
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-primary" id="startBtn">Начать тест →</button>
      </div>
      <div class="notice">
        ⚠️ После начала теста будет идти отсчёт времени. Результаты будут сохранены в файл с твоим ФИО.
      </div>
    </div>
  `;
  document.getElementById('startBtn').addEventListener('click', startTest);
}

function startTest() {
  const fio = document.getElementById('fio').value.trim();
  const grade = document.getElementById('grade').value;
  const school = document.getElementById('school').value.trim();

  let valid = true;
  if (fio.split(' ').length < 2 || fio.length < 5) {
    document.getElementById('fioError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('fioError').classList.remove('show');
  }
  if (!grade) {
    document.getElementById('gradeError').classList.add('show');
    valid = false;
  } else {
    document.getElementById('gradeError').classList.remove('show');
  }
  if (!valid) return;

  student = { fio, grade, school };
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
    q.options.forEach((opt, i) => {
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

function showResult() {
  clearInterval(timerInterval);
  endTime = new Date();
  const elapsedSec = Math.floor((endTime - startTime) / 1000);

  document.getElementById('progressFill').style.width = '100%';
  document.getElementById('progressText').textContent = 'Тест завершён';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все ответы верные! Ты отлично разбираешься в пропорциях.'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые понятия усвоены. Повтори те вопросы, где были ошибки.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем перечитать тему и попробовать ещё раз.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию об отношениях и пропорциях, затем пройди тест заново.'; }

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
        <div><strong>Ученик:</strong> ${student.fio}</div>
        <div><strong>Класс:</strong> ${student.grade}${student.school ? ' • ' + student.school : ''}</div>
        <div><strong>Начало теста:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Окончание теста:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Время выполнения:</strong> ${formatTime(elapsedSec)}</div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
      </div>
      <div class="result-details">${details}</div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="sendBtn">📤 Отправить результаты</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
      <div class="notice" id="sendNotice" style="display:none;"></div>
    </div>
  `;

  document.getElementById('sendBtn').addEventListener('click', sendResults);
  document.getElementById('restartBtn').addEventListener('click', () => {
    showRegistration();
  });
}

// ============ ФОРМИРОВАНИЕ И СКАЧИВАНИЕ ФАЙЛА ============
function sendResults() {
  const notice = document.getElementById('sendNotice');
  notice.style.display = 'block';
  notice.innerHTML = '⏳ Формируем файл статистики...';

  setTimeout(() => {
    const elapsedSec = Math.floor((endTime - startTime) / 1000);
    const percent = (score / questions.length) * 100;

    let fileContent = `========================================\n`;
    fileContent += `  СТАТИСТИКА ТЕСТА\n`;
    fileContent += `  Тема: Отношения и пропорции (6 класс)\n`;
    fileContent += `========================================\n\n`;
    fileContent += `УЧЕНИК\n`;
    fileContent += `  ФИО:    ${student.fio}\n`;
    fileContent += `  Класс:  ${student.grade}\n`;
    if (student.school) fileContent += `  Школа:  ${student.school}\n`;
    fileContent += `\n`;
    fileContent += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
    fileContent += `  Начало:     ${formatDateTime(startTime)}\n`;
    fileContent += `  Окончание:  ${formatDateTime(endTime)}\n`;
    fileContent += `  Длительность: ${formatTime(elapsedSec)}\n`;
    fileContent += `\n`;
    fileContent += `РЕЗУЛЬТАТ\n`;
    fileContent += `  Правильных ответов: ${score} из ${questions.length}\n`;
    fileContent += `  Процент: ${percent}%\n`;
    fileContent += `\n`;
    fileContent += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
    fileContent += `----------------------------------------\n`;
    answers.forEach((a, i) => {
      fileContent += `\nВопрос ${i + 1}: ${a.question}\n`;
      fileContent += `  Ответ ученика: ${a.userAnswer}\n`;
      fileContent += `  Правильный ответ: ${a.correctAnswer}\n`;
      fileContent += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
    });
    fileContent += `\n========================================\n`;
    fileContent += `Файл сформирован: ${formatDateTime(new Date())}\n`;
    fileContent += `========================================\n`;

    // Скачивание файла
    const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    // Имя файла = ФИО ученика
    const fileName = student.fio.replace(/\s+/g, '_') + '_результат.txt';
    a.href = url;
    a.download = fileName;
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
    URL.revokeObjectURL(url);

    notice.innerHTML = `
      ✅ <strong>Файл сформирован и скачан!</strong><br>
      Имя файла: <strong>${fileName}</strong><br><br>
      📌 <strong>Чтобы сохранить файл в облако Mail.ru:</strong><br>
      1. Открой <a href="https://cloud.mail.ru/public/i5Pb/rSJ6bCG6b" target="_blank" style="color:#667eea; font-weight:700;">общую папку в Облаке Mail.ru</a><br>
      2. Нажми кнопку «Загрузить» и выбери скачанный файл <strong>${fileName}</strong><br>
      3. Файл будет сохранён в общей папке под твоим именем.<br><br>
      <em style="color:#744210;">Примечание: браузер не может напрямую загружать файлы в облако Mail.ru без авторизации — это ограничение безопасности. Поэтому файл скачивается на устройство, а загрузку в облако нужно выполнить вручную (это займёт 10 секунд).</em>
    `;
  }, 500);
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>
