
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini VS Code</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#1e1e1e;
color:white;
height:100vh;
display:flex;
flex-direction:column;
}

.header{
background:#252526;
padding:10px;
display:flex;
justify-content:space-between;
align-items:center;
}

.logo{
font-size:18px;
font-weight:bold;
}

.editor-container{
display:flex;
flex:1;
}

.sidebar{
width:220px;
background:#2d2d30;
padding:10px;
}

.sidebar h3{
margin-bottom:10px;
}

.file{
padding:8px;
cursor:pointer;
}

.file:hover{
background:#3c3c3c;
}

.main{
flex:1;
display:flex;
flex-direction:column;
}

textarea{
flex:1;
background:#1e1e1e;
color:#ffffff;
border:none;
outline:none;
padding:15px;
font-size:15px;
resize:none;
}

.buttons{
background:#252526;
padding:10px;
}

button{
padding:8px 15px;
background:#0078d7;
color:white;
border:none;
cursor:pointer;
border-radius:5px;
}

button:hover{
background:#005ea6;
}

iframe{
height:250px;
border:none;
background:white;
}
</style>
</head>
<body>

<div class="header">
<div class="logo">Mini VS Code</div>
</div>

<div class="editor-container">

<div class="sidebar">
<h3>Explorer</h3>
<div class="file">index.html</div>
<div class="file">style.css</div>
<div class="file">script.js</div>
</div>

<div class="main">

<textarea id="code">
<h1>Hello World</h1>
<p>Mini VS Code Editor</p>
</textarea>

<div class="buttons">
<button onclick="runCode()">Run Code</button>
</div>

<iframe id="output"></iframe>

</div>
</div>

<script>
function runCode(){
let code=document.getElementById("code").value;
document.getElementById("output").srcdoc=code;
}
</script>

</body>
</html>
