<!DOCTYPE html>
<html lang="ko">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>오봉댐 물 채우기 게임</title>
   <script src="https://cdn.tailwindcss.com"></script>
   <style>
       @import url('https://fonts.googleapis.com/css2?family=Jua&display=swap');
       body {
           font-family: 'Jua', sans-serif;
           background-color: #8c735d; /* 가뭄으로 갈라진 땅 배경색으로 변경 */
           display: flex;
           align-items: center;
           justify-content: center;
           min-height: 100vh;
       }
       .container {
           max-width: 700px;
           margin: auto;
           padding: 24px;
           background-color: #ffffff;
           border-radius: 16px;
           box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05);
           text-align: center;
       }
       /* 개선된 댐 컨테이너 스타일 */
       .dam-container {
           width: 100%;
           height: 250px;
           background-color: #c4a484; /* 댐 주변 색상 변경 */
           border: 4px solid #8b6b55; /* 댐 주변 테두리 색상 변경 */
           border-radius: 12px;
           position: relative;
           overflow: hidden;
           margin-bottom: 20px;
           box-shadow: inset 0 0 10px rgba(0,0,0,0.2), 0 5px 10px rgba(0,0,0,0.1);
       }
       /* 댐 벽면 스타일 */
       .dam-wall {
           position: absolute;
           top: 0;
           left: 0;
           width: 100%;
           height: 100%;
           background: linear-gradient(to bottom, #d2b48c, #a08160); /* 댐 벽면 그라데이션 변경 */
           border-radius: 12px;
           z-index: 1;
       }
       /* 댐 내부 물 스타일 */
       .dam-water {
           width: 100%;
           background: linear-gradient(to top, #4a90e2, #75b3ff);
           position: absolute;
           bottom: 0;
           transition: height 0.5s ease-in-out;
           z-index: 2;
       }
       /* 10라운드 성공 시 황금빛 물 스타일 */
       .dam-water-golden {
           background: linear-gradient(to top, #ffd700, #ffec8b); /* 황금색 그라데이션 */
           transition: background 1s ease-in-out, height 0.5s ease-in-out;
       }
       .cloud-container {
           position: relative;
           height: 150px;
           width: 100%;
           margin-top: 20px;
       }
       .rain-cloud, .helicopter, .hot-sun, .water-ghost {
           font-size: 50px;
           cursor: pointer;
           position: absolute;
           transition: transform 0.2s ease-in-out;
       }
       .rain-cloud:hover, .helicopter:hover, .hot-sun:hover, .water-ghost:hover {
           transform: scale(1.1);
       }
       .rain-cloud {
           animation: float 5s ease-in-out infinite;
       }
       .helicopter {
           animation: spin-float 3s ease-in-out infinite;
       }
       .hot-sun {
           animation: spin-float 3s ease-in-out infinite;
           filter: drop-shadow(0 0 5px rgba(255, 165, 0, 0.8));
       }
       .water-ghost {
           animation: float 4s ease-in-out infinite;
       }
       @keyframes float {
           0% { transform: translateY(0); }
           50% { transform: translateY(-10px); }
           100% { transform: translateY(0); }
       }
       @keyframes spin-float {
           0% { transform: translateY(0) rotate(0deg); }
           50% { transform: translateY(-10px) rotate(15deg); }
           100% { transform: translateY(0) rotate(0deg); }
       }
       .message-box {
           position: fixed;
           top: 50%;
           left: 50%;
           transform: translate(-50%, -50%);
           background-color: #333;
           color: white;
           padding: 20px;
           border-radius: 8px;
           z-index: 1000;
           text-align: center;
           opacity: 0;
           transition: opacity 0.5s ease-in-out;
           pointer-events: none;
       }
       .message-box.show {
           opacity: 1;
           pointer-events: auto;
       }
   </style>
</head>
<body>
   <div class="container">
       <h1 class="text-4xl font-bold text-gray-800 mb-2">오봉댐 물 채우기 게임</h1>
       <p class="text-gray-600 mb-6">구름, 소방차, 헬기를 활용해 오봉댐에 물을 채우세요!</p>


       <div class="flex justify-between items-center mb-6 text-xl">
           <div class="p-2 bg-blue-100 rounded-lg">
               <p>물 양: <span id="dam-level" class="font-bold text-blue-600">0%</span></p>
           </div>
           <div class="p-2 bg-green-100 rounded-lg">
               <p>점수: <span id="score" class="font-bold text-green-600">0</span></p>
           </div>
           <div class="p-2 bg-gray-100 rounded-lg">
               <p>라운드: <span id="round-level" class="font-bold text-gray-800">1</span></p>
           </div>
           <div class="p-2 bg-red-100 rounded-lg">
               <p>목숨: <span id="lives-count" class="font-bold text-red-600">3</span></p>
           </div>
       </div>


       <div class="dam-container">
           <div id="dam-water" class="dam-water" style="height: 0%;"></div>
       </div>


       <div id="cloud-container" class="cloud-container"></div>
      
       <div class="flex justify-center items-center space-x-4 mt-8">
           <button id="start-button" class="px-8 py-3 bg-blue-500 text-white font-bold rounded-full hover:bg-blue-600 transition-colors shadow-lg">게임 시작</button>
           <button id="fire-truck-button" class="px-8 py-3 bg-red-600 text-white font-bold rounded-full hover:bg-red-700 transition-colors shadow-lg disabled:opacity-50" style="display:none;">소방차 출동!</button>
           <button id="bonus-item-button" class="px-8 py-3 bg-yellow-500 text-white font-bold rounded-full hover:bg-yellow-600 transition-colors shadow-lg disabled:opacity-50" style="display:none;">💦 수분 보충제 (+50%)</button>
       </div>


       <div id="message-box" class="message-box"></div>
   </div>


   <script>
       const damWaterEl = document.getElementById('dam-water');
       const damLevelEl = document.getElementById('dam-level');
       const scoreEl = document.getElementById('score');
       const roundLevelEl = document.getElementById('round-level');
       const livesCountEl = document.getElementById('lives-count');
       const cloudContainer = document.getElementById('cloud-container');
       const startButton = document.getElementById('start-button');
       const fireTruckButton = document.getElementById('fire-truck-button');
       const bonusItemButton = document.getElementById('bonus-item-button');
       const messageBox = document.getElementById('message-box');


       let damLevel = 0;
       let score = 0;
       let currentRound = 1;
       const maxRounds = 10;
       let lives = 3;
       let gameInterval;
       let isGameOver = false;
       let fireTruckCooldown = false;
       let bonusItemUsed = false;
       let difficultyLevel = 1;


       // 메세지 표시 함수
       function showMessage(message, duration = 3000) {
           messageBox.textContent = message;
           messageBox.classList.add('show');
           setTimeout(() => {
               messageBox.classList.remove('show');
           }, duration);
       }


       // UI 업데이트 함수
       function updateUI() {
           damWaterEl.style.height = `${damLevel}%`;
           damLevelEl.textContent = `${Math.round(damLevel)}%`;
           scoreEl.textContent = score;
           roundLevelEl.textContent = currentRound;
           livesCountEl.textContent = lives;
       }


       // 구름 생성 함수
       function createRainCloud() {
           if (isGameOver) return;
           const cloud = document.createElement('div');
           cloud.textContent = '☁️';
           cloud.classList.add('rain-cloud');
          
           const x = Math.random() * (cloudContainer.offsetWidth - 60);
           const y = Math.random() * (cloudContainer.offsetHeight - 60);
          
           cloud.style.left = `${x}px`;
           cloud.style.top = `${y}px`;
          
           cloud.onclick = () => {
               if (damLevel < 100) {
                   damLevel = Math.min(100, damLevel + 5);
                   score += 10;
                   updateUI();
                   checkWinLose();
               }
               cloud.remove();
           };
          
           cloudContainer.appendChild(cloud);


           setTimeout(() => {
               if(cloud.parentNode) {
                   cloud.remove();
               }
           }, 5000); // 5초 후 구름 자동 제거
       }


       // 헬리콥터 생성 함수
       function createHelicopter() {
           if (isGameOver) return;
           const heli = document.createElement('div');
           heli.textContent = '🚁';
           heli.classList.add('helicopter');
          
           const x = Math.random() * (cloudContainer.offsetWidth - 60);
           const y = Math.random() * (cloudContainer.offsetHeight - 60);
          
           heli.style.left = `${x}px`;
           heli.style.top = `${y}px`;
          
           heli.onclick = () => {
               if (damLevel < 100) {
                   damLevel = Math.min(100, damLevel + 15);
                   score += 50;
                   updateUI();
                   checkWinLose();
                   showMessage('헬기가 물을 뿌렸어요!');
               }
               heli.remove();
           };
          
           cloudContainer.appendChild(heli);


           setTimeout(() => {
               if(heli.parentNode) {
                   heli.remove();
               }
           }, 6000); // 6초 후 헬기 자동 제거
       }


       // 뜨거운 태양 생성 함수
       function createHotSun() {
           if (isGameOver) return;
           const sun = document.createElement('div');
           sun.textContent = '☀️';
           sun.classList.add('hot-sun');
          
           const x = Math.random() * (cloudContainer.offsetWidth - 60);
           const y = Math.random() * (cloudContainer.offsetHeight - 60);
          
           sun.style.left = `${x}px`;
           sun.style.top = `${y}px`;
          
           sun.onclick = () => {
               if (damLevel > 0) {
                   damLevel = Math.max(0, damLevel - 30); // 클릭하면 30% 물 감소
                   score -= 50; // 점수도 감소
                   updateUI();
                   checkWinLose();
                   showMessage('태양이 물을 증발시켰어요!');
               }
               sun.remove();
           };
          
           cloudContainer.appendChild(sun);


           setTimeout(() => {
               if(sun.parentNode) {
                   sun.remove();
               }
           }, 5000); // 5초 후 태양 자동 제거
       }


       // 물귀신 생성 함수
       function createWaterGhost() {
           if (isGameOver) return;
           const ghost = document.createElement('div');
           ghost.textContent = '👻';
           ghost.classList.add('water-ghost');


           const x = Math.random() * (cloudContainer.offsetWidth - 60);
           const y = Math.random() * (cloudContainer.offsetHeight - 60);


           ghost.style.left = `${x}px`;
           ghost.style.top = `${y}px`;


           ghost.onclick = () => {
               if (damLevel > 0) {
                   damLevel = Math.max(0, damLevel - 70); // 클릭하면 70% 물 감소
                   score -= 100; // 점수도 크게 감소
                   updateUI();
                   checkWinLose();
                   showMessage('앗! 물귀신이 물을 앗아갔어요!');
               }
               ghost.remove();
           };
          
           cloudContainer.appendChild(ghost);


           setTimeout(() => {
               if(ghost.parentNode) {
                   ghost.remove();
               }
           }, 3000); // 3초 후 물귀신 자동 제거 (더 빠르게)
       }


       // 물 양 자동 감소 함수 (가뭄 시뮬레이션)
       function decreaseWaterAutomatically() {
           if (isGameOver) return;
          
           let decreaseRate = 0.6 + currentRound * 0.25; // 기본 감소 속도 증가
          
           // 5라운드부터 물 감소 속도 가속화
           if (currentRound >= 5) {
               decreaseRate += (currentRound - 4) * 0.4; // 가속화 속도 증가
           }


           damLevel = Math.max(0, damLevel - decreaseRate);
           updateUI();
           checkWinLose();
       }


       // 소방차 버튼 클릭 핸들러
       function handleFireTruckClick() {
           if (isGameOver || fireTruckCooldown) return;
          
           damLevel = Math.min(100, damLevel + 25);
           score += 100;
           updateUI();
           checkWinLose();
           showMessage('소방차가 물을 채워줬어요!');


           fireTruckCooldown = true;
           fireTruckButton.disabled = true;
           fireTruckButton.textContent = '대기 중...';


           setTimeout(() => {
               fireTruckCooldown = false;
               fireTruckButton.disabled = false;
               fireTruckButton.textContent = '소방차 출동!';
           }, 10000); // 10초 쿨다운
       }


       // 보너스 아이템 클릭 핸들러
       function handleBonusItemClick() {
           if (isGameOver || bonusItemUsed) return;
          
           damLevel = Math.min(100, damLevel + 50);
           score += 200;
           updateUI();
           checkWinLose();
           showMessage('수분 보충제 효과 발동! 댐에 물이 가득 채워졌어요!');


           bonusItemUsed = true;
           bonusItemButton.disabled = true;
           bonusItemButton.style.display = 'none';
       }


       // 게임 승패 확인 함수
       function checkWinLose() {
           if (damLevel >= 100) {
               isGameOver = true;
               clearInterval(gameInterval);
              
               if (currentRound < maxRounds) {
                   showMessage(`${currentRound}라운드 성공! 수분 보충제 아이템을 획득했어요!`, 5000);
                   currentRound++;
                   difficultyLevel = currentRound;
                   bonusItemButton.style.display = 'block';
                   bonusItemUsed = false;
                   bonusItemButton.disabled = false;
                  
                   setTimeout(() => {
                       damLevel = 20; // 다음 라운드는 20%부터 시작
                       isGameOver = false;
                       startGameLoop();
                       showMessage(`${currentRound}라운드 시작! 뜨거운 태양과 물귀신을 조심하세요!`, 3000);
                   }, 5000);
               } else if (currentRound === maxRounds) {
                   isGameOver = true;
                   clearInterval(gameInterval);
                   damWaterEl.classList.add('dam-water-golden');
                   showMessage(`최종 성공! 10라운드까지 오봉댐을 지켜냈습니다! 최종 점수: ${score} 🎉 오봉댐이 황금빛으로 빛나고 있어요!`, 7000);
                  
                   startButton.textContent = '다시 시작';
                   startButton.style.display = 'block';
                   fireTruckButton.style.display = 'none';
                   bonusItemButton.style.display = 'none';
               }
           } else if (damLevel <= 0) {
               lives--;
               if (lives > 0) {
                   showMessage(`목숨을 잃었어요! 남은 목숨: ${lives}개`, 3000);
                   damLevel = 20; // 물을 다시 채우고 게임 계속
                   updateUI();
               } else {
                   isGameOver = true;
                   clearInterval(gameInterval);
                   showMessage(`게임 오버! 오봉댐의 물이 모두 말랐어요. 최종 점수: ${score}`, 5000);
                   startButton.textContent = '다시 시작';
                   startButton.style.display = 'block';
                   fireTruckButton.style.display = 'none';
                   bonusItemButton.style.display = 'none';
               }
           }
       }


       // 게임 루프 시작 함수
       function startGameLoop() {
           clearInterval(gameInterval);
           gameInterval = setInterval(() => {
               decreaseWaterAutomatically();
               // 라운드에 따라 구름, 헬기, 태양, 물귀신 생성 확률 증가
               if (Math.random() < (0.2 + currentRound * 0.05)) { // 구름 확률 소폭 감소
                   createRainCloud();
               }
               if (Math.random() < (0.04 + currentRound * 0.01)) { // 헬기 확률 소폭 감소
                   createHelicopter();
               }
               if (currentRound >= 2 && Math.random() < (0.07 + currentRound * 0.02)) { // 태양 확률 증가
                   createHotSun();
               }
               if (currentRound >= 6 && Math.random() < (0.08 + (currentRound - 5) * 0.04)) { // 물귀신 확률 크게 증가
                   createWaterGhost();
               }
           }, 1000);
       }


       // 게임 시작/리셋 함수
       function startGame() {
           damLevel = 0;
           score = 0;
           currentRound = 1;
           lives = 3;
           difficultyLevel = 1;
           isGameOver = false;
           fireTruckCooldown = false;
           bonusItemUsed = false;
           cloudContainer.innerHTML = '';
           damWaterEl.classList.remove('dam-water-golden');
           updateUI();
           startButton.style.display = 'none';
           fireTruckButton.style.display = 'block';
           fireTruckButton.disabled = false;
           fireTruckButton.textContent = '소방차 출동!';
           bonusItemButton.style.display = 'none';


           startGameLoop();
       }


       startButton.onclick = startGame;
       fireTruckButton.onclick = handleFireTruckClick;
       bonusItemButton.onclick = handleBonusItemClick;
   </script>
</body>
</html>



