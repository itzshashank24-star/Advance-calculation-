<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Advanced Calculator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: 'Arial', sans-serif;
        }

        .calculator {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 20px;
            width: 360px;
        }

        .display-container {
            background: #333;
            border-radius: 10px;
            padding: 15px;
            margin-bottom: 20px;
        }

        .previous-operand {
            color: #888;
            font-size: 18px;
            min-height: 24px;
            text-align: right;
        }

        .display {
            color: #fff;
            font-size: 32px;
            text-align: right;
            min-height: 50px;
            word-wrap: break-word;
            word-break: break-all;
        }

        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

        button {
            padding: 20px;
            font-size: 18px;
            border: none;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.2s ease;
            font-weight: bold;
        }

        button:hover {
            transform: scale(1.05);
        }

        button:active {
            transform: scale(0.95);
        }

        .number, .decimal {
            background: #f0f0f0;
            color: #333;
        }

        .number:hover, .decimal:hover {
            background: #e0e0e0;
        }

        .operator {
            background: #667eea;
            color: white;
        }

        .operator:hover {
            background: #5568d3;
        }

        .equals {
            background: #48bb78;
            color: white;
        }

        .equals:hover {
            background: #38a169;
        }

        .clear {
            background: #f56565;
            color: white;
        }

        .clear:hover {
            background: #e53e3e;
        }

        .function {
            background: #ed8936;
            color: white;
            font-size: 16px;
        }

        .function:hover {
            background: #dd6b20;
        }

        .backspace {
            background: #fc8181;
            color: white;
        }

        .backspace:hover {
            background: #f56565;
        }

        .wide {
            grid-column: span 2;
        }
    </style>
</head>
<body>
    <div class="calculator">
        <div class="display-container">
            <div class="previous-operand" id="previousOperand"></div>
            <div class="display" id="display">0</div>
        </div>
        <div class="buttons">
            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="backspace" onclick="deleteLast()">DEL</button>
            <button class="function" onclick="appendFunction('sqrt')">√</button>
            <button class="operator" onclick="appendOperator('/')">&divide;</button>
            
            <button class="number" onclick="appendNumber('7')">7</button>
            <button class="number" onclick="appendNumber('8')">8</button>
            <button class="number" onclick="appendNumber('9')">9</button>
            <button class="operator" onclick="appendOperator('*')">&times;</button>
            
            <button class="number" onclick="appendNumber('4')">4</button>
            <button class="number" onclick="appendNumber('5')">5</button>
            <button class="number" onclick="appendNumber('6')">6</button>
            <button class="operator" onclick="appendOperator('-')">-</button>
            
            <button class="number" onclick="appendNumber('1')">1</button>
            <button class="number" onclick="appendNumber('2')">2</button>
            <button class="number" onclick="appendNumber('3')">3</button>
            <button class="operator" onclick="appendOperator('+')">+</button>
            
            <button class="number" onclick="appendNumber('0')">0</button>
            <button class="decimal" onclick="appendDecimal()">.</button>
            <button class="function" onclick="appendFunction('percent')">%</button>
            <button class="equals" onclick="calculate()">=</button>

            <button class="function wide" onclick="appendFunction('square')">x²</button>
            <button class="function wide" onclick="toggleSign()">&plusmn;</button>
        </div>
    </div>

    <script>
        let display = document.getElementById('display');
        let previousOperandEl = document.getElementById('previousOperand');
        let currentValue = '0';
        let previousValue = '';
        let operator = null;
        let shouldResetDisplay = false;

        function updateDisplay() {
            display.textContent = currentValue;
            if (operator) {
                previousOperandEl.textContent = previousValue + ' ' + operator;
            } else {
                previousOperandEl.textContent = '';
            }
        }

        function appendNumber(num) {
            if (shouldResetDisplay) {
                currentValue = num;
                shouldResetDisplay = false;
            } else {
                currentValue = currentValue === '0' ? num : currentValue + num;
            }
            updateDisplay();
        }

        function appendOperator(op) {
            if (currentValue === '') return;
            
            if (operator !== null && !shouldResetDisplay) {
                calculate();
            }
            previousValue = currentValue;
            operator = op;
            shouldResetDisplay = true;
            updateDisplay();
        }

        function appendDecimal() {
            if (shouldResetDisplay) {
                currentValue = '0.';
                shouldResetDisplay = false;
            } else if (!currentValue.includes('.')) {
                currentValue += '.';
            }
            updateDisplay();
        }

        function toggleSign() {
            const num = parseFloat(currentValue);
            currentValue = (num * -1).toString();
            updateDisplay();
        }

        function deleteLast() {
            if (shouldResetDisplay) return;
            currentValue = currentValue.slice(0, -1) || '0';
            updateDisplay();
        }

        function appendFunction(func) {
            const num = parseFloat(currentValue);
            let result;

            switch(func) {
                case 'sqrt':
                    result = Math.sqrt(num);
                    break;
                case 'square':
                    result = num * num;
                    break;
                case 'percent':
                    result = num / 100;
                    break;
                default:
                    return;
            }

            currentValue = result.toString();
            shouldResetDisplay = true;
            updateDisplay();
        }

        function calculate() {
            if (operator === null || shouldResetDisplay) {
                return;
            }

            let result;
            const prev = parseFloat(previousValue);
            const current = parseFloat(currentValue);

            switch(operator) {
                case '+':
                    result = prev + current;
                    break;
                case '-':
                    result = prev - current;
                    break;
                case '*':
                    result = prev * current;
                    break;
                case '/':
                    result = current !== 0 ? prev / current : 'Error';
                    break;
                default:
                    return;
            }

            currentValue = result.toString();
            operator = null;
            shouldResetDisplay = true;
            updateDisplay();
        }

        function clearDisplay() {
            currentValue = '0';
            previousValue = '';
            operator = null;
            shouldResetDisplay = false;
            updateDisplay();
        }

        // Keyboard support
        document.addEventListener('keydown', (e) => {
            if (e.key >= '0' && e.key <= '9') appendNumber(e.key);
            if (e.key === '.') appendDecimal();
            if (e.key === '+') { e.preventDefault(); appendOperator('+'); }
            if (e.key === '-') { e.preventDefault(); appendOperator('-'); }
            if (e.key === '*') { e.preventDefault(); appendOperator('*'); }
            if (e.key === '/') { e.preventDefault(); appendOperator('/'); }
            if (e.key === 'Enter' || e.key === '=') { e.preventDefault(); calculate(); }
            if (e.key === 'Backspace') { e.preventDefault(); deleteLast(); }
            if (e.key === 'Escape') { e.preventDefault(); clearDisplay(); }
        });

        // Initialize display
        updateDisplay();
    </script>
</body>
</html>
