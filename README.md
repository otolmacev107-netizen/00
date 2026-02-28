<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мир Пипа — иллюстрация</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #1a2f3f 0%, #2c4a5a 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .card {
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 30px;
            padding: 30px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
            border: 1px solid rgba(255, 255, 255, 0.2);
            max-width: 800px;
            width: 100%;
        }
        
        h1 {
            color: #ffd89c;
            font-size: 2em;
            margin-bottom: 20px;
            text-align: center;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            letter-spacing: 2px;
        }
        
        .subtitle {
            color: #a8d8ea;
            text-align: center;
            margin-bottom: 30px;
            font-style: italic;
        }
        
        .illustration {
            background: linear-gradient(145deg, #3a5a6a 0%, #1e3a4a 100%);
            border-radius: 20px;
            padding: 40px 20px;
            margin-bottom: 20px;
            border: 2px solid #ffb56b;
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.5);
        }
        
        svg {
            display: block;
            margin: 0 auto;
            max-width: 100%;
            height: auto;
            filter: drop-shadow(0 10px 8px rgba(0, 0, 0, 0.4));
        }
        
        .caption {
            color: #e6e6fa;
            text-align: center;
            padding: 15px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 15px;
            font-size: 0.95em;
            line-height: 1.6;
            border-left: 4px solid #ff9f4b;
        }
        
        .caption span {
            color: #ffb56b;
            font-weight: bold;
        }
        
        .button-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 25px;
        }
        
        .btn {
            background: linear-gradient(145deg, #4a6a7a, #2a4a5a);
            border: none;
            color: white;
            padding: 12px 25px;
            border-radius: 30px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
            border: 1px solid #ffb56b;
            transition: all 0.3s ease;
        }
        
        .btn:hover {
            background: linear-gradient(145deg, #5a7a8a, #3a5a6a);
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(255, 181, 107, 0.4);
        }
        
        .btn:active {
            transform: scale(0.95);
        }
        
        .quote {
            margin-top: 20px;
            color: #b0c4de;
            font-size: 0.9em;
            text-align: center;
            border-top: 1px dashed #ffb56b;
            padding-top: 15px;
        }
    </style>
</head>
<body>
    <div class="card">
        <h1>✨ Мир, где живут лилипуты ✨</h1>
        <div class="subtitle">Иллюстрация из вселенной Пипа</div>
        
        <div class="illustration">
            <svg width="600" height="400" viewBox="0 0 600 400">
                <!-- Фон — гигантская комната (вид снизу) -->
                <rect width="600" height="400" fill="#2c4a5a" />
                
                <!-- Огромный стул (символ мира великанов) -->
                <rect x="350" y="150" width="200" height="30" fill="#8b5a2b" rx="5" />
                <rect x="540" y="50" width="20" height="100" fill="#6b4a1b" />
                <rect x="360" y="50" width="20" height="100" fill="#6b4a1b" />
                
                <!-- Гигантская книга (как гора для лилипутов) -->
                <rect x="50" y="250" width="200" height="30" fill="#d2b48c" rx="5" />
                <rect x="70" y="200" width="180" height="50" fill="#b89a7a" />
                <line x1="70" y1="215" x2="250" y2="215" stroke="#8b5a2b" stroke-width="2" />
                <line x1="70" y1="230" x2="250" y2="230" stroke="#8b5a2b" stroke-width="2" />
                
                <!-- Крошечный Пип, сидящий на стуле (почти незаметный, нужно увеличить) -->
                <!-- Увеличим Пипа для наглядности и добавим обводку -->
                <circle cx="460" cy="140" r="6" fill="#f5deb3" stroke="#000" stroke-width="1" />
                <!-- Одежда Пипа -->
                <rect x="457" y="135" width="6" height="4" fill="#556b2f" />
                <!-- Руки -->
                <line x1="455" y1="138" x2="451" y2="135" stroke="#f5deb3" stroke-width="1.5" />
                <line x1="465" y1="138" x2="469" y2="135" stroke="#f5deb3" stroke-width="1.5" />
                <!-- Глаза и рот -->
                <circle cx="458" cy="137" r="1" fill="black" />
                <circle cx="462" cy="137" r="1" fill="black" />
                <path d="M459 141 Q461 143, 463 141" stroke="black" stroke-width="0.5" fill="none" />
                
                <!-- Добавим указатель "Пип здесь" -->
                <rect x="440" y="80" width="40" height="20" fill="#ffd700" rx="3" opacity="0.9" />
                <text x="445" y="95" fill="black" font-size="8" font-weight="bold">Пип</text>
                <line x1="460" y1="100" x2="460" y2="130" stroke="#ffd700" stroke-width="2" stroke-dasharray="3 3" />
                
                <!-- Лилипутский домик из мха (под стулом) -->
                <ellipse cx="400" cy="190" rx="30" ry="15" fill="#2e8b57" opacity="0.6" />
                <rect x="385" y="175" width="30" height="20" fill="#8b4513" rx="3" />
                <circle cx="395" cy="180" r="2" fill="#ffd700" /> <!-- окошко -->
                
                <!-- Гигантская крошка хлеба (как напоминание о Тиме) -->
                <ellipse cx="200" cy="320" rx="40" ry="20" fill="#deb887" />
                <ellipse cx="190" cy="315" rx="10" ry="5" fill="#cd853f" />
                
                <!-- Текст в SVG (подпись) -->
                <text x="250" cy="370" fill="white" font-size="12" font-family="Arial" text-anchor="middle">
                    <tspan x="250" dy="0">"Я нормального роста!" — Пип, 700 лет</tspan>
                </text>
            </svg>
        </div>
        
        <div class="caption">
            <p>🌿 <span>Пип</span> сидит на огромном стуле (для него это целая скала).<br>
            Внизу — лилипутский домик из мха, а рядом гигантская крошка хлеба,<br>
            которую оставил <span>Тимофей</span>... но где же сейчас Тима?</p>
        </div>
        
        <div class="button-container">
            <button class="btn" onclick="showQuote()">📜 Случайная фраза Пипа</button>
            <button class="btn" onclick="changeColor()">🎨 Сменить оттенок</button>
        </div>
        
        <div id="quote-box" class="quote">
            Нажми на кнопку, чтобы услышать Пипа
        </div>
    </div>

    <script>
        const quotes = [
            '"Я не маленький! Я оптимального размера!"',
            '"Опять в трусы? Ну сколько можно!"',
            '"Тима... ты меня найдёшь?"',
            '"Я лилипут, а не игрушка!"',
            '"Салют — это единственное, что я ненавижу больше, чем трусы."',
            '"Денис, ты маленький изверг!"',
            '"Своих не бросают... даже в трусах."',
            '"Мне семьсот лет, между прочим!"',
            '"Лучше скучно, чем в лаборатории."',
            '"Я нормального роста! Это вы перекормленные!"'
        ];
        
        function showQuote() {
            const randomIndex = Math.floor(Math.random() * quotes.length);
            document.getElementById('quote-box').innerHTML = quotes[randomIndex];
        }
        
        function changeColor() {
            const colors = ['#1a2f3f', '#2a4f4a', '#4a3a5a', '#5a3a4a', '#3a5a4a'];
            const randomColor = colors[Math.floor(Math.random() * colors.length)];
            document.body.style.background = `linear-gradient(135deg, ${randomColor} 0%, #2c4a5a 100%)`;
        }
        
        // Добавим пасхалку при клике на Пипа (на самом деле на область SVG)
        document.querySelector('svg').addEventListener('click', function(e) {
            // Просто забавный эффект — меняем цвет фона карточки
            const card = document.querySelector('.card');
            card.style.transition = 'background 0.3s';
            card.style.background = 'rgba(255, 200, 150, 0.2)';
            setTimeout(() => {
                card.style.background = 'rgba(255, 255, 255, 0.1)';
            }, 300);
            
            // Показываем сообщение
            document.getElementById('quote-box').innerHTML = '"Эй, не тыкай в меня!" — Пип';
        });
    </script>
</body>
</html>
