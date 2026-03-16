<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3D Scanner Design Activities</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin:0;
    background:#f4f4f4;
}

.header{
    background:#2c3e50;
    color:white;
    text-align:center;
    padding:30px;
    font-size:30px;
    font-weight:bold;
}

.container{
    width:90%;
    margin:30px auto;
    background:white;
    padding:25px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}

h2{
    margin-top:30px;
    color:#2c3e50;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:15px;
}

th,td{
    border:1px solid #ccc;
    padding:10px;
    text-align:left;
}

th{
    background:#e6e6e6;
}

img{
    display:block;
    margin:auto;
    max-width:80%;
}
</style>

</head>

<body>

<div class="header">
3D Scanner Machine Design Activities
</div>

<div class="container">

<h2>Activity 1 – Functions</h2>

<table>
<tr>
<th>Sl No</th>
<th>Functions from User Perspective</th>
<th>Functions from Designer Perspective</th>
</tr>

<tr><td>1</td><td>Object scanning</td><td>Sense the object</td></tr>
<tr><td>2</td><td>3D model creation</td><td>Project light on the object</td></tr>
<tr><td>3</td><td>Real time monitoring</td><td>Capture image</td></tr>
<tr><td>4</td><td></td><td>Process the object</td></tr>
<tr><td>5</td><td></td><td>Extract shape and size</td></tr>
<tr><td>6</td><td></td><td>Convert to digital 3D model</td></tr>
<tr><td>7</td><td></td><td>Measure dimensions</td></tr>
<tr><td>8</td><td></td><td>Check defects</td></tr>
<tr><td>9</td><td></td><td>Orient the image</td></tr>
<tr><td>10</td><td></td><td>Alert inconvenience</td></tr>
<tr><td>11</td><td></td><td>Map the texture</td></tr>
<tr><td>12</td><td></td><td>Manage rotation speed</td></tr>
<tr><td>13</td><td></td><td>Alert after image formation</td></tr>
<tr><td>14</td><td></td><td>Process the image</td></tr>
<tr><td>15</td><td></td><td>Detect object position</td></tr>
</table>


<h2>Activity 3 – Morphological Chart</h2>

<table>
<tr>
<th>Serial No</th>
<th>Subfunctions</th>
<th>Means 1</th>
<th>Means 2</th>
<th>Means 3</th>
<th>Means 4</th>
<th>Means 5</th>
</tr>

<tr>
<td>1</td>
<td>Fixing & positioning</td>
<td>manual clamp</td>
<td>bush fixing</td>
<td>magnetic base</td>
<td>vacuum holder</td>
<td>tripod stand</td>
</tr>

<tr>
<td>2</td>
<td>Light projection</td>
<td>laser line</td>
<td>structured light</td>
<td>white light</td>
<td>infrared light</td>
<td>Digital Micromirror Device</td>
</tr>

<tr>
<td>3</td>
<td>Sense the object</td>
<td>IR sensors</td>
<td>ultrasonic sensors</td>
<td>stereoscopic sensors</td>
<td>optic sensor</td>
<td>laser sensor</td>
</tr>

<tr>
<td>4</td>
<td>3D model generation</td>
<td>point cloud method</td>
<td>mesh reconstruction</td>
<td>voxel modelling</td>
<td>CAD surface fitting</td>
<td>texture mapping</td>
</tr>

<tr>
<td>5</td>
<td>Manage rotation</td>
<td>manual rotation</td>
<td>motorised rotation</td>
<td>robotic arm rotation</td>
<td>multi-axis rotation</td>
<td>integrated scanner-table</td>
</tr>

<tr>
<td>6</td>
<td>Data processing</td>
<td>embedded processor</td>
<td>external PC</td>
<td>FPGA processing</td>
<td>cloud processing</td>
<td>Iterative Closest Point</td>
</tr>

<tr>
<td>7</td>
<td>Image capturing</td>
<td>single HD camera</td>
<td>dual stereo cameras</td>
<td>depth sensor</td>
<td>LiDAR sensor</td>
<td>infrared camera</td>
</tr>

</table>


<h2>Concept Design</h2>

<table>
<tr>
<th>Serial No</th>
<th>Subfunctions</th>
<th>Concept1</th>
<th>Concept2</th>
<th>Concept3</th>
<th>Concept4</th>
<th>Concept5</th>
</tr>

<tr><td>1</td><td>Fixing & positioning</td><td>magnetic base</td><td>bush fixing</td><td>magnetic base</td><td>manual clamp</td><td>tripod stand</td></tr>
<tr><td>2</td><td>Light projection</td><td>white light</td><td>laser line</td><td>white light projection</td><td>structured light</td><td>DMD</td></tr>
<tr><td>3</td><td>Sensors</td><td>stereoscopic sensor</td><td>ultrasonic sensor</td><td>stereoscopic sensor</td><td>IR sensor</td><td>laser sensor</td></tr>
<tr><td>4</td><td>Image capturing</td><td>dual stereo camera</td><td>dual stereo camera</td><td>depth sensor</td><td>single HD camera</td><td>texture mapping</td></tr>
<tr><td>5</td><td>Manage rotation</td><td>motorised rotation</td><td>motorised rotation</td><td>robotic arm</td><td>manual rotation</td><td>scanner table</td></tr>
<tr><td>6</td><td>Data processing</td><td>cloud processing</td><td>external PC</td><td>external PC</td><td>embedded processor</td><td>ICP</td></tr>
<tr><td>7</td><td>3D model generation</td><td>mesh reconstruction</td><td>point cloud</td><td>voxel modelling</td><td>point cloud method</td><td>infrared camera</td></tr>

</table>


<h2>Activity 2 – Function Tree</h2>

<p style="text-align:center;">Insert your Function Tree diagram below</p>

<img src="function_tree.png" alt="Function Tree Diagram">

</div>

</body>
</html>
<img width="1515" height="615" alt="image" src="https://github.com/user-attachments/assets/8c3293d3-0d32-4db5-915e-d27ddb6d33cc" />
