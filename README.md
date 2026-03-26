<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Lendário Flappy Edition</title>
    <style>
        :root {
            --bg-color: #0b0c10;
            --neon-pink: #ff007f;
            --neon-blue: #00f0ff;
            --neon-purple: #7a0cd1;
            --neon-yellow: #ffd700;
            --text-color: #ffffff;
            --glow-blur: 15px;
            --animation-speed: 2s;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Roboto, sans-serif;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background-color: #05050a;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            color: var(--text-color);
            touch-action: manipulation;
        }

        #game-container {
            width: 380px;
            height: 480px;
            background: linear-gradient(to bottom, #0b0c10, #1f2833);
            border: 3px solid var(--neon-blue);
            border-radius: 20px;
            box-shadow: 0 0 var(--glow-blur) var(--neon-blue);
            position: relative;
            overflow: hidden;
        }

        .grid-bg {
            position: absolute;
            width: 100%;
            height: 100%;
            background-image: 
                linear-gradient(rgba(0, 240, 255, 0.1) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 240, 255, 0.1) 1px, transparent 1px);
            background-size: 40px 40px;
            animation: moveGrid 2s linear infinite;
        }

        @keyframes moveGrid {
            0% { background-position: 0 0; }
            100% { background-position: -40px 0; }
        }

        #bird {
            width: 35px;
            height: 25px;
            background: var(--neon-pink);
            position: absolute;
            left: 80px;
            top: 200px;
            border-radius: 50% 50% 20% 20%;
            box-shadow: 0 0 var(--glow-blur) var(--neon-pink);
            z-index: 10;
        }

        .gold-skin {
            background: linear-gradient(45deg, #ffd700, #fff, #ffd700, #b8860b) !important;
            background-size: 300% 300% !important;
            animation: goldFlow 2s linear infinite;
            box-shadow: 0 0 calc(var(--glow-blur) * 1.5) var(--neon-yellow) !important;
        }
        @keyframes goldFlow { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }

        .led-skin {
            animation: rgbFlow 3s linear infinite !important;
            box-shadow: 0 0 calc(var(--glow-blur) * 2) var(--neon-blue) !important;
        }
        @keyframes rgbFlow {
            0% { background: #ff0000; }
            33% { background: #00ff00; }
            66% { background: #0000ff; }
            100% { background: #ff0000; }
        }

        .purple-led-skin {
            background: #a300ff !important;
            box-shadow: 0 0 10px #a300ff !important;
        }

        .pipe {
            position: absolute;
            width: 60px;
            background: linear-gradient(90deg, var(--neon-purple), #45a29e);
            border: 2px solid var(--neon-blue);
            box-shadow: 0 0 var(--glow-blur) var(--neon-purple);
            border-radius: 8px;
        }

        .gem {
            position: absolute;
            width: 22px;
            height: 22px;
            background: var(--neon-blue);
            clip-path: polygon(50% 0%, 100% 35%, 82% 100%, 18% 100%, 0% 35%);
            box-shadow: 0 0 var(--glow-blur) var(--neon-blue);
            z-index: 15;
            animation: spin 1.5s linear infinite;
        }
        @keyframes spin { 0% { transform: rotateY(0deg); } 100% { transform: rotateY(360deg); } }

        .hud {
            position: absolute;
            top: 15px;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            z-index: 20;
        }

        #score-display { font-size: 2.2rem; font-weight: bold; text-shadow: 0 0 10px var(--neon-blue); }
        #wallet-display { font-size: 1.5rem; color: var(--neon-blue); font-weight: bold; text-shadow: 0 0 10px var(--neon-blue); }

        .menu-overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(11, 12, 16, 0.96);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 30;
            backdrop-filter: blur(5px);
            padding: 15px;
        }

        h1 { font-size: 1.5rem; margin-bottom: 5px; color: var(--neon-pink); text-shadow: 0 0 10px var(--neon-pink); text-transform: uppercase; text-align: center; }

        .creator-tag {
            font-size: 0.75rem;
            color: #aaa;
            margin-bottom: 10px;
            font-weight: bold;
            letter-spacing: 1px;
        }

        .panel {
            width: 100%;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 12px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            max-height: 250px;
            overflow-y: auto;
        }

        .panel-title { font-size: 0.9rem; color: var(--neon-blue); text-align: center; margin-bottom: 10px; font-weight: bold; text-transform: uppercase;}

        .btn-action {
            width: 220px;
            padding: 12px 30px;
            font-size: 1.1rem;
            font-weight: bold;
            color: #fff;
            background: transparent;
            border: 2px solid var(--neon-pink);
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 0 var(--glow-blur) var(--neon-pink);
            text-transform: uppercase;
            transition: 0.2s;
            margin-bottom: 12px;
        }
        .btn-action:hover { background: var(--neon-pink); box-shadow: 0 0 25px var(--neon-pink); }

        .btn-secondary {
            border-color: var(--neon-blue);
            box-shadow: 0 0 var(--glow-blur) var(--neon-blue);
        }

        .graphics-options { display: flex; justify-content: space-between; gap: 8px; margin-bottom: 15px;}
        .graphic-btn {
            flex: 1; padding: 10px; border-radius: 8px; border: 2px solid #333;
            background: #1a1a1a; color: #fff; cursor: pointer; font-weight: bold; font-size: 0.75rem; transition: all 0.2s;
        }
        .graphic-btn.active { border-color: var(--neon-blue); box-shadow: 0 0 10px var(--neon-blue); background: rgba(0, 240, 255, 0.2); }

        .skins-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            width: 100%;
            padding: 5px;
        }

        .skin-card {
            background: #151515;
            padding: 8px;
            border-radius: 10px;
            border: 2px solid #333;
            display: flex;
            flex-direction: column;
            align-items: center;
            cursor: pointer;
            transition: 0.2s;
        }
        .skin-card.selected { border-color: var(--neon-blue); box-shadow: 0 0 10px var(--neon-blue); }
        .skin-preview-box { width: 35px; height: 25px; border-radius: 5px; margin-bottom: 6px; }
        .skin-name { font-size: 0.75rem; font-weight: bold; margin-bottom: 4px; text-align: center; }
        .skin-price { font-size: 0.7rem; color: #888; }

        .mission-item {
            background: #151515;
            padding: 10px;
            border-radius: 8px;
            border: 1px solid #333;
            font-size: 0.75rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 5px;
            cursor: pointer;
        }
        .mission-item:hover { border-color: var(--neon-pink); }

        .editor-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 0.8rem;
            margin-bottom: 10px;
        }
        .editor-row input {
            width: 100px;
            background: #151515;
            border: 1px solid #333;
            color: #fff;
            padding: 5px;
            border-radius: 5px;
        }

        .copyright-footer {
            font-size: 0.65rem;
            color: #777;
            text-align: center;
            margin-top: 15px;
            padding: 5px;
            line-height: 1.2;
        }

        .controls-area {
            width: 380px;
            display: flex;
            justify-content: center;
            margin-top: 15px;
            z-index: 40;
        }
        .control-btn {
            flex: 1; padding: 20px; background: #111; color: var(--neon-blue);
            border: 2px solid var(--neon-blue); border-radius: 15px;
            font-size: 1.2rem; font-weight: bold; cursor: pointer;
        }
        .control-btn:active { background: var(--neon-blue); color: #000; }

        .hide { display: none !important; }
    </style>
</head>
<body>

    <audio id="bg-music" src="https://files.catbox.moe/bo5uxm.mp3" loop></audio>

    <div id="game-container">
        <div class="grid-bg" id="bg-grid"></div>
        
        <div class="hud">
            <div id="score-display">0</div>
            <div id="wallet-display">💎 0</div>
        </div>

        <div id="bird"></div>

        <div id="main-menu" class="menu-overlay">
            <h1>LENDÁRIO FLAPPY EDITION</h1>
            <div class="creator-tag">Criadora: Lendário Studio</div>
            
            <div id="score-board" style="text-align: center; font-size: 0.9rem; color: #ccc; margin-bottom: 15px;">
                <div id="final-score-main"></div>
                <div id="best-score">Melhor Recorde: 0</div>
            </div>

            <button class="btn-action" id="start-btn">JOGAR</button>
            <button class="btn-action btn-secondary" id="config-btn">⚙️ CONFIGURAÇÕES</button>
        </div>

        <div id="death-menu" class="menu-overlay hide">
            <h1 style="color: red; text-shadow: 0 0 10px red;">VOCÊ MORREU!</h1>
            
            <div style="text-align: center; font-size: 1.1rem; margin-bottom: 20px;">
                <div id="death-score">Pontos: 0</div>
            </div>

            <button class="btn-action" id="continue-btn">CONTINUAR</button>
            <button class="btn-action btn-secondary" id="goto-menu-btn">VOLTAR AO MENU</button>
        </div>

        <div id="settings-menu" class="menu-overlay hide">
            <h1>CONFIGURAÇÕES</h1>
            
            <div class="panel">
                <div class="panel-title">🛠️ Criar Mapa Customizado</div>
                <button class="btn-action btn-secondary" style="width: 100%; margin-bottom: 10px; font-size: 0.9rem;" onclick="openEditor()">✏️ ABRIR EDITOR DE MAPA</button>

                <div class="panel-title">⚙️ Gráficos</div>
                <div class="graphics-options">
                    <button class="graphic-btn" onclick="setGraphics('baixo')" id="btn-g-baixo">BAIXO</button>
                    <button class="graphic-btn" onclick="setGraphics('medio')" id="btn-g-medio">MÉDIO</button>
                    <button class="graphic-btn" onclick="setGraphics('pro')" id="btn-g-pro">PRO</button>
                </div>

                <div class="panel-title">📜 Missões Diárias</div>
                <div class="mission-item" onclick="startMission('score', 10)">
                    <span>Passe por 10 Canos</span>
                    <span style="color: var(--neon-blue);">Fazer Missão</span>
                </div>
                <div class="mission-item" onclick="startMission('collect', 20)">
                    <span>Colete 20 Gemas</span>
                    <span style="color: var(--neon-blue);">Fazer Missão</span>
                </div>

                <div class="panel-title">🛒 Loja de Skins</div>
                <div class="skins-grid" id="skins-shop-list"></div>

                <div class="copyright-footer">
                    2025-2026 © Lendário Studio. Todos os direitos reservados.<br>Jogo inspirado no Flappy Bird.
                </div>
            </div>

            <button class="btn-action" style="margin-top: 5px; width: 180px;" onclick="closeSettings()">VOLTAR</button>
        </div>

        <div id="editor-menu" class="menu-overlay hide">
            <h1>🎨 EDITOR DE MAPA</h1>
            
            <div class="panel">
                <div class="panel-title">Modifique os Padrões</div>
                <div class="editor-row"><span>Vão do Cano:</span><input type="number" id="edit-gap" value="145" step="5"></div>
                <div class="editor-row"><span>Gravidade (Queda):</span><input type="number" id="edit-gravity" value="0.22" step="0.02"></div>
                <div class="editor-row"><span>Força do Pulo:</span><input type="number" id="edit-jump" value="-5.0" step="0.5"></div>
                <div class="editor-row"><span>Velocidade de Avanço:</span><input type="number" id="edit-speed" value="2.6" step="0.2"></div>
                <div class="editor-row"><span>Cor do Cano:</span><input type="color" id="edit-pipe-color" value="#7a0cd1"></div>
            </div>

            <button class="btn-action" style="margin-bottom: 5px;" onclick="saveAndPlayCustomMap()">💾 SALVAR E JOGAR</button>
            <button class="btn-action btn-secondary" onclick="closeEditor()">DESCARTAR</button>
        </div>
    </div>

    <div class="controls-area">
        <button class="control-btn" id="jump-btn">🚀 VOAR</button>
    </div>

    <script>
        const gameContainer = document.getElementById('game-container');
        const bgGrid = document.getElementById('bg-grid');
        const bird = document.getElementById('bird');
        const scoreDisplay = document.getElementById('score-display');
        const walletDisplay = document.getElementById('wallet-display');
        const bgMusic = document.getElementById('bg-music');
        
        const mainMenu = document.getElementById('main-menu');
        const deathMenu = document.getElementById('death-menu');
        const settingsMenu = document.getElementById('settings-menu');
        const editorMenu = document.getElementById('editor-menu');
        
        const configBtn = document.getElementById('config-btn');
        const startBtn = document.getElementById('start-btn');
        const continueBtn = document.getElementById('continue-btn');
        const gotoMenuBtn = document.getElementById('goto-menu-btn');
        const jumpBtn = document.getElementById('jump-btn');
        const shopListContainer = document.getElementById('skins-shop-list');

        let audioCtx = null;
        function playSound(frequency, type, duration) {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                
                const oscillator = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();

                oscillator.type = type;
                oscillator.frequency.value = frequency;
                oscillator.connect(gainNode);
                gainNode.connect(audioCtx.destination);

                oscillator.start();
                gainNode.gain.setValueAtTime(0.08, audioCtx.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
                oscillator.stop(audioCtx.currentTime + duration);
            } catch (e) {}
        }

        function sfxDeath() {
            try {
                if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.state === 'suspended') audioCtx.resume();

                const osc1 = audioCtx.createOscillator();
                const osc2 = audioCtx.createOscillator();
                const gainNode = audioCtx.createGain();

                osc1.type = 'sawtooth';
                osc1.frequency.setValueAtTime(150, audioCtx.currentTime);
                osc1.frequency.exponentialRampToValueAtTime(40, audioCtx.currentTime + 0.3);

                osc2.type = 'square';
                osc2.frequency.setValueAtTime(100, audioCtx.currentTime);
                osc2.frequency.exponentialRampToValueAtTime(30, audioCtx.currentTime + 0.3);

                osc1.connect(gainNode);
                osc2.connect(gainNode);
                gainNode.connect(audioCtx.destination);

                osc1.start();
                osc2.start();
                gainNode.gain.setValueAtTime(0.2, audioCtx.currentTime);
                gainNode.gain.linearRampToValueAtTime(0, audioCtx.currentTime + 0.5);

                osc1.stop(audioCtx.currentTime + 0.5);
                osc2.stop(audioCtx.currentTime + 0.5);
            } catch (e) {}
        }

        function sfxClick() { playSound(600, 'square', 0.08); }
        function sfxGem() { playSound(1100, 'sine', 0.15); }
        function sfxJump() { playSound(400, 'triangle', 0.12); }

        let gems = parseInt(localStorage.getItem('lendarioGems')) || 0;
        let bestScore = parseInt(localStorage.getItem('lendarioBest')) || 0;
        let unlockedSkins = JSON.parse(localStorage.getItem('lendarioUnlocked')) || ['skin_padrao'];
        let activeSkin = localStorage.getItem('lendarioActiveSkin') || 'skin_padrao';
        let graphicQuality = localStorage.getItem('lendarioGraficos') || 'pro';

        let birdY = 200;
        let velocity = 0;
        let score = 0;
        let collectedInRound = 0;
        let isGameRunning = false;
        let pipes = [];
        let coinsInMap = [];
        let gameLoopId;
        let spawnerId;

        let mapConfig = {
            gap: 145,
            gravity: 0.22,
            jump: -5.0,
            speed: 2.6,
            pipeColor: '#7a0cd1'
        };

        let activeMissionType = null;
        let activeMissionGoal = 0;

        const skinNames = ["Fênix Carbono", "Trovão Azul", "Chama Escarlate", "Eco Cósmico", "Brisa Esmeralda", "Nave Cyber"];
        const baseColors = ["#ff007f", "#00ff2a", "#00f0ff", "#a300ff", "#ff5500"];

        const skinsDB = [
            { id: 'skin_ouro', name: 'Mestre Ouro', price: 100, class: 'gold-skin' },
            { id: 'skin_led', name: 'Cyber LED RGB', price: 200, class: 'led-skin' },
            { id: 'skin_roxa_super', name: 'Imperador Roxo', price: 300, class: 'purple-led-skin' }
        ];

        for (let i = 1; i <= 47; i++) {
            skinsDB.push({
                id: `skin_${i}`,
                name: `${skinNames[i % skinNames.length]} v${i}`,
                price: 10 + (i * 2),
                color: baseColors[i % baseColors.length]
            });
        }

        buildShopUI();
        setGraphics(graphicQuality);
        updateUIState();
        applySkinStyles();

        window.addEventListener('load', () => {
            bgMusic.volume = 0.5;
            bgMusic.play().catch(() => {
                document.body.addEventListener('click', firstTouchPlay, { once: true });
                document.body.addEventListener('keydown', firstTouchPlay, { once: true });
            });
        });

        function firstTouchPlay() {
            bgMusic.play();
        }

        function updateUIState() {
            walletDisplay.textContent = `💎 ${gems}`;
            document.getElementById('best-score').textContent = `Melhor Recorde: ${bestScore}`;
        }

        function buildShopUI() {
            shopListContainer.innerHTML = ""; 
            const defaultCard = document.createElement('div');
            defaultCard.className = `skin-card ${activeSkin === 'skin_padrao' ? 'selected' : ''}`;
            defaultCard.id = `card-skin_padrao`;
            defaultCard.onclick = () => { sfxClick(); equipOrBuySkin('skin_padrao', 0); };
            defaultCard.innerHTML = `<div class="skin-preview-box" style="background: #ff007f;"></div><span class="skin-name">Nave Pioneira</span><span class="skin-price" id="price-skin_padrao">Padrão</span>`;
            shopListContainer.appendChild(defaultCard);

            skinsDB.forEach(skin => {
                const card = document.createElement('div');
                card.className = `skin-card ${activeSkin === skin.id ? 'selected' : ''}`;
                card.id = `card-${skin.id}`;
                card.onclick = () => { sfxClick(); equipOrBuySkin(skin.id, skin.price); };
                card.innerHTML = `<div class="skin-preview-box ${skin.class || ""}" style="${skin.color ? "background: "+skin.color+";" : ""}"></div><span class="skin-name">${skin.name}</span><span class="skin-price" id="price-${skin.id}">💎 ${skin.price}</span>`;
                shopListContainer.appendChild(card);
            });
        }

        function equipOrBuySkin(skinId, price) {
            if (unlockedSkins.includes(skinId)) {
                activeSkin = skinId;
                localStorage.setItem('lendarioActiveSkin', skinId);
                applySkinStyles();
            } else if (gems >= price) {
                gems -= price;
                if (skinId === 'skin_roxa_super') {
                    gems += 1000;
                    if (!unlockedSkins.includes('skin_led')) unlockedSkins.push('skin_led');
                }
                localStorage.setItem('lendarioGems', gems);
                unlockedSkins.push(skinId);
                localStorage.setItem('lendarioUnlocked', JSON.stringify(unlockedSkins));
                activeSkin = skinId;
                localStorage.setItem('lendarioActiveSkin', skinId);
                updateUIState();
                applySkinStyles();
            } else {
                alert("Gemas insuficientes!");
            }
        }

        function applySkinStyles() {
            document.querySelectorAll('.skin-card').forEach(c => c.classList.remove('selected'));
            const selectedCard = document.getElementById(`card-${activeSkin}`);
            if (selectedCard) selectedCard.classList.add('selected');

            bird.className = ''; bird.style.background = '';
            if (activeSkin === 'skin_padrao') { bird.style.background = '#ff007f'; } else {
                const currentSkinData = skinsDB.find(s => s.id === activeSkin);
                if (currentSkinData) { if (currentSkinData.class) bird.classList.add(currentSkinData.class); else bird.style.background = currentSkinData.color; }
            }
        }

        function setGraphics(level) {
            graphicQuality = level;
            localStorage.setItem('lendarioGraficos', level);
            document.querySelectorAll('.graphic-btn').forEach(b => b.classList.remove('active'));
            const btn = document.getElementById(`btn-g-${level}`);
            if(btn) btn.classList.add('active');
            
            const root = document.documentElement;

            if (level === 'baixo') { root.style.setProperty('--glow-blur', '0px'); root.style.setProperty('--animation-speed', '0s'); bgGrid.style.display = 'none'; }
            else if (level === 'medio') { root.style.setProperty('--glow-blur', '8px'); root.style.setProperty('--animation-speed', '4s'); bgGrid.style.display = 'block'; }
            else if (level === 'pro') { root.style.setProperty('--glow-blur', '18px'); root.style.setProperty('--animation-speed', '2s'); bgGrid.style.display = 'block'; }
        }

        function openEditor() { sfxClick(); settingsMenu.classList.add('hide'); editorMenu.classList.remove('hide'); }
        function closeEditor() { sfxClick(); editorMenu.classList.add('hide'); settingsMenu.classList.remove('hide'); }

        function saveAndPlayCustomMap() {
            sfxClick();
            mapConfig.gap = parseFloat(document.getElementById('edit-gap').value) || 145;
            mapConfig.gravity = parseFloat(document.getElementById('edit-gravity').value) || 0.22;
            mapConfig.jump = parseFloat(document.getElementById('edit-jump').value) || -5.0;
            mapConfig.speed = parseFloat(document.getElementById('edit-speed').value) || 2.6;
            mapConfig.pipeColor = document.getElementById('edit-pipe-color').value;

            editorMenu.classList.add('hide');
            startGame();
        }

        function startMission(type, goal) {
            sfxClick();
            activeMissionType = type;
            activeMissionGoal = goal;
            
            mapConfig.gap = 145;
            mapConfig.gravity = 0.22;
            mapConfig.jump = -5.0;
            mapConfig.speed = 2.6;
            mapConfig.pipeColor = '#7a0cd1';

            settingsMenu.classList.add('hide');
            startGame();
        }

        function closeSettings() { sfxClick(); settingsMenu.classList.add('hide'); mainMenu.classList.remove('hide'); }

        configBtn.addEventListener('click', (e) => { 
            sfxClick(); 
            e.stopPropagation(); 
            mainMenu.classList.add('hide'); 
            settingsMenu.classList.remove('hide'); 
        });

        function startGame() {
            if (document.activeElement) document.activeElement.blur();

            birdY = 200;
            velocity = 0;
            score = 0;
            collectedInRound = 0;
            scoreDisplay.textContent = '0';
            isGameRunning = true;

            pipes.forEach(p => { p.topElement.remove(); p.bottomElement.remove(); });
            coinsInMap.forEach(c => c.element.remove());
            pipes = [];
            coinsInMap = [];

            mainMenu.classList.add('hide');
            settingsMenu.classList.add('hide');
            deathMenu.classList.add('hide');

            clearInterval(spawnerId);
            cancelAnimationFrame(gameLoopId);

            bgMusic.play();

            spawnerId = setInterval(spawnLevelElements, 1800);
            gameLoop();
        }

        function birdJump() {
            if (!isGameRunning) return;
            sfxJump();
            velocity = mapConfig.jump;
            bird.style.transform = 'rotate(-25deg)';
        }

        function gameLoop() {
            if (!isGameRunning) return;

            velocity += mapConfig.gravity;
            birdY += velocity;
            bird.style.top = `${birdY}px`;

            let rotation = Math.min(Math.max(velocity * 4, -30), 70);
            bird.style.transform = `rotate(${rotation}deg)`;

            if (birdY < 0 || birdY > 455) { gameOver(); return; }

            for (let i = 0; i < pipes.length; i++) {
                let p = pipes[i];
                p.x -= mapConfig.speed;
                p.topElement.style.left = `${p.x}px`;
                p.bottomElement.style.left = `${p.x}px`;

                if (checkPipeCollision(p)) { gameOver(); return; }

                if (!p.passed && p.x + 60 < 80) {
                    score++;
                    scoreDisplay.textContent = score;
                    p.passed = true;
                }
            }

            for (let i = 0; i < coinsInMap.length; i++) {
                let c = coinsInMap[i];
                c.x -= mapConfig.speed;
                c.element.style.left = `${c.x}px`;

                if (!c.collected && checkCoinCollision(c)) {
                    gems++;
                    collectedInRound++;
                    sfxGem();
                    localStorage.setItem('lendarioGems', gems);
                    updateUIState();
                    c.collected = true;
                    c.element.style.display = 'none';
                }
            }

            pipes = pipes.filter(p => { 
                if (p.x < -100) { 
                    p.topElement.remove(); 
                    p.bottomElement.remove(); 
                    return false; 
                } 
                return true; 
            });

            coinsInMap = coinsInMap.filter(c => { 
                if (c.x < -100) { 
                    c.element.remove(); 
                    return false; 
                } 
                return true; 
            });

            gameLoopId = requestAnimationFrame(gameLoop);
        }

        function spawnLevelElements() {
            const topHeight = Math.floor(Math.random() * (250 - 40 + 1)) + 40;
            const bottomHeight = 480 - topHeight - mapConfig.gap;

            const topPipe = document.createElement('div');
            topPipe.classList.add('pipe');
            topPipe.style.height = `${topHeight}px`; topPipe.style.top = '0px'; topPipe.style.left = '380px';
            topPipe.style.background = `linear-gradient(90deg, ${mapConfig.pipeColor}, #45a29e)`;

            const bottomPipe = document.createElement('div');
            bottomPipe.classList.add('pipe');
            bottomPipe.style.height = `${bottomHeight}px`; bottomPipe.style.bottom = '0px'; bottomPipe.style.left = '380px';
            bottomPipe.style.background = `linear-gradient(90deg, ${mapConfig.pipeColor}, #45a29e)`;

            gameContainer.appendChild(topPipe); gameContainer.appendChild(bottomPipe);

            pipes.push({ x: 380, topHeight, bottomHeight, topElement: topPipe, bottomElement: bottomPipe, passed: false });

            const coinY = topHeight + (mapConfig.gap / 2) - 11;
            const coinEl = document.createElement('div');
            coinEl.classList.add('gem');
            coinEl.style.top = `${coinY}px`; coinEl.style.left = '420px';
            gameContainer.appendChild(coinEl);

            coinsInMap.push({ x: 420, y: coinY, element: coinEl, collected: false });
        }

        function checkPipeCollision(pipe) {
            const birdRect = { x: 80, y: birdY, w: 35, h: 25 };
            if (birdRect.x < pipe.x + 60 && birdRect.x + birdRect.w > pipe.x && birdRect.y < pipe.topHeight) return true;
            if (birdRect.x < pipe.x + 60 && birdRect.x + birdRect.w > pipe.x && birdRect.y + birdRect.h > 480 - pipe.bottomHeight) return true;
            return false;
        }

        function checkCoinCollision(coin) {
            const birdRect = { x: 80, y: birdY, w: 35, h: 25 };
            return (birdRect.x < coin.x + 22 && birdRect.x + birdRect.w > coin.x && birdRect.y < coin.y + 22 && birdRect.y + birdRect.h > coin.y);
        }

        function gameOver() {
            isGameRunning = false;
            clearInterval(spawnerId);
            cancelAnimationFrame(gameLoopId);

            try {
                bgMusic.pause();
                bgMusic.currentTime = 0;
            } catch (e) {}
            sfxDeath();

            if (activeMissionType === 'score' && score >= activeMissionGoal) {
                alert("🎉 Missão Concluída! Ganhou 50 gemas!");
                gems += 50;
            } else if (activeMissionType === 'collect' && collectedInRound >= activeMissionGoal) {
                alert("🎉 Missão Concluída! Ganhou 50 gemas extras!");
                gems += 50;
            }

            activeMissionType = null;
            activeMissionGoal = 0;

            if (score > bestScore) {
                bestScore = score;
                localStorage.setItem('lendarioBest', bestScore);
            }

            localStorage.setItem('lendarioGems', gems);

            updateUIState();

            document.getElementById('death-score').textContent = `Você fez ${score} Pontos!`;
            
            deathMenu.classList.remove('hide'); 
        }

        continueBtn.addEventListener('click', () => {
            sfxClick();
            startGame();
        });

        gotoMenuBtn.addEventListener('click', () => {
            sfxClick();
            deathMenu.classList.add('hide');
            mainMenu.classList.remove('hide');
            
            bgMusic.play();
            document.getElementById('final-score-main').textContent = `Última Pontuação: ${score}`;
        });

        startBtn.addEventListener('click', startGame);

        jumpBtn.addEventListener('mousedown', birdJump);
        jumpBtn.addEventListener('touchstart', (e) => { 
            e.preventDefault(); 
            birdJump(); 
        });

        window.addEventListener('keydown', (e) => {
            if (e.code === 'Space') {
                if (isGameRunning) {
                    birdJump();
                } else if (!mainMenu.classList.contains('hide') && settingsMenu.classList.contains('hide') && deathMenu.classList.contains('hide')) {
                    startGame();
                }
            }
        });
    </script>
</body>
</html>
