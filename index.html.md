#   
<!DOCTYPE html>  
<html lang="zh-TW">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <title>職能治療：蔬菜分類大挑戰</title>  
    <style>  
        body { margin: 0; padding: 0; overflow: hidden; background: #fdf6e3; font-family: sans-serif; touch-action: none; }  
        #ui { position: absolute; top: 20px; width: 100%; display: flex; justify-content: space-around; font-size: 24px; font-weight: bold; pointer-events: none; }  
        #timer { color: #d33682; }  
        #score { color: #268bd2; }  
        #end-screen { display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); color: white; flex-direction: column; justify-content: center; align-items: center; z-index: 100; }  
        button { padding: 15px 30px; font-size: 20px; cursor: pointer; border-radius: 10px; border: none; background: #859900; color: white; margin-top: 20px; }  
    </style>  
</head>  
<body>  
  
<div id="ui">  
    <div>⏳ 時間: <span id="timer">60</span></div>  
    <div>🥬 分數: <span id="score">0</span></div>  
</div>  
  
<div id="end-screen">  
    <h1>遊戲結束！</h1>  
    <p id="final-score">你的分數: 0</p>  
    <button onclick="location.reload()">再玩一次</button>  
</div>  
  
<canvas id="gameCanvas"></canvas>  
  
<script>  
    const canvas = document.getElementById('gameCanvas');  
    const ctx = canvas.getContext('2d');  
    canvas.width = window.innerWidth;  
    canvas.height = window.innerHeight;  
  
    let score = 0;  
    let timeLeft = 60;  
    let gameRunning = true;  
  
    // 蔬菜定義 (可以使用 Emoji 代替圖片，方便測試)  
    const vegTypes = [  
        { name: '胡蘿蔔', icon: '🥕', targetX: 150 },  
        { name: '番茄', icon: '🍅', targetX: 350 },  
        { name: '青花菜', icon: '🥦', targetX: 550 }  
    ];  
  
    let currentVeg = null;  
  
    function createVeg() {  
        const type = vegTypes[Math.floor(Math.random() * vegTypes.length)];  
        const isRotten = Math.random() < 0.3; // 30% 出現爛蔬菜  
        currentVeg = {  
            ...type,  
            isRotten: isRotten,  
            x: canvas.width / 2,  
            y: canvas.height - 150,  
            radius: 60,  
            isDragging: false  
        };  
    }  
  
    function draw() {  
        ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
        // 1. 畫籃子 (目標區)  
        vegTypes.forEach(t => {  
            ctx.fillStyle = "#eee8d5";  
            ctx.roundRect(t.targetX - 70, 80, 140, 100, 10);  
            ctx.fill();  
            ctx.font = "40px serif";  
            ctx.fillText(t.icon, t.targetX - 25, 145);  
        });  
  
        // 2. 畫垃圾桶  
        ctx.fillStyle = "#93a1a1";  
        ctx.fillRect(canvas.width - 180, 80, 140, 100);  
        ctx.fillStyle = "white";  
        ctx.font = "20px Arial";  
        ctx.fillText("🗑️ 垃圾桶", canvas.width - 165, 140);  
  
        // 3. 畫當前蔬菜  
        if (currentVeg) {  
            ctx.save();  
            if (currentVeg.isRotten) {  
                ctx.filter = "grayscale(80%) sepia(50%)"; // 讓蔬菜看起來「爛掉」  
            }  
            ctx.font = "80px serif";  
            ctx.fillText(currentVeg.isRotten ? "🤢" : currentVeg.icon, currentVeg.x - 40, currentVeg.y + 30);  
            ctx.restore();  
        }  
    }  
  
    // 觸控邏輯優化  
    canvas.addEventListener('touchstart', (e) => {  
        const t = e.touches[0];  
        const dist = Math.sqrt((t.clientX - currentVeg.x)**2 + (t.clientY - currentVeg.y)**2);  
        if (dist < 80) currentVeg.isDragging = true;  
    });  
  
    canvas.addEventListener('touchmove', (e) => {  
        if (!currentVeg.isDragging || !gameRunning) return;  
        const t = e.touches[0];  
        currentVeg.x = t.clientX;  
        currentVeg.y = t.clientY;  
        draw();  
    });  
  
    canvas.addEventListener('touchend', (e) => {  
        if (!currentVeg.isDragging) return;  
        currentVeg.isDragging = false;  
  
        let isCorrect = false;  
  
        // 判斷是否進籃子  
        vegTypes.forEach(t => {  
            if (Math.abs(currentVeg.x - t.targetX) < 80 && currentVeg.y < 200) {  
                if (!currentVeg.isRotten && currentVeg.name === t.name) isCorrect = true;  
            }  
        });  
  
        // 判斷是否進垃圾桶  
        if (currentVeg.x > canvas.width - 180 && currentVeg.y < 200) {  
            if (currentVeg.isRotten) isCorrect = true;  
        }  
  
        if (isCorrect) {  
            score += 10;  
            document.getElementById('score').innerText = score;  
            createVeg();  
        } else {  
            // 彈回原位  
            currentVeg.x = canvas.width / 2;  
            currentVeg.y = canvas.height - 150;  
        }  
        draw();  
    });  
  
    // 計時器  
    const timer = setInterval(() => {  
        if (timeLeft > 0) {  
            timeLeft--;  
            document.getElementById('timer').innerText = timeLeft;  
        } else {  
            gameRunning = false;  
            clearInterval(timer);  
            document.getElementById('end-screen').style.display = 'flex';  
            document.getElementById('final-score').innerText = "你的分數: " + score;  
        }  
    }, 1000);  
  
    createVeg();  
    draw();  
  
    // Canvas 圓角矩形輔助函數  
    CanvasRenderingContext2D.prototype.roundRect = function (x, y, w, h, r) {  
        if (w < 2 * r) r = w / 2;  
        if (h < 2 * r) r = h / 2;  
        this.beginPath();  
        this.moveTo(x + r, y);  
        this.arcTo(x + w, y, x + w, y + h, r);  
        this.arcTo(x + w, y + h, x, y + h, r);  
        this.arcTo(x, y + h, x, y, r);  
        this.arcTo(x, y, x + w, y, r);  
        this.closePath();  
        return this;  
    }  
</script>  
</body>  
</html>  
