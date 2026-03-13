<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Secret Garden</title>
    <link href="https://fonts.googleapis.com/css2?family=VT323&display=swap" rel="stylesheet">
    <style>
        :root {
            --game-blue: #add8e6;
            --game-pink: #ffb6c1;
            --game-yellow: #ffff00;
            --deep-rose: #ff85a1;
            --grass-light: #90ee90;
            --grass-dark: #7ccd7c;
        }

        body {
            margin: 0; padding: 0;
            font-family: 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, var(--game-blue), var(--game-pink), var(--game-yellow));
            height: 100vh; display: flex; justify-content: center; align-items: center;
            overflow: hidden;
        }

        .screen {
            display: none; width: 95%; max-width: 450px;
            background: rgba(255, 255, 255, 0.95);
            padding: 25px; border-radius: 15px; border: 4px solid white;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
            flex-direction: column; align-items: center; text-align: center;
        }

        .screen.active { display: flex; animation: fadeIn 0.4s ease-in-out; }

        @keyframes fadeIn { from { opacity: 0; transform: scale(0.95); } to { opacity: 1; transform: scale(1); } }

        h1 { font-family: 'VT323', monospace; font-size: 2.8rem; color: var(--deep-rose); margin: 0 0 10px; }

        .btn {
            background: var(--deep-rose); color: white; border: 3px solid #ff4d79;
            padding: 12px 24px; border-radius: 8px; font-family: 'VT323', monospace;
            font-size: 1.4rem; cursor: pointer; text-transform: uppercase; margin-top: 10px;
        }

        /* Game Grid */
        #grid-container {
            display: grid; grid-template-columns: repeat(10, 1fr);
            width: 100%; aspect-ratio: 1/1; background: #333; border: 5px solid #555; gap: 1px;
        }

        .cell {
            background-color: var(--grass-light); display: flex; justify-content: center;
            align-items: center; font-size: 1.6rem; image-rendering: pixelated;
        }
        .cell:nth-child(even) { background-color: var(--grass-dark); }
        .cell.gate { background-color: gold !important; animation: pulse 1s infinite; font-size: 1.8rem; }
        @keyframes pulse { 0% { opacity: 0.7; } 50% { opacity: 1; } 100% { opacity: 0.7; } }

        /* Controls */
        .controls { display: grid; grid-template-columns: repeat(3, 60px); gap: 8px; margin-top: 15px; }
        .d-btn { background: #eee; border: 3px solid #ccc; border-radius: 8px; font-size: 1.2rem; height: 55px; cursor: pointer; }

        /* Scene Styles */
        #scene-area {
            width: 100%; height: 280px; background: #b4eeb4;
            border-radius: 10px; position: relative; overflow: hidden;
            border: 4px solid #8fbc8f;
        }
        .actor { position: absolute; font-size: 2.8rem; transition: all 2.5s cubic-bezier(0.4, 0, 0.2, 1); }
        .scenery-item { position: absolute; font-size: 1.4rem; pointer-events: none; }

        /* Letter Styles */
        #letter-content {
            display: block; background: #fffaf0; padding: 25px; border-radius: 10px;
            border: 2px dashed var(--deep-rose); font-family: 'VT323', monospace;
            line-height: 1.6; text-align: left; font-size: 1.15rem;
            max-height: 65vh; overflow-y: auto;
        }
        .poem-box {
            text-align: center; font-style: italic; color: #b03a2e; margin-bottom: 20px;
            padding: 10px; border-bottom: 1px double #ffb6c1;
        }
    </style>
