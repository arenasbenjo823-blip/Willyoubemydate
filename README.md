<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Date Question</title>

<style>
body{
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
}

.container{
    background:white;
    padding:40px;
    border-radius:15px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

h1{
    font-size:32px;
    margin-bottom:30px;
}

button{
    padding:12px 30px;
    font-size:18px;
    border:none;
    border-radius:8px;
    margin:10px;
    cursor:pointer;
}

.yes{
    background:#ff4d6d;
    color:white;
}

.no{
    background:#ccc;
}
</style>
</head>

<body>

<div class="container">
    <h1>CAN I TAKE YOU ON A DATE? ❤️</h1>

    <button class="yes" onclick="yes()">YES</button>
    <button class="no" onclick="moveButton(this)">NO</button>
</div>

<script>

function yes(){
    window.location.href="https://sahilgogna.github.io/v-day/yes.html";
}

function moveButton(btn){
    btn.style.position="absolute";
    btn.style.top=Math.random()*80+"%";
    btn.style.left=Math.random()*80+"%";
}

</script>

</body>
</html>
