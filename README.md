# Jarvis
Personal ai
jarvis html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#030914">
<title>JARVIS</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:radial-gradient(circle,#103c59,#020711 75%);color:#9cefff;font-family:Arial;text-align:center;min-height:100vh;padding:25px 16px}
h1{letter-spacing:7px;color:#55eaff}
#clock{font-size:25px;margin-top:30px}
.reactor{width:180px;height:180px;border:3px solid #35dfff;border-radius:50%;margin:55px auto;display:grid;place-items:center;box-shadow:0 0 35px #00cfff,inset 0 0 30px #00cfff;animation:pulse 3s infinite}
.reactor div{width:105px;height:105px;border:5px solid #8cf5ff;border-radius:50%;box-shadow:0 0 25px #00cfff}
@keyframes pulse{50%{box-shadow:0 0 55px #00cfff,inset 0 0 40px #00cfff}}
.panel{border:1px solid #168bb5;padding:18px;border-radius:12px;background:#041725;margin-top:20px}
input{width:68%;padding:13px;background:#020b14;border:1px solid #168bb5;color:white;border-radius:8px}
button{padding:13px;background:#07516b;color:white;border:1px solid #35dfff;border-radius:8px}
#answer{margin-top:15px;line-height:1.5}
</style>
</head>
<body>
<h1>J.A.R.V.I.S.</h1>
<div>STARK INDUSTRIES • SYSTEM ONLINE</div>
<div id="clock"></div>
<div class="reactor"><div></div></div>
<div class="panel">
<h3>COMMAND INTERFACE</h3>
<input id="cmd" placeholder="Type a command">
<button onclick="run()">SEND</button>
<button onclick="voice()">🎙</button>
<div id="answer">Good evening. How can I help you?</div>
</div>
<script>
function tick(){document.getElementById('clock').textContent=new Date().toLocaleTimeString('en-GB')}
setInterval(tick,1000);tick();
function run(){
let q=document.getElementById('cmd').value.toLowerCase(),a="I am ready. My AI system will be connected soon.";
if(q.includes("hello"))a="Hello, sir. How may I assist you?";
if(q.includes("time"))a="The time is "+new Date().toLocaleTimeString('en-GB');
if(q.includes("date"))a="Today is "+new Date().toLocaleDateString('en-GB');
document.getElementById('answer').textContent=a;
let u=new SpeechSynthesisUtterance(a);u.lang="en-GB";speechSynthesis.speak(u);
}
function voice(){
let R=window.SpeechRecognition||window.webkitSpeechRecognition;
if(!R){alert("Voice input is not supported in this browser.");return}
let r=new R();r.lang="en-GB";
r.onresult=e=>{document.getElementById('cmd').value=e.results[0][0].transcript;run()};
r.start();
}
</script>
</body>
</html>
