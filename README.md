
<!DOCTYPE html>
<html>
<head>
<title>Valentine Special</title>
<style>
body{
margin:0;
padding:0;
background: linear-gradient(to right,#ff416c,#ff4b2b);
font-family: Arial, sans-serif;
text-align:center;
color:white;
}

.container{
margin-top:100px;
}

h1{
font-size:45px;
}

p{
font-size:20px;
}

button{
padding:15px 35px;
font-size:20px;
border:none;
border-radius:30px;
background:white;
color:#ff416c;
cursor:pointer;
transition:0.3s;
}

button:hover{
background:pink;
transform:scale(1.1);
}
</style>
</head>
<body>

<div class="container">
<h1>💖 Happy Valentine's Day 💖</h1>
<p>You are my forever and always ❤️</p>
<button onclick="showLove()">Click Me</button>
</div>

<script>
function showLove(){
alert("I Love You So Much ❤️");
}
</script>

</body>
</html>
