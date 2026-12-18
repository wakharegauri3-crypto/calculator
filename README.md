<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background: #e6f2ff;
        }

        .calculator {
            width: 280px;
            margin: 80px auto;
            padding: 20px;
            background: white;
            border-radius: 15px;
            box-shadow: 0 0 10px gray;
        }

        input {
            width: 90%;
            height: 40px;
            font-size: 22px;
            margin-bottom: 10px;
            text-align: right;
        }

        button {
            width: 55px;
            height: 45px;
            margin: 4px;
            font-size: 18px;
            border: none;
            border-radius: 5px;
            background: #3399ff;
            color: white;
            cursor: pointer;
        }

        button:hover {
            background: #0066cc;
        }
    </style>
</head>

<body>

<div class="calculator">
    <h2>My Calculator</h2>

    <input type="text" id="display" readonly>

    <br>

    <button onclick="clearDisplay()">C</button>
    <button onclick="add('/')">/</button>
    <button onclick="add('*')">*</button>
    <button onclick="add('-')">-</button>

    <br>

    <button onclick="add('7')">7</button>
    <button onclick="add('8')">8</button>
    <button onclick="add('9')">9</button>
    <button onclick="add('+')">+</button>

    <br>

    <button onclick="add('4')">4</button>
    <button onclick="add('5')">5</button>
    <button onclick="add('6')">6</button>
    <button onclick="calculate()">=</button>

    <br>

    <button onclick="add('1')">1</button>
    <button onclick="add('2')">2</button>
    <button onclick="add('3')">3</button>
    <button onclick="add('0')">0</button>
</div>

<script>
    function add(value) {
        document.getElementById("display").value += value;
    }

    function clearDisplay() {
        document.getElementById("display").value = "";
    }

    function calculate() {
        try {
            let result = Function(
                '"use strict"; return (' +
                document.getElementById("display").value + ')'
            )();

            document.getElementById("display").value =
                Number.isFinite(result) ? result : "Error";

        } catch {
            document.getElementById("display").value = "Error";
        }
    }
</script>

</body>
</html>
