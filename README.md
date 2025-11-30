# tic-tac-toe-game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Epic Tic Tac Toe</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            transition: background 0.5s;
        }
        body.neon {
            background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
        }
        body.ocean {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
        }
        body.sunset {
            background: linear-gradient(135deg, #ff6b6b 0%, #feca57 100%);
        }
        .particles {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }
        .particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: rgba(255,255,255,0.5);
            border-radius: 50%;
            animation: float 4s infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0) translateX(0); opacity: 0; }
            50% { opacity: 1; }
            100% { transform: translateY(-100vh) translateX(50px); opacity: 0; }
        }
        .game-container {
            background: rgba(255,255,255,0.95);
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.4);
            text-align: center;
            max-width: 550px;
            position: relative;
            z-index: 2;
            backdrop-filter: blur(10px);
        }
        .neon .game-container {
            background: rgba(15,12,41,0.95);
            box-shadow: 0 0 40px rgba(102,126,234,0.5);
        }
        h1 {
            color: #667eea;
            margin-bottom: 10px;
            font-size: 42px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
            animation: glow 2s ease-in-out infinite;
        }
        .neon h1 {
            color: #00ffff;
            text-shadow: 0 0 10px #00ffff, 0 0 20px #00ffff;
        }
        @keyframes glow {
            0%, 100% { filter: brightness(1); }
            50% { filter: brightness(1.2); }
        }
        .settings {
            margin: 20px 0;
            padding: 20px;
            background: rgba(240,240,240,0.8);
            border-radius: 15px;
        }
        .neon .settings {
            background: rgba(48,43,99,0.5);
        }
        .setting-row {
            margin: 12px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        .setting-label {
            font-weight: bold;
            color: #333;
            font-size: 14px;
        }
        .neon .setting-label {
            color: #00ffff;
        }
        .mode-select button, .difficulty-btn, .theme-btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 8px 14px;
            margin: 2px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 13px;
            transition: all 0.3s;
            font-weight: 600;
        }
        .mode-select button:hover, .difficulty-btn:hover, .theme-btn:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        .mode-select button.active, .difficulty-btn.active, .theme-btn.active {
            background: linear-gradient(135deg, #ff6b6b 0%, #feca57 100%);
            box-shadow: 0 5px 15px rgba(255,107,107,0.4);
        }
        .sound-toggle {
            width: 50px;
            height: 26px;
            background: #ccc;
            border-radius: 13px;
            position: relative;
            cursor: pointer;
            transition: background 0.3s;
        }
        .sound-toggle.active {
            background: linear-gradient(135deg, #4ecdc4 0%, #44a08d 100%);
        }
        .sound-toggle::after {
            content: '';
            position: absolute;
            width: 22px;
            height: 22px;
            background: white;
            border-radius: 50%;
            top: 2px;
            left: 2px;
            transition: left 0.3s;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        .sound-toggle.active::after {
            left: 26px;
        }
        .status {
            font-size: 26px;
            margin: 20px 0;
            color: #333;
            font-weight: bold;
            min-height: 35px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }
        .neon .status {
            color: #fff;
            text-shadow: 0 0 10px #00ffff;
        }
        .timer {
            font-size: 20px;
            color: #ff6b6b;
            margin: 10px 0;
            font-weight: bold;
        }
        .board {
            display: grid;
            grid-template-columns: repeat(3, 110px);
            grid-gap: 12px;
            margin: 30px auto;
            max-width: 360px;
            perspective: 1000px;
        }
        .cell {
            width: 110px;
            height: 110px;
            background: linear-gradient(145deg, #f5f5f5, #e0e0e0);
            border: none;
            border-radius: 15px;
            font-size: 52px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s;
            color: #667eea;
            position: relative;
            box-shadow: 5px 5px 15px rgba(0,0,0,0.1);
        }
        .neon .cell {
            background: linear-gradient(145deg, #302b63, #24243e);
            box-shadow: 0 0 10px rgba(0,255,255,0.3);
        }
        .cell:hover:not(:disabled) {
            transform: scale(1.1) translateY(-5px);
            box-shadow: 0 10px 30px rgba(102,126,234,0.4);
        }
        .cell:disabled {
            cursor: not-allowed;
        }
        .cell.x {
            color: #ff6b6b;
            animation: popIn 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }
        .cell.o {
            color: #4ecdc4;
            animation: popIn 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55);
        }
        .neon .cell.x {
            color: #ff00ff;
            text-shadow: 0 0 15px #ff00ff;
        }
        .neon .cell.o {
            color: #00ffff;
            text-shadow: 0 0 15px #00ffff;
        }
        .cell.winner {
            background: linear-gradient(135deg, #ffd93d 0%, #feca57 100%);
            animation: winPulse 0.6s infinite, rotate3d 1s;
        }
        .cell.hint {
            animation: hintPulse 0.8s;
        }
        @keyframes hintPulse {
            0%, 100% { box-shadow: 0 0 0 rgba(78,205,196,0); }
            50% { box-shadow: 0 0 20px 5px rgba(78,205,196,0.8); }
        }
        .cell.last-move::after {
            content: '';
            position: absolute;
            top: 8px;
            right: 8px;
            width: 12px;
            height: 12px;
            background: #ff6b6b;
            border-radius: 50%;
            animation: blink 1s infinite;
            box-shadow: 0 0 10px #ff6b6b;
        }
        @keyframes popIn {
            0% { transform: scale(0) rotate(0deg); opacity: 0; }
            50% { transform: scale(1.3) rotate(180deg); }
            100% { transform: scale(1) rotate(360deg); opacity: 1; }
        }
        @keyframes winPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.15); }
        }
        @keyframes rotate3d {
            0% { transform: rotateY(0deg); }
            100% { transform: rotateY(360deg); }
        }
        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0; }
        }
        .controls {
            margin-top: 30px;
            display: flex;
            gap: 10px;
            justify-content: center;
            flex-wrap: wrap;
        }
        .reset-btn, .undo-btn, .hint-btn {
            background: linear-gradient(135deg, #ff6b6b 0%, #ee5a6f 100%);
            color: white;
            border: none;
            padding: 12px 24px;
            font-size: 16px;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
            box-shadow: 0 4px 15px rgba(255,107,107,0.3);
        }
        .undo-btn {
            background: linear-gradient(135deg, #ffa726 0%, #fb8c00 100%);
            box-shadow: 0 4px 15px rgba(255,167,38,0.3);
        }
        .hint-btn {
            background: linear-gradient(135deg, #4ecdc4 0%, #44a08d 100%);
            box-shadow: 0 4px 15px rgba(78,205,196,0.3);
        }
        .reset-btn:hover, .undo-btn:hover, .hint-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.3);
        }
        .reset-btn:disabled, .undo-btn:disabled, .hint-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }
        .score {
            display: flex;
            justify-content: space-around;
            margin-top: 30px;
            padding: 20px;
            background: rgba(240,240,240,0.8);
            border-radius: 15px;
        }
        .neon .score {
            background: rgba(48,43,99,0.5);
        }
        .score-item {
            text-align: center;
        }
        .score-label {
            font-size: 13px;
            color: #666;
            margin-bottom: 5px;
        }
        .neon .score-label {
            color: #aaa;
        }
        .score-value {
            font-size: 32px;
            font-weight: bold;
            color: #667eea;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }
        .neon .score-value {
            color: #00ffff;
            text-shadow: 0 0 10px #00ffff;
        }
        .streak {
            margin-top: 15px;
            font-size: 16px;
            color: #ff6b6b;
            font-weight: bold;
        }
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            background: #ffd93d;
            position: absolute;
            animation: confettiFall 3s ease-out forwards;
        }
        @keyframes confettiFall {
            to {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="particles" id="particles"></div>
    
    <div class="game-container">
        <h1>✨ Epic Tic Tac Toe ✨</h1>
        
        <div class="settings">
            <div class="setting-row">
                <span class="setting-label">Mode:</span>
                <div class="mode-select">
                    <button onclick="setMode('computer')" class="active" id="computerBtn">🤖 vs AI</button>
                    <button onclick="setMode('player')" id="playerBtn">👥 vs Player</button>
                </div>
            </div>
            
            <div class="setting-row" id="difficultyRow">
                <span class="setting-label">AI Level:</span>
                <div>
                    <button class="difficulty-btn" onclick="setDifficulty('easy')" id="easyBtn">😊 Easy</button>
                    <button class="difficulty-btn active" onclick="setDifficulty('medium')" id="mediumBtn">😎 Medium</button>
                    <button class="difficulty-btn" onclick="setDifficulty('hard')" id="hardBtn">🔥 Hard</button>
                </div>
            </div>
            
            <div class="setting-row">
                <span class="setting-label">Theme:</span>
                <div>
                    <button class="theme-btn active" onclick="setTheme('default')" id="defaultBtn">🌈 Default</button>
                    <button class="theme-btn" onclick="setTheme('neon')" id="neonBtn">💜 Neon</button>
                    <button class="theme-btn" onclick="setTheme('ocean')" id="oceanBtn">🌊 Ocean</button>
                    <button class="theme-btn" onclick="setTheme('sunset')" id="sunsetBtn">🌅 Sunset</button>
                </div>
            </div>
            
            <div class="setting-row">
                <span class="setting-label">Sound:</span>
                <div class="sound-toggle active" id="soundToggle" onclick="toggleSound()"></div>
            </div>
        </div>
        
        <div class="status" id="status">Your turn! 🎮</div>
        <div class="timer" id="timer"></div>
        
        <div class="board" id="board">
            <button class="cell" onclick="makeMove(0)"></button>
            <button class="cell" onclick="makeMove(1)"></button>
            <button class="cell" onclick="makeMove(2)"></button>
            <button class="cell" onclick="makeMove(3)"></button>
            <button class="cell" onclick="makeMove(4)"></button>
            <button class="cell" onclick="makeMove(5)"></button>
            <button class="cell" onclick="makeMove(6)"></button>
            <button class="cell" onclick="makeMove(7)"></button>
            <button class="cell" onclick="makeMove(8)"></button>
        </div>
        
        <div class="controls">
            <button class="hint-btn" onclick="showHint()" id="hintBtn">💡 Hint</button>
            <button class="undo-btn" onclick="undoMove()" id="undoBtn" disabled>↩️ Undo</button>
            <button class="reset-btn" onclick="resetGame()">🔄 New Game</button>
        </div>
        
        <div class="score">
            <div class="score-item">
                <div class="score-label">You 🎯</div>
                <div class="score-value" id="playerScore">0</div>
            </div>
            <div class="score-item">
                <div class="score-label">Draws 🤝</div>
                <div class="score-value" id="drawScore">0</div>
            </div>
            <div class="score-item">
                <div class="score-label" id="opponentLabel">AI 🤖</div>
                <div class="score-value" id="computerScore">0</div>
            </div>
        </div>
        
        <div class="streak" id="streak"></div>
    </div>

    <script>
        let board = ['', '', '', '', '', '', '', '', ''];
        let currentPlayer = 'X';
        let gameActive = true;
        let gameMode = 'computer';
        let difficulty = 'medium';
        let scores = { player: 0, computer: 0, draw: 0 };
        let moveHistory = [];
        let soundEnabled = true;
        let currentTheme = 'default';
        let timerInterval;
        let moveTime = 0;
        let winStreak = 0;
        let hintsUsed = 0;

        const winPatterns = [
            [0, 1, 2], [3, 4, 5], [6, 7, 8],
            [0, 3, 6], [1, 4, 7], [2, 5, 8],
            [0, 4, 8], [2, 4, 6]
        ];

        // Create floating particles
        function createParticles() {
            const container = document.getElementById('particles');
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                particle.style.left = Math.random() * 100 + '%';
                particle.style.animationDelay = Math.random() * 4 + 's';
                particle.style.animationDuration = (Math.random() * 3 + 2) + 's';
                container.appendChild(particle);
            }
        }
        createParticles();

        function playSound(type) {
            if (!soundEnabled) return;
            const audioContext = new (window.AudioContext || window.webkitAudioContext)();
            const oscillator = audioContext.createOscillator();
            const gainNode = audioContext.createGain();
            
            oscillator.connect(gainNode);
            gainNode.connect(audioContext.destination);
            
            if (type === 'move') {
                oscillator.frequency.value = 400;
                gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1);
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.1);
            } else if (type === 'win') {
                [523, 659, 784].forEach((freq, i) => {
                    const osc = audioContext.createOscillator();
                    const gain = audioContext.createGain();
                    osc.connect(gain);
                    gain.connect(audioContext.destination);
                    osc.frequency.value = freq;
                    gain.gain.setValueAtTime(0.2, audioContext.currentTime + i * 0.15);
                    gain.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + i * 0.15 + 0.3);
                    osc.start(audioContext.currentTime + i * 0.15);
                    osc.stop(audioContext.currentTime + i * 0.15 + 0.3);
                });
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('soundToggle').classList.toggle('active', soundEnabled);
        }

        function setMode(mode) {
            gameMode = mode;
            document.getElementById('computerBtn').classList.toggle('active', mode === 'computer');
            document.getElementById('playerBtn').classList.toggle('active', mode === 'player');
            document.getElementById('opponentLabel').textContent = mode === 'computer' ? 'AI 🤖' : 'Player 2 ❌';
            document.getElementById('difficultyRow').style.display = mode === 'computer' ? 'flex' : 'none';
            resetGame();
        }

        function setDifficulty(level) {
            difficulty = level;
            ['easy', 'medium', 'hard'].forEach(d => {
                document.getElementById(d + 'Btn').classList.toggle('active', d === level);
            });
        }

        function setTheme(theme) {
            currentTheme = theme;
            document.body.className = theme;
            ['default', 'neon', 'ocean', 'sunset'].forEach(t => {
                document.getElementById(t + 'Btn').classList.toggle('active', t === theme);
            });
        }

        function startTimer() {
            moveTime = 0;
            clearInterval(timerInterval);
            timerInterval = setInterval(() => {
                moveTime++;
                document.getElementById('timer').textContent = `⏱️ ${moveTime}s`;
            }, 1000);
        }

        function stopTimer() {
            clearInterval(timerInterval);
            document.getElementById('timer').textContent = '';
        }

        function makeMove(index) {
            if (!gameActive || board[index] !== '') return;

            document.querySelectorAll('.cell').forEach(c => c.classList.remove('last-move'));
            
            moveHistory.push([...board]);
            board[index] = currentPlayer;
            updateBoard();
            playSound('move');
            
            document.querySelectorAll('.cell')[index].classList.add('last-move');
            document.getElementById('undoBtn').disabled = false;
            
            if (checkWin()) {
                endGame(currentPlayer);
                return;
            }
            
            if (board.every(cell => cell !== '')) {
                endGame('draw');
                return;
            }

            currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
            updateStatus();

            if (gameMode === 'computer' && currentPlayer === 'O' && gameActive) {
                setTimeout(computerMove, 600);
            }
        }

        function computerMove() {
            let move = -1;
            
            if (difficulty === 'easy') {
                const available = board.map((cell, i) => cell === '' ? i : -1).filter(i => i !== -1);
                move = available[Math.floor(Math.random() * available.length)];
            } else if (difficulty === 'medium') {
                move = Math.random() < 0.7 ? getBestMove() : getRandomMove();
            } else {
                move = getBestMove();
            }
            
            if (move !== -1) {
                makeMove(move);
            }
        }

        function getRandomMove() {
            const available = board.map((cell, i) => cell === '' ? i : -1).filter(i => i !== -1);
            return available[Math.floor(Math.random() * available.length)];
        }

        function getBestMove() {
            for (let pattern of winPatterns) {
                let oCount = 0, xCount = 0, emptyIndex = -1;
                for (let i of pattern) {
                    if (board[i] === 'O') oCount++;
                    else if (board[i] === 'X') xCount++;
                    else emptyIndex = i;
                }
                if (oCount === 2 && emptyIndex !== -1) return emptyIndex;
            }

            for (let pattern of winPatterns) {
                let oCount = 0, xCount = 0, emptyIndex = -1;
                for (let i of pattern) {
                    if (board[i] === 'O') oCount++;
                    else if (board[i] === 'X') xCount++;
                    else emptyIndex = i;
                }
                if (xCount === 2 && emptyIndex !== -1) return emptyIndex;
            }

            if (board[4] === '') return 4;

            const corners = [0, 2, 6, 8];
            const availableCorners = corners.filter(i => board[i] === '');
            if (availableCorners.length > 0) {
                return availableCorners[Math.floor(Math.random() * availableCorners.length)];
            }

            return getRandomMove();
        }

        function showHint() {
            if (!gameActive || currentPlayer !== 'X') return;
            
            hintsUsed++;
            const bestMove = getBestMove();
            if (bestMove !== -1) {
                const cells = document.querySelectorAll('.cell');
                cells[bestMove].classList.add('hint');
                setTimeout(() => cells[bestMove].classList.remove('hint'), 800);
            }
        }

        function undoMove() {
            if (moveHistory.length === 0) return;
            
            if (gameMode === 'computer' && moveHistory.length >= 2) {
                moveHistory.pop();
                board = moveHistory.pop();
            } else {
                board = moveHistory.pop();
            }
            
            currentPlayer = 'X';
            gameActive = true;
            updateBoard();
            updateStatus();
            
            if (moveHistory.length === 0) {
                document.getElementById('undoBtn').disabled = true;
            }
        }

        function checkWin() {
            for (let pattern of winPatterns) {
                const [a, b, c] = pattern;
                if (board[a] && board[a] === board[b] && board[a] === board[c]) {
                    highlightWinner(pattern);
                    return true;
                }
            }
            return false;
        }

        function highlightWinner(pattern) {
            const cells = document.querySelectorAll('.cell');
            pattern.forEach(i => cells[i].classList.add('winner'));
        }

        function createConfetti() {
            for (let i = 0; i < 50; i++) {
                setTimeout(() => {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.left = Math.random() * 100 + '%';
                    confetti.style.top = '-10px';
                    confetti.style.background = ['#ff6b6b', '#4ecdc4', '#ffd93d', '#a8e6cf'][Math.floor(Math.random() * 4)];
                    document.body.appendChild(confetti);
                    setTimeout(() => confetti.remove(), 3000);
                }, i * 30);
            }
        }

        function endGame(winner) {
            gameActive = false;
            stopTimer();
            const status = document.getElementById('status');
            
            if (winner === 'draw') {
                status.textContent = "It's a Draw! 🤝";
                scores.draw++;
                document.getElementById('drawScore').textContent = scores.draw;
                winStreak = 0;
            } else if (winner === 'X') {
                status.textContent = `🎉 You Win! Amazing! 🎉`;
                scores.player++;
                document.getElementById('playerScore').textContent = scores.player;
                playSound('win');
                createConfetti();
                winStreak++;
                updateStreak();
            } else {
                const opponentName = gameMode === 'computer' ? '🤖 AI' : '👥 Player 2';
                status.textContent = `${opponentName} Wins! 🏆`;
                scores.computer++;
                document.getElementById('computerScore').textContent = scores.computer;
                winStreak = 0;
                updateStreak();
            }
        }

        function updateStreak() {
            const streakEl = document.getElementById('streak');
            if (winStreak >= 2) {
                streakEl.textContent = `🔥 ${winStreak} Win Streak! Keep going! 🔥`;
            } else {
                streakEl.textContent = '';
            }
        }

        function updateBoard() {
            const cells = document.querySelectorAll('.cell');
            cells.forEach((cell, i) => {
                cell.textContent = board[i];
                cell.disabled = board[i] !== '' || !gameActive;
                cell.className = 'cell';
                if (board[i] === 'X') cell.classList.add('x');
                if (board[i] === 'O') cell.classList.add('o');
            });
        }

        function updateStatus() {
            const status = document.getElementById('status');
            if (gameActive) {
                if (gameMode === 'computer') {
                    status.textContent = currentPlayer === 'X' ? '🎮 Your turn!' : '🤖 AI is thinking...';
                } else {
                    status.textContent = `${currentPlayer === 'X' ? '🎯 Player 1' : '❌ Player 2'}'s turn!`;
                }
            }
        }

        function resetGame() {
            board = ['', '', '', '', '', '', '', '', ''];
            currentPlayer = 'X';
            gameActive = true;
            moveHistory = [];
            hintsUsed = 0;
            updateBoard();
            updateStatus();
            stopTimer();
            startTimer();
            document.getElementById('undoBtn').disabled = true;
            document.querySelectorAll('.cell').forEach(c => c.classList.remove('last-move'));
        }

        startTimer();
    </script>
</body>
</html>
