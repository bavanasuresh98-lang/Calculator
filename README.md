# Calculator

## Ex.No: 06 JavaScript Calculator

**Date:**

## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
### index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cute Calculator</title>
<link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="calculator">
    <p class="brand">CUTE CALC ♡</p>
    <p class="model">ELECTRONIC CALCULATOR</p>

    <!-- Display field -->
    <div class="screen">
      <div class="flags"><span id="minusFlag">▬ MINUS</span><span id="memFlag">MEMORY</span></div>
      <input type="text" id="display" value="0" readonly>
    </div>

    <!-- Memory row -->
    <div class="top-keys">
      <button onclick="memRecall()">MRC</button>
      <button onclick="memAdd(-1)">M−</button>
      <button onclick="memAdd(1)">M+</button>
      <button onclick="squareRoot()">√</button>
      <button onclick="turnOff()">OFF</button>
    </div>

    <!-- Main keys -->
    <div class="buttons">
      <button class="del" onclick="clearDisplay()">AC</button>
      <button class="del" onclick="clearEntry()">C</button>
      <button class="fn" onclick="toggleSign()">+/−</button>
      <button class="fn" onclick="percent()">%</button>

      <button onclick="press('7')">7</button>
      <button onclick="press('8')">8</button>
      <button onclick="press('9')">9</button>
      <button class="op" onclick="press('/')">÷</button>

      <button onclick="press('4')">4</button>
      <button onclick="press('5')">5</button>
      <button onclick="press('6')">6</button>
      <button class="op" onclick="press('*')">×</button>

      <button onclick="press('1')">1</button>
      <button onclick="press('2')">2</button>
      <button onclick="press('3')">3</button>
      <button class="op" onclick="press('-')">−</button>

      <button onclick="press('0')">0</button>
      <button onclick="press('.')">.</button>
      <button class="equal" onclick="calculate()">=</button>
      <button class="op" onclick="press('+')">+</button>
    </div>
  </div>
  <script src="script.js"></script>
</body>
</html>
```
### style.css
```css
* { box-sizing: border-box; }
body {
  margin: 0; min-height: 100vh; display: grid; place-items: center;
  background: #ffe9f0; font-family: "Trebuchet MS", "Segoe UI", sans-serif;
}
.calculator {
  width: min(88vw, 300px); padding: 16px 16px 22px;
  background: linear-gradient(160deg, #f9c3d2, #f2a2bb);
  border: 4px solid #e58aa8; border-radius: 20px;
  box-shadow: 0 10px 0 #d9748f, 0 18px 30px rgba(180, 60, 100, .25);
}
.brand { margin: 0; text-align: center; color: #fff; font-weight: bold; font-size: 1.3rem; letter-spacing: 2px; }
.model { margin: 2px 0 12px; text-align: center; color: #fff; font-size: .62rem; letter-spacing: 1.5px; opacity: .9; }
.screen {
  background: #e3f1e9; border: 3px solid #c97a93; border-radius: 10px;
  padding: 4px 12px 6px; margin-bottom: 14px;
}
.flags { display: flex; justify-content: space-between; min-height: 14px; font-size: .62rem; font-weight: bold; color: #1d3326; }
#memFlag, #minusFlag { visibility: hidden; }
#display {
  width: 100%; height: 48px; padding: 0; border: 0; background: transparent; color: #1d3326;
  text-align: right; font-size: 1.9rem; font-weight: bold; font-family: "Courier New", monospace;
}
.top-keys { display: grid; grid-template-columns: repeat(5, 1fr); gap: 7px; margin-bottom: 12px; }
.buttons { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }
button {
  border: 0; border-radius: 9px; padding: 17px 0; font-size: 1.25rem; font-family: inherit;
  background: #f68fae; color: #fff; cursor: pointer; box-shadow: 0 3px 0 #c9617f;
}
button:active { transform: translateY(3px); box-shadow: none; }
.top-keys button { padding: 9px 0; font-size: .75rem; border-radius: 8px; background: #fff3f6; color: #6b2a40; box-shadow: 0 3px 0 #d58aa2; }
.op, .fn { background: #fde0e8; color: #6b2a40; box-shadow: 0 3px 0 #d58aa2; }
.del { background: #ff6f9b; box-shadow: 0 3px 0 #c9456f; }
.equal { background: #e63e75; box-shadow: 0 3px 0 #a8264f; }
```
### script.css
```javascript
const display = document.getElementById("display");
const memFlag = document.getElementById("memFlag");
const minusFlag = document.getElementById("minusFlag");
let memory = 0;
let isOff = false;
let lastWasMRC = false;

// Add the clicked number or operator to the display
function press(value) {
  if (isOff) return;
  lastWasMRC = false;
  if (display.value === "0" && value !== ".") display.value = value;
  else if (display.value === "Error") display.value = value;
  else display.value += value;
}

// Evaluate the arithmetic expression on the display
function evaluate() {
  const result = Function('"use strict"; return (' + display.value + ')')();
  if (!isFinite(result)) throw new Error("Error");
  return parseFloat(result.toPrecision(12));
}

// = button: show the calculated result
function calculate() {
  if (isOff) return;
  try { display.value = evaluate(); } catch (e) { display.value = "Error"; }
}

// AC: reset everything (also turns the calculator on)
function clearDisplay() {
  isOff = false;
  display.value = "0";
}

// C: clear the last number entered
function clearEntry() {
  if (isOff) return;
  display.value = display.value.replace(/\(?-?[\d.]+\)?$/, "") || "0";
}

// +/− : change the sign of the last number
function toggleSign() {
  if (isOff) return;
  const v = display.value;
  if (/\(-[\d.]+\)$/.test(v)) display.value = v.replace(/\(-([\d.]+)\)$/, "$1");
  else if (/^-[\d.]+$/.test(v)) display.value = v.slice(1);
  else if (/^[\d.]+$/.test(v)) display.value = v === "0" ? v : "-" + v;
  else display.value = v.replace(/([\d.]+)$/, "(-$1)");
}

// % : convert the last number to a percentage
function percent() {
  if (isOff) return;
  display.value = display.value.replace(/([\d.]+)$/, "($1/100)");
  calculate();
}

// √ : square root of the current value
function squareRoot() {
  if (isOff) return;
  try {
    const v = evaluate();
    display.value = v < 0 ? "Error" : parseFloat(Math.sqrt(v).toPrecision(12));
  } catch (e) { display.value = "Error"; }
}

// Memory keys
function memAdd(sign) {
  if (isOff) return;
  try {
    memory += sign * evaluate();
    memFlag.style.visibility = "visible";
  } catch (e) { display.value = "Error"; }
}

function memRecall() {
  if (isOff) return;
  if (lastWasMRC) {           // second press clears the memory
    memory = 0;
    memFlag.style.visibility = "hidden";
    lastWasMRC = false;
    return;
  }
  display.value = memory;
  lastWasMRC = true;
}

// OFF: blank the screen (press AC to switch on)
function turnOff() {
  isOff = true;
  display.value = "";
  memFlag.style.visibility = "hidden";
}

// Show MINUS / MEMORY labels on the screen after every key press
document.addEventListener("click", function () {
  minusFlag.style.visibility = display.value.startsWith("-") ? "visible" : "hidden";
  memFlag.style.visibility = memory !== 0 && !isOff ? "visible" : "hidden";
});
```
## OUTPUT

![Output](Output6.png)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
