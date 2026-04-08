# Arthur.github.io
<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎓 數位學習知識王 - 進階挑戰版</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="game-container">

<div id="start-screen">
<h1 style="font-size: 40px;">🎓</h1>
<h1>數位學習知識王</h1>
<p>每題只有 10 秒思考時間！<br>準備好挑戰你的反應與知識了嗎？</p>
<button onclick="startGame()">開始挑戰</button>
</div>

<div id="quiz-screen" style="display: none;">
<div class="header-info">
<div class="progress-bar">第 <span id="current-count">1</span> / 5 題</div>
<div id="timer-display">⏳ 倒數：<span id="time-left">10</span> 秒</div>
</div>
<h2 id="question-text">題目載入中...</h2>
<div id="options" class="options-grid"></div>
<p id="feedback"></p>
</div>

<div id="result-screen" style="display: none;">
<h1>挑戰結束</h1>
<div id="final-score"></div>
<br>
<button onclick="location.reload()">重新挑戰</button>
</div>
</div>

<audio id="bg-music" loop>
<source src="bgm.mp3" type="audio/mpeg">
</audio>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>

<script src="script.js"></script>
</body>
</html>
