<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Product Architecture</title>

<style>

body{
font-family: Arial, sans-serif;
background:#f4f4f4;
margin:0;
}

.header{
background:#2c3e50;
color:white;
text-align:center;
padding:25px;
font-size:28px;
font-weight:bold;
}

.container{
width:90%;
margin:auto;
margin-top:30px;
background:white;
padding:25px;
box-shadow:0 0 10px rgba(0,0,0,0.2);
}

h2{
color:#2c3e50;
margin-top:30px;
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

</style>
</head>

<body>

<div class="header">
Product Architecture
</div>

<div class="container">

<h2>Activity 2.1 – Functional Clustering</h2>
<img width="1394" height="677" alt="image" src="https://github.com/user-attachments/assets/47c676b3-7cb1-4450-833f-7ab8ae1d861f" />


<table>

<tr>
<th>Cluster</th>
<th>Description</th>
</tr>

<tr>
<td>Indication Unit</td>
<td>Displays scanning status and alerts to the user</td>
</tr>

<tr>
<td>Input Output Unit</td>
<td>Handles user commands and transfers scanning data</td>
</tr>

<tr>
<td>Table Unit</td>
<td>Supports the object and rotates it during scanning</td>
</tr>

<tr>
<td>Camera Positioning Unit</td>
<td>Adjusts and aligns the camera and sensors</td>
</tr>

<tr>
<td>Support System</td>
<td>Provides mechanical support and stability</td>
</tr>

</table>



<h2>Activity 2.2 – Subsystem List</h2>

<table>

<tr>
<th>SL No</th>
<th>Subsystem</th>
</tr>

<tr>
<td>1</td>
<td>Indication Unit</td>
</tr>

<tr>
<td>2</td>
<td>Input Output Unit</td>
</tr>

<tr>
<td>3</td>
<td>Table Unit</td>
</tr>

<tr>
<td>4</td>
<td>Camera Positioning Unit</td>
</tr>

<tr>
<td>5</td>
<td>Support System</td>
</tr>

</table>



<h2>Activity 3 – Interaction Details</h2>

<table>

<tr>
<th>Subsystem 1</th>
<th>Subsystem 2</th>
<th>Spatial</th>
<th>Data</th>
<th>Material</th>
</tr>

<tr>
<td>Subsystem 1</td>
<td>Subsystem 2</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>

<tr>
<td>Subsystem 1</td>
<td>Subsystem 3</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>

<tr>
<td>Subsystem 1</td>
<td>Subsystem 4</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>

<tr>
<td>Subsystem 2</td>
<td>Subsystem 3</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>

<tr>
<td>Subsystem 2</td>
<td>Subsystem 4</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
</tr>

<tr>
<td>Subsystem 3</td>
<td>Subsystem 5</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
</tr>

<tr>
<td>Subsystem 4</td>
<td>Subsystem 5</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
</tr>

<tr>
<td>Subsystem 5</td>
<td>Subsystem 1</td>
<td>Yes</td>
<td>No</td>
<td>Yes</td>
</tr>

</table>

</div>

</body>
</html>