<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ＡＮＴＩ－ＡＢＵＲＲＩＭＩＥＮＴＯ 2.0</title>
  <style>
    /* 🎨 FONDO FUTURISTA + ESTILOS GENERALES */
    body {
      margin: 0;
      padding: 0;
      font-family: 'Exo 2', sans-serif;
      background: linear-gradient(135deg, #ff6ec7, #f5f0e6, #a0e7ff);
      background-size: 400% 400%;
      animation: gradientBG 15s ease infinite;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: white;
      overflow-x: hidden;
      position: relative;
    }

    @keyframes gradientBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* ✨ EFECTO REJILLA HEXAGONAL SUTIL (opcional) */
    body::before {
      content: "";
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-image: 
        radial-gradient(circle at 25px 25px, rgba(255,255,255,0.03) 2px, transparent 0),
        radial-gradient(circle at 75px 75px, rgba(255,255,255,0.03) 2px, transparent 0);
      background-size: 100px 100px;
      pointer-events: none;
    }

    /* 🖋️ ESTILOS DE TEXTO */
    .title {
      font-family: 'Orbitron', sans-serif;
      font-size: 3.5rem;
      font-weight: 800;
      text-align: center;
      margin: 0 0 10px 0;
      letter-spacing: 4px;
      color: white;
      text-shadow: 
        0 0 10px rgba(255,255,255,0.8),
        0 0 20px #ff6ec7,
        0 0 30px #a0e7ff;
      animation: glow 4s ease-in-out infinite alternate;
    }

    @keyframes glow {
      from { text-shadow: 0 0 10px rgba(255,255,255,0.8), 0 0 20px #ff6ec7, 0 0 30px #a0e7ff; }
      to { text-shadow: 0 0 15px rgba(255,255,255,0.8), 0 0 25px #a0e7ff, 0 0 35px #ff6ec7; }
    }

    .subtitle {
      font-family: 'Exo 2', cursive;
      font-size: 1.2rem;
      font-style: italic;
      text-align: center;
      color: #c0c0c0;
      margin: 0 0 40px 0;
      text-shadow: 0 0 5px rgba(255,255,255,0.3);
      transition: text-shadow 0.3s;
    }

    .subtitle:hover {
      text-shadow: 0 0 10px gold;
    }

    /* 📋 FORMULARIO */
    .form-container {
      background: rgba(0,0,0,0.2);
      backdrop-filter: blur(10px);
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 0 30px rgba(255,110,199,0.3);
      border: 1px solid rgba(255,255,255,0.1);
      text-align: center;
      max-width: 500px;
      width: 90%;
      margin: 0 auto 40px;
    }

    input {
      width: 100%;
      padding: 15px;
      margin: 15px 0;
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 10px;
      background: rgba(255,255,255,0.1);
      color: white;
      font-size: 1rem;
      box-sizing: border-box;
      transition: all 0.3s;
    }

    input:focus {
      outline: none;
      border-color: #a0e7ff;
      box-shadow: 0 0 15px rgba(160,231,255,0.5);
    }

    input::placeholder {
      color: rgba(255,255,255,0.6);
    }

    /* 🚀 BOTÓN COMENZAR AVENTURA */
    .btn-start {
      background: linear-gradient(90deg, #ff6ec7, #a0e7ff);
      color: white;
      border: none;
      padding: 15px 40px;
      font-size: 1.1rem;
      font-weight: bold;
      border-radius: 50px;
      cursor: pointer;
      margin-top: 20px;
      box-shadow: 0 5px 15px rgba(255,110,199,0.4);
      transition: all 0.3s;
      font-family: 'Exo 2', sans-serif;
      letter-spacing: 1px;
      position: relative;
      overflow: hidden;
    }

    .btn-start:hover {
      transform: translateY(-3px) scale(1.05);
      box-shadow: 0 8px 25px rgba(255,110,199,0.6);
      animation: pulse 1s infinite;
    }

    @keyframes pulse {
      0% { box-shadow: 0 5px 15px rgba(255,110,199,0.4); }
      50% { box-shadow: 0 5px 15px rgba(160,231,255,0.6); }
      100% { box-shadow: 0 5px 15px rgba(255,110,199,0.4); }
    }

    /* 💬 BOTÓN DE CHAT FLOTANTE */
    .chat-btn {
      position: fixed;
      top: 30px;
      right: 30px;
      width: 60px;
      height: 60px;
      background: rgba(0,0,0,0.3);
      backdrop-filter: blur(10px);
      border: 2px solid rgba(255,255,255,0.2);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 1.8rem;
      cursor: pointer;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
      z-index: 1000;
      transition: all 0.3s;
    }

    .chat-btn:hover {
      transform: scale(1.1);
      background: rgba(255,110,199,0.3);
    }

    /* 🧠 RESULTADO (OCULTO POR DEFECTO) */
    #result {
      display: none;
      background: rgba(0,0,0,0.4);
      backdrop-filter: blur(10px);
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 0 30px rgba(0,0,0,0.3);
      border: 1px solid rgba(255,255,255,0.1);
      text-align: left;
      max-width: 800px;
      width: 90%;
      margin: 40px auto;
      position: relative;
    }

    .result-title {
      font-family: 'Orbitron', sans-serif;
      color: #ff6ec7;
      margin-top: 0;
    }

    .tag {
      display: inline-block;
      background: rgba(255,110,199,0.2);
      padding: 5px 10px;
      border-radius: 5px;
      font-size: 0.9rem;
      margin-right: 10px;
      margin-bottom: 10px;
    }

    .btn {
      background: rgba(255,255,255,0.1);
      border: 1px solid rgba(255,255,255,0.3);
      color: white;
      padding: 10px 20px;
      border-radius: 50px;
      margin: 10px 10px 10px 0;
      cursor: pointer;
      transition: all 0.3s;
    }

    .btn:hover {
      background: rgba(255,110,199,0.3);
      transform: translateY(-2px);
    }

    /* 🏷️ FOOTER */
    footer {
      position: fixed;
      bottom: 20px;
      right: 20px;
      font-size: 0.8rem;
      color: rgba(255,255,255,0.6);
      font-family: 'Exo 2', sans-serif;
    }

    /* 🗨️ MODAL DE CHAT (OCULTO POR DEFECTO) */
    #chatModal {
      display: none;
      position: fixed;
      top: 0;
      right: 0;
      width: 350px;
      height: 100vh;
      background: rgba(10,10,20,0.95);
      backdrop-filter: blur(10px);
      border-left: 1px solid rgba(255,255,255,0.1);
      z-index: 2000;
      padding: 20px;
      box-sizing: border-box;
      color: white;
      font-family: 'Exo 2', sans-serif;
      overflow-y: auto;
    }

    .chat-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 15px;
      border-bottom: 1px solid rgba(255,255,255,0.1);
      margin-bottom: 15px;
    }

    .close-chat {
      background: none;
      border: none;
      color: white;
      font-size: 1.5rem;
      cursor: pointer;
    }

    .chat-messages {
      height: calc(100% - 150px);
      overflow-y: auto;
      padding: 10px 0;
    }

    .message {
      margin: 15px 0;
      padding: 10px 15px;
      border-radius: 10px;
      max-width: 85%;
    }

    .user-message {
      background: rgba(255,110,199,0.2);
      margin-left: auto;
      text-align: right;
    }

    .ai-message {
      background: rgba(160,231,255,0.1);
      margin-right: auto;
    }

    .chat-input {
      position: absolute;
      bottom: 20px;
      width: calc(100% - 40px);
      display: flex;
    }

    .chat-input input {
      flex: 1;
      padding: 12px;
      border: 1px solid rgba(255,255,255,0.2);
      border-radius: 50px 0 0 50px;
      background: rgba(255,255,255,0.1);
      color: white;
    }

    .chat-input button {
      padding: 12px 20px;
      background: linear-gradient(90deg, #ff6ec7, #a0e7ff);
      border: none;
      color: white;
      border-radius: 0 50px 50px 0;
      cursor: pointer;
    }

    /* 📱 RESPONSIVE */
    @media (max-width: 768px) {
      .title { font-size: 2.5rem; }
      .form-container, #result { padding: 25px; }
      #chatModal { width: 100%; }
    }
  </style>
</head>
<body>
  <!-- 💬 Botón de chat flotante -->
  <div class="chat-btn" id="openChat">💬</div>

  <!-- 🗨️ Modal de chat -->
  <div id="chatModal">
    <div class="chat-header">
      <h3>Tu Terapeuta Digital (con mala leche)</h3>
      <button class="close-chat" id="closeChat">✕</button>
    </div>
    <div class="chat-messages" id="chatMessages">
      <div class="message ai-message">
        ¿Hablando conmigo? Qué lindo… y patético. ¿Qué necesitas arruinar hoy?
      </div>
    </div>
    <div class="chat-input">
      <input type="text" id="userInput" placeholder="Escribe tu pregunta sarcástica...">
      <button id="sendBtn">➤</button>
    </div>
  </div>

  <!-- 🎯 Contenido principal -->
  <div class="title">ＡＮＴＩ－ＡＢＵＲＲＩＭＩＥＮＴＯ</div>
  <div class="subtitle">porque hasta el cinismo tiene corazón</div>

  <!-- 📋 Formulario -->
  <div class="form-container" id="formSection">
    <input type="text" id="nombre" placeholder="Nombre (el que usas en Tinder)">
    <input type="text" id="edad" placeholder="Edad (en años terrestres)">
    <input type="text" id="ocupacion" placeholder="Ocupación (¿o solo finges trabajar?)">
    <button class="btn-start" id="startBtn">🚀 COMENZAR AVENTURA</button>
  </div>

  <!-- 🧠 Resultado (se muestra después de hacer clic) -->
  <div id="result">
    <h2 class="result-title">¡Felicidades, <span id="resultName">[Nombre]</span>!</h2>
    <p id="resultText">[Aquí aparecerá tu antídoto personalizado, generado con 80% sarcasmo, 10% amabilidad y 10% gracia.]</p>
    <div>
      <span class="tag">⏱️ <span id="resultTime">[Tiempo]</span></span>
      <span class="tag">🧠 <span id="resultEffort">[Esfuerzo]</span></span>
    </div>
    <div style="margin-top: 20px;">
      <button class="btn" id="newIdeaBtn">🌀 Generar Nueva Idea</button>
      <button class="btn">📤 Compartir en Redes</button>
    </div>
  </div>

  <!-- 🏷️ Footer -->
  <footer>Created by MiniMax Agent — v2.0 “Sassy Edition”</footer>

  <!-- 🧠 Script de IA Sarcástica -->
  <script>
    // 🚀 Lógica para generar ideas sarcásticas
    document.getElementById('startBtn').addEventListener('click', function() {
      const nombre = document.getElementById('nombre').value || "Anónimo Desesperado";
      const edad = document.getElementById('edad').value || "suficiente para saber que esto es una mala idea";
      const ocupacion = document.getElementById('ocupacion').value || "Experto en procrastinar";

      // 🧠 Base de datos de ideas sarcásticas (puedes expandirla)
      const ideas = [
        {
          ocupacionKey: "programador",
          text: `Según nuestro análisis de tus 12 horas diarias frente a una pantalla y tu dieta a base de Red Bull y lágrimas de compilación, tu cerebro está pidiendo… no un break… un <strong>reboot emocional</strong>.<br><br>
                 <strong>“Debuggea tu vida (literalmente)”</strong><br>
                 Abre tu editor de texto favorito. Crea un archivo llamado <code>mi_vida.py</code>. Escribe una función que imprima: <em>“¿Por qué sigo aquí?”</em>. Luego, añade un <br>
                 <code>try: except ExistentialCrisisError: print(“Vale, tomemos un café.”)</code><br>
                 Ejecútalo. Si falla, felicidades: acabas de simular tu lunes.`,
          time: "15 minutos (el mismo que tardas en hacer un deploy roto)",
          effort: "Bajo (como tu fe en los QA)"
        },
        {
          ocupacionKey: "maestro",
          text: `Tras analizar tus 37 intentos diarios de explicar por qué “no, los dinosaurios NO viven en el patio”, y tu consumo masivo de galletas escondidas... tu sistema de recompensa necesita un <strong>update urgente</strong>.<br><br>
                 <strong>“Clase magistral para plantas (sí, ellas te escuchan mejor)”</strong><br>
                 Elige una planta (o un cactus si estás de mal humor). Prepárale una mini-lección de 10 minutos sobre un tema ABSURDO: “La historia secreta de las cucharas”. Usa pizarrón, voz de maestra y hasta un puntero.<br>
                 Si la planta no responde… ¡felicidades! Acabas de tener la clase más tranquila de tu carrera.`,
          time: "20 minutos (menos que una reunión de claustro inútil)",
          effort: "Medio (igual que fingir entusiasmo por el Día del Reciclaje)"
        },
        {
          ocupacionKey: "influencer",
          text: `Detectamos que llevas 3 días en tu cuarto editando fotos de Bali que tomaste hace 6 meses... Tu alma (y tu algoritmo) necesitan un <strong>refresh auténtico</strong>.<br><br>
                 <strong>“Haz turismo en tu propio barrio (con narrativa épica)”</strong><br>
                 Sal con tu teléfono. Toma 5 fotos de cosas “mundanas” (un bote de basura, un gato durmiendo) y edítalas como si fueran <em>portadas de National Geographic</em>.<br>
                 Ponles títulos épicos: <em>“El Guardián del Contenedor: Vigilante Nocturno de la Ciudad Dormida”</em>.<br>
                 Súbelas con la leyenda: <em>“Explorando las ruinas del Primer Mundo. #DeepTravel”</em>.`,
          time: "45 minutos (incluye 20 min de edición y 5 min de debate interno sobre qué filtro usar)",
          effort: "Medio-Alto (igual que fingir que te gusta el café de aeropuerto)"
        },
        {
          ocupacionKey: "default",
          text: `Nuestros sensores detectaron que tu ocupación (“${ocupacion}”) es tan única que ni nuestro algoritmo la entiende. Así que aquí va un clásico atemporal:<br><br>
                 <strong>“La Gran Búsqueda del Objeto Perdido (que nunca existió)”</strong><br>
                 Busca en tu casa algo que “seguro dejaste aquí”. Un cargador, un calcetín, tu motivación… Da vueltas durante 10 minutos. Cuando te rindas, siéntate y di en voz alta: <em>“Lo encontré: mi dignidad. Estaba bajo el sofá, junto a mis sueños.”</em>`,
          time: "10-15 minutos (el tiempo promedio de atención humana en 2025)",
          effort: "Mínimo (como tu entusiasmo en lunes por la mañana)"
        }
      ];

      // 🔍 Buscar idea por ocupación (case-insensitive)
      let idea = ideas.find(i => ocupacion.toLowerCase().includes(i.ocupacionKey)) || ideas.find(i => i.ocupacionKey === "default");

      // 🎯 Mostrar resultado
      document.getElementById('resultName').innerText = nombre;
      document.getElementById('resultText').innerHTML = idea.text;
      document.getElementById('resultTime').innerText = idea.time;
      document.getElementById('resultEffort').innerText = idea.effort;

      document.getElementById('formSection').style.display = 'none';
      document.getElementById('result').style.display = 'block';

      // Scroll suave al resultado
      document.getElementById('result').scrollIntoView({ behavior: 'smooth' });
    });

    // 🔄 Generar nueva idea (elige una aleatoria)
    document.getElementById('newIdeaBtn').addEventListener('click', function() {
      const nombre = document.getElementById('resultName').innerText;
      const ideas = [
        `¡Otra dosis, ${nombre}! <strong>“Reto del Espejo Sarcástico”</strong>: párate frente al espejo y dite 3 cosas que odias de ti… luego ríete. Si no puedes, felicidades: acabas de descubrir tu nuevo stand-up material.`,
        `Para ti, ${nombre}: <strong>“Simulador de Reunión Familiar”</strong>. Siéntate solo en la mesa. Haz preguntas incómodas. Respóndete con evasivas. Tómate un trago después de cada respuesta. Nivel de realismo: 100%.`,
        `${nombre}, tu nueva misión: <strong>“Traductor de Memes Antiguos”</strong>. Elige un meme de 2012. Explícaselo a una persona imaginaria nacida en 2020. Si te ríes solo, ¡éxito! Si lloras, también. Ambos son válidos.`
      ];
      document.getElementById('resultText').innerHTML = ideas[Math.floor(Math.random() * ideas.length)];
    });

    // 💬 Chat sarcástico
    document.getElementById('openChat').addEventListener('click', function() {
      document.getElementById('chatModal').style.display = 'block';
    });

    document.getElementById('closeChat').addEventListener('click', function() {
      document.getElementById('chatModal').style.display = 'none';
    });

    document.getElementById('sendBtn').addEventListener('click', sendMessage);
    document.getElementById('userInput').addEventListener('keypress', function(e) {
      if (e.key === 'Enter') sendMessage();
    });

    function sendMessage() {
      const input = document.getElementById('userInput');
      const message = input.value.trim();
      if (!message) return;

      // Mostrar mensaje del usuario
      const messagesDiv = document.getElementById('chatMessages');
      const userMsg = document.createElement('div');
      userMsg.className = 'message user-message';
      userMsg.textContent = message;
      messagesDiv.appendChild(userMsg);

      // Respuesta sarcástica de la IA
      const responses = [
        "¡Felicidades! Has alcanzado el nivel “Humano Promedio”. Recomendación: mira el techo y pregúntate por qué pagaste por Netflix.",
        "Claro. Igual que creo en los unicornios, los políticos honestos y el WiFi gratis en el infierno. Todos existen… en tu imaginación.",
        "¿Por qué existes? Buena pregunta. Nuestro departamento filosófico está de huelga. Mientras tanto, prueba con chocolate y una serie mala. Suele funcionar.",
        "¿Recomendarte un auto? Uno que no compres. Pero si insistes: un DeLorean. No por velocidad… por el valor nostálgico de tus sueños rotos.",
        "¿Amor? Sí, claro. Igual que el WiFi en el metro: todos dicen que lo tienen, pero cuando lo necesitas… desaparece mágicamente.",
        "¿Religión? Una app con demasiadas actualizaciones, pocos parches de seguridad y bugs existenciales. ¿Quieres que te recomiende una versión beta?",
        "¿Matemáticas? La única relación donde x siempre te abandona, y nunca te entiende, y z aparece sin invitación. ¿Suena familiar?"
      ];

      setTimeout(() => {
        const aiMsg = document.createElement('div');
        aiMsg.className = 'message ai-message';
        aiMsg.textContent = responses[Math.floor(Math.random() * responses.length)];
        messagesDiv.appendChild(aiMsg);
        messagesDiv.scrollTop = messagesDiv.scrollHeight; // Scroll al final
      }, 600);

      input.value = '';
      messagesDiv.scrollTop = messagesDiv.scrollHeight;
    }
  </script>
</body>
</html>
