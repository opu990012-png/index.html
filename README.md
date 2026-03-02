<!DOCTYPE html>
<html lang="en">
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday My Love ❤️</title>

<style>
body{
margin:0;
font-family: 'Segoe UI', sans-serif;
background:#ffe6eb;
overflow:hidden;
color:#ff4d6d;
}

.page{
display:none;
height:100vh;
justify-content:center;
align-items:center;
flex-direction:row;
flex-wrap:wrap;
position:relative;
}

.active{
display:flex;
}

/* LEFT SIDE */
.left{
flex:1;
text-align:center;
}

.left h1{
font-size:45px;
color:#ff4d6d;
text-shadow:2px 2px 8px white;
}

.subtitle{
color:#555;
font-size:18px;
margin-bottom:20px;
}

button{
padding:10px 20px;
border:none;
border-radius:25px;
background:#ff4d6d;
color:white;
cursor:pointer;
margin:10px;
box-shadow:0 4px 10px rgba(0,0,0,0.2);
}

/* RIGHT SIDE IMAGE */
.right{
flex:1;
text-align:center;
position:relative;
}

.circle-img{
width:260px;
height:260px;
border-radius:50%;
object-fit:cover;
border:8px solid #ff4d6d;
box-shadow:0 0 30px #ff4d6d;
}

/* Balloon */
.balloon{
position:absolute;
font-size:35px;
animation:float 3s infinite ease-in-out;
}

@keyframes float{
0%{transform:translateY(0);}
50%{transform:translateY(-20px);}
100%{transform:translateY(0);}
}

/* Modal */
.modal{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.6);
display:none;
justify-content:center;
align-items:center;
}

.modal-content{
background:white;
padding:25px;
width:90%;
max-width:400px;
border-radius:15px;
text-align:center;
animation:fadeIn 1s;
}

@keyframes fadeIn{
from{opacity:0;}
to{opacity:1;}
}

#wishText{
min-height:80px;
color:#333;
}

/* Page 2 */
.page2{
flex-direction:column;
}

#question span{
font-size:40px;
font-weight:bold;
margin:5px;
opacity:0;
transition:1s;
}

#loveMsg{
display:none;
font-size:45px;
color:#ff4d6d;
animation:pop 1s infinite alternate;
}

@keyframes pop{
from{transform:scale(1);}
to{transform:scale(1.2);}
}

/* Mystery */
.box{
width:130px;
height:130px;
background:#ff4d6d;
color:white;
display:flex;
justify-content:center;
align-items:center;
border-radius:20px;
margin:10px;
cursor:pointer;
font-weight:bold;
}

.memory-img{
width:120px;
margin:10px;
border-radius:15px;
}

#giftImage{
display:none;
width:200px;
border-radius:20px;
margin-top:20px;
}
</style>
</head>
<body>

<!-- PAGE 1 -->
<div class="page active" id="page1">

<div class="left">
<h1>🎉 Happy Birthday My Love</h1>
<div class="subtitle">You are the most special person in my life 💕</div>
<button onclick="openModal()">Click for Surprise 💌</button>
</div>

<div class="right">
<img src="gf.jpg" class="circle-img">
<div class="balloon" style="top:10%;left:10%;">🎈</div>
<div class="balloon" style="top:20%;right:10%;">🎈</div>
<div class="balloon" style="bottom:10%;left:20%;">❤️</div>
</div>

</div>

<!-- MODAL -->
<div class="modal" id="modal">
<div class="modal-content">
<h3>To My Love ❤️</h3>
<div id="wishText"></div>
<br>
<button onclick="goPage2()">Next</button>
</div>
</div>

<!-- PAGE 2 -->
<div class="page page2" id="page2">
<div id="question"></div>
<div>
<button onclick="showLove()">Yes</button>
<button id="noBtn" onmouseover="moveNo()">No</button>
</div>
<div id="loveMsg">I LOVE YOU ❤️🎈</div>
<button id="nextAfterLove" style="display:none;" onclick="goPage3()">Next</button>
</div>

<!-- PAGE 3 -->
<div class="page page2" id="page3">
<h2>Select One 💖</h2>

<div style="display:flex;">
<div class="box" id="giftBox" onclick="moveGift()">Gift</div>
<div class="box" onclick="showMemories()">Our Memories</div>
</div>

