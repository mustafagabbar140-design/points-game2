# points-game2
لعبة تجميع النقاط - العب مجاناً
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة تجميع النقاط</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: white;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            max-width: 800px;
            width: 100%;
            text-align: center;
        }
        
        header {
            margin-bottom: 30px;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .description {
            font-size: 1.2rem;
            margin-bottom: 20px;
            opacity: 0.9;
        }
        
        .game-info {
            display: flex;
            justify-content: space-between;
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            margin-bottom: 20px;
            backdrop-filter: blur(5px);
        }
        
        .score-container, .timer-container {
            font-size: 1.5rem;
            font-weight: bold;
        }
        
        .game-area {
            position: relative;
            width: 100%;
            height: 400px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            overflow: hidden;
            margin-bottom: 20px;
            backdrop-filter: blur(5px);
        }
        
        .target {
            position: absolute;
            width: 60px;
            height: 60px;
            background-color: #ff4757;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 0 15px rgba(255, 71, 87, 0.7);
            transition: transform 0.2s;
        }
        
        .target:hover {
            transform: scale(1.1);
        }
        
        .controls {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-bottom: 20px;
        }
        
        button {
            padding: 12px 25px;
            font-size: 1.1rem;
            background-color: #ff9f43;
            color: white;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: bold;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        
        button:hover {
            background-color: #ff7f00;
            transform: translateY(-3px);
        }
        
        button:active {
            transform: translateY(1px);
        }
        
        .instructions {
            background-color: rgba(255, 255, 255, 0.1);
            padding: 20px;
            border-radius: 10px;
            margin-top: 20px;
            backdrop-filter: blur(5px);
        }
        
        .instructions h2 {
            margin-bottom: 10px;
        }
        
        .instructions ul {
            text-align: right;
            list-style-position: inside;
        }
        
        .instructions li {
            margin-bottom: 8px;
        }
        
        @media (max-width: 600px) {
            h1 {
                font-size: 2rem;
            }
            
            .game-area {
                height: 300px;
            }
            
            .target {
                width: 50px;
                height: 50px;
            }
            
            .controls {
                flex-direction: column;
                align-items: center;
            }
            
            button {
                width: 80%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>لعبة تجميع النقاط</h1>
            <p class="description">انقر على الأهداف لتجميع أكبر عدد ممكن من النقاط!</p>
        </header>
        
        <div class="game-info">
            <div class="score-container">
                النقاط: <span id="score">0</span>
            </div>
            <div class="timer-container">
                الوقت المتبقي: <span id="timer">60</span> ثانية
            </div>
        </div>
        
        <div class="game-area" id="gameArea">
            <!-- سيتم إنشاء الأهداف هنا ديناميكيًا -->
        </div>
        
        <div class="controls">
            <button id="startBtn">بدء اللعبة</button>
            <button id="resetBtn">إعادة تعيين</button>
        </div>
        
        <div class="instructions">
            <h2>كيفية اللعب</h2>
            <ul>
                <li>انقر على زر "بدء اللعبة" لبدء اللعب</li>
                <li>انقر على الأهداف الحمراء التي تظهر على الشاشة</li>
                <li>كل نقر على هدف يعطيك نقطة واحدة</li>
                <li>لديك 60 ثانية لتجميع أكبر عدد ممكن من النقاط</li>
                <li>انقر على زر "إعادة تعيين" لبدء جولة جديدة</li>
            </ul>
        </div>
    </div>

    <script>
        // عناصر DOM
        const gameArea = document.getElementById('gameArea');
        const scoreElement = document.getElementById('score');
        const timerElement = document.getElementById('timer');
        const startBtn = document.getElementById('startBtn');
        const resetBtn = document.getElementById('resetBtn');
        
        // متغيرات اللعبة
        let score = 0;
        let timeLeft = 60;
        let gameInterval;
        let targetInterval;
        let isGameActive = false;
        
        // بدء اللعبة
        startBtn.addEventListener('click', startGame);
        
        // إعادة تعيين اللعبة
        resetBtn.addEventListener('click', resetGame);
        
        function startGame() {
            if (isGameActive) return;
            
            isGameActive = true;
            score = 0;
            timeLeft = 60;
            updateScore();
            updateTimer();
            
            // إخفاء زر البدء
            startBtn.disabled = true;
            startBtn.style.opacity = '0.5';
            
            // بدء المؤقت
            gameInterval = setInterval(() => {
                timeLeft--;
                updateTimer();
                
                if (timeLeft <= 0) {
                    endGame();
                }
            }, 1000);
            
            // إنشاء الأهداف
            targetInterval = setInterval(createTarget, 800);
        }
        
        function resetGame() {
            // إيقاف المؤقتات
            clearInterval(gameInterval);
            clearInterval(targetInterval);
            
            // إعادة تعيين المتغيرات
            isGameActive = false;
            score = 0;
            timeLeft = 60;
            
            // تحديث العرض
            updateScore();
            updateTimer();
            
            // إعادة تمكين زر البدء
            startBtn.disabled = false;
            startBtn.style.opacity = '1';
            
            // إزالة جميع الأهداف
            const targets = document.querySelectorAll('.target');
            targets.forEach(target => target.remove());
        }
        
        function createTarget() {
            if (!isGameActive) return;
            
            const target = document.createElement('div');
            target.classList.add('target');
            
            // تحديد موقع عشوائي للهدف
            const maxX = gameArea.offsetWidth - 60;
            const maxY = gameArea.offsetHeight - 60;
            const randomX = Math.floor(Math.random() * maxX);
            const randomY = Math.floor(Math.random() * maxY);
            
            target.style.left = `${randomX}px`;
            target.style.top = `${randomY}px`;
            
            // إضافة حدث النقر
            target.addEventListener('click', () => {
                if (!isGameActive) return;
                
                score++;
                updateScore();
                target.remove();
                
                // تأثير صوتي (سيتم إضافة الصوت لاحقًا)
                playClickSound();
            });
            
            gameArea.appendChild(target);
            
            // إزالة الهدف تلقائيًا بعد 2 ثانية
            setTimeout(() => {
                if (target.parentNode) {
                    target.remove();
                }
            }, 2000);
        }
        
        function updateScore() {
            scoreElement.textContent = score;
        }
        
        function updateTimer() {
            timerElement.textContent = timeLeft;
        }
        
        function endGame() {
            isGameActive = false;
            clearInterval(gameInterval);
            clearInterval(targetInterval);
            
            // إزالة جميع الأهداف
            const targets = document.querySelectorAll('.target');
            targets.forEach(target => target.remove());
            
            // إعادة تمكين زر البدء
            startBtn.disabled = false;
            startBtn.style.opacity = '1';
            
            // عرض نتيجة اللعبة
            alert(`انتهى الوقت! لقد جمعت ${score} نقطة.`);
        }
        
        function playClickSound() {
            // يمكن إضافة صوت للنقر هنا
            // هذا مثال بسيط باستخدام Web Audio API
            try {
                const audioContext = new (window.AudioContext || window.webkitAudioContext)();
                const oscillator = audioContext.createOscillator();
                const gainNode = audioContext.createGain();
                
                oscillator.connect(gainNode);
                gainNode.connect(audioContext.destination);
                
                oscillator.frequency.value = 800;
                oscillator.type = 'sine';
                
                gainNode.gain.setValueAtTime(0.3, audioContext.currentTime);
                gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.2);
                
                oscillator.start(audioContext.currentTime);
                oscillator.stop(audioContext.currentTime + 0.2);
            } catch (e) {
                console.log("Web Audio API غير مدعوم في هذا المتصفح");
            }
        }
    </script>
</body>
</html>
