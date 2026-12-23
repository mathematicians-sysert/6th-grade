<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Математика • 6 класс</title>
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
    max-width: 820px;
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
  .header h1 { font-size: 24px; margin-bottom: 8px; }
  .header p { opacity: 0.95; font-size: 15px; line-height: 1.5; }
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    background: rgba(255,255,255,0.2);
    color: #fff;
  }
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
  .q-block {
    display: inline-block;
    background: #edf2ff;
    color: #667eea;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .q-text {
    font-size: 17px;
    line-height: 1.6;
    margin-bottom: 14px;
    font-weight: 500;
    color: #2d3748;
  }
  .q-expression {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 20px 24px;
    border-radius: 8px;
    font-size: 22px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    font-style: italic;
    margin: 12px 0 18px;
    color: #2d3748;
    text-align: center;
    letter-spacing: 1px;
    line-height: 1.8;
  }
  .q-task {
    background: #f7fafc;
    border-left: 4px solid #667eea;
    padding: 14px 18px;
    border-radius: 8px;
    font-size: 15px;
    margin: 12px 0 18px;
    color: #2d3748;
    font-weight: 600;
  }
  .fraction {
    display: inline-block;
    vertical-align: middle;
    text-align: center;
    margin: 0 4px;
    font-style: normal;
  }
  .fraction .num {
    display: block;
    border-bottom: 2px solid #2d3748;
    padding: 0 8px 4px;
    font-size: 1em;
  }
  .fraction .den {
    display: block;
    padding: 4px 8px 0;
    font-size: 1em;
  }
  .mixed {
    display: inline-flex;
    align-items: center;
    font-style: normal;
  }
  .mixed .whole {
    font-size: 1em;
    margin-right: 2px;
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
  .input-answer:focus { outline: none; border-color: #667eea; }
  .frac-input-row {
    display: flex;
    align-items: center;
    gap: 14px;
    justify-content: center;
    margin: 16px 0;
  }
  .frac-input-box {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
  }
  .frac-input-box label {
    font-size: 12px;
    color: #718096;
    font-weight: 700;
  }
  .frac-input-box input {
    width: 90px;
    padding: 10px;
    border: 2px solid #e2e8f0;
    border-radius: 10px;
    font-size: 18px;
    text-align: center;
    font-family: inherit;
    transition: border-color 0.2s;
  }
  .frac-input-box input:focus { outline: none; border-color: #667eea; }
  .frac-input-line {
    width: 90px;
    height: 3px;
    background: #2d3748;
    margin: 4px 0;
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
    line-height: 1.6;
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
  .feedback .formula {
    display: inline-block;
    background: rgba(255,255,255,0.6);
    padding: 6px 12px;
    border-radius: 6px;
    font-family: 'Cambria Math', 'Times New Roman', serif;
    margin: 4px 0;
  }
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
  .form-group input:focus { outline: none; border-color: #667eea; }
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
    .q-expression { font-size: 18px; padding: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>📐 Математика • 6 класс</h1>
      <p>Задания на урок</p>
      <div class="structure-info">
        <span class="structure-badge">Блок 1: Выражения</span>
        <span class="structure-badge">Блок 2: Отношения</span>
        <span class="structure-badge">Блок 3: Уравнения</span>
        <span class="structure-badge">Блок 4: Задачи</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 8</span>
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
function pick(arr) {
  return arr[Math.floor(Math.random() * arr.length)];
}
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
function formatDate(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()}`;
}
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
function fracText(num, den) {
  return `${num}/${den}`;
}
function gcd(a, b) { return b === 0 ? a : gcd(b, a % b); }
function reduceFrac(n, d) {
  const g = gcd(Math.abs(n), Math.abs(d));
  return { n: n / g, d: d / g };
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ================= БЛОК 1: Значение выражений (2 задания) =================
  const variants1a = [
    { expr: '(3,5 + 0,45) − 0,25 + 1,2', answer: '2', steps: '(3,5 + 0,45) − 0,25 + 1,2 = 3,95 − 0,25 + 1,2 = 3,7 + 1,2 = 4,9' },
    { expr: '(2,7 + 0,35) − 0,15 + 1,4', answer: '4,3', steps: '(2,7 + 0,35) − 0,15 + 1,4 = 3,05 − 0,15 + 1,4 = 2,9 + 1,4 = 4,3' },
    { expr: '(4,2 + 0,55) − 0,35 + 1,1', answer: '5,5', steps: '(4,2 + 0,55) − 0,35 + 1,1 = 4,75 − 0,35 + 1,1 = 4,4 + 1,1 = 5,5' },
    { expr: '(5,1 + 0,25) − 0,45 + 1,3', answer: '6,2', steps: '(5,1 + 0,25) − 0,45 + 1,3 = 5,35 − 0,45 + 1,3 = 4,9 + 1,3 = 6,2' },
    { expr: '(6,3 + 0,15) − 0,25 + 1,05', answer: '7,25', steps: '(6,3 + 0,15) − 0,25 + 1,05 = 6,45 − 0,25 + 1,05 = 6,2 + 1,05 = 7,25' }
  ];
  const v1a = pick(variants1a);
  questions.push({
    block: 'Блок 1',
    blockNum: '1а',
    topic: 'Выражение',
    inputType: 'single',
    text: `Найдите значение выражения:`,
    expressionHTML: v1a.expr,
    expressionText: v1a.expr,
    task: `Вычисли и запиши ответ.`,
    correct: v1a.answer,
    formulaHTML: v1a.steps,
    formulaText: v1a.steps,
    explanation: `Выполняем действия по порядку: ${v1a.steps}.`
  });

  const variants1b = [
    { expr: '3,5 − 0,25 + 0,85 − 1,1', answer: '3', steps: '3,5 − 0,25 + 0,85 − 1,1 = 3,25 + 0,85 − 1,1 = 4,1 − 1,1 = 3' },
    { expr: '4,2 − 0,25 + 0,65 − 1,3', answer: '3,3', steps: '4,2 − 0,25 + 0,65 − 1,3 = 3,95 + 0,65 − 1,3 = 4,6 − 1,3 = 3,3' },
    { expr: '5,4 − 0,25 + 1,05 − 2,2', answer: '4', steps: '5,4 − 0,25 + 1,05 − 2,2 = 5,15 + 1,05 − 2,2 = 6,2 − 2,2 = 4' },
    { expr: '2,8 − 0,25 + 1,35 − 1,4', answer: '2,5', steps: '2,8 − 0,25 + 1,35 − 1,4 = 2,55 + 1,35 − 1,4 = 3,9 − 1,4 = 2,5' }
  ];
  const v1b = pick(variants1b);
  questions.push({
    block: 'Блок 1',
    blockNum: '1б',
    topic: 'Выражение',
    inputType: 'single',
    text: `Найдите значение выражения:`,
    expressionHTML: v1b.expr,
    expressionText: v1b.expr,
    task: `Вычисли и запиши ответ.`,
    correct: v1b.answer,
    formulaHTML: v1b.steps,
    formulaText: v1b.steps,
    explanation: `Выполняем действия по порядку: ${v1b.steps}.`
  });

  // ================= БЛОК 2: Отношение величин (2 задания) =================
  const variants2 = [
    { a: 18, unitA: 'см', b: 45, unitB: 'см', convB: 1, convText: '' },
    { a: 350, unitA: 'г', b: 1.4, unitB: 'кг', convB: 1000, convText: '1,4 кг = 1400 г' },
    { a: 15, unitA: 'мин', b: 1, unitB: 'ч', convB: 60, convText: '1 ч = 60 мин' },
    { a: 400, unitA: 'м', b: 2, unitB: 'км', convB: 1000, convText: '2 км = 2000 м' },
    { a: 24, unitA: 'см', b: 36, unitB: 'см', convB: 1, convText: '' },
    { a: 250, unitA: 'г', b: 1, unitB: 'кг', convB: 1000, convText: '1 кг = 1000 г' },
    { a: 45, unitA: 'мин', b: 1, unitB: 'ч', convB: 60, convText: '1 ч = 60 мин' },
    { a: 600, unitA: 'м', b: 3, unitB: 'км', convB: 1000, convText: '3 км = 3000 м' },
    { a: 12, unitA: 'см', b: 48, unitB: 'см', convB: 1, convText: '' },
    { a: 750, unitA: 'г', b: 2.5, unitB: 'кг', convB: 1000, convText: '2,5 кг = 2500 г' }
  ];
  const v2 = shuffle(variants2).slice(0, 2);
  v2.forEach((v, idx) => {
    const bInSameUnits = v.b * v.convB;
    const r = reduceFrac(v.a, bInSameUnits);
    const letter = idx === 0 ? '2а' : '2б';
    let convLine = v.convText ? v.convText + '. ' : '';
    questions.push({
      block: 'Блок 2',
      blockNum: letter,
      topic: 'Отношение',
      inputType: 'fraction',
      text: `Найдите отношение величин (запишите в виде несократимой дроби):`,
      expressionHTML: `${v.a} ${v.unitA} к ${v.b} ${v.unitB}`,
      expressionText: `${v.a} ${v.unitA} к ${v.b} ${v.unitB}`,
      task: `Запиши ответ в виде несократимой дроби.`,
      correctNum: r.n,
      correctDen: r.d,
      correct: fracText(r.n, r.d),
      formulaHTML: `${convLine}${fracHTML(v.a, bInSameUnits)} = ${fracHTML(r.n, r.d)}`,
      formulaText: `${convLine}${v.a}/${bInSameUnits} = ${fracText(r.n, r.d)}`,
      explanation: `${convLine}Отношение: ${v.a} / ${bInSameUnits} = ${fracText(r.n, r.d)}.`
    });
  });

  // ================= БЛОК 3: Уравнения через пропорцию (2 задания) =================
  const variants3 = [
    { expr: `${fracHTML('x', '4,8')} = ${fracHTML('3', '1,2')}`, ans: '12',
      steps: `По основному свойству пропорции: x · 1,2 = 4,8 · 3. x = ${fracHTML('14,4', '1,2')} = 12.` },
    { expr: `${fracHTML('6,4', 'x')} = ${fracHTML('1,6', '0,5')}`, ans: '2',
      steps: `По основному свойству пропорции: x · 1,6 = 6,4 · 0,5. x = ${fracHTML('3,2', '1,6')} = 2.` },
    { expr: `${fracHTML('9', 'x')} = ${fracHTML('3,6', '1,2')}`, ans: '3',
      steps: `По основному свойству пропорции: x · 3,6 = 9 · 1,2. x = ${fracHTML('10,8', '3,6')} = 3.` },
    { expr: `${fracHTML('3,2', '0,8')} = ${fracHTML('x', '2,5')}`, ans: '10',
      steps: `По основному свойству пропорции: x · 0,8 = 3,2 · 2,5. x = ${fracHTML('8', '0,8')} = 10.` },
    { expr: `${fracHTML('x', '2,5')} = ${fracHTML('4,2', '1,4')}`, ans: '7,5',
      steps: `По основному свойству пропорции: x · 1,4 = 2,5 · 4,2. x = ${fracHTML('10,5', '1,4')} = 7,5.` },
    { expr: `${fracHTML('5,4', 'x')} = ${fracHTML('2,7', '1,5')}`, ans: '3',
      steps: `По основному свойству пропорции: x · 2,7 = 5,4 · 1,5. x = ${fracHTML('8,1', '2,7')} = 3.` },
    { expr: `${fracHTML('7,2', 'x')} = ${fracHTML('2,4', '0,5')}`, ans: '1,5',
      steps: `По основному свойству пропорции: x · 2,4 = 7,2 · 0,5. x = ${fracHTML('3,6', '2,4')} = 1,5.` },
    { expr: `${fracHTML('2,8', '0,7')} = ${fracHTML('x', '1,5')}`, ans: '6',
      steps: `По основному свойству пропорции: x · 0,7 = 2,8 · 1,5. x = ${fracHTML('4,2', '0,7')} = 6.` }
  ];
  const v3 = shuffle(variants3).slice(0, 2);
  v3.forEach((v, idx) => {
    const letter = idx === 0 ? '3а' : '3б';
    questions.push({
      block: 'Блок 3',
      blockNum: letter,
      topic: 'Уравнение',
      inputType: 'single',
      text: `Решите уравнение с помощью основного свойства пропорции:`,
      expressionHTML: v.expr,
      expressionText: 'уравнение',
      task: `Найди значение x.`,
      correct: v.ans,
      formulaHTML: v.steps,
      formulaText: v.steps,
      explanation: v.steps
    });
  });

  // ================= БЛОК 4: Задачи с пропорцией (2 задания) =================
  const variants4 = [
    {
      text: `Из 20 кг свежих яблок получается 3,6 кг сушёных. Сколько килограммов сушёных яблок получится из 35 кг свежих?`,
      ans: '6,3',
      steps: `Составим пропорцию: ${fracHTML('20', '3,6')} = ${fracHTML('35', 'x')}. x = ${fracHTML('3,6 · 35', '20')} = ${fracHTML('126', '20')} = 6,3 кг.`
    },
    {
      text: `Из 15 кг свежих яблок получается 2,7 кг сушёных. Сколько килограммов сушёных яблок получится из 40 кг свежих?`,
      ans: '7,2',
      steps: `Составим пропорцию: ${fracHTML('15', '2,7')} = ${fracHTML('40', 'x')}. x = ${fracHTML('2,7 · 40', '15')} = ${fracHTML('108', '15')} = 7,2 кг.`
    },
    {
      text: `Поезд прошёл 210 км за 3,5 ч. Какое расстояние он пройдёт за 5 ч при той же скорости?`,
      ans: '300',
      steps: `Составим пропорцию: ${fracHTML('210', '3,5')} = ${fracHTML('x', '5')}. x = ${fracHTML('210 · 5', '3,5')} = ${fracHTML('1050', '3,5')} = 300 км.`
    },
    {
      text: `Поезд прошёл 180 км за 3 ч. Какое расстояние он пройдёт за 5 ч при той же скорости?`,
      ans: '300',
      steps: `Составим пропорцию: ${fracHTML('180', '3')} = ${fracHTML('x', '5')}. x = ${fracHTML('180 · 5', '3')} = ${fracHTML('900', '3')} = 300 км.`
    },
    {
      text: `На 5 одинаковых костюмов израсходовали 15 м ткани. Сколько метров ткани потребуется на 8 таких же костюмов?`,
      ans: '24',
      steps: `Составим пропорцию: ${fracHTML('5', '15')} = ${fracHTML('8', 'x')}. x = ${fracHTML('15 · 8', '5')} = ${fracHTML('120', '5')} = 24 м.`
    },
    {
      text: `На 4 одинаковых платья израсходовали 12 м ткани. Сколько метров ткани потребуется на 7 таких же платьев?`,
      ans: '21',
      steps: `Составим пропорцию: ${fracHTML('4', '12')} = ${fracHTML('7', 'x')}. x = ${fracHTML('12 · 7', '4')} = ${fracHTML('84', '4')} = 21 м.`
    },
    {
      text: `За 4 часа автомат упаковывает 36 коробок. Сколько коробок он упакует за 7 часов при той же производительности?`,
      ans: '63',
      steps: `Составим пропорцию: ${fracHTML('4', '36')} = ${fracHTML('7', 'x')}. x = ${fracHTML('36 · 7', '4')} = ${fracHTML('252', '4')} = 63 коробки.`
    },
    {
      text: `За 3 часа насос выкачивает 45 литров воды. Сколько литров он выкачает за 5 часов при той же производительности?`,
      ans: '75',
      steps: `Составим пропорцию: ${fracHTML('3', '45')} = ${fracHTML('5', 'x')}. x = ${fracHTML('45 · 5', '3')} = ${fracHTML('225', '3')} = 75 л.`
    }
  ];
  const v4 = shuffle(variants4).slice(0, 2);
  v4.forEach((v, idx) => {
    const letter = idx === 0 ? '4а' : '4б';
    questions.push({
      block: 'Блок 4',
      blockNum: letter,
      topic: 'Задача',
      inputType: 'single',
      text: v.text,
      expressionHTML: '',
      expressionText: '',
      task: `Реши задачу с помощью пропорции и запиши ответ (число, без единиц измерения).`,
      correct: v.ans,
      formulaHTML: v.steps,
      formulaText: v.steps,
      explanation: v.steps
    });
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = new Date();
let endTime = null;
let timerInterval = null;

// ============ ЭКРАНЫ ============
const content = document.getElementById('content');
const progressWrap = document.getElementById('progressWrap');
const timerEl = document.getElementById('timer');
const timerValue = document.getElementById('timerValue');

function startGlobalTimer() {
  timerEl.style.display = 'inline-block';
  timerInterval = setInterval(() => {
    const elapsed = Math.floor((Date.now() - startTime.getTime()) / 1000);
    timerValue.textContent = formatTime(elapsed);
  }, 1000);
}

function showRegistration() {
  progressWrap.style.display = 'none';
  content.innerHTML = `
    <div class="reg-form">
      <h2 style="margin-bottom:8px; text-align:center;">📝 Задания на урок</h2>
      <p style="text-align:center; color:#718096; margin-bottom:24px; font-size:14px;">
        Укажи фамилию и имя перед началом работы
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
        <button class="btn btn-primary" id="startBtn">Начать работу →</button>
      </div>
      <div class="notice">
        ⚠️ Тебе предстоит решить <strong>8 заданий</strong> из 4 блоков:<br>
        • <strong>Блок 1</strong> — значение выражений (2 задания)<br>
        • <strong>Блок 2</strong> — отношения величин (2 задания)<br>
        • <strong>Блок 3</strong> — уравнения через пропорцию (2 задания)<br>
        • <strong>Блок 4</strong> — задачи с пропорцией (2 задания)<br><br>
        📌 После завершения файл со статистикой будет <strong>автоматически скачан</strong>.<br>
        ⏱ <strong>Время отсчитывается с момента открытия страницы</strong>.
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

  progressWrap.style.display = 'block';
  renderQuestion();
}

function updateProgress() {
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let exprBlock = '';
  if (q.expressionHTML) {
    exprBlock = `<div class="q-expression">${q.expressionHTML}</div>`;
  }

  let inputBlock = '';
  if (q.inputType === 'fraction') {
    inputBlock = `
      <div class="frac-input-row">
        <div class="frac-input-box">
          <label>Числитель</label>
          <input type="number" id="userNum" placeholder="?" autocomplete="off">
          <div class="frac-input-line"></div>
          <input type="number" id="userDen" placeholder="?" autocomplete="off">
          <label>Знаменатель</label>
        </div>
      </div>
    `;
  } else {
    inputBlock = `
      <input type="text" class="input-answer" id="userInput" placeholder="Введи ответ..." autocomplete="off">
    `;
  }

  let html = `<div class="question">
    <div>
      <span class="q-number">№ ${q.blockNum}</span>
      <span class="q-block">${q.block}</span>
    </div>
    <div class="q-text">${q.text}</div>
    ${exprBlock}
    <div class="q-task">🎯 ${q.task}</div>
    ${inputBlock}
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const checkBtn = document.getElementById('checkBtn');

  if (q.inputType === 'fraction') {
    const numInput = document.getElementById('userNum');
    const denInput = document.getElementById('userDen');
    const checkInputs = () => {
      checkBtn.disabled = !(numInput.value.trim() && denInput.value.trim());
    };
    numInput.addEventListener('input', checkInputs);
    denInput.addEventListener('input', checkInputs);
    numInput.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    denInput.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    numInput.focus();
  } else {
    const input = document.getElementById('userInput');
    input.addEventListener('input', () => {
      checkBtn.disabled = input.value.trim() === '';
    });
    input.addEventListener('keypress', (e) => {
      if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
    });
    input.focus();
  }

  checkBtn.addEventListener('click', checkAnswer);
}

function normalizeAnswer(s) {
  return s.trim().replace(/\s+/g, '').replace(',', '.');
}

function checkAnswer() {
  const q = questions[current];
  let userAnswer = '';
  let isCorrect = false;

  if (q.inputType === 'fraction') {
    const numInput = document.getElementById('userNum');
    const denInput = document.getElementById('userDen');
    const userNum = parseInt(numInput.value.trim());
    const userDen = parseInt(denInput.value.trim());
    numInput.disabled = true;
    denInput.disabled = true;

    userAnswer = `${userNum}/${userDen}`;
    // Ответ верен, если числитель и знаменатель точно совпадают с несократимой дробью
    isCorrect = (userNum === q.correctNum && userDen === q.correctDen);

    if (isCorrect) {
      numInput.style.borderColor = '#38a169';
      numInput.style.background = '#c6f6d5';
      denInput.style.borderColor = '#38a169';
      denInput.style.background = '#c6f6d5';
    } else {
      numInput.style.borderColor = '#e53e3e';
      numInput.style.background = '#fed7d7';
      denInput.style.borderColor = '#e53e3e';
      denInput.style.background = '#fed7d7';
    }
  } else {
    const input = document.getElementById('userInput');
    const rawAnswer = input.value.trim();
    userAnswer = normalizeAnswer(rawAnswer);
    input.disabled = true;

    const correctNorm = normalizeAnswer(q.correct);
    const userNum = parseFloat(userAnswer);
    const correctNum = parseFloat(correctNorm);

    if (userAnswer === correctNorm) {
      isCorrect = true;
    } else if (!isNaN(userNum) && !isNaN(correctNum) && Math.abs(userNum - correctNum) < 1e-6) {
      isCorrect = true;
    }

    input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
    input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';
  }

  if (isCorrect) score++;

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    block: q.block,
    blockNum: q.blockNum,
    question: `${q.text} ${q.expressionText || ''}`,
    topic: q.topic,
    formula: q.formulaText
  });

  const feedback = document.getElementById('feedback');
  feedback.className = 'feedback ' + (isCorrect ? 'correct' : 'wrong');
  feedback.innerHTML = `<strong>${isCorrect ? '✅ Верно!' : '❌ Неверно'}</strong>
    ${!isCorrect ? `Твой ответ: ${userAnswer}. Правильный ответ: <strong>${q.correct}</strong>.<br>` : ''}
    <div class="formula">${q.formulaHTML}</div><br>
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

  const byBlock = {};
  answers.forEach(a => {
    if (!byBlock[a.block]) byBlock[a.block] = { total: 0, correct: 0 };
    byBlock[a.block].total++;
    if (a.correct) byBlock[a.block].correct++;
  });

  let c = `====================================================\n`;
  c += `  МАТЕМАТИКА • 6 КЛАСС\n`;
  c += `  Темы: обыкновенные и десятичные дроби, смешанные числа,\n`;
  c += `        отношения, пропорция\n`;
  c += `====================================================\n\n`;
  c += `УЧЕНИК(ЦА)\n`;
  c += `  Фамилия: ${student.lastName}\n`;
  c += `  Имя:     ${student.firstName}\n`;
  c += `  Дата:    ${formatDate(endTime)}\n`;
  c += `\n`;
  c += `ВРЕМЯ ВЫПОЛНЕНИЯ\n`;
  c += `  Страница открыта: ${formatDateTime(startTime)}\n`;
  c += `  Работа завершена: ${formatDateTime(endTime)}\n`;
  c += `  Общее время:      ${formatTime(elapsedSec)}\n`;
  c += `  (включая время регистрации)\n`;
  c += `\n`;
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО БЛОКАМ\n`;
  Object.keys(byBlock).sort().forEach(b => {
    c += `  ${b}: ${byBlock[b].correct} / ${byBlock[b].total}\n`;
  });
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\n№ ${a.blockNum} [${a.block} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
    c += `  Ответ ученика:    ${a.userAnswer}\n`;
    c += `  Правильный ответ: ${a.correctAnswer}\n`;
    c += `  Статус: ${a.correct ? 'ВЕРНО' : 'НЕВЕРНО'}\n`;
  });
  c += `\n====================================================\n`;
  c += `Файл сформирован: ${formatDateTime(new Date())}\n`;
  c += `====================================================\n`;
  return c;
}

function downloadResultFile() {
  const fileContent = buildFileContent();
  const blob = new Blob([fileContent], { type: 'text/plain;charset=utf-8' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  const fileName = `${student.lastName}_${student.firstName}_6класс_результат.txt`;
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
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  const byBlock = {};
  answers.forEach(a => {
    if (!byBlock[a.block]) byBlock[a.block] = { total: 0, correct: 0 };
    byBlock[a.block].total++;
    if (a.correct) byBlock[a.block].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания решены верно! Отличная работа!'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо владеешь темой. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори темы, где были ошибки.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить правила действий с дробями и основное свойство пропорции.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию и попробуй ещё раз.'; }

  let blockDetails = Object.keys(byBlock).sort().map(b =>
    `<div style="margin:4px 0;"><strong>${b}:</strong> ${byBlock[b].correct} из ${byBlock[b].total}</div>`
  ).join('');

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>№ ${a.blockNum} <span style="color:#718096; font-size:12px;">(${a.block})</span></span>
      <span class="${a.correct ? 'status-ok' : 'status-no'}">${a.correct ? '✓ Верно' : '✗ Неверно'}</span>
    </div>`).join('');

  content.innerHTML = `
    <div class="result">
      <div class="result-emoji">${emoji}</div>
      <div class="result-title">${title}</div>
      <div class="result-score">${score} <span>/ ${questions.length}</span></div>
      <div class="result-message">${message}</div>
      <div class="time-info">
        <div><strong>Ученик(ца):</strong> ${student.lastName} ${student.firstName}</div>
        <div><strong>Дата:</strong> ${formatDate(endTime)}</div>
        <div><strong>Страница открыта:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Работа завершена:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Общее время:</strong> ${formatTime(elapsedSec)} <span style="font-size:12px; color:#718096;">(включая регистрацию)</span></div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По блокам:</strong>
          ${blockDetails}
        </div>
      </div>
      <div class="result-details">${details}</div>
      <div class="success-notice">
        <strong>✅ Файл со статистикой автоматически сформирован и скачан!</strong>
        Имя файла: <strong>${fileName}</strong><br>
        Файл сохранён в папку «Загрузки» на твоём устройстве.
      </div>
      <div class="btn-row" style="justify-content:center;">
        <button class="btn btn-success" id="downloadAgainBtn">📥 Скачать файл ещё раз</button>
        <button class="btn btn-secondary" id="restartBtn">🔄 Пройти ещё раз</button>
      </div>
    </div>
  `;

  document.getElementById('downloadAgainBtn').addEventListener('click', downloadResultFile);
  document.getElementById('restartBtn').addEventListener('click', () => {
    startTime = new Date();
    startGlobalTimer();
    showRegistration();
  });
}

// ============ СТАРТ ============
startGlobalTimer();
showRegistration();
</script>
</body>
</html>
