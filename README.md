<!DOCTYPE html>
<html lang="ro">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🥕 Vânătoarea Comorilor Sănătoase 🍎</title>
    <style>
        body{
            font-family:'Comic Sans MS',cursive,sans-serif;
            background:linear-gradient(135deg,#ffecd2 0%,#fcb69f 25%,#a8edea 50%,#fed6e3 75%,#ffecd2 100%);
            display:flex;flex-direction:column;align-items:center;justify-content:center;
            min-height:100vh;margin:0;padding:20px;box-sizing:border-box;color:#333;
            text-shadow:1px 1px 2px rgba(255,255,255,0.8);
        }
        h1{font-size:2.8em;margin:0 0 15px;animation:bounce 2s infinite;}
        @keyframes bounce{0%,20%,50%,80%,100%{transform:translateY(0)}40%{transform:translateY(-15px)}60%{transform:translateY(-7px)}}
        #game{background:white;border-radius:20px;padding:30px;box-shadow:0 10px 30px rgba(0,0,0,0.2);
            text-align:center;max-width:520px;width:100%;}
        #score,#timer{font-size:2em;margin:10px 0;}
        #score{color:#4CAF50;} #timer{color:#FF9800;}
        .food-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:15px;margin:25px 0;}
        .food-btn{font-size:4em;width:80px;height:80px;border:none;border-radius:50%;cursor:pointer;
            transition:all .3s;box-shadow:0 5px 15px rgba(0,0,0,0.2);}
        .food-btn:hover{transform:scale(1.15);}
        .clicked{transform:scale(0.8);opacity:0.5;}
        button{font-size:1.5em;padding:15px 30px;background:#2196F3;color:white;border:none;
            border-radius:30px;cursor:pointer;margin:10px;transition:all .3s;}
        button:hover{background:#1976D2;transform:scale(1.05);}
        #message{font-size:1.8em;margin:20px 0;min-height:60px;}
        .win{color:#4CAF50;animation:pulse 1s infinite;}
        .lose{color:#F44336;}
        @keyframes pulse{0%,100%{transform:scale(1)}50%{transform:scale(1.05)}}
        footer{margin-top:30px;font-size:0.9em;color:#555;}
        footer a{color:#2196F3;}
    </style>
</head>
<body>

<div id="game">
    <h1>🥕 Vânătoarea Comorilor Sănătoase! 🍎</h1>
    <div id="score">Scor: <span id="score-value">0</span></div>
    <div id="timer">Timp: <span id="timer-value">30</span>s</div>
    <div id="message">Apasă START pentru a începe aventura! 🌟</div>
    <div id="grid" class="food-grid" style="display:none;"></div>
    <button id="start-btn">START Jocul! 🚀</button>
    <button id="restart-btn" style="display:none;">Joacă Din Nou! 🔄</button>
</div>

<footer>
    <p>
        <strong>Vânătoarea Comorilor Sănătoase</strong><br>
        Autori: Emilia Dudaș & Ema77711<br>
        <a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/deed.ro">
            <img alt="Licență Creative Commons" style="border-width:0;vertical-align:middle;" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" />
        </a><br>
        Resursă Educațională Deschisă • <a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/deed.ro">CC-BY-SA 4.0</a>
    </p>
</footer>

<script>
    const healthy = ['🥕','🍎','🍌','🥦','🥑','🍳','🥛','🐟','🍓','🥜','🍊','🥗','🍉','🥚'];
    const unhealthy = ['🍬','🍟','🥤','🍕','🍩','🍔','🍦','🍰','🍫','🌭'];
    let score=0, timeLeft=30, gameActive=false, timerId, foods=[];

    const scoreEl=document.getElementById('score-value');
    const timerEl=document.getElementById('timer-value');
    const messageEl=document.getElementById('message');
    const gridEl=document.getElementById('grid');
    const startBtn=document.getElementById('start-btn');
    const restartBtn=document.getElementById('restart-btn');

    function generateFoods(){
        foods=[]; const total=12;
        const healthyCount=Math.floor(Math.random()*5)+4;
        for(let i=0;i<healthyCount;i++) foods.push({emoji:healthy[Math.floor(Math.random()*healthy.length)],healthy:true});
        for(let i=0;i<total-healthyCount;i++) foods.push({emoji:unhealthy[Math.floor(Math.random()*unhealthy.length)],healthy:false});
        foods.sort(()=>Math.random()-0.5);
    }

    function renderGrid(){
        gridEl.innerHTML='';
        foods.forEach(f=>{
            const b=document.createElement('button');
            b.className='food-btn';
            b.textContent=f.emoji;
            b.dataset.healthy=f.healthy;
            b.onclick=e=>{
                if(!gameActive) return;
                const isHealthy=e.target.dataset.healthy==='true';
                e.target.classList.add('clicked');
                document.querySelectorAll('.food-btn').forEach(x=>x.disabled=true);
                if(isHealthy){
                    score+=10; scoreEl.textContent=score;
                    messageEl.textContent='Super! 🌟 Comoară sănătoasă!';
                    messageEl.className='win';
                }else{
                    score-=5; scoreEl.textContent=score;
                    messageEl.textContent='Oops! 😅 Alege fructe și legume!';
                    messageEl.className='lose';
                }
                setTimeout(()=>{
                    if(gameActive){generateFoods();renderGrid();messageEl.textContent='Găsește comorile sănătoase! ⏰';messageEl.className='';}
                },2000);
            };
            gridEl.appendChild(b);
        });
    }

    function startGame(){
        score=0;timeLeft=30;gameActive=true;
        scoreEl.textContent=0;timerEl.textContent=30;
        messageEl.textContent='Găsește alimentele SĂNĂTOASE! Click rapid! ⏰';
        gridEl.style.display='grid';
        startBtn.style.display='none';
        generateFoods();renderGrid();
        timerId=setInterval(()=>{
            timeLeft--;timerEl.textContent=timeLeft;
            if(timeLeft<=0) endGame();
        },1000);
    }

    function endGame(){
        gameActive=false;clearInterval(timerId);
        gridEl.style.display='none';
        const msg=score>=50?`BRAVO! Ești Super-Erou al Sănătății! 🏆 Scor: ${score}`
                 :score>=20?`Bine ai lucrat! 🌟 Scor: ${score} - Mai exersează!`
                 :`Încă puțin și ajungi campion! 💪 Scor: ${score}`;
        messageEl.textContent=msg;
        messageEl.className=score>=50?'win':'';
        restartBtn.style.display='inline-block';
    }

    startBtn.onclick=startGame;
    restartBtn.onclick()=>location.reload();
</script>
</body>
</html>
