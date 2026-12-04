<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Lily Point-Lines</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;800&display=swap" rel="stylesheet">
<style>
  html,body{margin:0;height:100%;background:#000;overflow:hidden}
  canvas{position:fixed;inset:0;width:100%;height:100%;display:block}
</style>
</head>
<body>
<canvas id="gl"></canvas>

<div style="
position:fixed;
bottom:9%;
left:0;
width:100%;
padding:0 16px;
box-sizing:border-box;
text-align:center;
z-index:10;
color:white;
direction:rtl;
font-family:'Cairo',Tahoma,Arial,sans-serif;
pointer-events:none;
">
  <h1 style="
  color:#ff5b91;
  font-size:clamp(26px,4.2vw,50px);
  font-weight:800;
  text-shadow:0 0 15px #ff2875, 0 0 30px #ff2875;
  margin:0 0 10px;
  ">
    إلى أميرة 🌸
  </h1>
  <p style="
  font-size:clamp(18px,2.6vw,30px);
  font-weight:600;
  color:white;
  text-shadow:0 0 12px #ff5b91;
  margin:0;
  ">
    أنتِ اسمٌ على مُسمّى ❤️
  </p>
</div>

<script>
const TAU = Math.PI * 2;
const cv = document.getElementById('gl');
const gl = cv.getContext('webgl', { antialias: true, alpha: false, preserveDrawingBuffer: true });

let _s = 20261110;
function rand() { _s = (_s * 1664525 + 1013904223) >>> 0