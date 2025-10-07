<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CampusConnect - IIT Jodhpur</title>
  <link href="https://fonts.googleapis.com/css2?family=Mukta+Vaani:wght@400;600&display=swap" rel="stylesheet">
  <script src="https://kit.fontawesome.com/a2e0e6f55d.js" crossorigin="anonymous"></script>
  <style>
    body {
      font-family: 'Mukta Vaani', sans-serif;
      background: #f4f7fc;
      text-align: center;
      margin: 0;
      padding: 0;
    }

    header {
      background: #0056b3;
      color: white;
      padding: 15px 0;
      font-size: 1.5em;
      font-weight: 600;
    }

    .mic-btn {
      background: #ff9800;
      border: none;
      border-radius: 50%;
      width: 80px;
      height: 80px;
      margin: 20px auto;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      box-shadow: 0px 4px 8px rgba(0,0,0,0.2);
    }

    .mic-btn:hover {
      background: #e68900;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 20px;
      padding: 20px;
    }

    .icon-card {
      background: white;
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      transition: 0.3s;
      cursor: pointer;
    }

    .icon-card:hover {
      transform: scale(1.05);
      background: #e3f2fd;
    }

    .icon-card i {
      font-size: 2.5em;
      color: #0056b3;
    }

    .icon-label {
      font-size: 1.1em;
      margin-top: 10px;
    }

    footer {
      margin-top: 30px;
      padding: 10px;
      font-size: 0.9em;
      color: gray;
    }
  </style>
</head>
<body>

  <header>🎙 CampusConnect – IIT Jodhpur</header>

  <button class="mic-btn" id="micBtn">
    <i class="fas fa-microphone"></i>
  </button>
  <p><b>Speak or click below</b> – Hindi/English supported</p>

  <div class="grid">
    <div class="icon-card" onclick="speak('Today’s mess menu: Rajma Chawal and Roti')">
      <i class="fas fa-utensils"></i>
      <div class="icon-label">Mess Menu</div>
    </div>

    <div class="icon-card" onclick="speak('Maintenance request section khul gaya hai')">
      <i class="fas fa-tools"></i>
      <div class="icon-label">Maintenance</div>
    </div>

    <div class="icon-card" onclick="speak('Next campus bus 10 minutes mein niklegi')">
      <i class="fas fa-bus"></i>
      <div class="icon-label">Shuttle</div>
    </div>

    <div class="icon-card" onclick="speak('Medical Help: Call 108 or visit Health Centre')">
      <i class="fas fa-briefcase-medical"></i>
      <div class="icon-label">Health Help</div>
    </div>

    <div class="icon-card" onclick="speak('Lost and Found section open ho gaya hai')">
      <i class="fas fa-search"></i>
      <div class="icon-label">Lost & Found</div>
    </div>

    <div class="icon-card" onclick="speak('Upcoming event: Robotics Workshop at 5 PM')">
      <i class="fas fa-bullhorn"></i>
      <div class="icon-label">Events</div>
    </div>
  </div>

  <footer>Made for IIT Jodhpur Hackathon | Voice + Icon UI for Everyone</footer>

  <script>
    // Voice Output Function
    function speak(text) {
      const msg = new SpeechSynthesisUtterance(text);
      msg.lang = "hi-IN"; // Hindi voice
      window.speechSynthesis.speak(msg);
    }

    // Voice Input Function
    const micBtn = document.getElementById('micBtn');
    micBtn.addEventListener('click', () => {
      const recognition = new (window.SpeechRecognition || window.webkitSpeechRecognition)();
      recognition.lang = 'hi-IN';
      recognition.start();

      recognition.onresult = function(event) {
        const userSpeech = event.results[0][0].transcript.toLowerCase();
        console.log("You said:", userSpeech);
        handleVoiceCommand(userSpeech);
      };
    });

    function handleVoiceCommand(text) {
      if (text.includes("mess") || text.includes("menu")) {
        speak("Today’s mess menu: Rajma Chawal and Roti");
      } else if (text.includes("maintenance") || text.includes("problem")) {
        speak("Maintenance request section khul gaya hai");
      } else if (text.includes("bus") || text.includes("shuttle")) {
        speak("Next campus bus 10 minutes mein niklegi");
      } else if (text.includes("health") || text.includes("medical")) {
        speak("Health center 24 ghante khula hai");
      } else if (text.includes("lost") || text.includes("found")) {
        speak("Lost and Found section open ho gaya hai");
      } else if (text.includes("event") || text.includes("notice")) {
        speak("Next event: Robotics Workshop at 5 PM");
      } else {
        speak("Sorry, mujhe samajh nahi aaya. Please try again.");
      }
    }
  </script>
</body>
</html>
