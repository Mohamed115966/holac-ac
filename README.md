# holac-ac
Website HOLAC AC
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HOLAC AC</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap" rel="stylesheet">
<style>
html { scroll-behavior: smooth; }
body {margin:0; font-family:'Poppins',sans-serif; background:linear-gradient(135deg,#e0f7fa,#b2ebf2); color:#003049;}
header {position:relative; background:linear-gradient(to right,#004e92,#000428); height:400px; color:white; display:flex; justify-content:center; align-items:center; text-align:center;}
header h1 {font-size:50px; background:linear-gradient(to right,#FFD700,#FF8C00); -webkit-background-clip:text; -webkit-text-fill-color:transparent; margin:0;}
header p {font-size:20px;color:#e0f7fa;margin-top:15px;}
nav {background-color:#0077b6;box-shadow:0 4px 10px rgba(0,0,0,0.2);}
nav ul {list-style:none;margin:0;padding:0;display:flex;justify-content:center;flex-wrap:wrap;}
nav ul li {margin:0 15px;}
nav ul li a {text-decoration:none;color:white;font-weight:600;padding:15px 0;display:inline-block;transition:all 0.3s ease;}
nav ul li a:hover{color:#FFD700;}
.message {max-width:1000px;margin:40px auto; background:linear-gradient(to bottom,#ffffff,#e0f7fa); padding:40px; border-radius:15px; box-shadow:0 8px 25px rgba(0,0,0,0.15); line-height:1.8; font-size:18px; color:#003049;}
.message h3 {font-size:28px; font-weight:700; color:#0077b6; margin-bottom:20px;}
.message p {font-size:18px;color:#003049;margin-bottom:15px;}
.players-grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:20px;margin:40px auto;}
.player-card {background:linear-gradient(135deg,#caf0f8,#ade8f4); border-radius:15px; padding:20px 10px; text-align:center; box-shadow:0 4px 15px rgba(0,0,0,0.2);}
.player-card img {width:100px;height:100px;border-radius:50%;margin-bottom:10px; object-fit:cover; border:3px solid #0077b6;}
.player-card h4 {margin:5px 0; font-size:18px;color:#0077b6;font-weight:700;}
.player-card p {margin:3px 0;font-size:14px;color:#003049;}
.score-card {background:linear-gradient(to right,#caf0f8,#ade8f4);padding:20px;border-radius:15px;margin:20px 0;box-shadow:0 4px 15px rgba(0,0,0,0.2);}
.score-card h3 {margin-top:0;color:#0077b6;font-size:22px;}
#contactMessage form {display:flex;flex-direction:column; gap:18px;}
#contactMessage input,#contactMessage textarea {padding:15px;font-size:16px;border:2px solid #0077b6;border-radius:10px;}
#contactMessage button {padding:15px;font-size:18px;border:none;border-radius:10px;background:linear-gradient(45deg,#0077b6,#00b4d8);color:white;font-weight:700;cursor:pointer;}
#contactMessage button:hover {background:linear-gradient(45deg,#005f86,#0096c7);}
@media(max-width:768px){nav ul{flex-direction:column;}nav ul li{margin:10px 0;}}
</style>
</head>
<body>

<header>
    <div>
        <h1>⚽️ HOLAC AC</h1>
        <p>Kooxda ciyaaraha ee dhalinta Soomaaliyeed, halkaas oo hibo iyo xirfad la isku kobciyo.</p>
    </div>
</header>

<nav>
    <ul>
        <li><a href="#homeMessage">Home</a></li>
        <li><a href="#aboutMessage">About</a></li>
        <li><a href="#playersMessage">Players</a></li>
        <li><a href="#contactMessage">Contact</a></li>
        <li><a href="#scoresMessage">Scores</a></li>
    </ul>
</nav>

<!-- Home -->
<div id="homeMessage" class="message">
    <h3>Ku soo dhawow HOLAC AC!</h3>
    <p><strong>HOLAC AC</strong> waa kooxda ciyaaraha ee dhalinta Soomaaliyeed, halkaas oo <em>hibo iyo xirfad</em> la isku kobciyo.</p>
    <p>Waxaad ka heli doontaa wararkii ugu dambeeyay, ciyaartoyda ugu fiican, iyo natiijooyinka xiisaha leh ee tartamada gudaha iyo caalamiga.</p>
</div>

<!-- About -->
<div id="aboutMessage" class="message">
    <h3>Ku saabsan HOLAC Academic</h3>
    <p>HOLAC Academic waxaa la aasaasay 2015 si loo dhiirrigeliyo ciyaaraha iyo horumarinta dhalinta Soomaaliyeed.</p>
    <p>Ujeedadeenu waa in dhalinyarada Soomaaliyeed ay helaan fursad ay ku horumariyaan xirfadahooda, isla markaana ay ka qeyb qaataan tartamada gudaha iyo caalamiga.</p>
</div>

<!-- Players -->
<div id="playersMessage" class="message">
    <h3 style="text-align:center; margin-bottom:30px;">Ciyaartoyda HOLAC AC</h3>
    <div class="players-grid">
        <div class="player-card">
            <img src="https://via.placeholder.com/100" alt="Ismacil">
            <h4>Ismacil</h4><p>Position: Forward</p><p>Goals: 12</p>
        </div>
        <div class="player-card">
            <img src="https://via.placeholder.com/100" alt="Cabdimalik">
            <h4>Cabdimalik</h4><p>Position: Midfielder</p><p>Goals: 7</p>
        </div>
        <div class="player-card">
            <img src="https://via.placeholder.com/100" alt="Niic">
            <h4>Niic</h4><p>Position: Forward</p><p>Goals: 10</p>
        </div>
        <div class="player-card">
            <img src="https://via.placeholder.com/100" alt="Kabalax">
            <h4>Kabalax</h4><p>Position: Forward</p><p>Goals: 9</p>
        </div>
        <div class="player-card">
            <img src="https://via.placeholder.com/100" alt="Sadaam">
            <h4>Sadaam</h4><p>Position: Midfielder</p><p>Goals: 6</p>
        </div>
        <!-- Ku dar ciyaartoyda kale sida hore (dhamaan 17 ciyaartoy) -->
    </div>
</div>

<!-- Scores -->
<div id="scoresMessage" class="message">
    <div class="score-card">
        <h3>Champions League</h3>
        <p>HOLAC AC waxay muujisay xirfad sare tartanka Champions League.</p>
    </div>
    <div class="score-card">
        <h3>Bundesliga</h3>
        <p>HOLAC AC waxay ka qeyb gashay 6 tartan Bundesliga oo xiiso leh.</p>
    </div>
</div>

<!-- Contact -->
<div id="contactMessage" class="message">
    <h3 style="text-align:center; margin-bottom:20px;">Contact Us</h3>
    <form>
        <input type="text" placeholder="Magacaaga" required>
        <input type="email" placeholder="Emailkaaga" required>
        <textarea placeholder="Fariintaada" rows="5" required></textarea>
        <button type="submit">Send Message</button>
    </form>
</div>

</body>
</html>
