<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Black Hole Challenge</title>

<style>
*{
    box-sizing:border-box;
}

body{
    margin:0;
    font-family:Arial, sans-serif;
    color:white;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:
    radial-gradient(circle at top, #243b55 0%, #141e30 40%, #000000 100%);
}

.container{
    width:90%;
    max-width:800px;
    background:rgba(0,0,0,0.75);
    padding:30px;
    border-radius:20px;
    box-shadow:0 0 25px rgba(255,255,255,0.2);
}

h1{
    text-align:center;
    margin-top:0;
    color:#ffd700;
}

#progressContainer{
    width:100%;
    height:20px;
    background:#333;
    border-radius:10px;
    overflow:hidden;
    margin-bottom:20px;
}

#progressBar{
    height:100%;
    width:0%;
    background:linear-gradient(to right,#00d4ff,#00ff88);
    transition:0.4s;
}

#question{
    font-size:1.5em;
    margin-bottom:20px;
}

.answer{
    width:100%;
    margin:10px 0;
    padding:15px;
    border:none;
    border-radius:12px;
    font-size:1.1em;
    cursor:pointer;
    background:#1f4e79;
    color:white;
    transition:0.2s;
}

.answer:hover{
    transform:scale(1.02);
    background:#2f6da7;
}

.correct{
    background:#28a745 !important;
}

.incorrect{
    background:#dc3545 !important;
}

#feedback{
    text-align:center;
    font-size:1.3em;
    margin-top:20px;
    min-height:40px;
}

#fact{
    margin-top:10px;
    text-align:center;
    color:#ffd700;
    min-height:50px;
}

#score{
    text-align:right;
    margin-bottom:10px;
    font-size:1.1em;
}

#nextBtn{
    display:none;
    width:100%;
    padding:15px;
    margin-top:20px;
    border:none;
    border-radius:12px;
    background:#ff9800;
    color:white;
    font-size:1.1em;
    cursor:pointer;
}

#nextBtn:hover{
    background:#ffac33;
}

.result{
    text-align:center;
}

.rank{
    font-size:2em;
    color:#ffd700;
}
</style>
</head>

<body>

<div class="container">

<h1>🌌 Black Hole Challenge 🌌</h1>

<div id="score">Score: 0 ⭐</div>

<div id="progressContainer">
<div id="progressBar"></div>
</div>

<div id="quizArea">
<h2 id="question"></h2>
<div id="answers"></div>
<div id="feedback"></div>
<div id="fact"></div>
<button id="nextBtn">Next Question ➜</button>
</div>

</div>

<script>

const quiz = [

{
question:"What is the edge of a black hole called?",
answers:["Singularity","Event Horizon","Accretion Disc"],
correct:1,
fact:"The Event Horizon is the point beyond which nothing can escape."
},

{
question:"What is the centre of a black hole called?",
answers:["Event Horizon","Singularity","Photon Sphere"],
correct:1,
fact:"The Singularity is where gravity becomes incredibly strong."
},

{
question:"Which of these is a type of black hole?",
answers:["Supermassive","Supernova","Nebula"],
correct:0,
fact:"Supermassive black holes can contain millions or billions of Suns."
},

{
question:"What kind of radiation causes a black hole to get smaller?",
answers:["Extra Radiation","Dark Radiation","Hawking Radiation"],
correct:2,
fact:"Hawking Radiation was proposed by physicist Stephen Hawking."
},

{
question:"Where would you find Sagittarius A*?",
answers:["Tesco","The centre of the Milky Way Galaxy","The edge of the Andromeda Galaxy"],
correct:1,
fact:"Sagittarius A* is the supermassive black hole at the centre of our galaxy."
}

];

let current = 0;
let score = 0;

const questionEl = document.getElementById("question");
const answersEl = document.getElementById("answers");
const feedbackEl = document.getElementById("feedback");
const factEl = document.getElementById("fact");
const scoreEl = document.getElementById("score");
const nextBtn = document.getElementById("nextBtn");
const progressBar = document.getElementById("progressBar");

function loadQuestion(){

feedbackEl.innerHTML="";
factEl.innerHTML="";
nextBtn.style.display="none";

const q = quiz[current];

questionEl.innerHTML =
`Question ${current+1} of ${quiz.length}<br><br>${q.question}`;

answersEl.innerHTML="";

q.answers.forEach((answer,index)=>{

const btn=document.createElement("button");
btn.className="answer";
btn.innerText=answer;

btn.onclick=()=>selectAnswer(index,btn);

answersEl.appendChild(btn);

});

updateProgress();

}

function selectAnswer(selected,button){

const q=quiz[current];
const buttons=document.querySelectorAll(".answer");

buttons.forEach(btn=>btn.disabled=true);

if(selected===q.correct){

button.classList.add("correct");
feedbackEl.innerHTML="✅ Correct!";
score++;

}
else{

button.classList.add("incorrect");
buttons[q.correct].classList.add("correct");
feedbackEl.innerHTML="❌ Not quite!";

}

factEl.innerHTML=q.fact;

scoreEl.innerHTML=`Score: ${score} ⭐`;

nextBtn.style.display="block";

}

function updateProgress(){

const percent=(current/quiz.length)*100;
progressBar.style.width=percent+"%";

}

nextBtn.addEventListener("click",()=>{

current++;

if(current<quiz.length){

loadQuestion();

}
else{

showResults();

}

});

function showResults(){

progressBar.style.width="100%";

let rank="Cadet 🚀";

if(score===5) rank="Black Hole Expert 🌌";
else if(score===4) rank="Space Scientist 🔭";
else if(score===3) rank="Space Explorer 🛰️";
else if(score===2) rank="Junior Astronomer ⭐";

document.getElementById("quizArea").innerHTML=`

<div class="result">

<h2>🎉 Mission Complete! 🎉</h2>

<h1>${score}/${quiz.length}</h1>

<div class="rank">${rank}</div>

<p>
${
score===5
? "Outstanding! You really know your black holes."
: "Great effort exploring the universe!"
}
</p>

<button id="nextBtn"
style="display:block"
onclick="location.reload()">
Play Again
</button>

</div>

`;

}

loadQuestion();

</script>

</body>
</html>
