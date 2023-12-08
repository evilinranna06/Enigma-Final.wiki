<!DOCTYPE html>
<html lang="en">

<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge"
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Enigma Final</title>
    <script src="script.js"></script>
    <link rel="stylesheet" href="estilo.css">
</head>

<body>
    <Div id="conteudo">
        <h2>Você está pronta para escrever mais um capitulo da nossa história juntas?</h2>
        <button class="btn" onclick="sim ()">SIM</button>
        <button class="btn" onclick="desvia(this)" onmouseover="desvia(this)">Não</button>
    </Div>
</body>

</html>

#conteudo {
    background: #c785a9;
    width: 100%;
    height: 100%;
    position: fixed;
    top: 0;
    left: 0;
    padding: 30px;
    text-align: center;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

.btn {
    background: #dd3590;
    color: white;
    border: none;
    padding: 10px;
    width: 80px;
    border-radius: 5px;
}

function sim() {
    alert("Meu amor, você quer ser oficialmente minha namorada e caminhar ao meu lado nesta linda jornada do amor?")
 // redireciona para um URL após clicar no SIM
 location.href = "https://music.youtube.com/watch?v=izGwDsrQ1eQ"
}

function desvia(t) {
    var btn = t;
    btn.style.position = "absolute";
    btn.style.bottom = geraPosicao(10, 90);
    btn.style.left = geraPosicao(10, 90);
    console.log("opa, desviei...");
}

function geraPosicao(min, max) {
    return (Math.random() * (max - min) + min) + "%";
}