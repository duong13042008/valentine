<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 50%, #fecfef 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            position: relative;
        }

        .hearts {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: 0;
        }

        .heart {
            position: absolute;
            bottom: -50px;
            animation: floatUp 8s linear infinite;
            opacity: 0.6;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(0) rotate(0deg);
                opacity: 0;
            }
            10% {
                opacity: 0.6;
            }
            90% {
                opacity: 0.6;
            }
            100% {
                transform: translateY(-100vh) rotate(360deg);
                opacity: 0;
            }
        }

        .container {
            text-align: center;
            z-index: 1;
            padding: 20px;
        }

        h1 {
            font-size: 3rem;
            color: #e91e63;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            margin-bottom: 10px;
        }

        .question {
            font-size: 1.5rem;
            color: #c2185b;
            margin-bottom: 40px;
        }

        .buttons {
            display: flex;
            gap: 30px;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 15px 50px;
            font-size: 1.3rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .btn-yes {
            background: linear-gradient(135deg, #ff6b6b, #ee5a24);
            color: white;
        }

        .btn-yes:hover {
            transform: scale(1.1);
            box-shadow: 0 6px 20px rgba(238, 90, 36, 0.4);
        }

        .btn-no {
            background: linear-gradient(135deg, #a55eea, #8854d0);
            color: white;
            position: relative;
        }

        .btn-no:hover {
            transform: scale(1.05);
        }

        .message {
            margin-top: 30px;
            font-size: 1.2rem;
            color: #e91e63;
            font-weight: bold;
            min-height: 30px;
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .message.show {
            opacity: 1;
        }

        .success-message {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(255, 182, 193, 0.95);
            display: none;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            z-index: 100;
            animation: fadeIn 0.5s ease;
        }

        .success-message.show {
            display: flex;
        }

        .success-message h1 {
            font-size: 4rem;
            animation: pulse 1s ease infinite;
        }

        @keyframes pulse {
            0%, 100% {
                transform: scale(1);
            }
            50% {
                transform: scale(1.1);
            }
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .hearts-celebration {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 99;
        }

        .celebration-heart {
            position: absolute;
            animation: fallDown 3s linear forwards;
            font-size: 2rem;
        }

        @keyframes fallDown {
            0% {
                transform: translateY(-50px) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(720deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="hearts" id="hearts"></div>

    <div class="container">
        <h1>💕 Valentine 💕</h1>
        <p class="question">Will you be my valentine?</p>

        <div class="buttons">
            <button class="btn btn-yes" id="yesBtn">YES</button>
            <button class="btn btn-no" id="noBtn">NO</button>
        </div>

        <p class="message" id="message"></p>
    </div>

    <div class="success-message" id="successMessage">
        <div class="hearts-celebration" id="celebrationHearts"></div>
        <h1>💕 YES! 💕</h1>
        <p style="font-size: 2.5rem; color: #e91e63; margin-top: 20px;">i love u sm sweetheart</p>
    </div>

    <script>
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const message = document.getElementById('message');
        const successMessage = document.getElementById('successMessage');
        const heartsContainer = document.getElementById('hearts');
        const celebrationHearts = document.getElementById('celebrationHearts');

        const messages = [
            "are you sure?",
            "bbong thuiiii u sure???",
            "emmmm bônggg",
            "just say yes plsssss",
            "baby pleaseeee"
        ];

        let currentMessageIndex = 0;
        let yesScale = 1;

        // Create floating hearts background
        function createBackgroundHeart() {
            const heart = document.createElement('div');
            heart.className = 'heart';
            heart.innerHTML = '💕';
            heart.style.left = Math.random() * 100 + '%';
            heart.style.fontSize = (Math.random() * 20 + 15) + 'px';
            heart.style.animationDuration = (Math.random() * 4 + 6) + 's';
            heartsContainer.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 10000);
        }

        setInterval(createBackgroundHeart, 500);

        // NO button click handler
        noBtn.addEventListener('click', () => {
            // Show message
            message.textContent = messages[currentMessageIndex];
            message.classList.add('show');
            currentMessageIndex = (currentMessageIndex + 1) % messages.length;

            // Make YES button bigger
            yesScale += 0.3;
            yesBtn.style.transform = `scale(${yesScale})`;

            // Add some wiggle effect to NO button
            noBtn.style.transform = `translateX(${(Math.random() - 0.5) * 50}px) rotate(${(Math.random() - 0.5) * 20}deg)`;
        });

        // YES button click handler
        yesBtn.addEventListener('click', () => {
            // Create celebration hearts
            for (let i = 0; i < 50; i++) {
                setTimeout(() => {
                    createCelebrationHeart();
                }, i * 50);
            }

            // Show success message after a short delay
            setTimeout(() => {
                successMessage.classList.add('show');
            }, 500);
        });

        function createCelebrationHeart() {
            const heart = document.createElement('div');
            heart.className = 'celebration-heart';
            heart.innerHTML = ['💕', '💗', '💖', '💓', '💝', '❤️'][Math.floor(Math.random() * 6)];
            heart.style.left = Math.random() * 100 + '%';
            heart.style.fontSize = (Math.random() * 30 + 20) + 'px';
            celebrationHearts.appendChild(heart);

            setTimeout(() => {
                heart.remove();
            }, 3000);
        }

        // Initial heart creation
        for (let i = 0; i < 20; i++) {
            setTimeout(createBackgroundHeart, i * 300);
        }
    </script>
</body>
</html>
