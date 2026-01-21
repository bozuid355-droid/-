<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>مولد أكواد عشوائية</title>

<style>
    body {
        background: #121212;
        color: white;
        font-family: Arial, sans-serif;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        direction: rtl;
    }

    .app {
        background: #1e1e1e;
        padding: 25px;
        border-radius: 10px;
        width: 300px;
        text-align: center;
    }

    h2 {
        margin-bottom: 15px;
    }

    #code {
        font-size: 22px;
        background: #000;
        padding: 10px;
        border-radius: 5px;
        margin-bottom: 15px;
        letter-spacing: 2px;
    }

    button {
        width: 100%;
        padding: 10px;
        font-size: 18px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        background: #4CAF50;
        color: white;
    }

    button:hover {
        opacity: 0.85;
    }
</style>
</head>

<body>

<div class="app">
    <h2>🔐 مولّد الأكواد</h2>
    <div id="code">اضغط توليد</div>
    <button onclick="generateCode()">توليد كود</button>
</div>

<script>
    function generateCode() {
        const chars = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
        let code = "";
        let length = 10; // طول الكود

        for (let i = 0; i < length; i++) {
            let randomIndex = Math.floor(Math.random() * chars.length);
            code += chars[randomIndex];
        }

        document.getElementById("code").innerText = code;
    }
</script>

</body>
</html>
