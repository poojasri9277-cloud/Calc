# Ex.06 Design of a Standard Calculator
## Date:5-12-26

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
<!DOCTYPE html>
<html>
<head>
<title>Simple Calculator</title>
<style>
body{font-family:Arial;display:flex;justify-content:center;background:#f0f0f0}
.calc{background:#222;padding:20px;border-radius:15px;margin-top:50px;width:260px}
#display{width:100%;height:50px;font-size:24px;text-align:right;border:none;border-radius:8px;margin-bottom:15px;padding:5px}
button{width:60px;height:50px;font-size:20px;margin:3px;border:none;border-radius:10px;cursor:pointer}
.op{background:orange;color:white}
.eq{background:green;color:white;width:128px}
.clear{background:red;color:white}
</style>
</head>
<body>
<div class="calc">
<input type="text" id="display" readonly>
<br>
<button onclick="add('7')">7</button>
<button onclick="add('8')">8</button>
<button onclick="add('9')">9</button>
<button class="op" onclick="add('/')">/</button>
<br>
<button onclick="add('4')">4</button>
<button onclick="add('5')">5</button>
<button onclick="add('6')">6</button>
<button class="op" onclick="add('*')">*</button>
<br>
<button onclick="add('1')">1</button>
<button onclick="add('2')">2</button>
<button onclick="add('3')">3</button>
<button class="op" onclick="add('-')">-</button>
<br>
<button onclick="add('0')">0</button>
<button onclick="add('.')">.</button>
<button class="clear" onclick="clearDisplay()">C</button>
<button class="op" onclick="add('+')">+</button>
<br>
<button class="eq" onclick="calculate()">=</button>
<button onclick="back()">⌫</button>
</div>

<script>
function add(val){
  document.getElementById('display').value += val;
}
function clearDisplay(){
  document.getElementById('display').value = '';
}
function back(){
  let d = document.getElementById('display');
  d.value = d.value.slice(0,-1);
}
function calculate(){
  let d = document.getElementById('display');
  try{
    d.value = eval(d.value);
  }catch(e){
    d.value = 'Error';
  }
}
</script>
</body>
</html>

## OUTPUT:
<img width="520" height="612" alt="Screenshot 2026-12-10 201940" src="https://github.com/user-attachments/assets/38bed308-1b52-4ec4-9536-1274c648eaf3" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
