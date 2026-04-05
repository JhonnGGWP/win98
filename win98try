<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Windows 98 Fake</title>
<style>
body {
    margin: 0;
    font-family: "MS Sans Serif", Arial;
    background: #008080;
    overflow: hidden;
}

/* Escritorio */
.desktop {
    width: 100vw;
    height: calc(100vh - 40px);
    position: relative;
}

/* Iconos */
.icon {
    width: 80px;
    text-align: center;
    color: white;
    margin: 10px;
    cursor: pointer;
}

.icon img {
    width: 32px;
}

/* Barra de tareas */
.taskbar {
    position: fixed;
    bottom: 0;
    width: 100%;
    height: 40px;
    background: #c0c0c0;
    display: flex;
    align-items: center;
    border-top: 2px solid white;
}

/* Botón inicio */
.start {
    background: #c0c0c0;
    border: 2px solid white;
    padding: 5px 10px;
    margin: 2px;
    cursor: pointer;
}

.start:active {
    border: 2px inset gray;
}

/* Menú inicio */
.start-menu {
    position: absolute;
    bottom: 40px;
    left: 0;
    width: 200px;
    background: #c0c0c0;
    border: 2px solid white;
    display: none;
}

.start-menu div {
    padding: 5px;
    cursor: pointer;
}

.start-menu div:hover {
    background: navy;
    color: white;
}

/* Ventana */
.window {
    position: absolute;
    width: 300px;
    height: 200px;
    background: #c0c0c0;
    border: 2px solid white;
    top: 100px;
    left: 100px;
    display: none;
}

.titlebar {
    background: navy;
    color: white;
    padding: 5px;
    display: flex;
    justify-content: space-between;
}

.close {
    cursor: pointer;
}
</style>
</head>
<body>

<div class="desktop">
    <div class="icon" onclick="openWindow()">
        <img src="https://cdn-icons-png.flaticon.com/512/32/32339.png">
        <div>Mi PC</div>
    </div>

    <div class="icon">
        <img src="https://cdn-icons-png.flaticon.com/512/565/565491.png">
        <div>Papelera</div>
    </div>
</div>

<!-- Ventana -->
<div class="window" id="window">
    <div class="titlebar">
        <span>Mi PC</span>
        <span class="close" onclick="closeWindow()">X</span>
    </div>
    <div style="padding:10px;">
        Bienvenido a Windows 98 😎
    </div>
</div>

<!-- Barra -->
<div class="taskbar">
    <div class="start" onclick="toggleMenu()">Inicio</div>
</div>

<!-- Menú inicio -->
<div class="start-menu" id="menu">
    <div onclick="openWindow()">Mi PC</div>
    <div>Configuración</div>
    <div>Apagar</div>
</div>

<script>
function toggleMenu() {
    let menu = document.getElementById("menu");
    menu.style.display = menu.style.display === "block" ? "none" : "block";
}

function openWindow() {
    document.getElementById("window").style.display = "block";
}

function closeWindow() {
    document.getElementById("window").style.display = "none";
}
</script>

</body>
</html>
