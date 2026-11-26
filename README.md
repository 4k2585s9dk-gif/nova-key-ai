# nova-key-ai
NOVA KEY AI 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>NOVA KEY AI</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;padding:20px;
 background:#10111b;color:white;
 font-family:Arial,sans-serif;
}
.app{max-width:480px;margin:auto}
header{text-align:center;padding:25px}
.logo{font-size:32px;color:#a78bfa;font-weight:bold}
.panel{
 background:#202235;padding:18px;
 border-radius:18px;margin:15px 0;
}
textarea,select,button{
 width:100%;padding:14px;
 border:0;border-radius:12px;
 margin:7px 0;font-size:16px;
}
textarea,select{background:#30334b;color:white}
button{background:#8059ef;color:white;font-weight:bold}
.keys{
 display:grid;
 grid-template-columns:repeat(10,1fr);
 gap:5px;margin-top:15px;
}
.key{
 background:#343750;padding:12px 2px;
 border-radius:7px;text-align:center;
 font-size:13px;
}
</style>
</head>
<body>
<div class="app">
<header>
<div class="logo">✦ NOVA KEY AI</div>
<p>Your Language. Your Keyboard.</p>
</header>

<div class="panel">
<h3>🌍 Select Language</h3>
<select id="lang">
<option>English</option>
<option>Sinhala</option>
<option>Korean</option>
<option>Japanese</option>
<option>Tamil</option>
</select>

<h3>⌨️ Type Here</h3>
<textarea id="msg" placeholder="Type your message..."></textarea>

<button onclick="voice()">🎤 Voice Typing</button>
<button onclick="translateText()">🌐 Translate</button>

<h3>Translation</h3>
<div id="result">Your translation appears here.</div>
</div>

<div class="panel">
<h3>🎨 My Theme</h3>
<input type="color" id="color" value="#8059ef">
<button onclick="theme()">Apply Theme</button>
</div>

<div class="panel">
<h3>⌨️ Keyboard</h3>
<div class="keys" id="keyboard"></div>
</div>
</div>

<script>
"QWERTYUIOPASDFGHJKLZXCVBNM".split("").forEach(k=>{
 let b=document.createElement("div");
 b.className="key";
 b.textContent=k;
 b.onclick=()=>{
 document.getElementById("msg").value+=k.toLowerCase();
 };
 document.getElementById("keyboard").appendChild(b);
});

function theme(){
 document.querySelectorAll("button").forEach(b=>{
 b.style.background=document.getElementById("color").value;
 });
}

function voice(){
 const S=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!S){alert("Voice typing unavailable in this browser");return}
 let r=new S();
 r.lang="si-LK";
 r.onresult=e=>{
 document.getElementById("msg").value+=e.results[0][0].transcript;
 };
 r.start();
}

function translateText(){
 alert("AI Translation API connection will be added in the next step.");
}
</script>
</body>
</html>
