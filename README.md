<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Perdón 🥺</title>
<style>
    body{
        font-family: Arial, sans-serif;
        background: #f2f2f2;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        overflow: hidden;
    }
    .card{
        background: white;
        padding: 30px;
        border-radius: 15px;
        text-align: center;
        box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        position: relative;
    }
    img{
        width: 150px;
    }
    h2{
        margin: 15px 0;
    }
    button{
        padding: 10px 20px;
        border: none;
        border-radius: 8px;
        font-size: 16px;
        cursor: pointer;
        margin: 10px;
    }
    .si{
        background: #28a745;
        color: white;
    }
    .no{
        background: #dc3545;
        color: white;
        position: absolute;
    }
</style>
</head>
<body>

<div class="card" id="card">
    <img src="https://i.imgur.com/4AiXzf8.png" alt="osito">
    <h2>¿Me perdonas? 🥺</h2>
    <p>Lo siento mucho, de verdad me importas 💔</p>
    
    <button class="si" onclick="perdonado()">Sí</button>
    <button class="no" onmouseover="moverBoton(this)">No</button>
</div>

<audio id="musica" src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3"></audio>

<script>
function perdonado(){
    alert("Sabía que me perdonarías 😏❤️");

    // cambiar contenido
    document.getElementById("card").innerHTML = `
        <h2>Gracias por perdonarme 💘</h2>
        <p>Prometo hacerlo mejor y cuidarte como mereces 🥺❤️</p>
        <p>Te quiero mucho 💖</p>
    `;

    // reproducir música
    document.getElementById("musica").play();
}

function moverBoton(btn){
    btn.style.top = Math.random() * window.innerHeight + "px";
    btn.style.left = Math.random() * window.innerWidth + "px";
}
</script>

</body>
</html>
