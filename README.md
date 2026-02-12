<!DOCTYPE html>
<html>
<head>
    <title>İnternet Öldü mü Lan?</title>
    <style>
        body { 
            margin: 0; 
            height: 100vh; 
            background: black; 
            color: lime; 
            font-family: 'Courier New', monospace; 
            display: flex; 
            flex-direction: column; 
            justify-content: center; 
            align-items: center; 
            overflow: hidden;
            cursor: pointer;
        }
        h1 {
            font-size: 3em;
            animation: blink 0.5s infinite;
        }
        @keyframes blink {
            50% { opacity: 0; }
        }
    </style>
</head>
<body onclick="alert('Daha çok beklersin! 😂')">
    <h1>Bağlantı Hatası!</h1>
    <p>İnternet bağlantınız koptu.</p>
</body>
</html>
