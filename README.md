<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>QR Magic Generator</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:Arial;
background:linear-gradient(135deg,#ff00cc,#3333ff,#00ffee);
background-size:400% 400%;
animation:bg 10s infinite alternate;
}

@keyframes bg{
0%{background-position:left;}
100%{background-position:right;}
}

.container{
width:95%;
max-width:500px;
background:rgba(255,255,255,0.1);
backdrop-filter:blur(20px);
padding:25px;
border-radius:20px;
text-align:center;
box-shadow:0 0 40px rgba(0,0,0,0.4);
}

h1{
color:white;
margin-bottom:20px;
}

input{
width:90%;
padding:12px;
border:none;
border-radius:10px;
font-size:16px;
margin-bottom:15px;
}

button{
padding:12px 20px;
border:none;
border-radius:10px;
margin:5px;
font-size:16px;
cursor:pointer;
}

.generate{
background:#00ffcc;
}

.download{
background:#ffcc00;
}

.share{
background:#ff4d6d;
color:white;
}

#qrcode{
margin-top:20px;
display:flex;
justify-content:center;
}

</style>
</head>

<body>

<div class="container">

<h1>⚡ QR Magic Generator</h1>

<input id="text" placeholder="Enter link or text">

<br>

<button class="generate" onclick="generateQR()">Generate QR</button>

<button class="download" onclick="downloadQR()">Download</button>

<button class="share" onclick="shareQR()">Share</button>

<div id="qrcode"></div>

</div>

<script>

let qr;

function generateQR(){

document.getElementById("qrcode").innerHTML="";

let text=document.getElementById("text").value;

qr=new QRCode(document.getElementById("qrcode"),{
text:text,
width:220,
height:220
});

}

function downloadQR(){

let img=document.querySelector("#qrcode img");

let link=document.createElement("a");
link.href=img.src;
link.download="qrcode.png";
link.click();

}

function shareQR(){

let text=document.getElementById("text").value;

if(navigator.share){

navigator.share({
title:"QR Code",
text:"Scan this QR",
url:text
});

}else{

alert("Sharing not supported on this device");

}

}

</script>

</body>
</html>
