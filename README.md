<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>For Bakhtawar ❤️</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(135deg, #ff4d6d, #ff8fab);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    overflow: hidden;
}

.card {
    background: #fff;
    padding: 28px;
    border-radius: 20px;
    text-align: center;
    width: 90%;
    max-width: 360px;
    box-shadow: 0 15px 35px rgba(0,0,0,0.3);
}

h1 {
    color: #ff4d6d;
    font-size: 22px;
}

p {
    color: #444;
    font-size: 15px;
    line-height: 1.6;
}

.buttons {
    margin-top: 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
}

button {
    border: none;
    padding: 12px;
    border-radius: 25px;
    font-size: 14px;
    cursor: pointer;
    background: #ff4d6d;
    color: white;
}

button:hover {
    opacity: 0.9;
}

.heart {
    position: absolute;
    bottom: -20px;
    color: rgba(255,255,255,0.7);
    animation: float 6s linear infinite;
}

@keyframes float {
    0% { transform: translateY(0); opacity: 0; }
    10% { opacity: 1; }
    100% { transform: translateY(-110vh); opacity: 0; }
}
</style>
</head>

<body>

<div class="card" id="card">
    <h1>Hey Bakhtawar ❤️</h1>
    <p>
        I have a few fun questions for you 😏<br>
        Answer honestly…
    </p>

    <div class="buttons">
        <button onclick="nextStep()">Let’s start 😄</button>
    </div>
</div>

<script>
let step = 0;
const card = document.getElementById("card");

const steps = [
    {
        title: "Question 1 😏",
        text: "Who secretly loves getting extra attention?",
        buttons: ["Me 🙈", "Me, but I deny it 😌"]
    },
    {
        title: "Question 2 🔥",
        text: "Late night talks usually end with…",
        buttons: ["Sleepy smiles 😴", "Not sleeping at all 😏"]
    },
    {
        title: "Question 3 😌",
        text: "If I pull you a little closer, you’d…",
        buttons: ["Act surprised 🙈", "Smile and stay 😏"]
    },
    {
        title: "Question 4 😈",
        text: "What’s more dangerous?",
        buttons: ["Your innocent face 😇", "Your not-so-innocent thoughts 😏"]
    },
    {
        title: "Final Question ❤️",
        text: "Bakhtawar… will you be my Valentine? 💕",
        buttons: ["YES 😍", "NO 🙈"]
    }
];

function nextStep() {
    if (step >= steps.length) return;

    const current = steps[step];
    let buttonsHTML = "";

    current.buttons.forEach((btnText, index) => {
        if (current.title.includes("Final") && index === 1) {
            buttonsHTML += `<button onclick="moveNo(this)">${btnText}</button>`;
        } else if (current.title.includes("Final") && index === 0) {
            buttonsHTML += `<button onclick="yesAnswer()">${btnText}</button>`;
        } else {
            buttonsHTML += `<button onclick="nextStep()">${btnText}</button>`;
        }
    });

    card.innerHTML = `
        <h1>${current.title}</h1>
        <p>${current.text}</p>
        <div class="buttons">${buttonsHTML}</div>
    `;

    step++;
}

function yesAnswer() {
    card.innerHTML = `
        <h1>She said YES! 💘</h1>
        <p>
            My heart is officially yours 😌❤️<br><br>
            Happy Valentine’s Day, Bakhtawar 🌹<br>
            You’re my favorite person.
        </p>
    `;
}

function moveNo(btn) {
    btn.style.transform = `translate(${Math.random()*200-100}px, ${Math.random()*200-100}px)`;
}

// floating hearts
setInterval(() => {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 15 + 15 + "px";
    document.body.appendChild(heart);
    setTimeout(() => heart.remove(), 6000);
}, 600);
</script>

</body>
</html>
