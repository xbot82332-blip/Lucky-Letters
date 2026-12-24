<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Super Letter — Party Word Game</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --accent: #38bdf8;
      --accent2: #a855f7;
      --gold: #facc15;
      --text: #f8fafc;
      --muted: #94a3b8;
      --green: #22c55e;
      --red: #ef4444;
    }

    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }

    body {
      margin: 0;
      min-height: 100vh;
      background: radial-gradient(circle at top, #1e1b4b, var(--bg) 60%);
      color: var(--text);
      display: flex;
      justify-content: center;
      padding: 20px;
    }

    .app {
      width: 100%;
      max-width: 560px;
    }

    .header {
      text-align: center;
      margin-bottom: 18px;
    }

    .header h1 {
      margin: 0;
      font-size: 2rem;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .header p {
      margin: 6px 0 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .card {
      background: rgba(30, 41, 59, 0.92);
      border: 1px solid rgba(148, 163, 184, 0.2);
      border-radius: 16px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }

    .hidden { display: none !important; }

    .row {
      display: flex;
      gap: 10px;
      margin-bottom: 12px;
      flex-wrap: wrap;
    }

    .col { flex: 1; min-width: 120px; }

    label {
      display: block;
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 6px;
      font-weight: 600;
      letter-spacing: 0.03em;
      text-transform: uppercase;
    }

    input, select {
      width: 100%;
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid rgba(148, 163, 184, 0.3);
      background: #0f172a;
      color: var(--text);
      font-size: 1rem;
      outline: none;
    }

    input:focus, select:focus {
      border-color: var(--accent);
    }

    .letters-input {
      text-transform: uppercase;
      letter-spacing: 0.25em;
      font-weight: 700;
      text-align: center;
      font-size: 1.3rem;
    }

    button {
      width: 100%;
      padding: 13px 16px;
      border: none;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.1s, opacity 0.2s;
    }

    button:active { transform: scale(0.98); }

    .btn-primary {
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      color: #fff;
    }

    .btn-secondary {
      background: #334155;
      color: var(--text);
    }

    .room-badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      border: 1px solid rgba(56, 189, 248, 0.4);
      color: var(--accent);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      letter-spacing: 0.1em;
    }

    .player-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin: 10px 0 14px;
    }

    .player-pill {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0f172a;
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid rgba(148, 163, 184, 0.15);
    }

    .remove-btn {
      width: auto;
      padding: 4px 10px;
      font-size: 0.8rem;
      background: rgba(239, 68, 68, 0.2);
      color: var(--red);
      border-radius: 8px;
    }

    .super-box {
      text-align: center;
      background: linear-gradient(135deg, rgba(250, 204, 21, 0.15), rgba(168, 85, 247, 0.15));
      border: 1px solid rgba(250, 204, 21, 0.45);
      border-radius: 14px;
      padding: 14px;
      margin: 14px 0;
    }

    .super-letter {
      font-size: 2.6rem;
      font-weight: 900;
      color: var(--gold);
      line-height: 1.1;
    }

    .target-tiles {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin: 16px 0;
      flex-wrap: wrap;
    }

    .tile {
      width: 48px;
      height: 54px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: linear-gradient(180deg, #334155, #1e293b);
      border: 2px solid var(--accent);
      border-radius: 10px;
      font-size: 1.6rem;
      font-weight: 800;
      color: #fff;
    }

    .result-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 12px;
      border-radius: 10px;
      background: #0f172a;
      margin-bottom: 8px;
      border-left: 4px solid var(--accent);
    }

    .result-row.hit { border-left-color: var(--gold); }

    .score-big {
      font-size: 1.2rem;
      font-weight: 800;
      color: var(--green);
    }

    .muted { color: var(--muted); font-size: 0.85rem; }
    .error { color: var(--red); font-size: 0.88rem; margin-top: 6px; min-height: 1.1em; }
    .center { text-align: center; }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <h1>SUPER LETTER</h1>
      <p>Pick your letters • Chase the Super Letter • Beat your friends</p>
    </div>

    <!-- 1. LOBBY / SETUP SCREEN -->
    <div id="lobbyScreen" class="card">
      <div class="row" style="align-items: center; justify-content: space-between;">
        <span class="room-badge" id="roomCodeBadge">ROOM: ------</span>
        <button class="btn-secondary" style="width: auto; padding: 6px 12px; font-size: 0.8rem;" onclick="generateNewRoomCode()">New Room Code</button>
      </div>

      <div class="row">
        <div class="col">
          <label for="roundsInput">Rounds</label>
          <input id="roundsInput" type="number" min="1" max="15" value="3" />
        </div>
        <div class="col">
          <label for="lengthInput">Word Length</label>
          <select id="lengthInput">
            <option value="4">4 Letters</option>
            <option value="5">5 Letters</option>
            <option value="6" selected>6 Letters</option>
            <option value="7">7 Letters</option>
            <option value="8">8 Letters</option>
          </select>
        </div>
      </div>

      <label for="playerNameInput">Add Player Name</label>
      <div class="row">
        <input id="playerNameInput" type="text" maxlength="16" placeholder="e.g. Alex" style="flex: 2;" />
        <button class="btn-secondary" style="flex: 1;" onclick="addPlayer()">+ Add</button>
      </div>

      <div class="player-list" id="playerList"></div>
      <div id="lobbyError" class="error"></div>

      <button class="btn-primary" onclick="startGame()">Start Game</button>
    </div>

    <!-- 2. PICKING TURN SCREEN -->
    <div id="pickScreen" class="card hidden">
      <div class="row" style="justify-content: space-between; align-items: center;">
        <span class="room-badge" id="roundBadge">ROUND 1 / 3</span>
        <span class="muted" id="turnProgress">Player 1 of 2</span>
      </div>

      <h2 id="currentPlayerName" style="margin: 12px 0 4px;">Player 1's Turn</h2>
      <p class="muted" style="margin-top: 0;">Pick <strong id="requiredLengthText">6</strong> letters (A–Z). No peeking!</p>

      <div class="super-box">
        <div class="muted" style="text-transform: uppercase; font-weight: 700;">Your Random Super Letter (+2 Bonus)</div>
        <div class="super-letter" id="superLetterDisplay">A</div>
      </div>

      <label for="lettersInput">Your Letters</label>
      <input id="lettersInput" class="letters-input" type="text" maxlength="8" placeholder="ATPUOS" autocomplete="off" />
      <div id="pickError" class="error"></div>

      <button class="btn-primary" style="margin-top: 10px;" onclick="submitTurn()">Lock In Letters</button>
    </div>

    <!-- 3. REVEAL / ROUND RESULTS SCREEN -->
    <div id="revealScreen" class="card hidden">
      <div class="center">
        <span class="room-badge" id="revealRoundBadge">ROUND 1 RESULT</span>
        <p class="muted" style="margin: 10px 0 4px;">Target Word</p>
        <div class="target-tiles" id="targetTiles"></div>
        <p class="muted" id="wordSourceNote" style="margin-top: 0;"></p>
      </div>

      <div id="roundResultsList" style="margin: 14px 0;"></div>

      <button class="btn-primary" id="nextRoundBtn" onclick="nextRound()">Next Round</button>
    </div>

    <!-- 4. FINAL WINNER SCREEN -->
    <div id="finalScreen" class="card hidden center">
      <span class="room-badge">FINAL SCOREBOARD</span>
      <h2 id="winnerBanner" style="font-size: 1.8rem; margin: 14px 0 6px; color: var(--gold);">🏆 Winner!</h2>
      <p class="muted" style="margin-top: 0;">Final rankings across all rounds</p>

      <div id="finalLeaderboard" style="text-align: left; margin: 16px 0;"></div>

      <button class="btn-primary" onclick="resetToLobby()">Play Again</button>
    </div>
  </div>

  <script>
    const FALLBACK_WORDS = {
      4: ["STAR", "FIRE", "WIND", "MOON", "GOLD", "BOOK", "GAME", "PLAY", "TIME", "DARK", "WAVE", "HERO"],
      5: ["STORM", "LIGHT", "BRAVE", "FLAME", "CLOUD", "STONE", "SWIFT", "CROWN", "NIGHT", "MAGIC", "POWER"],
      6: ["PLANET", "FRIGHT", "STORMY", "ROCKET", "BRIDGE", "CASTLE", "SILVER", "DRAGON", "FALCON", "JUNGLE", "WINTER", "MARKET"],
      7: ["THUNDER", "DIAMOND", "MYSTERY", "VICTORY", "KINGDOM", "CAPTAIN", "SHADOWS", "CRYSTAL", "WARRIOR"],
      8: ["CHAMPION", "TREASURE", "LIGHTING", "MOUNTAIN", "STRENGTH", "ABSOLUTE", "GUARDIAN", "MAGNETIC"]
    };

    const ALPHABET = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
    let players = [
      { name: "Player 1", score: 0, hand: "", superLetter: "A" },
      { name: "Player 2", score: 0, hand: "", superLetter: "A" }
    ];
    let totalRounds = 3;
    let wordLength = 6;
    let currentRound = 1;
    let currentPlayerIdx = 0;

    function randomLetter() {
      return ALPHABET[Math.floor(Math.random() * ALPHABET.length)];
    }

    function generateNewRoomCode() {
      let code = "";
      for (let i = 0; i < 6; i++) code += randomLetter();
      document.getElementById("roomCodeBadge").textContent = "ROOM: " + code;
    }

    function renderPlayers() {
      const list = document.getElementById("playerList");
      list.innerHTML = "";
      players.forEach((p, idx) => {
        const div = document.createElement("div");
        div.className = "player-pill";
        div.innerHTML = `
          <span><strong>${escapeHtml(p.name)}</strong></span>
          ${players.length > 1 ? `<button class="remove-btn" onclick="removePlayer(${idx})">Remove</button>` : ""}
        `;
        list.appendChild(div);
      });
    }

    function escapeHtml(str) {
      return str.replace(/[&<>"']/g, m => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[m]));
    }

    function addPlayer() {
      const input = document.getElementById("playerNameInput");
      const name = input.value.trim();
      const err = document.getElementById("lobbyError");
      if (!name) {
        err.textContent = "Enter a player name first.";
        return;
      }
      err.textContent = "";
      players.push({ name: name.slice(0, 16), score: 0, hand: "", superLetter: "A" });
      input.value = "";
      renderPlayers();
    }

    function removePlayer(idx) {
      if (players.length <= 1) return;
      players.splice(idx, 1);
      renderPlayers();
    }

    function showScreen(id) {
      ["lobbyScreen", "pickScreen", "revealScreen", "finalScreen"].forEach(s => {
        document.getElementById(s).classList.toggle("hidden", s !== id);
      });
    }

    function startGame() {
      const rVal = parseInt(document.getElementById("roundsInput").value, 10);
      const lVal = parseInt(document.getElementById("lengthInput").value, 10);
      const err = document.getElementById("lobbyError");

      if (players.length < 1) {
        err.textContent = "Add at least 1 player to start.";
        return;
      }
      if (!rVal || rVal < 1) {
        err.textContent = "Rounds must be at least 1.";
        return;
      }

      err.textContent = "";
      totalRounds = Math.min(rVal, 15);
      wordLength = lVal;
      currentRound = 1;
      players.forEach(p => { p.score = 0; });

      beginRound();
    }

    function beginRound() {
      currentPlayerIdx = 0;
      players.forEach(p => {
        p.hand = "";
        p.superLetter = randomLetter();
      });
      showTurn();
    }

    function showTurn() {
      const p = players[currentPlayerIdx];
      document.getElementById("roundBadge").textContent = `ROUND ${currentRound} / ${totalRounds}`;
      document.getElementById("turnProgress").textContent = `Player ${currentPlayerIdx + 1} of ${players.length}`;
      document.getElementById("currentPlayerName").textContent = `${p.name}'s Turn`;
      document.getElementById("requiredLengthText").textContent = wordLength;
      document.getElementById("superLetterDisplay").textContent = p.superLetter;

      const input = document.getElementById("lettersInput");
      input.value = "";
      input.maxLength = wordLength;
      input.placeholder = "A".repeat(wordLength);
      document.getElementById("pickError").textContent = "";

      showScreen("pickScreen");
      input.focus();
    }

    async function getRandomMeaningfulWord(length) {
      try {
        const res = await fetch(`https://random-word-api.herokuapp.com/word?length=${length}`);
        if (res.ok) {
          const data = await res.json();
          const word = String(data[0] || "").trim().toUpperCase();
          if (word.length === length && /^[A-Z]+$/.test(word)) {
            return { word, source: "Live dictionary" };
          }
        }
      } catch (e) {
        // Offline fallback below
      }
      const pool = FALLBACK_WORDS[length] || FALLBACK_WORDS[6];
      return { word: pool[Math.floor(Math.random() * pool.length)], source: "Offline word deck" };
    }

    async function submitTurn() {
      const raw = document.getElementById("lettersInput").value.trim().toUpperCase();
      const err = document.getElementById("pickError");

      if (raw.length !== wordLength || !/^[A-Z]+$/.test(raw)) {
        err.textContent = `Please enter exactly ${wordLength} letters (A–Z).`;
        return;
      }

      players[currentPlayerIdx].hand = raw;
      currentPlayerIdx++;

      if (currentPlayerIdx < players.length) {
        showTurn();
      } else {
        await revealRoundResults();
      }
    }

    function calculateScore(hand, targetWord, superLetter) {
      let matches = 0;
      const counted = new Set();
      for (const ch of hand) {
        if (!counted.has(ch) && targetWord.includes(ch)) {
          matches++;
          counted.add(ch);
        }
      }
      const bonus = targetWord.includes(superLetter) ? 2 : 0;
      return { matches, bonus, total: matches + bonus };
    }

    async function revealRoundResults() {
      const { word, source } = await getRandomMeaningfulWord(wordLength);
      document.getElementById("revealRoundBadge").textContent = `ROUND ${currentRound} / ${totalRounds} RESULT`;
      document.getElementById("wordSourceNote").textContent = `Source: ${source}`;

      const tiles = document.getElementById("targetTiles");
      tiles.innerHTML = "";
      for (const ch of word) {
        const div = document.createElement("div");
        div.className = "tile";
        div.textContent = ch;
        tiles.appendChild(div);
      }

      const roundData = players.map(p => {
        const s = calculateScore(p.hand, word, p.superLetter);
        p.score += s.total;
        return { ...p, ...s };
      }).sort((a, b) => b.total - a.total);

      const list = document.getElementById("roundResultsList");
      list.innerHTML = "";
      roundData.forEach(r => {
        const row = document.createElement("div");
        row.className = `result-row ${r.bonus > 0 ? "hit" : ""}`;
        row.innerHTML = `
          <div>
            <strong>${escapeHtml(r.name)}</strong>
            <div class="muted">${r.hand} • Matches: ${r.matches} • Super (${r.superLetter}): +${r.bonus}</div>
          </div>
          <div class="center">
            <div class="score-big">+${r.total}</div>
            <div class="muted">Total: ${r.score}</div>
          </div>
        `;
        list.appendChild(row);
      });

      document.getElementById("nextRoundBtn").textContent =
        currentRound < totalRounds ? "Next Round" : "See Final Winner";

      showScreen("revealScreen");
    }

    function nextRound() {
      if (currentRound < totalRounds) {
        currentRound++;
        beginRound();
      } else {
        showFinalResults();
      }
    }

    function showFinalResults() {
      const sorted = [...players].sort((a, b) => b.score - a.score);
      const topScore = sorted[0].score;
      const winners = sorted.filter(p => p.score === topScore).map(p => p.name);

      document.getElementById("winnerBanner").textContent =
        winners.length > 1
          ? `🤝 Tie: ${winners.join(" & ")}!`
          : `🏆 ${winners[0]} Wins!`;

      const board = document.getElementById("finalLeaderboard");
      board.innerHTML = "";
      sorted.forEach((p, i) => {
        const row = document.createElement("div");
        row.className = `result-row ${i === 0 ? "hit" : ""}`;
        row.innerHTML = `
          <strong>#${i + 1} ${escapeHtml(p.name)}</strong>
          <span class="score-big">${p.score} pts</span>
        `;
        board.appendChild(row);
      });

      showScreen("finalScreen");
    }

    function resetToLobby() {
      showScreen("lobbyScreen");
    }

    // Enter key convenience
    document.getElementById("playerNameInput").addEventListener("keydown", e => {
      if (e.key === "Enter") addPlayer();
    });
    document.getElementById("lettersInput").addEventListener("keydown", e => {
      if (e.key === "Enter") submitTurn();
    });

    // Init
    generateNewRoomCode();
    renderPlayers();
  </script>
</body>
</html>
