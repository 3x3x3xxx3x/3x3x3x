<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Project 3x3x3x</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: black;
            color: #660000;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
            font-family: 'Courier New', Courier, monospace;
            cursor: none;
            user-select: none;
        }

        #message {
            font-size: clamp(2rem, 10vw, 6rem);
            letter-spacing: 15px;
            font-weight: bold;
            text-shadow: 0 0 20px rgba(139, 0, 0, 0.7);
            position: relative;
        }

        /* Glitch Animation */
        @keyframes glitch {
            0% { transform: translate(0); opacity: 0.8; }
            20% { transform: translate(-3px, 3px); opacity: 1; }
            40% { transform: translate(-3px, -3px); }
            60% { transform: translate(3px, 3px); }
            80% { transform: translate(3px, -3px); }
            100% { transform: translate(0); opacity: 0.8; }
        }

        .shaking {
            animation: glitch 0.1s infinite;
        }

        #click-prompt {
            position: absolute;
            bottom: 20px;
            color: #333;
            font-size: 0.8rem;
            letter-spacing: 2px;
        }
    </style>
</head>
<body>

    <div id="message" class="shaking">(3x3x3x)</div>
    <div id="click-prompt">CLICK TO INITIALIZE</div>

    <audio id="rain" loop>
        <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
        </audio>

    <script>
        const message = document.getElementById('message');
        const rainAudio = document.getElementById('rain');
        const prompt = document.getElementById('click-prompt');

        window.addEventListener('click', () => {
            // Start Audio
            rainAudio.play();
            
            // Hide prompt
            prompt.style.display = 'none';

            // Fullscreen mode (optional for immersion)
            if (document.documentElement.requestFullscreen) {
                document.documentElement.requestFullscreen();
            }

            // Intensity increase over time
            let intensity = 0;
            setInterval(() => {
                intensity += 0.1;
                message.style.textShadow = `0 0 ${20 + intensity}px rgba(255, 0, 0, 0.8)`;
            }, 1000);
        });

        // Random jitter intensity
        setInterval(() => {
            const x = Math.random() * 4 - 2;
            const y = Math.random() * 4 - 2;
            message.style.transform = `translate(${x}px, ${y}px)`;
        }, 50);
    </script>
</body>
</html>
