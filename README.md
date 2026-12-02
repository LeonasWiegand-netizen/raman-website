
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Raman</title>
<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  background: #080014;
  color: white;
  font-family: Arial, sans-serif;
  cursor: crosshair;
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background: radial-gradient(
    circle at var(--x, 50%) var(--y, 50%),
    #a100ff55,
    transparent 35%
  );
  pointer-events: none;
}

h1 {
  font-size: clamp(35px, 8vw, 85px);
  text-align: center;
  text-shadow: 0 0 15px #c000ff,
               0 0 35px #8a00ff;
  animation: pulse 2s infinite alternate;
  z-index: 1;
}

@keyframes pulse {
  from { transform: scale(1); }
  to { transform: scale(1.08); }
}
</style>
</head>
<body>

<h1>Raman ist gay 🌈</h1>

<script>
document.addEventListener("mousemove", (e) => {
  document.body.style.setProperty("--x", e.clientX + "px");
  document.body.style.setProperty("--y", e.clientY + "px");
});
</script>

</body>
</html>

