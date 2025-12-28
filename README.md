let coins = 100;
const colors = ["Red", "Green", "Violet"];

function play(userColor) {
  const randomColor = colors[Math.floor(Math.random() * colors.length)];
  
  if (userColor === randomColor) {
    coins += 10;
    document.getElementById("result").innerText =
      "✅ जीत गए! Result: " + randomColor;
  } else {
    coins -= 10;
    document.getElementById("result").innerText =
      "❌ हार गए! Result: " + randomColor;
  }

  document.getElementById("coins").innerText = coins;
}
