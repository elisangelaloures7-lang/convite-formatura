<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Convite de Formatura</title>

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
}

body{
background:#f7f1ff;
overflow-x:hidden;
}

#envelope-screen{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
background:linear-gradient(135deg,#c9a7ff,#ffffff);
}

.envelope{
width:280px;
height:180px;
position:relative;
cursor:pointer;
}

.base{
position:absolute;
width:100%;
height:100%;
background:#9d6cff;
border-radius:12px;
}

.flap{
position:absolute;
width:100%;
height:100%;
background:#8754f5;
clip-path:polygon(0 0,100% 0,50% 60%);
transform-origin:top;
transition:1s;
}

.envelope.open .flap{
transform:rotateX(180deg);
}

.selo{
position:absolute;
width:60px;
height:60px;
border-radius:50%;
background:gold;
bottom:20px;
left:50%;
transform:translateX(-50%);
}

.text{
margin-top:30px;
font-size:18px;
color:#4d2a7a;
}

#content{
display:none;
padding:30px;
}

.card{
background:white;
padding:25px;
border-radius:20px;
margin:20px auto;
max-width:600px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
text-align:center;
}

h1{
color:#8754f5;
margin-bottom:10px;
}

button{
background:#8754f5;
color:white;
border:none;
padding:12px 20px;
border-radius:25px;
margin-top:15px;
}

</style>
</head>

<body>

<section id="envelope-screen">

<div class="envelope" onclick="abrirConvite()">

<div class="base"></div>

<div class="flap"></div>

<div class="selo"></div>

</div>

<p class="text">
Toque no selo para abrir seu convite 💜
</p>

</section>

<section id="content">

<div class="card">
<h1>Elisângela Loures Pereira</h1>
<p>Licenciatura em Pedagogia</p>
<p>Universidade do Estado da Bahia - UNEB</p>
</div>

<div class="card">
<h1>Convite Especial</h1>
<p>
Entre sonhos e desafios, chegou o grande dia.
Foram anos de estudo, aprendizado e vitória.
Com o coração cheio de gratidão, convido você para celebrar comigo este momento tão especial.
</p>
</div>

<div class="card">
<h1>Colação de Grau</h1>
<p>11 de agosto de 2026</p>
<p>19h00</p>
<p>Em frente à UNEB</p>
</div>

<div class="card">
<h1>Celebração</h1>
<p>15 de agosto de 2026</p>
<p>Local a confirmar</p>
</div>

<div class="card">
<h1>Espero por você!</h1>
<p>
Sua presença tornará esse momento ainda mais especial.
</p>

<button>Confirmar Presença</button>

</div>

</section>

<script>

function abrirConvite(){

document.querySelector('.envelope')
.classList.add('open');

setTimeout(()=>{

document.getElementById('envelope-screen')
.style.display='none';

document.getElementById('content')
.style.display='block';

},1000);

}

</script>

</body>
</html>
