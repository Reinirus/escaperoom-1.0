# escaperoom-1.0
dit is een test om escaperoom app te laten werken
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Escape Game Mediawijsheid</title>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f4f7fb;
      color: #1f2937;
    }

    header {
      background: #1d4ed8;
      color: white;
      padding: 20px;
      text-align: center;
    }

    main {
      max-width: 900px;
      margin: 20px auto;
      padding: 16px;
    }

    .card {
      background: white;
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 18px;
      box-shadow: 0 4px 14px rgba(0,0,0,0.08);
    }

    h1, h2, h3 {
      margin-top: 0;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .badge {
      background: #dbeafe;
      color: #1e3a8a;
      padding: 10px 14px;
      border-radius: 999px;
      font-weight: bold;
    }

    .question {
      font-size: 1.1rem;
      margin-bottom: 12px;
    }

    .answers {
      display: grid;
      gap: 10px;
      margin: 12px 0 18px 0;
    }

    button {
      border: none;
      border-radius: 10px;
      padding: 12px 16px;
      font-size: 1rem;
      cursor: pointer;
    }

    .answer-btn {
      background: #e5e7eb;
      text-align: left;
    }

    .answer-btn:hover {
      background: #d1d5db;
    }

    .primary {
      background: #2563eb;
      color: white;
    }

    .primary:hover {
      background: #1d4ed8;
    }

    .secondary {
      background: #f59e0b;
      color: white;
    }

    .secondary:hover {
      background: #d97706;
    }

    input[type="text"] {
      width: 100%;
      max-width: 280px;
      padding: 12px;
      font-size: 1rem;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      margin-right: 10px;
    }

    .hidden {
      display: none;
    }

    .message {
      margin-top: 12px;
      font-weight: bold;
      min-height: 24px;
    }

    .success {
      color: #15803d;
    }

    .error {
      color: #b91c1c;
    }

    .hint {
      margin-top: 12px;
      background: #fff7ed;
      border-left: 5px solid #f59e0b;
      padding: 12px;
      border-radius: 8px;
    }

    .code-box {
      background: #111827;
      color: #f9fafb;
      padding: 16px;
      border-radius: 10px;
      font-family: Consolas, monospace;
      margin: 10px 0;
      overflow-x: auto;
    }

    .start-screen,
    .end-screen {
      text-align: center;
    }

    .small {
      font-size: 0.95rem;
      color: #475569;
    }

    .progress {
      height: 14px;
      background: #e5e7eb;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 12px;
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: #22c55e;
      transition: width 0.4s ease;
    }

    @media (max-width: 600px) {
      .topbar {
        flex-direction: column;
        align-items: flex-start;
      }

      input[type="text"] {
        width: 100%;
        max-width: 100%;
        margin-bottom: 10px;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Escape Game: Mediawijsheid</h1>
    <p>Los 5 opdrachten op en kraak de eindcode.</p>
  </header>

  <main>
    <section id="startScreen" class="card start-screen">
      <h2>Welkom</h2>
      <p>
        Jij zit vast in het digitale doolhof.  
        Alleen slimme keuzes over mediawijsheid helpen je eruit.
      </p>
      <p>
        Los elke opdracht op. Na elke goede opdracht krijg je een cijfer.
        Aan het einde vormen die cijfers samen de eindcode.
      </p>
      <p class="small">
        Tip: lees goed, werk samen en denk na voordat je klikt.
      </p>
      <button class="primary" onclick="startGame()">Start spel</button>
    </section>

    <section id="gameScreen" class="hidden">
      <div class="topbar">
        <div class="badge">Opdracht: <span id="roomNumber">1</span> / 5</div>
        <div class="badge">Tijd: <span id="timer">15:00</span></div>
        <div class="badge">Codes: <span id="collectedCodes">-</span></div>
      </div>

      <div class="progress">
        <div id="progressBar" class="progress-bar"></div>
      </div>

      <section class="card">
        <h2 id="roomTitle">Opdracht 1</h2>
        <p id="roomText" class="question"></p>
        <div id="answers" class="answers"></div>

        <div id="codeSection" class="hidden">
          <p><strong>Goed gedaan.</strong> Typ de code die je hebt gevonden om door te gaan.</p>
          <div class="code-box">Jouw code voor deze opdracht: <span id="currentCode"></span></div>
          <input type="text" id="codeInput" placeholder="Typ hier de code" />
          <button class="primary" onclick="submitCode()">Controleer code</button>
        </div>

        <div id="message" class="message"></div>

        <button id="hintBtn" class="secondary" onclick="showHint()">Hint</button>
        <div id="hintBox" class="hint hidden"></div>
      </section>
    </section>

    <section id="endScreen" class="card end-screen hidden">
      <h2>Vrij!</h2>
      <p>Jullie zijn ontsnapt uit het digitale doolhof.</p>
      <p><strong>Eindcode:</strong> <span id="finalCode"></span></p>
      <p id="finalTimeText"></p>
      <p class="small">
        Bespreek nu samen:
        Welke fout zie je online vaak?  
        Wat ga jij vanaf nu slimmer doen?
      </p>
      <button class="primary" onclick="restartGame()">Speel opnieuw</button>
    </section>
  </main>

  <script>
    const rooms = [
      {
        title: "Opdracht 1: Nepnieuws",
        text: "Je ziet online een schokkend bericht. Wat doe je het best eerst?",
        options: [
          { text: "Direct delen met iedereen", correct: false },
          { text: "Controleren of de bron betrouwbaar is", correct: true },
          { text: "Alleen de titel lezen", correct: false }
        ],
        hint: "Kijk altijd eerst waar het bericht vandaan komt.",
        code: "4"
      },
      {
        title: "Opdracht 2: Sterk wachtwoord",
        text: "Welk wachtwoord is het veiligst?",
        options: [
          { text: "123456", correct: false },
          { text: "Welkom01", correct: false },
          { text: "Fiets!Boom7Ster", correct: true }
        ],
        hint: "Een sterk wachtwoord is lang en bevat verschillende tekens.",
        code: "8"
      },
      {
        title: "Opdracht 3: Online pesten",
        text: "Iemand wordt gepest in een groepsapp. Wat is slim om te doen?",
        options: [
          { text: "Mee lachen", correct: false },
          { text: "Niets doen", correct: false },
          { text: "Bewaren, melden en hulp vragen", correct: true }
        ],
        hint: "Pak het serieus aan. Bewijs bewaren helpt.",
        code: "2"
      },
      {
        title: "Opdracht 4: Privacy",
        text: "Welke informatie deel je beter niet openbaar online?",
        options: [
          { text: "Je volledige adres en telefoonnummer", correct: true },
          { text: "Je favoriete eten", correct: false },
          { text: "Je lievelingskleur", correct: false }
        ],
        hint: "Denk aan gegevens waarmee iemand jou echt kan vinden.",
        code: "6"
      },
      {
        title: "Opdracht 5: AI en beelden",
        text: "Je ziet een perfecte foto online. Wat is slim om te onthouden?",
        options: [
          { text: "Alles wat je ziet is echt", correct: false },
          { text: "Beelden kunnen nep of met AI gemaakt zijn", correct: true },
          { text: "Alleen filmpjes kunnen nep zijn", correct: false }
        ],
        hint: "AI kan vandaag ook foto's heel echt laten lijken.",
        code: "9"
      }
    ];

    let currentRoom = 0;
    let collected = [];
    let awaitingCode = false;
    let timeLeft = 900;
    let timerInterval = null;

    function startGame() {
      currentRoom = 0;
      collected = [];
      awaitingCode = false;
      timeLeft = 900;

      document.getElementById("startScreen").classList.add("hidden");
      document.getElementById("endScreen").classList.add("hidden");
      document.getElementById("gameScreen").classList.remove("hidden");

      startTimer();
      renderRoom();
    }

    function startTimer() {
      clearInterval(timerInterval);
      updateTimer();

      timerInterval = setInterval(() => {
        timeLeft--;
        updateTimer();

        if (timeLeft <= 0) {
          clearInterval(timerInterval);
          document.getElementById("gameScreen").classList.add("hidden");
          document.getElementById("endScreen").classList.remove("hidden");
          document.getElementById("finalCode").textContent = collected.join("") || "-";
          document.getElementById("finalTimeText").textContent =
            "De tijd is om. Bespreek samen welke vragen lastig waren.";
        }
      }, 1000);
    }

    function updateTimer() {
      const min = String(Math.floor(timeLeft / 60)).padStart(2, "0");
      const sec = String(timeLeft % 60).padStart(2, "0");
      document.getElementById("timer").textContent = `${min}:${sec}`;
    }

    function renderRoom() {
      const room = rooms[currentRoom];

      document.getElementById("roomNumber").textContent = currentRoom + 1;
      document.getElementById("roomTitle").textContent = room.title;
      document.getElementById("roomText").textContent = room.text;
      document.getElementById("message").textContent = "";
      document.getElementById("message").className = "message";
      document.getElementById("hintBox").classList.add("hidden");
      document.getElementById("hintBox").textContent = "";
      document.getElementById("codeSection").classList.add("hidden");
      document.getElementById("codeInput").value = "";
      document.getElementById("currentCode").textContent = room.code;
      document.getElementById("collectedCodes").textContent = collected.length ? collected.join(" - ") : "-";

      const progress = ((currentRoom) / rooms.length) * 100;
      document.getElementById("progressBar").style.width = `${progress}%`;

      const answersDiv = document.getElementById("answers");
      answersDiv.innerHTML = "";

      room.options.forEach(option => {
        const btn = document.createElement("button");
        btn.className = "answer-btn";
        btn.textContent = option.text;
        btn.onclick = () => checkAnswer(option.correct);
        answersDiv.appendChild(btn);
      });

      awaitingCode = false;
    }

    function checkAnswer(correct) {
      const message = document.getElementById("message");
      if (awaitingCode) return;

      if (correct) {
        message.textContent = "Goed. Je hebt het juiste antwoord. Noteer de code.";
        message.className = "message success";
        document.getElementById("codeSection").classList.remove("hidden");
        awaitingCode = true;
      } else {
        message.textContent = "Niet goed. Denk opnieuw na.";
        message.className = "message error";
      }
    }

    function submitCode() {
      const input = document.getElementById("codeInput").value.trim();
      const correctCode = rooms[currentRoom].code;
      const message = document.getElementById("message");

      if (input === correctCode) {
        collected.push(correctCode);

        if (currentRoom < rooms.length - 1) {
          currentRoom++;
          renderRoom();
        } else {
          finishGame();
        }
      } else {
        message.textContent = "De code klopt niet. Kijk goed.";
        message.className = "message error";
      }
    }

    function showHint() {
      const hintBox = document.getElementById("hintBox");
      hintBox.textContent = rooms[currentRoom].hint;
      hintBox.classList.remove("hidden");
    }

    function finishGame() {
      clearInterval(timerInterval);
      document.getElementById("gameScreen").classList.add("hidden");
      document.getElementById("endScreen").classList.remove("hidden");
      document.getElementById("finalCode").textContent = collected.join("");

      const usedTime = 900 - timeLeft;
      const min = Math.floor(usedTime / 60);
      const sec = usedTime % 60;
      document.getElementById("finalTimeText").textContent =
        `Jullie hebben het gehaald in ${min} min en ${sec} sec.`;
    }

    function restartGame() {
      document.getElementById("startScreen").classList.remove("hidden");
      document.getElementById("gameScreen").classList.add("hidden");
      document.getElementById("endScreen").classList.add("hidden");
      clearInterval(timerInterval);
    }
  </script>
</body>
</html>
