<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Animated Heart</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: Arial, sans-serif;
        }

        .container {
            text-align: center;
        }

        .heart {
            position: relative;
            width: 200px;
            height: 200px;
            margin: 0 auto;
        }

        .heart::before,
        .heart::after {
            content: '';
            position: absolute;
            top: 0;
            width: 120px;
            height: 200px;
            background: #ff6b9d;
            border-radius: 120px 120px 0 0;
            animation: heartbeat 1.2s ease-in-out infinite;
        }

        .heart::before {
            left: 0;
            transform: rotate(-45deg);
            transform-origin: 0 200px;
        }

        .heart::after {
            left: 40px;
            transform: rotate(45deg);
            transform-origin: 120px 200px;
        }

        @keyframes heartbeat {
            0%, 100% {
                transform: scale(1);
            }
            25% {
                transform: scale(1.3);
            }
            50% {
                transform: scale(1);
            }
        }

        h1 {
            color: white;
            margin-top: 40px;
            font-size: 28px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        p {
            color: rgba(255, 255, 255, 0.9);
            font-size: 16px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="heart"></div>
        <h1>💖 Animated Heart 💖</h1>
        <p>A beautiful beating heart animation</p>
    </div>
</body>
</html>