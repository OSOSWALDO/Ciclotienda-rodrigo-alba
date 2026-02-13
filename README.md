# Ciclotienda-rodrigo-alba
Venta de bicicletas de cualquier gama 
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ciclo Tienda Rodrigo Alba</title>

<style>
body{
    margin:0;
    font-family: Arial, sans-serif;
    background:#f4f4f4;
}

header{
    background:#0a7f3f;
    color:white;
    text-align:center;
    padding:30px;
}

header h1{
    margin:0;
    font-size:32px;
}

.catalogo{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
    padding:30px;
}

.card{
    background:white;
    border-radius:10px;
    padding:20px;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:scale(1.03);
}

.precio{
    font-size:22px;
    color:#0a7f3f;
    font-weight:bold;
}

button{
    background:#25D366;
    border:none;
    padding:10px 15px;
    color:white;
    border-radius:5px;
    cursor:pointer;
    margin-top:10px;
}

button:hover{
    background:#1ebe5d;
}

.whatsapp-float{
    position:fixed;
    width:60px;
    height:60px;
    bottom:20px;
    right:20px;
    background:#25D366;
    color:white;
    border-radius:50%;
    text-align:center;
    font-size:30px;
    line-height:60px;
    box-shadow:2px 2px 3px #999;
    z-index:100;
    text-decoration:none;
}
</style>
</head>

<body>

<header>
<h1>CICLO TIENDA RODRIGO ALBA</h1>
<p>Elige la bicicleta ideal para ti 🚴‍♂️</p>
</header>

<section class="catalogo">

<div class="card">
<h2>Bicicleta Rin 29 Atlas</h2>
<p class="precio">$591.000</p>
<p>Marco GW Atlas 29 acero, 21 velocidades, frenos mecánicos, rin 29, peso 17kg aprox.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Atlas" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

<div class="card">
<h2>Bicicleta Rin 29 Titan</h2>
<p class="precio">$730.000</p>
<p>Marco acero hidroformado, 21 velocidades Shimano, freno disco mecánico, llantas Chaoyang.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Titan" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

<div class="card">
<h2>Bicicleta Rin 29 Monkey</h2>
<p class="precio">$827.000</p>
<p>Marco aluminio 6061, 21 velocidades, frenos mecánicos, rin 29 aluminio.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Monkey" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

<div class="card">
<h2>Bicicleta Rin 29 Lynx</h2>
<p class="precio">$865.000</p>
<p>Marco aluminio GW, 21 velocidades Shimano, frenos disco mecánico.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Lynx" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

<div class="card">
<h2>Bicicleta Rin 29 Jaguar</h2>
<p class="precio">$1.115.000</p>
<p>Marco aluminio 2025, 9 velocidades Shimano CUES, frenos hidráulicos MT200.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Jaguar" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

<div class="card">
<h2>Bicicleta Rin 29 Cliff Muddy</h2>
<p class="precio">$1.340.000</p>
<p>Marco aluminio 6061, transmisión Shimano Altus 2x8, suspensión con bloqueo remoto.</p>
<a href="https://wa.me/573138107039?text=Hola%20quiero%20información%20sobre%20la%20Bicicleta%20Cliff%20Muddy" target="_blank">
<button>Preguntar por WhatsApp</button>
</a>
</div>

</section>

<a href="https://wa.me/573138107039" class="whatsapp-float" target="_blank">💬</a>

</body>
</html>
