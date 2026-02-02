<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>A Question for You...</title>
    <style>
        body { margin: 0; padding: 0; display: flex; align-items: center; justify-content: center; min-height: 100vh; background-color: #ffe4e1; font-family: 'Comic Sans MS', cursive, sans-serif; overflow: hidden; touch-action: manipulation; }
        .container { text-align: center; padding: 20px; width: 90%; max-width: 400px; }
        .img-wrapper img { width: 100%; max-width: 220px; border-radius: 20px; box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
        h1 { color: #d63384; font-size: 1.4rem; margin: 20px 0; line-height: 1.3; }
        .buttons { display: flex; justify-content: center; align-items: center; gap: 20px; margin-top: 30px; position: relative; height: 60px; }
        button { padding: 15px 30px; font-size: 1.2rem; font-weight: bold; border: none; border-radius: 50px; cursor: pointer; z-index: 10; }
        #yesBtn { background-color: #ff4d6d; color: white; box-shadow: 0 5px 15px rgba(255, 77, 109, 0.4); }
        #noBtn { background-color: #adb5bd; color: white; position: absolute; transition: all 0.1s ease; }
        .hidden { display: none; }
        .success-text { color: #ff4d6d; animation: bounce 1s infinite; }
        @keyframes bounce { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
    </style>
</head>
<body>

    <div id="main-card" class="container">
        <div class="img-wrapper">
            <img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExMXp4b2w2bW1qYmk1emI0Mmx1dDhnY3A1dTViYnNiMDlod280empmMyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/YZOsKxJfmvzG0/giphy.gif">
        </div>
        <h1>Can I gift you something special on Valentine's Day? 🧸</h1>
        <div class="buttons">
            <button id="yesBtn">Yes!</button>
            <button id="noBtn">No</button>
        </div>
    </div>

    <div id="celebration" class="container hidden">
        <div class="img-wrapper">
            <img src="https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExcG42bmljZnZ5ZXJuY2V1dmI1NWZjOHlkdDZ3d25ldDE5Y3hvMmgyYiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/7IXORlm8lFBgx1hVjB/giphy.gif">
        </div>
        <h1 class="success-text">Yay! I'll pick out something you'll love! ❤️✨</h1>
    </div>

    <script>
        const noBtn = document.getElementById('noBtn');
        const yesBtn = document.getElementById('yesBtn');
        const mainCard = document.getElementById('main-card');
        const celebration = document.getElementById('celebration');

        const moveButton = () => {
            const padding = 80;
            const maxX = window.innerWidth - noBtn.offsetWidth - padding;
            const maxY = window.innerHeight - noBtn.offsetHeight - padding;
            const randomX = Math.floor(Math.random() * maxX) + padding/2;
            const randomY = Math.floor(Math.random() * maxY) + padding/2;
            noBtn.style.position = 'fixed';
            noBtn.style.left = `${randomX}px`;
            noBtn.style.top = `${randomY}px`;
        };

        noBtn.addEventListener('touchstart', (e) => { e.preventDefault(); moveButton(); });
        noBtn.addEventListener('mouseover', moveButton);
        yesBtn.addEventListener('click', () => {
            mainCard.classList.add('hidden');
            celebration.classList.remove('hidden');
        });
    </script>
</body>
</html>
