# my-new-game-guess-the-number-


                                                                    #HTML
<!DOCTYPE html>
<html lang="hy">
<head>
  <meta charset="UTF-8">
  <title>Գուշակիր Թիվը</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  
    
<div class="game-container">
  <div id="lives" class="lives"></div>
  <h1>Գուշակիր Թիվը</h1>
  <input type="number" id="guessInput" min="1" max="100">
  <button onclick="checkGuess()">Ստուգել</button>
  <p id="message"></p>
  <button onclick="resetGame()">Սկսել Նորից</button>
</div>

 
  <script src="script.js"></script>
</body>
</html>  





                                                                      #CSS

body {
  font-family: Arial, sans-serif;
  background: linear-gradient(to right, #74ebd5, #ACB6E5);
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.game-container {
  background-color: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 0 15px rgba(0,0,0,0.2);
  text-align: center;
}

input {
  padding: 10px;
  font-size: 16px;
  width: 60px;
  margin-right: 10px;
}

button {
  padding: 10px 15px;
  font-size: 16px;
  cursor: pointer;
  margin-top: 10px;
}
.lives {
  display: flex;
  justify-content: center;
  margin-bottom: 15px;
}
                                                                #JS

let secretNumber = Math.floor(Math.random() * 100) + 1;
let lives = 5;

function updateLivesDisplay() {
  const livesContainer = document.getElementById('lives');
  livesContainer.textContent = '❤️'.repeat(lives);
}

function checkGuess() {
  const guess = Number(document.getElementById('guessInput').value);
  const message = document.getElementById('message');

  if (!guess || guess < 1 || guess > 100) {
    message.textContent = "Խնդրում ենք մուտքագրել թիվ 1-ից 100 միջակայքում։";
    return;
  }

  if (guess === secretNumber) {
    message.textContent = "🎉 Ճիշտ է։ Դու հաղթեցիր։";
    message.style.color = "green";
  } else if (guess < secretNumber) {
    message.textContent = "📉 Փոքր է։ Փորձիր ավելի մեծ թիվ։";
    message.style.color = "blue";
  } else {
    message.textContent = "📈 Մեծ է։ Փորձիր ավելի փոքր թիվ։";
    message.style.color = "orange";
  }
}

function resetGame() {
  secretNumber = Math.floor(Math.random() * 100) + 1;
  document.getElementById('message').textContent = "";
  document.getElementById('guessInput').value = "";
  lives = 5;
  updateLivesDisplay();
}
                               #LINK                                
file:///C:/Users/Arsen/OneDrive/Desktop/game.html/game.html
