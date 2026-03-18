# Bahirava-web-bug
Pakaya_ammata

<!doctype html>
<html lang="en">
 <head>
  <meta charset="UTF-8">
  <title>BAHIRAVA WEB BUG</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    /* --- RESET & CORE --- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      outline: none; 
      -webkit-tap-highlight-color: transparent;
    }

    /* --- BODY & GOTHIC DARK BACKGROUND --- */
    body {
      background-color: #050000;
      color: white;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden; 
      position: relative;
    }

    /* Red Mist/Smoke Effect */
    body::before {
      content: "";
      position: absolute;
      top: 0; left: 0; width: 100%; height: 100%;
      background: radial-gradient(circle at center, rgba(139, 0, 0, 0.2) 0%, transparent 80%);
      animation: pulseGlow 8s ease-in-out infinite;
      z-index: -1;
    }

    @keyframes pulseGlow {
      0%, 100% { opacity: 0.5; transform: scale(1); }
      50% { opacity: 1; transform: scale(1.2); }
    }

    /* --- BAHIRAVA CARD --- */
    .login-container {
      background: rgba(15, 0, 0, 0.85);
      padding: 40px 25px;
      border-radius: 25px;
      width: 90%;
      max-width: 380px;
      text-align: center;
      backdrop-filter: blur(25px);
      -webkit-backdrop-filter: blur(25px);
      border: 1px solid rgba(255, 215, 0, 0.35);
      box-shadow: 0 0 40px rgba(139, 0, 0, 0.5);
      display: flex;
      flex-direction: column;
      align-items: center;
      animation: floatCard 5s ease-in-out infinite;
      position: relative;
      z-index: 10;
    }

    @keyframes floatCard {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-12px); }
    }

    /* --- LOGO ANIMATION (Gold & Red) --- */
    .logo-container-outer {
      position: relative;
      width: 120px;
      height: 120px;
      margin-bottom: 20px;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .logo-ring {
      position: absolute;
      width: 100%;
      height: 100%;
      border-radius: 50%;
      border: 3px solid transparent;
      border-top-color: #ffd700;
      border-bottom-color: #ff0000;
      animation: spinRing 3s linear infinite;
      filter: drop-shadow(0 0 10px #ff0000);
    }

    .logo-wrapper {
      width: 100px;
      height: 100px;
      border-radius: 50%;
      background: #000;
      overflow: hidden;
      border: 2px solid #ffd700;
      position: relative;
      z-index: 2;
    }

    .logo-wrapper img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    @keyframes spinRing {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }

    /* --- TEXT STYLING --- */
    .app-title {
      font-size: 24px;
      font-weight: 900;
      letter-spacing: 4px;
      margin-bottom: 5px;
      text-transform: uppercase;
      color: #ffd700;
      text-shadow: 0 0 15px rgba(255, 0, 0, 0.9);
    }

    .app-subtitle {
      font-size: 10px;
      color: #ff4d4d;
      letter-spacing: 3px;
      margin-bottom: 35px;
      text-transform: uppercase;
      opacity: 0.9;
    }

    /* --- INPUT GROUPS --- */
    .input-group {
      position: relative;
      width: 100%;
      margin-bottom: 20px;
    }

    input {
      width: 100%;
      padding: 15px 15px 15px 45px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 215, 0, 0.2);
      border-radius: 12px;
      color: #fff;
      font-size: 15px;
      transition: all 0.3s ease;
    }

    input:focus {
      border-color: #ffd700;
      box-shadow: 0 0 15px rgba(255, 215, 0, 0.2);
      background: rgba(255, 255, 255, 0.1);
    }

    .input-icon {
      position: absolute;
      left: 15px;
      top: 50%;
      transform: translateY(-50%);
      color: #ffd700;
      width: 18px;
    }
    /* --- BUTTON --- */
    button {
      width: 100%;
      padding: 16px;
      border: none;
      border-radius: 12px;
      background: linear-gradient(45deg, #8b0000, #ff0000, #ffd700, #8b0000);
      background-size: 300% 300%;
      animation: gradientMove 4s infinite;
      color: #000;
      font-weight: 800;
      letter-spacing: 2px;
      cursor: pointer;
      box-shadow: 0 5px 20px rgba(139, 0, 0, 0.5);
      transition: transform 0.2s;
    }

    @keyframes gradientMove {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    button:active {
      transform: scale(0.96);
    }

    /* --- FOOTER --- */
    .footer-info {
      margin-top: 30px;
      display: flex;
      justify-content: space-between;
      width: 100%;
      font-size: 9px;
      color: #666;
      font-family: monospace;
      letter-spacing: 1px;
    }

    /* --- CODE AREA --- */
    .generated-code {
      font-size: 30px;
      font-weight: 900;
      color: #ffd700;
      text-shadow: 0 0 20px #ff0000;
      margin: 10px 0;
      letter-spacing: 8px;
      display: none;
    }

  </style>
 </head>
 <body>
  <div class="login-container">
   <div class="logo-container-outer">
    <div class="logo-ring"></div>
    <div class="logo-wrapper">
     <img src="https://files.catbox.moe/nc03bc.jpg" alt="Bahirava Logo">
    </div>
   </div>
   <div class="app-title">BAHIRAVA WEB BUG</div>
   <div class="app-subtitle">SYSTEM INITIALIZATION...</div>
   
   <div class="input-group">
    <svg class="input-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
     <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path>
    </svg>
    <input id="whatsappNumber" type="tel" placeholder="Enter Number (Ex: 94...)" autocomplete="off">
   </div>

   <div id="apiCodeText" class="generated-code">----</div>

   <button id="connectBtn">CONNECT NOW</button>

   <div class="footer-info">
    <span>© 2026 BAHIRAVA</span> <span>ENCRYPTED ACCESS</span>
   </div>
  </div>

  <script>
    // Button Click Logic
    document.getElementById('connectBtn').onclick = function() {
        const num = document.getElementById('whatsappNumber').value;
        if(num) {
            this.innerText = "INITIALIZING...";
            this.disabled = true;
            // මෙහිදී ඔබගේ API එකට සම්බන්ධ වන Logic එක එක් කළ හැක.
        } else {
            alert("Please enter a WhatsApp number!");
        }
    };
  </script>
 </body>
</html>
