<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>untuk laluna wlee</title>
    <style>
        body {
           margin: 0;
            padding: 0;
            font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
            background-color: #2d0b0b;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        .popup {
            position: relative;
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            padding: 20px;
            text-align: center;
            animation: fadeIn 3s ease-in-out;
        }

        .popup img {
            max-width: 300px;
            height: auto;
            border-radius: 10px;
        }

        .heart {
            position: absolute;
            color: #ff69b4;
            font-size: 24px;
            animation: float 3s ease-in-out infinite;
        }

        .heart:nth-child(1) { top: 10%; left: 20%; animation-delay: 0s; }
        .heart:nth-child(2) { top: 20%; right: 15%; animation-delay: 1s; }
        .heart:nth-child(3) { bottom: 15%; left: 25%; animation-delay: 2s; }
        .heart:nth-child(4) { bottom: 20%; right: 20%; animation-delay: 0.5s; }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.8); }
            to { opacity: 1; transform: scale(1); }
        }

        @keyframes float {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
        }
    </style>
</head>
<body>
    <div class="popup">
        <img src="file:///C:/Users/chsta/Documents/CLIPSTUDIO%20ART/DIP/valentinezz.jpg" alt="Valentine's Image">
        <p>Happy Valentine's Day Sayang!</p>
        <div class="heart">❤️</div>
        <div class="heart">💖</div>
        <div class="heart">💕</div>
        <div class="heart">💗</div>
    </div>
</body>
</html>
