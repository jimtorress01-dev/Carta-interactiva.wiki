<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Carta para ti</title>
<style>
    body {
        margin: 0;
        padding: 0;
        background: #f5e9d7;
        font-family: "Georgia", serif;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }

    .portada {
        width: 95%;
        max-width: 500px;
        height: 650px;
        background: white;
        border-radius: 20px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        position: relative;
        padding: 20px;
        text-align: center;
    }

    .imagen-carta {
        width: 100%;
        height: 80%;
        background-image: url('https://i.imgur.com/LDmlZL2.png'); /* carta ilustrada */
        background-size: contain;
        background-repeat: no-repeat;
        background-position: center;
    }

    .corazon {
        width: 90px;
        height: 90px;
        background: #ff4d6d;
        color: white;
        border-radius: 50%;
        display: flex;
        justify-content: center;
        align-items: center;
        font-size: 40px;
        font-weight: bold;
        cursor: pointer;
        position: absolute;
        bottom: 30px;
        left: 50%;
        transform: translateX(-50%);
        transition: 0.3s;
        box-shadow: 0 8px 20px rgba(255,0,60,0.35);
    }

    .corazon:hover {
        transform: translateX(-50%) scale(1.1);
    }

    /* Sección carta desplegable */
    .carta {
        width: 90%;
        max-width: 650px;
        background: white;
        border-radius: 20px;
        padding: 40px;
        box-shadow: 0 10px 35px rgba(0,0,0,0.3);
        position: absolute;
        top: 50%;
        transform: translateY(-50%) scale(0.1);
        opacity: 0;
        transition: 0.6s ease-in-out;
        overflow-y: auto;
        max-height: 80vh;
    }

    .carta.visible {
        transform: translateY(-50%) scale(1);
        opacity: 1;
    }

    h1 {
        text-align: center;
        color: #b03a48;
        font-size: 32px;
        margin-bottom: 20px;
    }

    p {
        font-size: 20px;
        line-height: 1.6;
        white-space: pre-line;
    }
</style>
</head>
<body>

<div class="portada" id="portada">
    <div class="imagen-carta"></div>
    <div class="corazon" onclick="abrirCarta()">❤</div>
</div>

<div class="carta" id="carta">
    <h1>Para ti, mi amor</h1>
    <p>
Mi amor…

Quise hacerte esta carta porque hay cosas que no puedo decirte solo con palabras
o mensajes. A veces siento que lo que tengo para decirte se merece un lugar bonito,
un espacio donde pueda quedarse guardado, como un pequeño tesoro para ti.

Quiero que sepas que cada día que pasa te pienso, te extraño y te valoro más
de lo que tú imaginas. No importa qué tan difícil sea todo lo que esté pasando,
ni cuánto intenten alejarnos… yo sigo firme, sigo contigo, sigo creyendo en
nosotros.

Tú eres esa persona que me inspira a ser mejor, la que me hace sonreír incluso en
mis días complicados. Me haces sentir que amar vale la pena, que luchar vale la pena,
que esperar también vale la pena.

Todo lo que siento por ti no es algo que desaparece, es algo que crece… algo real,
algo que quiero cuidar contigo.

Quiero estar allí para ti.
Quiero ser alguien que recuerdes con cariño.
Quiero que sepas que no estás sola.
Y quiero que, pese a todo, puedas sentir mi amor aunque no podamos vernos cuando
deseamos.

Gracias por existir, por estar en mi vida, y por hacer que mi corazón encuentre su
lugar en ti.

Con todo mi amor,
Tu bebé ❤️
    </p>
</div>

<script>
function abrirCarta() {
    document.getElementById("portada").style.display = "none";
    document.getElementById("carta").classList.add("visible");
}
</script>

</body>

