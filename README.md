# My-site
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">

<meta name="viewport"
      content="width=device-width,
      initial-scale=1.0,
      maximum-scale=1.0,
      user-scalable=no">

<title>For Dhanu ❤️</title>

<style>

/* ================================
   RESET
================================ */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}


/* ================================
   PAGE
================================ */

html,
body {
    width: 100%;
    height: 100%;
}

body {
    overflow: hidden;

    font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        Arial,
        sans-serif;

    color: white;

    background:
        radial-gradient(
            circle at 15% 20%,
            rgba(255,255,255,0.25),
            transparent 25%
        ),

        radial-gradient(
            circle at 85% 80%,
            rgba(255,255,255,0.15),
            transparent 25%
        ),

        linear-gradient(
            135deg,
            #ff758c,
            #ff7eb3,
            #8e44ad
        );
}


/* ================================
   SCREEN
================================ */

.screen {

    position: fixed;

    inset: 0;

    display: flex;

    align-items: center;

    justify-content: center;

    padding: 20px;

    opacity: 1;

    transform: scale(1);

    transition:
        opacity 0.55s ease,
        transform 0.55s ease;
}

.hidden {

    opacity: 0;

    pointer-events: none;

    transform: scale(0.82);
}


/* ================================
   GLASS CARD
================================ */

.card {

    width: min(92vw, 430px);

    max-height: 90vh;

    overflow-y: auto;

    padding: 35px 25px;

    text-align: center;

    border-radius: 30px;

    background:
        rgba(255,255,255,0.14);

    border:
        1px solid
        rgba(255,255,255,0.25);

    backdrop-filter:
        blur(18px);

    -webkit-backdrop-filter:
        blur(18px);

    box-shadow:
        0 25px 60px
        rgba(0,0,0,0.25);

    animation:
        cardAppear 0.8s ease;
}

.card::-webkit-scrollbar {
    display: none;
}


/* ================================
   TEXT
================================ */

h1 {

    font-size:
        clamp(28px, 8vw, 38px);

    margin-bottom: 18px;

    text-shadow:
        0 4px 15px
        rgba(0,0,0,0.15);
}

h2 {

    font-size: 23px;

    margin:
        15px 0;
}

p {

    font-size: 17px;

    line-height: 1.65;

    margin-bottom: 22px;
}

.small {

    font-size: 13px;

    opacity: 0.8;
}


/* ================================
   BUTTONS
================================ */

button {

    border: none;

    border-radius: 50px;

    padding:
        15px 25px;

    margin: 6px;

    min-width: 145px;

    font-size: 16px;

    font-weight: 700;

    cursor: pointer;

    -webkit-tap-highlight-color:
        transparent;

    transition:
        transform 0.2s ease,
        box-shadow 0.2s ease;
}

button:active {

    transform:
        scale(0.94);
}

.yes {

    background: white;

    color: #ff477e;

    box-shadow:
        0 8px 25px
        rgba(255,255,255,0.25);
}

.time {

    background:
        rgba(0,0,0,0.23);

    color: white;

    border:
        1px solid
        rgba(255,255,255,0.25);
}

.retry {

    background: white;

    color: #8e44ad;
}


/* ================================
   HEART
================================ */

.bigHeart {

    font-size: 80px;

    margin-bottom: 15px;

    animation:
        heartbeat
        1.2s
        infinite
        ease-in-out;
}


/* ================================
   ERROR
================================ */

.error {

    font-size: 70px;

    margin-bottom: 10px;

    animation:
        errorShake
        0.45s
        infinite
        alternate;
}


/* ================================
   GLOW
================================ */

.glow {

    text-shadow:
        0 0 8px white,
        0 0 18px #ffb6d9,
        0 0 30px #ff477e;
}


/* ================================
   FLOATING HEARTS
================================ */

.heart {

    position: fixed;

    bottom: -40px;

    pointer-events: none;

    z-index: 2;

    animation:
        heartFloat
        linear
        forwards;
}

@keyframes heartFloat {

    0% {

        transform:
            translateY(0)
            rotate(0deg);

        opacity: 0;
    }

    10% {

        opacity: 1;
    }

    100% {

        transform:
            translateY(-115vh)
            rotate(360deg);

        opacity: 0;
    }
}


/* ================================
   CONFETTI
================================ */

.confetti {

    position: fixed;

    top: -20px;

    width: 9px;

    height: 14px;

    z-index: 10;

    animation:
        confettiFall
        linear
        forwards;
}