</head>
<body>

    <audio id="bgMusic" loop>
        <source src="WhatsApp Audio 2026-03-05 at 19.17.28.mp4" type="audio/mpeg">
    </audio>

    <div id="menu-screen" class="screen active">
        <h1>GARDEN QUEST</h1>
        <p style="font-family:'VT323'; font-size:1.4rem;">Collect the 14 blooms to reach .....</p>
        <button class="btn" onclick="startGame()">Start Journey</button>
        <button class="btn" style="background:var(--game-blue); border-color:#87ceeb;" onclick="toggleMusic()">🎵 Music Toggle</button>
    </div>

    <div id="game-screen" class="screen">
        <div style="width:100%; display:flex; justify-content:space-between; font-family:'VT323'; font-size:1.4rem; margin-bottom:5px;">
            <span>FLOWERS: <span id="score">0</span>/14</span>
            <span id="game-hint" style="color:var(--deep-rose)">Gather the beauty...</span>
        </div>
        <div id="grid-container"></div>
        <div class="controls">
            <div style="grid-column:2"><button class="d-btn" onclick="movePlayer(0,-1)">▲</button></div>
            <button class="d-btn" style="grid-row:2; grid-column:1" onclick="movePlayer(-1,0)">◀</button>
            <button class="d-btn" style="grid-row:2; grid-column:2" onclick="movePlayer(0,1)">▼</button>
            <button class="d-btn" style="grid-row:2; grid-column:3" onclick="movePlayer(1,0)">▶</button>
        </div>
    </div>

    <div id="scene-screen" class="screen">
        <h1>The Reunion</h1>
        <div id="scene-area">
            <div id="female-actor" class="actor" style="right: 30px; top: 110px;">👸</div>
            <div id="male-actor" class="actor" style="left: -60px; top: 110px;">🧑‍🌾</div>
        </div>
        <div id="dialogue-box" style="margin-top:15px; font-family:'VT323'; font-size:1.5rem;">
            ..... is walking towards .....
        </div>
        <button id="final-btn" class="btn" style="display:none;" onclick="showLetter()">Read the Letter ✉️</button>
    </div>

    <div id="letter-screen" class="screen">
        <h1>For .....</h1>
        <div id="letter-content">
            <div class="poem-box">
                "The sketches you ink with such delicate grace,<br>
                Mirror the lines of your beautiful face.<br>
                I’ve watched as you capture a world so divine,<br>
                Through every portrait and hand-drawn design.<br>
                But no canvas or page could ever hold true,<br>
                For you look as beautiful as the drawings made by you."
            </div>

            <p><strong>Dearest .....,</strong></p>
            <p>In the quiet garden of my thoughts, you are the most vibrant bloom. I wanted to thank you for the light you bring—a kindness so poetic it leaves me breathless. Your friendship is a melody I hope to play forever, a masterpiece I am lucky enough to witness every day.</p>
            
            <p>Forgive me for the times the colors ran thin or the shadows grew too long. I am sorry for every moment I lacked the grace you deserve; my mistakes are but rough drafts in a story where you are the perfect finish. I carry a heavy heart for the times I let you down, but I carry a joyful spirit because you are in my life.</p>
            
            <p>Happy 14th Birthday. May your year be as colorful as your art and as bright as your soul.</p>
            
            <p style="text-align:right; font-weight:bold;">Forever, .....</p>
            <p style="text-align:center; color:var(--deep-rose); font-size:1.5rem;">🌸 🌷 🌺 🌻</p>
        </div>
        <button class="btn" onclick="location.reload()">Back to Start</button>
    </div>

    <script>
        let score = 0;
        let playerPos = { x: 0, y: 0 };
        const flowerTypes = ['🌻', '🌺', '🌷', '🌸']; 
        const gridSize = 10;
        let gateActive = false;

        const mapLayout = [
            "P . . . B . F . . B",
            ". B B . . . B . F .",
            "F . . . F . . . . .",
            ". . B B . B B . F .",
            "B . . F . F . . . B",
            ". . F . B . B . F .",
            "F . . . . . F . . .",
            ". B B . F . . B B .",
            "F . . . B . F . . .",
            ". . F . . . B . F ."
        ];

        function switchScreen(id) {
            document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
            document.getElementById(id).classList.add('active');
        }

        function toggleMusic() {
            const m = document.getElementById('bgMusic');
            if (m.paused) { m.play().catch(() => alert("Click the screen first to enable music!")); }
            else { m.pause(); }
        }

        function startGame() {
            score = 0;
            gateActive = false;
            switchScreen('game-screen');
            buildGrid();
            document.addEventListener('keydown', handleKeys);
        }

        function buildGrid() {
            const container = document.getElementById('grid-container');
            container.innerHTML = '';
            for (let y = 0; y < gridSize; y++) {
                let row = mapLayout[y].split(' ');
                for (let x = 0; x < gridSize; x++) {
                    let cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.id = `cell-${x}-${y}`;
                    if (row[x] === 'B') cell.innerText = '🌳';
                    else if (row[x] === 'F') cell.innerText = flowerTypes[Math.floor(Math.random()*4)];
                    else if (row[x] === 'P') { playerPos = {x, y}; cell.innerText = '🧑‍🌾'; }
                    container.appendChild(cell);
                }
            }
        }

        function movePlayer(dx, dy) {
            let nx = playerPos.x + dx, ny = playerPos.y + dy;
            if (nx < 0 || nx >= gridSize || ny < 0 || ny >= gridSize) return;
            
            let target = document.getElementById(`cell-${nx}-${ny}`);
            if (target.innerText === '🌳') return;

            if (gateActive && nx === 9 && ny === 5) {
                startCutscene();
                return;
            }

            document.getElementById(`cell-${playerPos.x}-${playerPos.y}`).innerText = '';
            
            if (flowerTypes.includes(target.innerText)) {
                score++;
                document.getElementById('score').innerText = score;
                if (score >= 14) activateGate();
            }

            playerPos = {x: nx, y: ny};
            target.innerText = '🧑‍🌾';
        }

        function handleKeys(e) {
            if (e.key.includes('Arrow')) {
                const map = {ArrowUp:[0,-1], ArrowDown:[0,1], ArrowLeft:[-1,0], ArrowRight:[1,0]};
                movePlayer(...map[e.key]);
            }
        }

        function activateGate() {
            gateActive = true;
            const gateCell = document.getElementById('cell-9-5');
            gateCell.innerText = '🚪';
            gateCell.classList.add('gate');
            document.getElementById('game-hint').innerText = "THE PATH IS OPEN!";
        }

        function startCutscene() {
            document.removeEventListener('keydown', handleKeys);
            switchScreen('scene-screen');
            const area = document.getElementById('scene-area');
            
            // Add decorative trees/flowers for the scene
            for(let i=0; i<18; i++) {
                let f = document.createElement('div');
                f.className = 'scenery-item';
                f.innerText = ['🌺','🌷','🌸','🌻','🌲','🌳'][Math.floor(Math.random()*6)];
                f.style.left = Math.random()*90+'%';
                f.style.top = Math.random()*85+'%';
                area.appendChild(f);
            }

            setTimeout(() => {
                const male = document.getElementById('male-actor');
                male.style.left = '120px';
                
                setTimeout(() => {
                    document.getElementById('dialogue-box').innerText = "..... presents the bouquet.";
                    male.innerText = '💐';
                    setTimeout(() => {
                        document.getElementById('dialogue-box').innerText = "Happy Birthday, .....!";
                        document.getElementById('final-btn').style.display = 'block';
                    }, 1200);
                }, 2600);
            }, 500);
        }

        function showLetter() {
            switchScreen('letter-screen');
        }
    </script>
</body>
</html>
