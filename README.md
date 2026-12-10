<!DOCTYPE html>
<html>
<head>
<title>Circuit Detective Simulator</title>

<style>
body {
  font-family: Arial;
  background: #101827;
  color: white;
  text-align: center;
  padding: 15px;
}

.container {
  background: #1e293b;
  max-width: 750px;
  margin: auto;
  padding: 20px;
  border-radius: 15px;
}

select, button {
  padding: 12px;
  margin: 8px;
  border-radius: 8px;
  border: none;
  font-size: 15px;
}

button {
  background: #2563eb;
  color: white;
  cursor: pointer;
}

svg {
  width: 100%;
  background: #e2e8f0;
  border-radius: 12px;
  margin-top: 15px;
}

.node {
  fill: #2563eb;
  stroke: white;
  stroke-width: 3;
  cursor: pointer;
}

.node:hover {
  fill: #facc15;
}

.wire {
  stroke: #dc2626;
  stroke-width: 5;
  stroke-linecap: round;
}

#ledLight {
  fill: #64748b;
  stroke: #334155;
  stroke-width: 3;
}

#result {
  margin-top: 18px;
  line-height: 1.6;
}

.clue {
  background: #334155;
  padding: 12px;
  border-radius: 8px;
}
</style>
</head>

<body>

<div class="container">

<h1>🔎 CIRCUIT QUEST</h1>
<h3>CASE #001: RESTORE THE LIGHT</h3>

<p>
Choose the correct LED and connect the circuit!
</p>

<div class="clue">
<b>LEVEL 1: LED COLOR CLUE</b>
<p>
"I am the color of a stop sign.
Choose the correct LED!"
</p>
</div>

<select id="color" onchange="updateColor()">
<option value="">Choose LED Color</option>
<option value="red">Red LED</option>
<option value="blue">Blue LED</option>
<option value="green">Green LED</option>
</select>

<h3>LEVEL 2: FIX YOUR CIRCUIT</h3>

<p>
Click one terminal, then click another terminal
to connect them with a wire.
</p>

<svg viewBox="0 0 700 300">

<!-- Wires -->
<g id="wires"></g>

<!-- Battery -->
<text x="55" y="40" fill="#111827" font-size="17">BATTERY</text>
<rect x="65" y="70" width="75" height="170"
rx="8" fill="#475569"/>

<text x="88" y="100" fill="white" font-size="20">+</text>
<text x="90" y="220" fill="white" font-size="20">-</text>

<!-- Resistor -->
<text x="320" y="40" fill="#111827" font-size="17">RESISTOR</text>
<rect x="285" y="75" width="145" height="35"
rx="5" fill="#d6a45b" stroke="#713f12" stroke-width="2"/>

<path d="M310 75 V110 M330 75 V110
M385 75 V110 M405 75 V110"
stroke="#78350f" stroke-width="4"/>

<!-- LED -->
<text x="555" y="40" fill="#111827" font-size="17">LED</text>
<circle id="ledLight" cx="570" cy="110" r="27"/>

<path d="M560 137 V185 M580 137 V185"
stroke="#334155" stroke-width="5"/>

<!-- Terminals -->
<circle class="node" cx="140" cy="90" r="10"
data-node="battery+"/>
<circle class="node" cx="140" cy="220" r="10"
data-node="battery-"/>

<circle class="node" cx="285" cy="90" r="10"
data-node="resistor1"/>
<circle class="node" cx="430" cy="90" r="10"
data-node="resistor2"/>

<circle class="node" cx="570" cy="90" r="10"
data-node="led+"/>
<circle class="node" cx="570" cy="185" r="10"
data-node="led-"/>

<text x="110" y="270" fill="#111827" font-size="13">
Battery terminals
</text>
<text x="300" y="270" fill="#111827" font-size="13">
Resistor terminals
</text>
<text x="545" y="270" fill="#111827" font-size="13">
LED terminals
</text>

</svg>

