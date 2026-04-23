<!DOCTYPE html>
<html>
<head>
    <title>Happy Birthday Mahek 💖</title>

    <style>
        body {
            margin: 0;
            font-family: 'Segoe UI', sans-serif;
            text-align: center;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            color: white;
            overflow-x: hidden;
        }

        .container {
            padding: 25px;
        }

        h1 {
            font-size: 42px;
            margin-top: 20px;
        }

        p {
            font-size: 18px;
            line-height: 1.7;
            margin: 15px;
        }

        .btn {
            background: white;
            color: #ff4e75;
            padding: 12px 25px;
            border-radius: 25px;
            border: none;
            font-size: 16px;
            cursor: pointer;
            margin-top: 20px;
        }

        .hidden {
            display: none;
            margin-top: 25px;
            animation: fadeIn 2s ease;
        }

        @keyframes fadeIn {
            from {opacity: 0;}
            to {opacity: 1;}
        }

        #typing {
            border-right: 2px solid white;
            white-space: nowrap;
            overflow: hidden;
            width: 0;
            animation: typing 4s steps(40, end) forwards;
        }

        @keyframes typing {
            from {width: 0}
            to {width: 100%}
        }

        .heart {
            position: fixed;
            color: white;
            animation: float 6s linear infinite;
            font-size: 20px;
        }

        @keyframes float {
            0% {transform: translateY(100vh);}
            100% {transform: translateY(-10vh);}
        }
    </style>
</head>

<body>

<!-- Background Music -->
<audio autoplay loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">
</audio>

<div class="container">

    <h1 id="typing">🎉 Happy Birthday Mahek 🎉</h1>

    <p>
        Today feels different… because it’s the day someone truly special came into this world 💖  
        And honestly, I don’t think people say this enough, but you really make everything around you better.
    </p>

    <p>
        Mahek, you’re not just beautiful by face (which you truly are 😍),  
        but there’s something about your nature that makes you stand out.  
        The way you talk, the way you smile, the way you care… it’s all just so real and rare.
    </p>

    <p>
        You have this calm, positive energy that makes people feel comfortable without even trying 🌸  
        And I don’t know how you do it, but even small moments feel special when you're part of them.
    </p>

    <p>
        Honestly… having you in life, even as a best friend, is something I genuinely feel lucky about 💫  
        Because people like you don’t come again and again.
    </p>

    <p>
        I just hope this year brings you everything you secretly wish for 🎂✨  
        Because if anyone deserves happiness without limits… it’s you.
    </p>

    <button class="btn" onclick="showMessage()">Click here… there’s something more 💌</button>

    <div class="hidden" id="surprise">

        <p>
            💕 Dear Mahek 💕 <br><br>

            I don’t always say this… but today feels like the right moment.  
            You are honestly one of the most special people I know.  

            It’s not just your beauty… it’s your heart, your kindness, your simplicity —  
            everything about you feels genuine and beautiful in its own way 🌷  

            And maybe I don’t say it directly…  
            but you really mean more to me than just a “friend”.
        </p>

        <p>
            No matter what happens, I just want you to always stay happy,  
            keep smiling like you always do, and never change who you are 💖  

            Because the way you are right now… is already perfect.
        </p>

        <h2>🎂 Happy Birthday Again 🎂</h2>

    </div>
</div>

<script>
    function showMessage() {
        document.getElementById("surprise").style.display = "block";
    }

    // Floating hearts
    setInterval(() => {
        let heart = document.createElement("div");
        heart.className = "heart";
        heart.innerHTML = "💖";
        heart.style.left = Math.random() * 100 + "vw";
        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 6000);
    }, 500);
</script>

</body>
</html>

