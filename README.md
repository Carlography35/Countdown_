<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title>MABO-Countdown – Die Abrechnung mit Mabo Fantastico</title>
<style>
    @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@700&display=swap');

    body {
        font-family: 'Cinzel', serif;
        background-color: black;
        color: #ff4444;
        text-align: center;
        padding-top: 50px;
        overflow: hidden;
        animation: flicker 0.15s infinite;
    }

    /* Hintergrundbild */
    .background {
        position: fixed;
        top: 0; left: 0;
        width: 100%; height: 100%;
        background: url('bild.png') center/cover no-repeat;
        filter: brightness(0.4) contrast(1.2);
        animation: zoomIn 20s ease-in-out infinite alternate;
        z-index: -3;
    }

    @keyframes zoomIn {
        from { transform: scale(1); }
        to { transform: scale(1.05); }
    }

    /* Flacker-Effekt wie alter Projektor */
    @keyframes flicker {
        0%, 100% { opacity: 1; }
        50% { opacity: 0.97; }
    }

    /* Rauch-Hintergrund */
    .smoke {
        position: fixed;
        top: 0; left: 0;
        width: 200%;
        height: 200%;
        background: url('https://www.transparenttextures.com/patterns/smoke.png');
        background-size: cover;
        opacity: 0.2;
        animation: smokeMove 60s linear infinite;
        z-index: -2;
    }

    @keyframes smokeMove {
        from { transform: translate(0,0) scale(1.2); }
        to { transform: translate(-500px, -500px) scale(1.2); }
    }

    h1 {
        font-size: 2.5em;
        margin-bottom: 20px;
        color: #ff5555;
        text-shadow: 0 0 10px #ff0000, 0 0 30px #ff0000;
        animation: pulse 2s infinite;
    }

    #countdown {
        font-size: 3em;
        font-weight: bold;
        letter-spacing: 2px;
        text-shadow: 0 0 15px #ff0000, 0 0 40px #ff0000;
        animation: fadeIn 2s ease-in-out;
    }

    @keyframes pulse {
        0% { text-shadow: 0 0 10px #ff0000, 0 0 30px #ff0000; }
        50% { text-shadow: 0 0 20px #ff0000, 0 0 50px #ff0000; }
        100% { text-shadow: 0 0 10px #ff0000, 0 0 30px #ff0000; }
    }

    @keyframes fadeIn {
        from { opacity: 0; transform: scale(0.9); }
        to { opacity: 1; transform: scale(1); }
    }

    /* Endboss-Pulsieren */
    .endboss {
        animation: endbossPulse 0.5s ease-in-out infinite;
    }

    @keyframes endbossPulse {
        0% { filter: brightness(0.4) contrast(1.2) drop-shadow(0 0 5px red); }
        50% { filter: brightness(0.6) contrast(1.5) drop-shadow(0 0 25px red); }
        100% { filter: brightness(0.4) contrast(1.2) drop-shadow(0 0 5px red); }
    }

    #end-screen {
        display: none;
        font-size: 2.5em;
        color: #fff;
        text-shadow: 0 0 15px red, 0 0 40px darkred;
        animation: explode 2s forwards;
    }

    @keyframes explode {
        0% { transform: scale(1); opacity: 1; }
        30% { transform: scale(1.5); opacity: 1; }
        100% { transform: scale(5); opacity: 0; }
    }
</style>
</head>
<body>
    <div class="background" id="bg"></div>
    <div class="smoke"></div>

    <h1>MABO-Countdown – Die Abrechnung mit Mabo Fantastico</h1>
    <div id="countdown"></div>
    <div id="end-screen">💥 Die Abrechnung hat begonnen!</div>

    <!-- Soundeffekte -->
    <audio id="final-sound" src="https://www.soundjay.com/mechanical/sounds/explosion-01.mp3" preload="auto"></audio>
    <audio id="heartbeat-slow" src="https://www.soundjay.com/human/heartbeat-01.mp3" preload="auto"></audio>
    <audio id="heartbeat-fast" src="https://www.soundjay.com/human/heartbeat-02.mp3" preload="auto"></audio>

    <script>
        const targetDate = new Date("August 14, 2025 12:00:00").getTime();
        let heartbeatStarted = false;
        let endbossStarted = false;

        const timer = setInterval(function() {
            const now = new Date().getTime();
            const distance = targetDate - now;

            const days = Math.floor(distance / (1000 * 60 * 60 * 24));
            const hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((distance % (1000 * 60)) / 1000);

            document.getElementById("countdown").innerHTML =
                days + "T " + hours + "Std " + minutes + "Min " + seconds + "Sek";

            // Herzschlag starten in den letzten 10 Sekunden
            if (!heartbeatStarted && distance > 0 && distance <= 10000) {
                heartbeatStarted = true;
                document.getElementById("heartbeat-slow").play();
                setTimeout(() => {
                    document.getElementById("heartbeat-fast").play();
                }, 5000);
            }

            // Endboss-Pulsieren in den letzten 5 Sekunden
            if (!endbossStarted && distance > 0 && distance <= 5000) {
                endbossStarted = true;
                document.getElementById("bg").classList.add("endboss");
            }

            // Finale Explosion
            if (distance < 0) {
                clearInterval(timer);
                document.getElementById("countdown").style.display = "none";
                document.getElementById("end-screen").style.display = "block";
                document.getElementById("final-sound").play();
                document.getElementById("bg").classList.remove("endboss");
            }
        }, 1000);
    </script>
</body>
</html>

