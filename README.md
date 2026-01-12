# Re-
Kay re
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Deepak's Special Gift</title>
    <style>
        body {
            background: radial-gradient(circle, #2c3e50, #000000);
            color: white;
            font-family: 'Arial', sans-serif;
            height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 0;
            overflow: hidden;
        }

        h1 { margin-bottom: 50px; text-shadow: 0 0 15px #f1c40f; color: #f1c40f; }

        /* 3D Rotating Gift Box */
        .gift-container {
            width: 150px;
            height: 150px;
            perspective: 600px;
            cursor: pointer;
            transition: transform 0.1s;
        }

        .gift-box {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            animation: rotateGift 5s infinite linear;
        }

        @keyframes rotateGift {
            from { transform: rotateY(0deg) rotateX(10deg); }
            to { transform: rotateY(360deg) rotateX(10deg); }
        }

        .face {
            position: absolute;
            width: 150px;
            height: 150px;
            background: #e74c3c;
            border: 4px solid #c0392b;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 40px;
            box-shadow: inset 0 0 40px rgba(0,0,0,0.3);
        }

        /* Ribbon effect */
        .face::after {
            content: '';
            position: absolute;
            background: #f1c40f;
            width: 30px;
            height: 100%;
        }
        .face::before {
            content: '';
            position: absolute;
            background: #f1c40f;
            width: 100%;
            height: 30px;
        }

        .front  { transform: translateZ(75px); }
        .back   { transform: rotateY(180deg) translateZ(75px); }
        .right  { transform: rotateY(90deg) translateZ(75px); }
        .left   { transform: rotateY(-90deg) translateZ(75px); }
        .top    { transform: rotateX(90deg) translateZ(75px); }
        .bottom { transform: rotateX(-90deg) translateZ(75px); }

        /* Result Styles */
        #result {
            display: none;
            font-size: 100px;
            animation: popUp 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        @keyframes popUp {
            0% { transform: scale(0); }
            100% { transform: scale(1.5); }
        }

        .message {
            margin-top: 40px;
            font-size: 1.5rem;
            color: #ecf0f1;
            font-weight: bold;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            50% { opacity: 0.3; }
        }

        #tap-count {
            margin-top: 10px;
            color: #f1c40f;
        }
    </style>
</head>
<body>

    <h1 id="title">Aapke Liye Ek Surprise Gift!</h1>

    <div class="gift-container" id="giftArea" onclick="handleTap()">
        <div class="gift-box" id="box">
            <div class="face front"></div>
            <div class="face back"></div>
            <div class="face right"></div>
            <div class="face left"></div>
            <div class="face top"></div>
            <div class="face bottom"></div>
        </div>
        <div id="result">🖕</div>
    </div>

    <p class="message" id="hint">Tap and Open</p>
    <p id="tap-count">Taps Left: 10</p>

    <script>
        let taps = 0;
        const maxTaps = 10;
        const box = document.getElementById('box');
        const result = document.getElementById('result');
        const hint = document.getElementById('hint');
        const tapCount = document.getElementById('tap-count');
        const title = document.getElementById('title');

        function handleTap() {
            if (taps < maxTaps) {
                taps++;
                let remaining = maxTaps - taps;
                tapCount.innerText = "Taps Left: " + remaining;
                
                // Tap hone par thoda hilega box
                box.style.transform = "scale(0.9)";
                setTimeout(() => {
                    box.style.transform = "scale(1)";
                }, 100);

                if (taps === maxTaps) {
                    openGift();
                }
            }
        }

        function openGift() {
            box.style.display = 'none';
            result.style.display = 'block';
            hint.innerText = "Hahaaa Deepak ne aapke saath prank kiya";
            title.innerText = "Badhai Ho!";
            tapCount.style.display = 'none';
            
            // Background color change for effect
            document.body.style.background = "red";
            setTimeout(() => {
                document.body.style.background = "black";
            }, 200);
        }
    </script>
</body>
</html>
