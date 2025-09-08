<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Hitung Volume Bola</title>
</head>
<body>
    <h2>Rumus Volume Bola</h2>
    <p>Rumus: V = 4/3 × π × r³</p>

    <label>Masukkan jari-jari (r): </label>
    <input type="number" id="radius" placeholder="contoh: 7">
    <button onclick="hitungVolume()">Hitung</button>

    <p id="hasil"></p>

    <script>
        function hitungVolume() {
            let r = document.getElementById("radius").value;
            let volume = (4/3) * Math.PI * Math.pow(r, 3);
            document.getElementById("hasil").innerHTML = 
                "Volume bola dengan jari-jari " + r + " adalah: " + volume.toFixed(2);
        }
    </script>
</body>
</html>
