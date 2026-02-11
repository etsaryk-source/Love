<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Валентинка 💖</title>

<style>
body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  background:linear-gradient(135deg,#ffb6c1,#ffc0cb);
  font-family:'Comic Sans MS', Arial, sans-serif;
  overflow:hidden;
}

.card{
  background:white;
  padding:25px;
  border-radius:25px;
  text-align:center;
  box-shadow:0 20px 40px rgba(0,0,0,.25);
  width:90%;
  max-width:320px;
  z-index:2;
}

.cat img{
  width:140px;
}

h1{
  color:#e91e63;
  font-size:22px;
}

.buttons{
  display:flex;
  justify-content:center;
  gap:15px;
  margin-top:15px;
}

button{
  border:none;
  border-radius:20px;
  padding:10px 18px;
  font-size:16px;
  cursor:pointer;
  transition:.2s;
}

button:hover{ transform:scale(1.1); }

.yes{ background:#ff4081; color:white; }
.no{ background:#eee; }

.message{
  margin-top:10px;
  color:#e91e63;
  font-size:18px;
}

.hearts{
  position:fixed;
  inset:0;
  pointer-events:none;
}

.heart{
  position:absolute;
  font-size:24px;
  animation:float 4s linear infinite;
}

@keyframes float{
  0%{transform:translateY(100vh);opacity:0;}
  10%{opacity:1;}
  100%{transform:translateY(-10vh);opacity:0;}
}
</style>
</head>

<body>

<div class="card">
  <div class="cat">
    <!-- GIF максимально схожий на TikTok котика -->
    <img src="https://media.giphy.com/media/3oriO0OEd9QIDdllqo/giphy.gif">
  </div>

  <h1 id="q">Ти будеш моєю валентинкою?</h1>

  <div class="buttons" id="btns">
    <button class="yes" onclick="yes()">Так 💕</button>
    <button class="no" id="noBtn" onclick="no()">Нє.</button>
  </div>

  <div class="message" id="msg"></div>
</div>

<div class="hearts" id="hearts"></div>

<script>
let noClicks = 0;

function no(){
  noClicks++;
  msg.textContent = "Будь ласка, подумай ще раз 🥺";

  if(noClicks >= 2){
    noBtn.style.display = "none";
  }

  setTimeout(()=>msg.textContent="",2000);
}

function yes(){
  q.textContent = "Урааа! Люблю тебе 💖";
  btns.style.display = "none";

  setInterval(()=>{
    let h = document.createElement("div");
    h.className = "heart";
    h.innerHTML = "💖";
    h.style.left = Math.random()*100 + "vw";
    hearts.appendChild(h);
    setTimeout(()=>h.remove(),4000);
  },200);
}
</script>

</body>
</html>
