<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3D Scanner Design Evaluation</title>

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
}

th{
    background:#e6e6e6;
}

.design{
    border:2px dashed #999;
    padding:20px;
    margin-top:20px;
    text-align:center;
}

img{
    max-width:400px;
}
</style>

</head>

<body>

<div class="header">
3D Scanner Design Evaluation
</div>

<div class="container">

<h2>Task 1 – Assign Weights to Objectives</h2>

<table>
<tr>
<th>Objectives</th>
<th>Weights</th>
</tr>

<tr>
<td>Stability of system</td>
<td>9</td>
</tr>

<tr>
<td>Portability</td>
<td>6</td>
</tr>

<tr>
<td>Quality of 3D image</td>
<td>7</td>
</tr>

<tr>
<td>Scanning Accuracy</td>
<td>8</td>
</tr>

<tr>
<td>Cost</td>
<td>6</td>
</tr>

</table>


<h2>Task 2 – Pugh Chart</h2>

<table>

<tr>
<th>Design Objectives</th>
<th>Weights</th>
<th>Design 1</th>
<th>Design 2</th>
<th>Design 3</th>
<th>Design 4</th>
<th>Design 5</th>
</tr>

<tr>
<td>Stability</td>
<td>9</td>
<td>++</td>
<td>Datum</td>
<td>-</td>
<td>+</td>
<td>0</td>
</tr>

<tr>
<td>Portability</td>
<td>6</td>
<td>+</td>
<td>Datum</td>
<td>-</td>
<td>+</td>
<td>0</td>
</tr>

<tr>
<td>Quality of 3D image</td>
<td>7</td>
<td>+</td>
<td>Datum</td>
<td>+</td>
<td>0</td>
<td>+</td>
</tr>

<tr>
<td>Scanning Accuracy</td>
<td>8</td>
<td>++</td>
<td>Datum</td>
<td>+</td>
<td>0</td>
<td>+</td>
</tr>

<tr>
<td>Cost</td>
<td>6</td>
<td>0</td>
<td>Datum</td>
<td>-</td>
<td>0</td>
<td>--</td>
</tr>

<tr>
<td>Total</td>
<td></td>
<td>47</td>
<td>0</td>
<td>-6</td>
<td>15</td>
<td>3</td>
</tr>

</table>

<h2>Task 3 – Justification for Scores</h2>

<table>

<tr>
<th>Design No</th>
<th>Objective</th>
<th>Score Allocated</th>
<th>Justification</th>
</tr>

<!-- Design 1 -->

<tr>
<td>1</td>
<td>Stability of system</td>
<td>++</td>
<td>Rigid frame and structural support provide stable scanning.</td>
</tr>

<tr>
<td>1</td>
<td>Portability</td>
<td>+</td>
<td>Easier to move due to compact structure.</td>
</tr>

<tr>
<td>1</td>
<td>Quality of 3D image</td>
<td>+</td>
<td>High resolution capture provides better object details.</td>
</tr>

<tr>
<td>1</td>
<td>Scanning accuracy</td>
<td>++</td>
<td>Combination of laser line projection and stereo cameras provides higher precision.</td>
</tr>

<tr>
<td>1</td>
<td>Cost</td>
<td>0</td>
<td>Comparable to the second design.</td>
</tr>


<!-- Design 2 -->

<tr>
<td>2</td>
<td>Stability of system</td>
<td>Datum</td>
<td>Moderate stability with balanced structural support.</td>
</tr>

<tr>
<td>2</td>
<td>Portability</td>
<td>Datum</td>
<td>Medium size structure allows reasonable portability.</td>
</tr>

<tr>
<td>2</td>
<td>Quality of 3D image</td>
<td>Datum</td>
<td>Dual stereo cameras provide standard image quality.</td>
</tr>

<tr>
<td>2</td>
<td>Scanning accuracy</td>
<td>Datum</td>
<td>Laser line and stereo cameras provide basic scanning accuracy.</td>
</tr>