@keyframes confettiFall {

    to {

        transform:
            translateY(115vh)
            rotate(720deg);
    }
}


/* ================================
   ANIMATIONS
================================ */

@keyframes heartbeat {

    0%,
    100% {

        transform:
            scale(1);
    }

    50% {

        transform:
            scale(1.18);
    }
}

@keyframes errorShake {

    from {

        transform:
            rotate(-4deg);
    }

    to {

        transform:
            rotate(4deg);
    }
}

@keyframes cardAppear {

    from {

        opacity: 0;

        transform:
            translateY(35px)
            scale(0.9);
    }

    to {

        opacity: 1;

        transform:
            translateY(0)
            scale(1);
    }
}


/* ================================
   SMALL PHONES
================================ */

@media (max-width: 380px) {

    .card {

        padding:
            28px 18px;
    }

    h1 {

        font-size: 27px;
    }

    p {

        font-size: 15px;
    }

    button {

        width: 90%;

        margin:
            5px auto;
    }
}

</style>
</head>


<body>


<!-- =========================================
     SCREEN 1
========================================= -->

<div
    class="screen"
    id="screen1">

    <div class="card">

        <div class="bigHeart">
            ❤️
        </div>

        <h1>
            Hey Dhanu...
        </h1>

        <p>
            I made something
            especially for you. ❤️
        </p>

        <p>
            There's something
            I've been wanting
            to tell you.
        </p>

        <button
            class="yes"
            onclick="openMessage()">

            Open ❤️

        </button>

    </div>

</div>



<!-- =========================================
     SCREEN 2
========================================= -->

<div
    class="screen hidden"
    id="screen2">

    <div class="card">

        <div class="bigHeart">
            💗
        </div>

        <h1>
            Dhanu 🌸
        </h1>

        <p>
            Before I say it...
        </p>

        <p>

            ✨ You make
            ordinary days better.

            <br><br>

            😊 Talking to you
            makes me smile.

            <br><br>

            💕 You're genuinely
            special to me.

        </p>

        <button
            class="yes"
            onclick="nextScreen()">

            Continue ❤️

        </button>

    </div>

</div>



<!-- =========================================
     SCREEN 3
========================================= -->

<div
    class="screen hidden"
    id="screen3">

    <div class="card">

        <div class="bigHeart">
            💓
        </div>

        <h1>
            Dhanu...
        </h1>

        <p>
            I've been wanting
            to tell you something
            for a while.
        </p>

        <p>
            I'm a little nervous
            saying it...
        </p>

        <button
            class="yes"
            onclick="showQuestion()">

            Tell me ❤️

        </button>

    </div>

</div>



<!-- =========================================
     SCREEN 4 — CONFESSION
========================================= -->

<div
    class="screen hidden"
    id="screen4">

    <div class="card">

        <div class="bigHeart">
            ❤️
        </div>

        <h1 class="glow">
            Dhanu,
            I like you.
        </h1>

        <p>
            A lot, actually. ❤️
        </p>

        <p>
            I don't know what
            you'll say,
            but I wanted to be
            honest with you.
        </p>

        <h2>
            Do you like me too? 🥹
        </h2>

        <button
            class="yes"
            onclick="yesAnswer()">

            YES ❤️

        </button>

        <button
            class="time"
            onclick="timeAnswer()">

            I NEED TIME 🌸

        </button>

        <p class="small">
            — Vikyath
        </p>

    </div>

</div>



<!-- =========================================
     SCREEN 5 — ERROR
========================================= -->

<div
    class="screen hidden"
    id="errorScreen">

    <div class="card">

        <div class="error">
            ⚠️
        </div>

        <h1>
            ERROR 404
        </h1>

        <p>
            “I need time”
            response temporarily
            unavailable. 😭
        </p>

        <p>
            <strong>
                SYSTEM MESSAGE:
            </strong>

            <br>

            Someone is probably
            blushing right now. 👀
        </p>

        <p class="small">

            Just kidding 😂

            <br>

            Take your time,
            Dhanu. ❤️

        </p>

        <button
            class="retry"
            onclick="backToQuestion()">

            Try Again 🔄

        </button>

    </div>

</div>



<!-- =========================================
     SCREEN 6 — YES
========================================= -->

