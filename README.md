# HTML-
Juego 
<!DOCTYPE html>
<html>
<head>
    <title>Adivina el número</title>
    <style>
        body { text-align: center; font-family: Arial; margin-top: 50px; }
        .contenedor { padding: 20px; border: 2px solid #333; border-radius: 10px; width: 300px; margin: 0 auto; }
    </style>
</head>
<body>
    <div class="contenedor">
        <h1>Adivina el número!</h1>
        <p>Estoy pensando en un número entre 1 y 10</p>
        <input type="number" id="numero" min="1" max="10">
        <button onclick="adivinar()">Probar!</button>
        <p id="resultado"></p>
    </div>

    <script>
        const numeroSecreto = Math.floor(Math.random() * 10) + 1;
        
        function adivinar() {
            const numeroUsuario = parseInt(document.getElementById('numero').value);
            const resultado = document.getElementById('resultado');
            
            if (numeroUsuario === numeroSecreto) {
                resultado.textContent = "¡Ganaste! Era el " + numeroSecreto;
                resultado.style.color = "green";
            } else {
                resultado.textContent = "Fallaste, intenta de nuevo!";
                resultado.style.color = "red";
            }
        }
    </script>
</body>
</html>
