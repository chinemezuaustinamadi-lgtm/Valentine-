<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <title>Will You Be My Valentine?</title>  
  <style>  
    body {  
      font-family: Arial, sans-serif;  
      background: #ffe6eb;  
      text-align: center;  
      padding-top: 100px;  
    }  
  
    h1 {  
      font-size: 2.2em;  
      margin-bottom: 40px;  
    }  
  
    button {  
      font-size: 18px;  
      padding: 12px 24px;  
      margin: 10px;  
      cursor: pointer;  
      border: none;  
      border-radius: 8px;  
    }  
  
    #yesBtn {  
      background-color: #ff4d6d;  
      color: white;  
      font-size: 20px;  
    }  
  
    #noBtn {  
      background-color: #999;  
      color: white;  
    }  
  </style>  
</head>  
<body>  
  
  <h1>Will you be my Valentine? ❤️</h1>  
  
  <button id="yesBtn" onclick="yesClicked()">Yes 💘</button>  
  <button id="noBtn" onclick="noClicked()">No 🙃</button>  
  
  <script>  
    let yesSize = 20;  
  
    function noClicked() {  
      yesSize += 15;  
      const yesBtn = document.getElementById("yesBtn");  
      yesBtn.style.fontSize = yesSize + "px";  
      yesBtn.style.padding = (yesSize / 2) + "px " + (yesSize) + "px";  
  
      if (yesSize > 120) {  
        document.getElementById("noBtn").style.display = "none";  
      }  
    }  
  
    function yesClicked() {  
      document.body.innerHTML =  
        "<h1>Yay! 💖 I knew you'd say yes 🥰</h1>";  
    }  
  </script>  
  
</body>  
</html>  
