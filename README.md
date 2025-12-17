# sistema-academico-ucp
Usuario: rocio.esteve
Contraseña: psicologia123
/sistema-academico
│ index.html        (login)
│ sistema.html      (situación académica)
│ style.css
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Campus Virtual – Acceso</title>
<link rel="stylesheet" href="style.css">
</head>
<body class="login-body">

<div class="login-box">
    <h2>Campus Virtual</h2>
    <input type="text" id="user" placeholder="Usuario">
    <input type="password" id="pass" placeholder="Contraseña">
    <button onclick="login()">Ingresar</button>
    <p id="error"></p>
</div>

<script>
function login(){
    if(
        document.getElementById("user").value === "rocio.esteve" &&
        document.getElementById("pass").value === "psicologia123"
    ){
        window.location.href = "sistema.html";
    } else {
        document.getElementById("error").innerText = "Credenciales incorrectas";
    }
}
</script>

</body>
</html>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f2f2f2;
}

/* LOGIN */
.login-body {
    background: #e6e6e6;
}
.login-box {
    width: 320px;
    margin: 120px auto;
    padding: 25px;
    background: white;
    box-shadow: 0 0 10px rgba(0,0,0,.3);
}
.login-box h2 {
    text-align: center;
}
.login-box input, button {
    width: 100%;
    padding: 10px;
    margin: 8px 0;
}
button {
    background: #1c7c1c;
    color: white;
    border: none;
}

/* SISTEMA */
.container {
    display: flex;
}
.menu {
    width: 220px;
    background: #ffffff;
    padding: 10px;
}
.menu button {
    width: 100%;
    margin: 6px 0;
    padding: 10px;
    border: none;
    color: white;
    cursor: pointer;
}
.verde { background: #4CAF50; }
.rojo { background: #d40000; }
.azul { background: #1e5aa8; }
.amarillo { background: #f4b400; }

.contenido {
    flex: 1;
    padding: 20px;
}

h3 {
    background: #cfe9c9;
    padding: 6px;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-bottom: 20px;
    background: white;
}
th, td {
    border: 1px solid #999;
    padding: 6px;
    font-size: 14px;
}
th {
    background: #e1f0dc;
}
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Situación Académica</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<div class="container">

<div class="menu">
    <button class="verde">Página Principal</button>
    <button class="verde">Cursado</button>
    <button class="rojo">Mesas de Exámenes</button>
    <button class="verde">Reportes y Cronogramas</button>
    <button class="azul">Reporte Académico</button>
    <button class="amarillo">Curso de Ingreso</button>
    <button class="verde">Constancias</button>
    <button class="verde" onclick="location.href='index.html'">Salir</button>
</div>

<div class="contenido">

<h2>Situación Académica del Alumno</h2>
<p><strong>Alumna:</strong> Esteve, Rocío del Cielo</p>
<p><strong>Carrera:</strong> Licenciatura en Psicología</p>

<h3>1° Año – 1° Cuatrimestre</h3>
<table>
<tr>
<th>Materia</th><th>Año-Cuat</th><th>Condición</th><th>Situación</th><th>Fecha</th><th>Nota</th><th>Vigencia</th>
</tr>
<tr>
<td>Neurociencias I</td><td>2023-1°</td><td>Regularizada</td><td>Aprobada</td><td>29/11/2024</td><td>8</td><td>28/02/2025</td>
</tr>
<tr>
<td>Psicología General I</td><td>2025-1°</td><td>Regularizada</td><td>Aprobada</td><td>30/06/2025</td><td>7</td><td>28/02/2027</td>
</tr>
</table>

<h3>2° Año – 1° Cuatrimestre</h3>
<table>
<tr>
<th>Materia</th><th>Año-Cuat</th><th>Condición</th><th>Situación</th><th>Fecha</th><th>Nota</th><th>Vigencia</th>
</tr>
<tr>
<td>Neurociencias II</td><td>2025-1°</td><td>Regularizada</td><td></td><td>31/07/2025</td><td>5</td><td>28/02/2027</td>
</tr>
<tr>
<td>Sociología</td><td>2025-1°</td><td>Regularizada</td><td>Aprobada</td><td>21/06/2025</td><td>8</td><td>28/02/2027</td>
</tr>
</table>

</div>
</div>

</body>
</html>
