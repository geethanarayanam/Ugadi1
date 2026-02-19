<html lang="te">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ugadi Subhakankshalu 2026</title>
    <style>
        body { margin: 0; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; overflow: hidden; background: #fffdf0; text-align: center; }
        .page { height: 100vh; width: 100vw; position: absolute; transition: 0.8s ease-in-out; display: flex; flex-direction: column; align-items: center; justify-content: center; }
        #page2 { transform: translateX(100%); background: #fff5e6; }

        /* Temple & Elements */
        .temple { font-size: 180px; line-height: 1; z-index: 5; margin-top: 20px; }
        .coconut { font-size: 60px; margin-top: -20px; }
        .bird-fly { position: absolute; font-size: 40px; animation: fly 8s linear infinite; top: 50px; }
        
        /* Falling Items */
        .falling { position: absolute; top: -50px; z-index: 1; pointer-events: none; animation: fall 4s linear forwards; }
        
        /* Buttons */
        .bell-btn { background: #ffd700; border: 2px solid #b8860b; border-radius: 50%; width: 80px; height: 80px; font-size: 40px; cursor: pointer; box-shadow: 0 4px 10px rgba(0,0,0,0.2); transition: 0.2s; margin: 10px; }
        .bell-btn:active { transform: scale(0.9) rotate(15deg); }
        .nav-btn { padding: 15px 40px; font-size: 20px; background: #e67e22; color: white; border: none; border-radius: 50px; cursor: pointer; margin-top: 20px; font-weight: bold; }

        /* Page 2 Om */
        .om-container { cursor: pointer; display: inline-block; transition: 0.5s; }
        .om-revolving { font-size: 120px; display: inline-block; animation: rotate 5s linear infinite; color: #d35400; }
        .blessing-msg { font-size: 28px; color: #2ecc71; margin-top: 30px; opacity: 0; transition: 2s; font-weight: bold; }

        /* Animations */
        @keyframes fly { from { left: -10%; } to { left: 110%; } }
        @keyframes fall { to { transform: translateY(110vh) rotate(360deg); } }
        @keyframes rotate { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
    </style>
</head>
<body>

    <div id="page1" class="page">
        <h1 style="color: #d35400;">🙏 నమస్కారం</h1>
        <h2 style="color: #b35900;">విశ్వావసు నామ సంవత్సర శుభాకాంక్షలు</h2>
        
        <div class="bird-fly">🕊️</div>
        
        <div class="temple">🛕</div>
        <div class="coconut">🥥</div>

        <div style="margin-top: 20px;">
            <button class="bell-btn" onclick="ringBell()">🔔</button>
        </div>

        <button class="nav-btn" onclick="nextPage()">Go for Blessings ➔</button>
    </div>

    <div id="page2" class="page">
        <div class="om-container" onclick="showBlessings()">
            <div class="om-revolving">🕉️</div>
            <p>Tap Om for Blessings</p>
        </div>
        
        <div id="blessingMsg" class="blessing-text" style="display:none; font-size: 30px; color: #8e44ad;">
            ✨ భగవంతుని ఆశీస్సులు మీకు కలగాలి! ✨<br>
            (May God's blessings be upon you!)
        </div>

        <button class="nav-btn" onclick="prevPage()" style="background:#7f8c8d;">⬅ Back</button>
    </div>

    <script>
        // Create falling leaves and mangoes
        function createFallingItem() {
            const items = ['🍃', '🌿', '🥭', '🥭'];
            const item = document.createElement('div');
            item.classList.add('falling');
            item.innerText = items[Math.floor(Math.random() * items.length)];
            item.style.left = Math.random() * 100 + 'vw';
            item.style.fontSize = Math.random() * 20 + 20 + 'px';
            item.style.duration = Math.random() * 3 + 2 + 's';
            document.body.appendChild(item);
            setTimeout(() => item.remove(), 4000);
        }
        setInterval(createFallingItem, 400);

        // Bell Sound Effect (Web Audio API)
        function ringBell() {
            const context = new (window.AudioContext || window.webkitAudioContext)();
            const osc = context.createOscillator();
            const gain = context.createGain();
            osc.connect(gain);
            gain.connect(context.destination);
            osc.type = 'sine';
            osc.frequency.value = 880; 
            osc.start();
            gain.gain.exponentialRampToValueAtTime(0.00001, context.currentTime + 1.5);
            osc.stop(context.currentTime + 1.5);
        }

        // Navigation
        function nextPage() {
            document.getElementById('page1').style.transform = 'translateX(-100%)';
            document.getElementById('page2').style.transform = 'translateX(0)';
        }
        function prevPage() {
            document.getElementById('page1').style.transform = 'translateX(0)';
            document.getElementById('page2').style.transform = 'translateX(100%)';
        }

        // Reveal Blessings
        function showBlessings() {
            const msg = document.getElementById('blessingMsg');
            msg.style.display = 'block';
            setTimeout(() => { msg.style.opacity = '1'; }, 10);
        }
    </script>
</body>
</html>
