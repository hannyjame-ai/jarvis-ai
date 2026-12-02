
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>J.A.R.V.I.S.</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#020912;color:#55dcff;
 font-family:Arial,sans-serif;min-height:100vh;
 text-align:center;overflow-x:hidden;
}
header{padding:24px 12px}
h1{font-size:35px;letter-spacing:8px;margin:10px}
.sub{font-size:11px;letter-spacing:4px;color:#8bbbc9}
.panel{margin:15px auto;max-width:550px;padding:15px}
.reactor{
 width:190px;height:190px;border:3px solid #27cfff;
 border-radius:50%;margin:35px auto;
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 20px #00bfff,inset 0 0 25px #00bfff;
 animation:pulse 2s infinite;
}
.core{
 width:90px;height:90px;border:3px solid #8deaff;
 transform:rotate(45deg);
 box-shadow:0 0 25px #00d9ff;
 background:radial-gradient(#b7f8ff,#087caa,#001827);
}
@keyframes pulse{
 50%{box-shadow:0 0 40px #00d9ff,inset 0 0 35px #00d9ff}
}
.status{color:#68ffbc;font-size:13px}
button{
 background:#06344a;color:#7eeaff;
 border:1px solid #26cfff;border-radius:9px;
 padding:13px 20px;margin:6px;font-size:14px;
}
button:active{background:#087ca5}
input{
 width:65%;padding:14px;background:#061725;
 color:white;border:1px solid #26cfff;border-radius:8px;
}
#chat{
 height:220px;overflow:auto;text-align:left;
 border:1px solid #15516a;padding:12px;
 border-radius:10px;background:#04111d;
}
.msg{padding:9px;margin:7px 0;border-radius:7px;
 background:#0b2639;color:#c5efff;overflow-wrap:anywhere}
footer{font-size:11px;color:#477e91;padding:25px}
</style>
</head>
<body>
<header>
 <h1>J.A.R.V.I.S.</h1>
 <div class="sub">PERSONAL AI ASSISTANT</div>
</header>
<div class="panel">
 <div class="status" id="status">● SYSTEM ONLINE</div>
 <div class="reactor"><div class="core"></div></div>
 <h3>GOOD DAY, SIR.</h3>
 <p id="reply">JARVIS system initialized. Awaiting your command.</p>
 <button onclick="listen()">🎙 SPEAK TO JARVIS</button>
 <button onclick="speak('At your service, sir.')">🔊 TEST VOICE</button>
 <h3>CONVERSATION</h3>
 <div id="chat"></div>
 <br>
 <input id="message" placeholder="Type your command..."
 onkeydown="if(event.key==='Enter')send()">
 <button onclick="send()">SEND</button>
</div>
<footer>J.A.R.V.I.S. SYSTEM · MOBILE INTERFACE</footer>
<script>
const chat=document.getElementById('chat');
function add(who,msg){
 const d=document.createElement('div');
 d.className='msg';
 d.textContent=who+': '+msg;
 chat.appendChild(d);
 chat.scrollTop=chat.scrollHeight;
}
function speak(text){
 document.getElementById('reply').textContent=text;
 if('speechSynthesis' in window){
  speechSynthesis.cancel();
  const u=new SpeechSynthesisUtterance(text);
  u.lang='en-US';u.rate=0.95;
  speechSynthesis.speak(u);
 }
}
function send(){
 const input=document.getElementById('message');
 const msg=input.value.trim();
 if(!msg)return;
 input.value='';
 add('YOU',msg);
 let answer='I am online, sir. My AI brain is not connected yet.';
 const m=msg.toLowerCase();
 if(m.includes('hello')||m.includes('hi'))
  answer='Hello sir. JARVIS is at your service.';
 else if(m.includes('your name'))
  answer='I am JARVIS, your personal assistant.';
 else if(m.includes('time'))
  answer='The current time is '+new Date().toLocaleTimeString()+'.';
 else if(m.includes('date'))
  answer='Today is '+new Date().toDateString()+'.';
 else if(m.includes('who are you'))
  answer='I am your personal JARVIS assistant.';
 add('JARVIS',answer);
 speak(answer);
}
function listen(){
 const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
 if(!SR){
  speak('Speech recognition is not supported in this browser.');
  return;
 }
 const rec=new SR();
 rec.lang='en-US';
 rec.onstart=()=>document.getElementById('status').textContent='● LISTENING...';
 rec.onresult=e=>{
  document.getElementById('message').value=e.results[0][0].transcript;
  send();
 };
 rec.onerror=()=>document.getElementById('status').textContent='● MICROPHONE ERROR';
 rec.onend=()=>document.getElementById('status').textContent='● SYSTEM ONLINE';
 rec.start();
}
</script>
</body>
</html>

