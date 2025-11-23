[index.html](https://github.com/user-attachments/files/23695912/index.html)
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8" />
<title>Test 20 pytań</title>
<style>
 body { font-family: Arial, sans-serif; margin: 20px; }
 h1 { font-size: 26px; margin-bottom: 10px; }
 .question { margin-bottom: 20px; }
 .hidden { display: none; }
 #timer { font-size: 20px; font-weight: bold; color: #b30000; margin-bottom: 20px; }
 #result, #corrections { margin-top: 20px; font-size: 18px; }
 button { padding: 10px 15px; }
</style>
</head>
<body>
<h1>Test — 20 pytań</h1>
<div id="timer">Pozostały czas: <span id="time">15:00</span></div>
<form id="quizForm">

<div class="question" data-answer="b">1. Które zdanie jest poprawne?<br>
<label><input type="radio" name="q1" value="a"> a) ...</label><br>
<label><input type="radio" name="q1" value="b"> b) ...</label><br>
<label><input type="radio" name="q1" value="c"> c) ...</label><br>
<label><input type="radio" name="q1" value="d"> d) ...</label></div>

<div class="question" data-answer="c">2. ...<br>
<label><input type="radio" name="q2" value="a"> a)</label><br>
<label><input type="radio" name="q2" value="b"> b)</label><br>
<label><input type="radio" name="q2" value="c"> c)</label><br>
<label><input type="radio" name="q2" value="d"> d)</label></div>

<div class="question" data-answer="a">20. ...<br>
<label><input type="radio" name="q20" value="a"> a)</label><br>
<label><input type="radio" name="q20" value="b"> b)</label><br>
<label><input type="radio" name="q20" value="c"> c)</label><br>
<label><input type="radio" name="q20" value="d"> d)</label></div>

<button type="button" onclick="finishQuiz()">Zakończ test</button>
</form>

<div id="result"></div>
<div id="corrections"></div>

<script>
let totalSeconds = 15 * 60;
let timerInterval = setInterval(() => {
  totalSeconds--;
  let min = Math.floor(totalSeconds / 60);
  let sec = totalSeconds % 60;
  document.getElementById("time").textContent =
    `${min}:${sec < 10 ? "0" + sec : sec}`;

  if (totalSeconds <= 0) {
    clearInterval(timerInterval);
    finishQuiz();
  }
}, 1000);

function finishQuiz() {
  clearInterval(timerInterval);
  const questions = document.querySelectorAll(".question");
  let score = 0;
  let total = questions.length;
  let wrong = [];

  questions.forEach((q, index) => {
    const name = "q" + (index + 1);
    const correct = q.dataset.answer;
    const selected = document.querySelector(`input[name="${name}"]:checked`);

    if (selected && selected.value === correct) {
      score++;
    } else {
      wrong.push(index + 1);
    }
  });

  let percent = Math.round((score / total) * 100);
  document.getElementById("result").innerHTML =
    `<b>Twój wynik:</b> ${score}/${total} (${percent}%)`;

  if (wrong.length > 0) {
    let html = `<h3>Błędne odpowiedzi – popraw je:</h3>`;
    wrong.forEach(n => {
      html += `<p>Pytanie ${n}:<br>`;
      html += document.querySelector(`.question:nth-of-type(${n})`).innerHTML;
      html += `</p>`;
    });
    document.getElementById("corrections").innerHTML = html;
  } else {
    document.getElementById("corrections").innerHTML = `<b>Wszystkie odpowiedzi poprawne!</b>`;
  }
}
</script>
</body>
</html>
