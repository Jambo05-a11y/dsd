<!DOCTYPE html>
<html lang="ru">

<head>
    <meta charset="UTF-8">
    <title>Красивая анимация</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0;
            font-family: Arial, sans-serif;
        }
        
        .animated-text {
            font-size: 3rem;
            color: white;
            text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
            opacity: 0;
            transform: translateY(20px);
            animation: fadeInUp 1.5s ease-out forwards, pulse 2s infinite alternate;
        }
        
        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        @keyframes pulse {
            from {
                transform: scale(1) translateY(0);
            }
            to {
                transform: scale(1.1) translateY(-5px);
                text-shadow: 0 0 20px rgba(255, 255, 255, 0.8);
            }
        }
    </style>
</head>

<body>
    <div class="animated-text">Загра ПАРЧИ!!!!!!!!</div>
</body>

</html>
