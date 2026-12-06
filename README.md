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
    <h1>♡ Cute Calculator ♡</h1>
    <p class="tagline">Simple, pink and pretty</p>

    <!-- Display field -->
    <input type="text" id="display" value="0" readonly>

    <!-- Buttons -->
    <div class="buttons">
      <button class="clear" onclick="clearDisplay()">AC</button>
      <button class="clear" onclick="deleteLast()">DEL</button>
      <button class="op" onclick="percent()">%</button>
      <button class="op" onclick="press('/')">÷</button>

      <button onclick="press('7')">7</button>
      <button onclick="press('8')">8</button>
      <button onclick="press('9')">9</button>
      <button class="op" onclick="press('*')">×</button>

      <button onclick="press('4')">4</button>
      <button onclick="press('5')">5</button>
      <button onclick="press('6')">6</button>
      <button class="op" onclick="press('-')">−</button>

      <button onclick="press('1')">1</button>
      <button onclick="press('2')">2</button>
      <button onclick="press('3')">3</button>
      <button class="op" onclick="press('+')">+</button>

      <button class="zero" onclick="press('0')">0</button>
      <button onclick="press('.')">.</button>
      <button class="equal" onclick="calculate()">=</button>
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
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background: #ffe9f0;
  font-family: "Trebuchet MS", "Segoe UI", sans-serif;
}

.calculator {
  width: min(92vw, 330px);
  padding: 22px 18px 20px;
  background: linear-gradient(160deg, #fff5f8, #fbd3df);
  border: 4px solid #f2a2bb;
  border-radius: 26px;
  box-shadow: 0 10px 0 #e58aa8, 0 18px 30px rgba(180, 60, 100, .2);
}

h1 {
  margin: 0;
  text-align: center;
  font-size: 1.35rem;
  color: #b8366a;
}

.tagline {
  margin: 4px 0 16px;
  text-align: center;
  font-size: .8rem;
  color: #8a4a62;
}

#display {
  width: 100%;
  height: 70px;
  padding: 0 16px;
  margin-bottom: 16px;
  background: #fff;
  color: #5a2540;
  border: 3px solid #f6a9bd;
  border-radius: 16px;
  text-align: right;
  font-size: 1.9rem;
  font-weight: bold;
  font-family: inherit;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

button {
  padding: 16px 0;
  border: 0;
  border-radius: 14px;
  background: #fff;
  color: #5a2540;
  font-size: 1.2rem;
  font-family: inherit;
  cursor: pointer;
  box-shadow: 0 3px 0 #e7b3c4;
}

button:active { transform: translateY(3px); box-shadow: none; }

.op    { background: #d9527f; color: #fff; box-shadow: 0 3px 0 #a93a60; }
.clear { background: #f08bab; color: #4a1a2e; box-shadow: 0 3px 0 #c9617f; }
.equal { background: #b8366a; color: #fff; box-shadow: 0 3px 0 #8c2450; }
.zero  { grid-column: span 2; }
```

### script.js

```javascript
const display = document.getElementById("display");

// Add the clicked number or operator to the display
function press(value) {
  if (display.value === "0" && value !== ".") {
    display.value = value;
  } else if (display.value === "Error") {
    display.value = value;
  } else {
    display.value += value;
  }
}

// Evaluate the arithmetic expression and show the result
function calculate() {
  try {
    const result = Function('"use strict"; return (' + display.value + ')')();
    display.value = isFinite(result) ? parseFloat(result.toPrecision(12)) : "Error";
  } catch (e) {
    display.value = "Error";
  }
}

// AC button: reset the calculator
function clearDisplay() {
  display.value = "0";
}

// DEL button: remove the last character
function deleteLast() {
  if (display.value === "Error" || display.value.length <= 1) {
    display.value = "0";
  } else {
    display.value = display.value.slice(0, -1);
  }
}

// % button: convert the last number into a percentage
function percent() {
  display.value = display.value.replace(/([\d.]+)$/, "($1/100)");
  calculate();
}
```

## OUTPUT

![Output](output6.png)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
