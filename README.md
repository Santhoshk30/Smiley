# Ex07 Smiley Drawing using HTML5 Canvas
## Date:8-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
<head>
    <title>Santhosh Smiley Face</title>
</head>
<body bgcolor="lavender">
    <center>
        <canvas id="myCanvas" width="450" height="450"></canvas>
    </center>
    <h1 align="center" style="color:darkblue; font-family:Arial;">SANTHOSH K</h1>
    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");
        
        ctx.beginPath();
        ctx.arc(225, 225, 180, 0, 2 * Math.PI);
        ctx.fillStyle = "orange";
        ctx.fill();
        ctx.lineWidth = 3;
        ctx.strokeStyle = "black";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(160, 170, 32, 0, 2 * Math.PI);
        ctx.fillStyle = "white";
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(290, 170, 32, 0, 2 * Math.PI);
        ctx.fillStyle = "white";
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(170, 170, 13, 0, 2 * Math.PI);
        ctx.fillStyle = "navy";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(300, 170, 13, 0, 2 * Math.PI);
        ctx.fillStyle = "navy";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(225, 235, 100, 0.2, Math.PI - 0.2);
        ctx.lineWidth = 8;
        ctx.strokeStyle = "brown";
        ctx.lineCap = "round";
        ctx.stroke();cd

        ctx.beginPath();
        ctx.arc(225, 335, 25, 0, Math.PI);
        ctx.fillStyle = "hotpink";
        ctx.fill();
        ctx.lineWidth = 2;
        ctx.strokeStyle = "black";
        ctx.stroke();
    </script>
</body>
</html>
```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
