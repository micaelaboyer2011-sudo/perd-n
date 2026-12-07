# perd-n


<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi Mami uwu 💗</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Pacifico&display=swap');

* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Quicksand', sans-serif;
  background: linear-gradient(135deg,#ffe5ef,#fff0f5,#fce1ed);
  color: #985b76;
  overflow-x: hidden;
}

.hearts {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.heart {
  position: absolute;
  bottom: -40px;
  animation: floatUp linear infinite;
  opacity: .65;
}

@keyframes floatUp {
  to { transform: translateY(-115vh) rotate(360deg); opacity: 0; }
}

main {
  position: relative;
  z-index: 1;
  width: min(92%, 570px);
  margin: 45px auto;
  text-align: center;
}

.card {
  background: rgba(255,255,255,.83);
  border: 2px solid white;
  border-radius: 30px;
  padding: 30px 23px;
  box-shadow: 0 12px 35px #d98ba533;
  margin-bottom: 22px;
}

.tag {
  display: inline-block;
  background: #ffe1ed;
  padding: 8px 17px;
  border-radius: 30px;
  font-size: 12px;
  font-weight: 700;
}

h1 {
  font-family: 'Pacifico', cursive;
  font-size: clamp(32px,8vw,48px);
  color: #d66f9c;
  margin: 20px 0 8px;
}

h2 { color: #ce7298; }

p { line-height: 1.8; }

.emoji {
  font-size: 65px;
  margin: 12px;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  50% { transform: translateY(-9px); }
}

button {
  border: none;
  border-radius: 30px;
  padding: 14px 23px;
  margin: 8px;
  font-family: inherit;
  font-weight: 700;
  font-size: 14px;
  cursor: pointer;
  transition: .25s;
}

button:hover { transform: scale(1.05); }

.primary {
  background: #e88bb0;
  color: white;
  box-shadow: 0 5px 12px #e88bb044;
}

.secondary {
  background: #ffe4ef;
  color: #bb648a;
}

.hidden { display: none; }

.letter {
  background: #fff8fb;
  border: 2px dashed #e9a2bd;
  border-radius: 20px;
  padding: 22px;
  text-align: left;
  animation: appear .6s ease;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

.promise {
  text-align: left;
  background: #fff0f6;
  padding: 14px;
  border-radius: 16px;
  margin: 10px 0;
}

footer {
  padding: 15px;
  font-size: 12px;
  opacity: .8;
}

#response {
  font-weight: 700;
  color: #cb6793;
  min-height: 30px;
}

</style>
</head>

<body>

<div class="hearts" id="hearts"></div>

<main>

  <section class="card">
    <span class="tag">💌 UNA CARTITA ESPECIAL 💌</span>
    <div class="emoji">🎀</div>

    <h1>Para mi Mami uwu</h1>

    <p>
      Tengo algo muy importante que decirte...
      ¿Me regalas unos minutitos de tu tiempo?
    </p>

    <button class="primary" onclick="openLetter()">
      Abrir mi cartita 💗
    </button>

    <div id="letter" class="hidden">
      <div class="letter">
        <h2>Mi querida mami ♡</h2>

        <p>
          Primero quiero decirte que te quiero muchísimo.
          Sé que últimamente he cometido errores y que mis
          decisiones te han preocupado y decepcionado.
        </p>

        <p>
          Quiero pedirte perdón por haber llegado en ese
          estado y por no haber actuado con la responsabilidad
          que debía. También entiendo que mis acciones
          afectaron la confianza que tienes en mí.
        </p>

        <p>
          No quiero justificar lo que hice ni pedirte que
          olvides todo de un momento a otro. Quiero demostrarte
          con hechos que puedo aprender de mis errores.
        </p>

        <p>
          Gracias por cuidarme, preocuparte por mí y querer
          lo mejor para mi vida, incluso cuando no estamos
          de acuerdo.
        </p>

        <p>
          Te quiero mucho, mami. 💗
        </p>

        <p style="text-align:right">
          Con mucho amor,<br>
          tu hija ♡
        </p>
      </div>

      <h2>Mi pequeña propuesta 🥺</h2>

      <p>Quisiera recuperar tu confianza poquito a poquito:</p>

      <div class="promise">
        💗 Respetar los horarios que acordemos.
      </div>
      <div class="promise">
        💗 Cumplir con mis responsabilidades antes de usar el celular.
      </div>
      <div class="promise">
        💗 Ser sincera contigo y hablar cuando tenga algún problema.
      </div>
      <div class="promise">
        💗 Aceptar límites y demostrar que puedo ser responsable.
      </div>

      <p>
        No espero que me devuelvas el celular inmediatamente.
        Me gustaría que pudiéramos acordar una oportunidad
        gradual para demostrarte que puedo hacerlo mejor.
      </p>

      <button class="primary" onclick="showProposal()">
        Tengo una preguntita... 💞
      </button>

      <div id="proposal" class="hidden">
        <h2>¿Podemos llegar a un acuerdo, mami? 🥹</h2>
        <p>
          Me gustaría conversar contigo y encontrar una
          solución que nos haga sentir tranquilas a las dos.
        </p>

        <button class="primary" onclick="answer('¡Claro que sí! Hablemos 💗')">
          Sí, hablemos 💗
        </button>

        <button class="secondary" onclick="answer('Necesito pensarlo un poquito. 🌷')">
          Necesito pensarlo 🌷
        </button>

        <p id="response"></p>
      </div>
    </div>
  </section>

  <footer>
    Hecho con muchísimo amor para la mejor mami ♡<br>
    100% amor, 0% excusas. 🎀
  </footer>

</main>

<script>
function openLetter() {
  document.getElementById('letter').classList.remove('hidden');
  document.getElementById('letter').scrollIntoView({
    behavior: 'smooth',
    block: 'start'
  });
}

function showProposal() {
  document.getElementById('proposal').classList.remove('hidden');
  document.getElementById('proposal').scrollIntoView({
    behavior: 'smooth',
    block: 'center'
  });
}

function answer(message) {
  document.getElementById('response').textContent = message;
}

const hearts = document.getElementById('hearts');

for (let i = 0; i < 22; i++) {
  const heart = document.createElement('span');
  heart.className = 'heart';
  heart.textContent = ['💗','💕','♡','🎀'][i % 4];
  heart.style.left = Math.random() * 100 + '%';
  heart.style.animationDuration = (7 + Math.random() * 9) + 's';
  heart.style.animationDelay = (Math.random() * 10) + 's';
  heart.style.fontSize = (14 + Math.random() * 17) + 'px';
  hearts.appendChild(heart);
}
</script>

</body>
</html>