<tr>
<td>2</td>
<td>Cost</td>
<td>Datum</td>
<td>Moderate cost design.</td>
</tr>


<!-- Design 3 -->

<tr>
<td>3</td>
<td>Stability of system</td>
<td>-</td>
<td>Scissor lift mechanism causes unstable positioning.</td>
</tr>

<tr>
<td>3</td>
<td>Portability</td>
<td>-</td>
<td>Complex mechanisms reduce portability.</td>
</tr>

<tr>
<td>3</td>
<td>Quality of 3D image</td>
<td>+</td>
<td>White light projection improves object detail capture.</td>
</tr>

<tr>
<td>3</td>
<td>Scanning accuracy</td>
<td>+</td>
<td>Multiple sensors and camera placement increase accuracy.</td>
</tr>

<tr>
<td>3</td>
<td>Cost</td>
<td>-</td>
<td>Additional mechanisms increase cost.</td>
</tr>


<!-- Design 4 -->

<tr>
<td>4</td>
<td>Stability of system</td>
<td>+</td>
<td>Good mechanical support improves stability.</td>
</tr>

<tr>
<td>4</td>
<td>Portability</td>
<td>+</td>
<td>Compact base improves portability.</td>
</tr>

<tr>
<td>4</td>
<td>Quality of 3D image</td>
<td>0</td>
<td>Similar image quality to Design 2.</td>
</tr>

<tr>
<td>4</td>
<td>Scanning accuracy</td>
<td>0</td>
<td>Scanning accuracy similar to Design 2.</td>
</tr>

<tr>
<td>4</td>
<td>Cost</td>
<td>0</td>
<td>Uses simple mechanical components.</td>
</tr>


<!-- Design 5 -->

<tr>
<td>5</td>
<td>Stability of system</td>
<td>0</td>
<td>Stable positioning enables reliable scanning.</td>
</tr>

<tr>
<td>5</td>
<td>Portability</td>
<td>0</td>
<td>Tripod stand and extra elements increase size.</td>
</tr>

<tr>
<td>5</td>
<td>Quality of 3D image</td>
<td>+</td>
<td>Advanced sensing improves image quality.</td>
</tr>

<tr>
<td>5</td>
<td>Scanning accuracy</td>
<td>+</td>
<td>Laser sensors, DMD and cameras provide high precision scanning.</td>
</tr>

<tr>
<td>5</td>
<td>Cost</td>
<td>--</td>
<td>DMD, infrared cameras and advanced sensors increase cost.</td>
</tr>

</table>












<h2>Task 2 – Design Concepts</h2>

<div class="design">
<h3>Design 1</h3>
<p>
<img width="437" height="631" alt="image" src="https://github.com/user-attachments/assets/be4c5a7b-3dbf-4964-b6ef-669f2adb91ef" />
</p>
<img src="design1.png" alt="Design 1">
</div>

<div class="design">
<h3>Design 2</h3>
<p>
<img width="439" height="497" alt="image" src="https://github.com/user-attachments/assets/1801f90f-7387-4221-8c58-6f56eb8dde1b" />
</p>
<img src="design2.png" alt="Design 2">
</div>

<div class="design">
<h3>Design 3</h3>
<p>
<img width="433" height="643" alt="image" src="https://github.com/user-attachments/assets/101486cd-14d4-4fce-84f8-b8b4fe33629e" />
</p>
<img src="design3.png" alt="Design 3">
</div>

<div class="design">
<h3>Design 4</h3>
<p>
<img width="507" height="672" alt="image" src="https://github.com/user-attachments/assets/504f6096-6e89-48a4-acb9-9cc4564f0064" />
</p>
<img src="design4.png" alt="Design 4">
</div>

<div class="design">
<h3>Design 5</h3>
<p>
<img width="522" height="651" alt="image" src="https://github.com/user-attachments/assets/92561f7a-e0c5-4026-89da-2f5741780711" />
</p>
<img src="design5.png" alt="Design 5">
</div>

</div>

</body>
</html>