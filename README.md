# -my-love-website

<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>เป็นแฟนกันนะ 💗</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  overflow: hidden;
  font-family: sans-serif;
  background: linear-gradient(135deg,#ffd6e7,#ffe9f2,#ffc5dc);
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
}

.card {
  width: 90%;
  max-width: 390px;
  background: rgba(255,255,255,0.85);
  border-radius: 30px;
  padding: 30px 20px;
  box-shadow: 0 10px 35px #e88eaf66;
  position: relative;
  z-index: 2;
}

.character {
  font-size: 85px;
  animation: bounce 1.5s infinite ease-in-out;
  display: inline-block;
}

@keyframes bounce {
  0%,100% { transform: translateY(0) rotate(-5deg); }
  50% { transform: translateY(-15px) rotate(5deg); }
}

h1 {
  color: #ff5c96;
  font-size: 27px;
  margin: 15px 0;
}

p {
  color: #ad6380;
  font-size: 17px;
  line-height: 1.8;
}

.buttons {
  margin-top: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 18px;
  position: relative;
  min-height: 65px;
}

button {
  border: none;
  border-radius: 50px;
  padding: 13px 28px;
  font-size: 17px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 5px 12px #e99ab866;
  touch-action: manipulation;
}

#yes {
  color: white;
  background: linear-gradient(45deg,#ff65a0,#ff91ba);
  z-index: 3;
}

#no {
  color: #ff6098;
  background: white;
  position: fixed;
  left: 55%;
  top: 70%;
  z-index: 5;
}

.heart {
  position: fixed;
  bottom: -30px;
  font-size: 22px;
  animation: floatUp 5s linear infinite;
  pointer-events: none;
  z-index: 1;
}

@keyframes floatUp {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

#result {
  display: none;
  margin-top: 20px;
  color: #ff5792;
  font-size: 21px;
  font-weight: bold;
  animation: bounce 1s infinite;
}

</style>
</head>

<body>

<div class="card">

  <div class="character">🐻💗</div>

  <h1>คอแนะ 💕</h1>

  <p>
    เรามีอะไรจะบอก...<br>
    เราชอบคอแนะนะ 🥺<br>
    อยากมีคอแนะอยู่ข้าง ๆ<br>
    เป็นแฟนกันนะ 💖
  </p>

  <div class="buttons">
    <button id="yes" onclick="accepted()">
      ตกลง 💗
    </button>
  </div>

  <div id="result">
    เย้!!! 💕<br>
    เราเป็นแฟนกันแล้วนะ<br>
    รักคอแนะที่สุดเลย 🥰<br>
    🧸💗🌷
  </div>

</div>

<button id="no">ไม่เป็น 🙈</button>

<script>
const no = document.getElementById("no");

function moveButton() {
  const padding = 15;

  const maxX = window.innerWidth - no.offsetWidth - padding;
  const maxY = window.innerHeight - no.offsetHeight - padding;

  const x = padding + Math.random() * (maxX - padding);
  const y = padding + Math.random() * (maxY - padding);

  no.style.left = x + "px";
  no.style.top = y + "px";
}

// เมื่อเอานิ้วหรือเมาส์เข้าใกล้ ปุ่มจะหนี
no.addEventListener("pointerdown", function(e) {
  e.preventDefault();
  moveButton();
});

no.addEventListener("pointerenter", moveButton);

// ถ้าหน้าจอเปลี่ยนขนาด
window.addEventListener("resize", moveButton);

// ปุ่มตกลง
function accepted() {
  document.getElementById("result").style.display = "block";
  document.querySelector(".buttons").style.display = "none";
  no.style.display = "none";

  document.querySelector(".character").innerHTML = "🐻💖🐰";
  document.querySelector("h1").innerHTML = "เย้! คอแนะตอบตกลง 💗";
}

// สร้างหัวใจลอย
function createHeart() {
  const heart = document.createElement("div");
  heart.className = "heart";

  const hearts = ["💗","💕","💖","💘","🌸","✨"];
  heart.innerHTML = hearts[
    Math.floor(Math.random() * hearts.length)
  ];

  heart.style.left = Math.random() * 100 + "vw";
  heart.style.animationDuration = (3 + Math.random() * 4) + "s";

  document.body.appendChild(heart);

  setTimeout(() => heart.remove(), 7000);
}

setInterval(createHeart, 400);
</script>

</body>
</html>
