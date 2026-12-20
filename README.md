<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Рабочий лист: Пропорции — 6 класс</title>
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
  .header h1 { font-size: 24px; margin-bottom: 8px; }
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
  .q-level {
    display: inline-block;
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
    margin-left: 8px;
  }
  .level-base { background: #c6f6d5; color: #22543d; }
  .level-advanced { background: #feebc8; color: #744210; }
  .level-high { background: #fed7d7; color: #742a2a; }
  .q-topic {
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
  .q-proportion {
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
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 14px;
    flex-wrap: wrap;
  }
  /* Двухэтажная дробь */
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
  .input-hint {
    font-size: 12px;
    color: #718096;
    margin-top: 6px;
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
  .structure-info {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 14px;
    flex-wrap: wrap;
  }
  .structure-badge {
    padding: 4px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 700;
  }
  @media (max-width: 600px) {
    .header, .content, .progress-wrap { padding-left: 20px; padding-right: 20px; }
    .header h1 { font-size: 20px; }
    .q-text { font-size: 16px; }
    .q-proportion { font-size: 19px; padding: 16px; }
  }
</style>
</head>
<body>
  <div class="container">
    <div class="header">
      <h1>⚖️ Пропорции</h1>
      <p>Рабочий лист • 6 класс • 10 заданий разного уровня</p>
      <div class="structure-info">
        <span class="structure-badge level-base">Базовый: 6</span>
        <span class="structure-badge level-advanced">Повышенный: 3</span>
        <span class="structure-badge level-high">Высокий: 1</span>
      </div>
      <div class="timer" id="timer" style="display:none;">⏱ <span id="timerValue">00:00</span></div>
    </div>
    <div class="progress-wrap" id="progressWrap" style="display:none;">
      <div class="progress-info">
        <span id="progressText">Задание 1 из 10</span>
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
function formatTime(seconds) {
  const m = Math.floor(seconds / 60).toString().padStart(2, '0');
  const s = (seconds % 60).toString().padStart(2, '0');
  return `${m}:${s}`;
}
function formatDateTime(d) {
  const pad = n => n.toString().padStart(2, '0');
  return `${pad(d.getDate())}.${pad(d.getMonth()+1)}.${d.getFullYear()} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`;
}
// Двухэтажная дробь HTML
function fracHTML(num, den) {
  return `<span class="fraction"><span class="num">${num}</span><span class="den">${den}</span></span>`;
}
// Дробь текстом
function fracText(num, den) {
  return `${num}/${den}`;
}
// Сокращение дроби
function reduceFrac(num, den) {
  const g = gcd(Math.abs(num), Math.abs(den));
  return { n: num / g, d: den / g, g };
}

// ============ ГЕНЕРАТОР ЗАДАЧ ============
function generateQuestions() {
  const questions = [];

  // ================= БАЗОВЫЙ УРОВЕНЬ (6 заданий) =================

  // ---------- Q1 (Б): Найти неизвестный член пропорции ----------
  const c1 = randInt(2, 8);
  const x1 = randInt(2, 12);
  const a1 = randInt(2, 8);
  let b1 = (x1 * c1) / a1;
  let c1f = c1, a1f = a1, b1f = b1, x1f = x1;
  if (!Number.isInteger(b1f)) {
    a1f = 4; c1f = 6; x1f = 8; b1f = 12;
  }
  questions.push({
    level: 'base',
    topic: 'Член пропорции',
    text: `Реши пропорцию:`,
    proportionHTML: `${fracHTML('x', a1f)} = ${fracHTML(b1f, c1f)}`,
    proportionText: `x/${a1f} = ${b1f}/${c1f}`,
    task: `Найди значение x.`,
    correct: String(x1f),
    formulaHTML: `x = ${fracHTML(`${a1f} · ${b1f}`, c1f)} = ${x1f}`,
    formulaText: `x = (${a1f}·${b1f})/${c1f} = ${x1f}`,
    explanation: `По основному свойству пропорции: x · ${c1f} = ${a1f} · ${b1f}. Тогда x = ${a1f*b1f} / ${c1f} = ${x1f}.`
  });

  // ---------- Q2 (Б): Цена и количество ----------
  const count2 = randInt(2, 5);
  const priceOne2 = randInt(5, 25);
  const total2 = count2 * priceOne2;
  const count2b = randInt(5, 12);
  const ans2 = count2b * priceOne2;
  questions.push({
    level: 'base',
    topic: 'Прямая пропорция',
    text: `${count2} одинаковые ручки стоят ${total2} рублей.`,
    proportionHTML: `${fracHTML(total2, count2)} = ${fracHTML('x', count2b)}`,
    proportionText: `${total2}/${count2} = x/${count2b}`,
    task: `Сколько рублей будут стоить ${count2b} таких же ручек?`,
    correct: String(ans2),
    formulaHTML: `x = ${fracHTML(`${total2} · ${count2b}`, count2)} = ${ans2}`,
    formulaText: `x = (${total2}·${count2b})/${count2} = ${ans2}`,
    explanation: `Цена одной ручки: ${total2} ÷ ${count2} = ${priceOne2} руб. Стоимость ${count2b} ручек: ${priceOne2} × ${count2b} = ${ans2} руб.`
  });

  // ---------- Q3 (Б): Процент от числа ----------
  const percent3 = [10, 20, 25, 50][randInt(0, 3)];
  let base3 = 100;
  if (percent3 === 25) base3 = randInt(2, 10) * 4;
  else if (percent3 === 20) base3 = randInt(2, 10) * 5;
  else if (percent3 === 50) base3 = randInt(2, 20) * 2;
  else base3 = randInt(2, 20) * 10;
  const ans3 = (percent3 * base3) / 100;
  questions.push({
    level: 'base',
    topic: 'Процент от числа',
    text: `Найди ${percent3}% от числа ${base3}.`,
    proportionHTML: `${fracHTML('x', base3)} = ${fracHTML(percent3, 100)}`,
    proportionText: `x/${base3} = ${percent3}/100`,
    task: `Запиши результат.`,
    correct: String(ans3),
    formulaHTML: `x = ${fracHTML(`${base3} · ${percent3}`, 100)} = ${ans3}`,
    formulaText: `x = (${base3}·${percent3})/100 = ${ans3}`,
    explanation: `Составим пропорцию: x/${base3} = ${percent3}/100. Отсюда x = ${base3} · ${percent3} / 100 = ${ans3}.`
  });

  // ---------- Q4 (Б): Отношение двух чисел ----------
  const rA4 = randInt(2, 5);
  const rB4 = randInt(2, 5);
  const knownA4 = randInt(2, 8) * rA4;
  const knownB4 = (knownA4 / rA4) * rB4;
  questions.push({
    level: 'base',
    topic: 'Отношение',
    text: `Отношение двух чисел равно ${rA4} : ${rB4}. Первое число равно ${knownA4}.`,
    proportionHTML: `${fracHTML(rA4, rB4)} = ${fracHTML(knownA4, 'x')}`,
    proportionText: `${rA4}/${rB4} = ${knownA4}/x`,
    task: `Найди второе число.`,
    correct: String(knownB4),
    formulaHTML: `x = ${fracHTML(`${knownA4} · ${rB4}`, rA4)} = ${knownB4}`,
    formulaText: `x = (${knownA4}·${rB4})/${rA4} = ${knownB4}`,
    explanation: `Составим пропорцию: ${rA4}/${rB4} = ${knownA4}/x. Отсюда x = ${knownA4} · ${rB4} / ${rA4} = ${knownB4}.`
  });

  // ---------- Q5 (Б): Рецепт (пропорция) ----------
  const portions5a = randInt(2, 5);
  const flour5 = portions5a * randInt(50, 150);
  const portions5b = randInt(4, 10);
  const flourPerPortion5 = flour5 / portions5a;
  const ans5 = flourPerPortion5 * portions5b;
  questions.push({
    level: 'base',
    topic: 'Рецепт',
    text: `Для приготовления ${portions5a} порций пирога нужно ${flour5} г муки.`,
    proportionHTML: `${fracHTML(flour5, portions5a)} = ${fracHTML('x', portions5b)}`,
    proportionText: `${flour5}/${portions5a} = x/${portions5b}`,
    task: `Сколько граммов муки нужно для ${portions5b} порций?`,
    correct: String(ans5),
    formulaHTML: `x = ${fracHTML(`${flour5} · ${portions5b}`, portions5a)} = ${ans5}`,
    formulaText: `x = (${flour5}·${portions5b})/${portions5a} = ${ans5}`,
    explanation: `На одну порцию: ${flour5} ÷ ${portions5a} = ${flourPerPortion5} г. На ${portions5b} порций: ${flourPerPortion5} × ${portions5b} = ${ans5} г.`
  });

  // ---------- Q6 (Б): Реши пропорцию (средний член неизвестен) ----------
  const a6 = randInt(3, 12);
  const c6 = randInt(2, 8);
  const b6 = randInt(2, 6);
  let x6 = (a6 * c6) / b6;
  let a6f = a6, b6f = b6, c6f = c6, x6f = x6;
  if (!Number.isInteger(x6f)) {
    a6f = 6; b6f = 4; c6f = 8; x6f = 12;
  }
  questions.push({
    level: 'base',
    topic: 'Член пропорции',
    text: `Реши пропорцию:`,
    proportionHTML: `${fracHTML(a6f, 'x')} = ${fracHTML(b6f, c6f)}`,
    proportionText: `${a6f}/x = ${b6f}/${c6f}`,
    task: `Найди значение x.`,
    correct: String(x6f),
    formulaHTML: `x = ${fracHTML(`${a6f} · ${c6f}`, b6f)} = ${x6f}`,
    formulaText: `x = (${a6f}·${c6f})/${b6f} = ${x6f}`,
    explanation: `По основному свойству пропорции: ${b6f} · x = ${a6f} · ${c6f}. Тогда x = ${a6f*c6f} / ${b6f} = ${x6f}.`
  });

  // ================= ПОВЫШЕННЫЙ УРОВЕНЬ (3 задания) =================

  // ---------- Q7 (П): Масштаб ----------
  const scale7 = [100, 200, 500, 1000][randInt(0, 3)];
  const planDist7 = randInt(2, 10);
  const realDist7m = (planDist7 * scale7) / 100;
  let scale7f = scale7, planDist7f = planDist7, realDist7mF = realDist7m;
  if (!Number.isInteger(realDist7mF)) {
    scale7f = 500; planDist7f = 4; realDist7mF = 20;
  }
  questions.push({
    level: 'advanced',
    topic: 'Масштаб',
    text: `Масштаб плана — 1 : ${scale7f}. Расстояние на плане равно ${planDist7f} см.`,
    proportionHTML: `${fracHTML(1, scale7f)} = ${fracHTML(planDist7f, 'x (см)')}`,
    proportionText: `1/${scale7f} = ${planDist7f}/x(см)`,
    task: `Найди реальное расстояние (в метрах).`,
    correct: String(realDist7mF),
    formulaHTML: `x = ${planDist7f} · ${scale7f} = ${planDist7f*scale7f} см = ${realDist7mF} м`,
    formulaText: `x = ${planDist7f}·${scale7f} = ${planDist7f*scale7f} см = ${realDist7mF} м`,
    explanation: `В 1 см плана — ${scale7f} см реальности. В ${planDist7f} см — ${planDist7f} · ${scale7f} = ${planDist7f*scale7f} см. Переведём в метры: ${planDist7f*scale7f} ÷ 100 = ${realDist7mF} м.`
  });

  // ---------- Q8 (П): Скорость и расстояние ----------
  const speed8 = randInt(4, 12) * 10;
  const time8a = randInt(2, 4);
  const dist8a = speed8 * time8a;
  const time8b = randInt(4, 8);
  const dist8b = speed8 * time8b;
  questions.push({
    level: 'advanced',
    topic: 'Движение',
    text: `Автомобиль за ${time8a} часа проехал ${dist8a} км.`,
    proportionHTML: `${fracHTML(dist8a, time8a)} = ${fracHTML('x', time8b)}`,
    proportionText: `${dist8a}/${time8a} = x/${time8b}`,
    task: `Сколько километров он проедет за ${time8b} часов с той же скоростью?`,
    correct: String(dist8b),
    formulaHTML: `x = ${fracHTML(`${dist8a} · ${time8b}`, time8a)} = ${dist8b}`,
    formulaText: `x = (${dist8a}·${time8b})/${time8a} = ${dist8b}`,
    explanation: `Скорость: ${dist8a} ÷ ${time8a} = ${speed8} км/ч. За ${time8b} часов: ${speed8} × ${time8b} = ${dist8b} км.`
  });

  // ---------- Q9 (П): Число по проценту ----------
  const percent9 = [10, 20, 25, 50][randInt(0, 3)];
  const value9 = randInt(4, 20);
  const part9 = (percent9 * value9) / 100;
  let percent9f = percent9, part9f = part9, value9f = value9;
  if (!Number.isInteger(part9f)) {
    percent9f = 25; value9f = 40; part9f = 10;
  }
  questions.push({
    level: 'advanced',
    topic: 'Число по проценту',
    text: `${percent9f}% некоторого числа равны ${part9f}.`,
    proportionHTML: `${fracHTML(percent9f, 100)} = ${fracHTML(part9f, 'x')}`,
    proportionText: `${percent9f}/100 = ${part9f}/x`,
    task: `Найди это число.`,
    correct: String(value9f),
    formulaHTML: `x = ${fracHTML(`${part9f} · 100`, percent9f)} = ${value9f}`,
    formulaText: `x = (${part9f}·100)/${percent9f} = ${value9f}`,
    explanation: `Составим пропорцию: ${percent9f}/100 = ${part9f}/x. Отсюда x = ${part9f} · 100 / ${percent9f} = ${value9f}.`
  });

  // ================= ВЫСОКИЙ УРОВЕНЬ (1 задание) =================

  // ---------- Q10 (В): Составная задача на пропорцию ----------
  // Сплав: меди и цинка в отношении a:b. Масса сплава M. Найти массу меди.
  const rA10 = randInt(2, 5);
  const rB10 = randInt(2, 5);
  const totalParts10 = rA10 + rB10;
  const partMass10 = randInt(5, 20);
  const mass10 = totalParts10 * partMass10;
  const copperMass10 = rA10 * partMass10;
  questions.push({
    level: 'high',
    topic: 'Составная задача',
    text: `Медь и цинк берут для изготовления сплава в отношении ${rA10} : ${rB10}. Масса полученного сплава — ${mass10} кг.`,
    proportionHTML: `${fracHTML('масса меди', mass10)} = ${fracHTML(rA10, `${rA10} + ${rB10}`)}`,
    proportionText: `масса меди/${mass10} = ${rA10}/(${rA10}+${rB10})`,
    task: `Найди массу меди в сплаве (в кг).`,
    correct: String(copperMass10),
    formulaHTML: `x = ${fracHTML(`${mass10} · ${rA10}`, totalParts10)} = ${copperMass10}`,
    formulaText: `x = (${mass10}·${rA10})/${totalParts10} = ${copperMass10}`,
    explanation: `Всего частей: ${rA10} + ${rB10} = ${totalParts10}. Масса одной части: ${mass10} ÷ ${totalParts10} = ${partMass10} кг. Масса меди (${rA10} частей): ${rA10} · ${partMass10} = ${copperMass10} кг.`
  });

  return questions;
}

// ============ СОСТОЯНИЕ ============
let student = { lastName: '', firstName: '' };
let questions = [];
let current = 0;
let score = 0;
let answers = [];
let startTime = null;
let endTime = null;
let timerInterval = null;

function levelName(level) {
  if (level === 'base') return 'Базовый';
  if (level === 'advanced') return 'Повышенный';
  return 'Высокий';
}
function levelClass(level) {
  if (level === 'base') return 'level-base';
  if (level === 'advanced') return 'level-advanced';
  return 'level-high';
}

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
        ⚠️ Тебе предстоит решить <strong>10 заданий</strong> на тему «Пропорции»:<br>
        • <span class="structure-badge level-base">Базовый: 6 заданий</span><br>
        • <span class="structure-badge level-advanced">Повышенный: 3 задания</span><br>
        • <span class="structure-badge level-high">Высокий: 1 задание</span><br><br>
        Отвечай только числом (без единиц измерения). После завершения файл со статистикой будет <strong>автоматически скачан</strong>.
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
  document.getElementById('progressText').textContent = `Задание ${current + 1} из ${questions.length}`;
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  document.getElementById('progressFill').style.width = `${(current / questions.length) * 100}%`;
}

function renderQuestion() {
  const q = questions[current];
  updateProgress();

  let html = `<div class="question">
    <div>
      <span class="q-number">Задание ${current + 1}</span>
      <span class="q-level ${levelClass(q.level)}">${levelName(q.level)}</span>
      <span class="q-topic">${q.topic}</span>
    </div>
    <div class="q-text">${q.text}</div>
    <div class="q-proportion">${q.proportionHTML}</div>
    <div class="q-task">🎯 ${q.task}</div>
    <input type="text" class="input-answer" id="userInput" placeholder="Введи числовой ответ..." autocomplete="off">
    <div class="input-hint">Запиши только число (без единиц измерения).</div>
    <div class="btn-row">
      <button class="btn btn-primary" id="checkBtn" disabled>Проверить</button>
    </div>
    <div id="feedback"></div>
  </div>`;

  content.innerHTML = html;

  const input = document.getElementById('userInput');
  const checkBtn = document.getElementById('checkBtn');
  input.addEventListener('input', () => {
    checkBtn.disabled = input.value.trim() === '';
  });
  input.addEventListener('keypress', (e) => {
    if (e.key === 'Enter' && !checkBtn.disabled) checkAnswer();
  });
  input.focus();
  checkBtn.addEventListener('click', checkAnswer);
}

function checkAnswer() {
  const q = questions[current];
  const input = document.getElementById('userInput');
  const userAnswer = input.value.trim().replace(',', '.');
  input.disabled = true;

  const isCorrect = userAnswer === q.correct || parseFloat(userAnswer) === parseFloat(q.correct);

  if (isCorrect) score++;
  input.style.borderColor = isCorrect ? '#38a169' : '#e53e3e';
  input.style.background = isCorrect ? '#c6f6d5' : '#fed7d7';

  answers.push({
    correct: isCorrect,
    userAnswer,
    correctAnswer: q.correct,
    question: `${q.text} ${q.proportionText} ${q.task}`,
    topic: q.topic,
    level: q.level,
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

  // Подсчёт по уровням
  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  let c = `========================================\n`;
  c += `  РАБОЧИЙ ЛИСТ — СТАТИСТИКА\n`;
  c += `  Тема: Пропорции\n`;
  c += `  Класс: 6\n`;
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
  c += `ОБЩИЙ РЕЗУЛЬТАТ\n`;
  c += `  Правильных ответов: ${score} из ${questions.length}\n`;
  c += `  Процент: ${percent}%\n`;
  c += `\n`;
  c += `РЕЗУЛЬТАТЫ ПО УРОВНЯМ\n`;
  c += `  Базовый (6 заданий):      ${byLevel.base.correct} / ${byLevel.base.total}\n`;
  c += `  Повышенный (3 задания):   ${byLevel.advanced.correct} / ${byLevel.advanced.total}\n`;
  c += `  Высокий (1 задание):      ${byLevel.high.correct} / ${byLevel.high.total}\n`;
  c += `\n`;
  c += `ДЕТАЛИЗАЦИЯ ОТВЕТОВ\n`;
  c += `----------------------------------------\n`;
  answers.forEach((a, i) => {
    c += `\nЗадание ${i + 1} [${levelName(a.level)} / ${a.topic}]:\n`;
    c += `  ${a.question}\n`;
    c += `  Решение: ${a.formula}\n`;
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
  document.getElementById('progressText').textContent = 'Работа завершена';
  document.getElementById('scoreText').textContent = `Баллы: ${score}`;
  timerEl.style.display = 'none';

  const fileName = downloadResultFile();

  // Подсчёт по уровням
  const byLevel = { base: { total: 0, correct: 0 }, advanced: { total: 0, correct: 0 }, high: { total: 0, correct: 0 } };
  answers.forEach(a => {
    byLevel[a.level].total++;
    if (a.correct) byLevel[a.level].correct++;
  });

  const percent = (score / questions.length) * 100;
  let emoji, title, message;
  if (percent === 100) { emoji = '🏆'; title = 'Превосходно!'; message = 'Все задания решены верно! Ты отлично владеешь темой «Пропорции».'; }
  else if (percent >= 80) { emoji = '🎉'; title = 'Отличный результат!'; message = 'Ты хорошо понимаешь тему. Ещё чуть-чуть — и будет идеально!'; }
  else if (percent >= 60) { emoji = '👍'; title = 'Хороший результат'; message = 'Базовые навыки усвоены. Повтори задания повышенного и высокого уровня.'; }
  else if (percent >= 40) { emoji = '📚'; title = 'Нужно подтянуть'; message = 'Рекомендуем повторить основное свойство пропорции и решение задач.'; }
  else { emoji = '💪'; title = 'Не сдавайся!'; message = 'Перечитай теорию о пропорциях и попробуй ещё раз.'; }

  let details = answers.map((a, i) => `
    <div class="result-item">
      <span>Задание ${i + 1} <span class="q-level ${levelClass(a.level)}" style="margin-left:6px; font-size:11px;">${levelName(a.level)}</span></span>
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
        <div><strong>Начало работы:</strong> ${formatDateTime(startTime)}</div>
        <div><strong>Окончание:</strong> ${formatDateTime(endTime)}</div>
        <div><strong>Время выполнения:</strong> ${formatTime(elapsedSec)}</div>
        <div><strong>Результат:</strong> ${score} из ${questions.length} (${percent}%)</div>
        <div style="margin-top:8px; border-top:1px solid #cbd5e0; padding-top:8px;">
          <strong>По уровням:</strong><br>
          <span class="q-level level-base">Базовый</span> ${byLevel.base.correct} / ${byLevel.base.total} &nbsp;
          <span class="q-level level-advanced">Повышенный</span> ${byLevel.advanced.correct} / ${byLevel.advanced.total} &nbsp;
          <span class="q-level level-high">Высокий</span> ${byLevel.high.correct} / ${byLevel.high.total}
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
    showRegistration();
  });
}

// ============ СТАРТ ============
showRegistration();
</script>
</body>
</html>