<div
    class="screen hidden"
    id="yesScreen">

    <div class="card">

        <div class="bigHeart">
            💖
        </div>

        <h1 class="glow">
            WAIT...
        </h1>

        <h2>
            REALLY?! 😭❤️
        </h2>

        <p>
            Dhanu,
            you just made me
            incredibly happy.
        </p>

        <p>
            ❤️ 💕 ❤️ 💕 ❤️
        </p>

        <h2>
            I'm really glad
            I told you.
        </h2>

        <p>
            — Vikyath ❤️
        </p>

        <p class="small">
            This moment has been
            permanently saved
            in my heart.
        </p>

    </div>

</div>



<!-- =========================================
     MUSIC
========================================= -->

<audio
    id="music"
    loop>

    <!--
        Put your own legally obtained
        audio file in the same folder
        as this index.html.

        Rename it:

        music.mp3
    -->

    <source
        src="music.mp3"
        type="audio/mpeg">

</audio>



<script>

/* =========================================
   SCREEN LIST
========================================= */

const screens = [

    "screen1",
    "screen2",
    "screen3",
    "screen4",
    "errorScreen",
    "yesScreen"

];


/* =========================================
   CHANGE SCREEN
========================================= */

function showScreen(id) {

    screens.forEach(function(screen) {

        document
            .getElementById(screen)
            .classList
            .add("hidden");

    });

    document
        .getElementById(id)
        .classList
        .remove("hidden");
}


/* =========================================
   MUSIC
========================================= */

function startMusic() {

    const music =
        document.getElementById("music");

    music.volume = 0.35;

    music.play()
        .catch(function() {

            /*
                Mobile browsers sometimes
                require user interaction
                before audio can play.
            */

        });
}


/* =========================================
   OPEN
========================================= */

function openMessage() {

    startMusic();

    showScreen("screen2");

}


/* =========================================
   CONTINUE
========================================= */

function nextScreen() {

    showScreen("screen3");

}


/* =========================================
   TELL ME
========================================= */

function showQuestion() {

    showScreen("screen4");

}


/* =========================================
   I NEED TIME
========================================= */

function timeAnswer() {

    showScreen("errorScreen");

    for (
        let i = 0;
        i < 10;
        i++
    ) {

        setTimeout(
            createHeart,
            i * 180
        );

    }

}


/* =========================================
   TRY AGAIN
========================================= */

function backToQuestion() {

    showScreen("screen4");

}


/* =========================================
   YES ❤️
========================================= */

function yesAnswer() {

    showScreen("yesScreen");


    /* HEART CELEBRATION */

    for (
        let i = 0;
        i < 45;
        i++
    ) {

        setTimeout(
            createHeart,
            i * 70
        );

    }


    /* CONFETTI */

    for (
        let i = 0;
        i < 100;
        i++
    ) {

        setTimeout(
            createConfetti,
            i * 25
        );

    }

}


/* =========================================
   CREATE HEART
========================================= */

function createHeart() {

    const heart =
        document.createElement("div");

    const heartTypes = [

        "❤️",
        "💗",
        "💖",
        "💕",
        "💓",
        "💘",
        "💞"

    ];


    heart.className =
        "heart";


    heart.innerText =
        heartTypes[
            Math.floor(
                Math.random()
                * heartTypes.length
            )
        ];


    heart.style.left =
        Math.random() * 100
        + "vw";


    heart.style.fontSize =
        (
            15 +
            Math.random() * 28
        )
        + "px";


    heart.style.animationDuration =
        (
            5 +
            Math.random() * 5
        )
        + "s";


    document
        .body
        .appendChild(heart);


    setTimeout(
        function() {

            heart.remove();

        },
        10000
    );

}


/* =========================================
   CREATE CONFETTI
========================================= */

function createConfetti() {

    const piece =
        document.createElement("div");


    piece.className =
        "confetti";


    piece.style.left =
        Math.random() * 100
        + "vw";


    piece.style.background =
        "hsl(" +
        Math.random() * 360 +
        ", 90%, 65%)";


    piece.style.animationDuration =
        (
            2 +
            Math.random() * 3
        )
        + "s";


    document
        .body
        .appendChild(piece);


    setTimeout(
        function() {

            piece.remove();

        },
        6000
    );

}


/* =========================================
   BACKGROUND HEARTS
========================================= */

setInterval(
    function() {

        if (
            Math.random() > 0.35
        ) {

            createHeart();

        }

    },
    1200
);


/* =========================================
   INITIAL HEARTS
========================================= */

for (
    let i = 0;
    i < 8;
    i++
) {

    setTimeout(
        createHeart,
        i * 500
    );

}

</script>

</body>
</html>