<div id="memories" style="display:none;">
<img src="memory1.jpg" class="memory-img">
<img src="memory2.jpg" class="memory-img">
<img src="memory3.jpg" class="memory-img">
<img src="memory4.jpg" class="memory-img">
<br>
<button onclick="showFinalGift()">Gift</button>
</div>

<img src="myphoto.jpg" id="giftImage">
</div>

<script>

/* TYPEWRITER */
var text=`প্রিয় জান,

শুভ জন্মদিন আমার ভালোবাসা। 🎂💖
আজকের এই বিশেষ দিনে আমি শুধু একটা কথাই বলতে চাই — তুমি আমার জীবনের সবচেয়ে সুন্দর প্রাপ্তি। তিন বছরেরও বেশি সময় ধরে আমরা একসাথে আছি। এই সময়টায় রাগ ছিল, অভিমান ছিল, ভুল বোঝাবুঝি ছিল… কিন্তু সব কিছুর মাঝেও আমাদের ভালোবাসাটা কখনো কমে যায়নি। বরং আরও গভীর হয়েছে।

আমি জানি, এতদিনে তোমাকে ঠিকভাবে বড় কোনো গিফট দিতে পারিনি। তোমার প্রাপ্যটা সবসময় দিতে পারিনি। কিন্তু বিশ্বাস করো, আমার মন থেকে তোমার জন্য ভালোবাসা আর সম্মান কখনো কম ছিল না। আমার সামর্থ্য যতটুকু, তার চেয়েও বেশি ভালোবাসা আমি তোমাকে দিতে চাই।

আমাদের সম্পর্কটা শুধু আজকের না — এটা আমাদের ভবিষ্যতেরও। আমি চাই আমরা একসাথে পূর্ণতা পাই, একসাথে স্বপ্ন দেখি, একসাথে সব রাগ-অভিমান পেরিয়ে জীবনের প্রতিটা মুহূর্ত কাটাই।

তুমি আমার শান্তি, তুমি আমার হাসি, তুমি আমার ভরসা। তোমার হাতটা যেন কোনোদিন না ছুটে যায়।

আল্লাহর কাছে শুধু এই দোয়া করি — তোমার জীবন সুখে, স্বাস্থ্যে আর সফলতায় ভরে উঠুক। আর সেই সুখের প্রতিটা মুহূর্তে যেন আমি তোমার পাশে থাকতে পারি।

শুভ জন্মদিন আমার জান।
অনেক অনেক ভালোবাসা রইলো তোমার জন্য। ❤️

তোমার জামাই 💕`;
var i=0;

function openModal(){
document.getElementById("modal").style.display="flex";
typeWriter();
}

function typeWriter(){
if(i<text.length){
document.getElementById("wishText").innerHTML+=text.charAt(i);
i++;
setTimeout(typeWriter,50);
}
}

function goPage2(){
document.getElementById("modal").style.display="none";
document.getElementById("page1").classList.remove("active");
document.getElementById("page2").classList.add("active");
animateQuestion();
}

/* LETTER ANIMATION */
function animateQuestion(){
let text="DO YOU LOVE ME";
let container=document.getElementById("question");
container.innerHTML="";
for(let i=0;i<text.length;i++){
let span=document.createElement("span");
span.innerText=text[i];
container.appendChild(span);
setTimeout(()=>{span.style.opacity=1;},i*200);
}
}

/* NO MOVE */
function moveNo(){
let btn=document.getElementById("noBtn");
btn.style.position="absolute";
btn.style.top=Math.random()*80+"%";
btn.style.left=Math.random()*80+"%";
}

function showLove(){
document.getElementById("loveMsg").style.display="block";
document.getElementById("nextAfterLove").style.display="inline-block";
}

function goPage3(){
document.getElementById("page2").classList.remove("active");
document.getElementById("page3").classList.add("active");
}

function moveGift(){
let box=document.getElementById("giftBox");
box.style.position="absolute";
box.style.top=Math.random()*80+"%";
box.style.left=Math.random()*80+"%";
}

function showMemories(){
document.getElementById("memories").style.display="block";
}

function showFinalGift(){
document.getElementById("giftImage").style.display="block";
}

</script>

</body>
</html>