<p id="instruction">
Select the first terminal.
</p>

<button onclick="checkCircuit()">
⚡ TEST CIRCUIT
</button>

<button onclick="resetCircuit()">
RESET WIRES
</button>

<div id="result"></div>

</div>

<script>

let firstNode = null;
let connections = [];

const positions = {
  "battery+": [140,90],
  "battery-": [140,220],
  "resistor1": [285,90],
  "resistor2": [430,90],
  "led+": [570,90],
  "led-": [570,185]
};

document.querySelectorAll(".node").forEach(node => {

  node.addEventListener("click", function() {

    let name = this.dataset.node;

    if (firstNode === null) {

      firstNode = name;

      document.getElementById("instruction").innerHTML =
      "First terminal selected: " + name +
      ". Now select another terminal.";

    } else {

      if (firstNode === name) {
        firstNode = null;
        document.getElementById("instruction").innerHTML =
        "Selection cancelled. Choose a terminal.";
        return;
      }

      let exists = connections.some(c =>
        (c[0] === firstNode && c[1] === name) ||
        (c[1] === firstNode && c[0] === name)
      );

      if (!exists) {
        connections.push([firstNode, name]);
        drawWires();
      }

      firstNode = null;

      document.getElementById("instruction").innerHTML =
      "Wire connected! Select another pair.";
    }

  });

});

function drawWires() {

  let svg = document.getElementById("wires");
  svg.innerHTML = "";

  connections.forEach(c => {

    let a = positions[c[0]];
    let b = positions[c[1]];

    let line = document.createElementNS(
      "http://www.w3.org/2000/svg", "line"
    );

    line.setAttribute("x1", a[0]);
    line.setAttribute("y1", a[1]);
    line.setAttribute("x2", b[0]);
    line.setAttribute("y2", b[1]);
    line.setAttribute("class", "wire");

    svg.appendChild(line);

  });

}

function updateColor() {

  document.getElementById("ledLight").style.fill =
  "#64748b";

}

function checkCircuit() {

  let correct = [
    ["battery+", "resistor1"],
    ["resistor2", "led+"],
    ["led-", "battery-"]
  ];

  let isCorrect = correct.every(pair =>
    connections.some(c =>
      (c[0] === pair[0] && c[1] === pair[1]) ||
      (c[1] === pair[0] && c[0] === pair[1])
    )
  );

  let color = document.getElementById("color").value;
  let result = document.getElementById("result");

  if (color === "" || !isCorrect) {

    result.innerHTML =
    "❌ CIRCUIT INCOMPLETE!<br>" +
    "Check your LED color and wire connections.";

    document.getElementById("ledLight").style.fill =
    "#64748b";

    return;
  }

  if (color !== "red") {

    result.innerHTML =
    "❌ WRONG LED COLOR!<br>" +
    "Your wires are correct, but review the color clue.";

    return;
  }

  document.getElementById("ledLight").style.fill = "red";

  document.getElementById("ledLight").style.filter =
  "drop-shadow(0px 0px 15px red)";

  result.innerHTML = `
  <h2>🎉 CIRCUIT RESTORED!</h2>

  <p>The LED is now LIGHTING UP!</p>

  <h3>🔐 SECRET CLUE UNLOCKED</h3>

  <p>
  "You can now proceed to the next mission!"
  "Think of the mathematical symbol π. What are its first three digits?"
  </p>

  <h2> NEXT OBJECT: BROWN ENVELOPE</h2>
  `;

}

function resetCircuit() {

  connections = [];
  firstNode = null;

  document.getElementById("wires").innerHTML = "";
  document.getElementById("result").innerHTML = "";
  document.getElementById("instruction").innerHTML =
  "Select the first terminal.";

  document.getElementById("ledLight").style.fill =
  "#64748b";

  document.getElementById("ledLight").style.filter =
  "none";

  document.getElementById("color").value = "";

}

</script>

</body>
</html>
