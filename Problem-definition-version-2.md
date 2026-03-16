<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>3D Scanner Constraints</title>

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
    font-size:28px;
    font-weight:bold;
}

.container{
    width:85%;
    margin:40px auto;
    background:white;
    padding:25px;
    box-shadow:0 0 10px rgba(0,0,0,0.2);
}

p{
    font-size:18px;
    line-height:1.6;
}

table{
    width:100%;
    border-collapse:collapse;
    margin-top:20px;
}

th,td{
    border:1px solid #ccc;
    padding:10px;
    font-size:17px;
}

th{
    background:#e6e6e6;
}
</style>

</head>

<body>

<div class="header">
**Problem definition version 2**
</div>

<div class="container">

<p>
Design a semi-automatic 3D scanner machine capable of scanning objects such as plastic,
clay and small objects. The machine should be eco-friendly, portable and include sensors
and a battery as the power source. The machine should have a rotating base for better
scanning. The machine must not exceed the budget of 2000 Rs and the size of 1.5 × 1.5 feet.
It should be able to carry 500 g weight and a maximum object height of 25 cm. The scanner
should have a minimum 12 MP camera and scan one object at a time with a scanning accuracy
of 1 mm, and the scanning time should not exceed 3 minutes per object.
</p>

<table>

<tr>
<th>Sl No</th>
<th>Constraint</th>
<th>Value</th>
</tr>

<tr>
<td>1</td>
<td>Maximum Budget</td>
<td>Up to 2000 Rs</td>
</tr>

<tr>
<td>2</td>
<td>Machine Size</td>
<td>1.5 × 1.5 feet</td>
</tr>

<tr>
<td>3</td>
<td>Maximum Object Weight</td>
<td>500 g</td>
</tr>

<tr>
<td>4</td>
<td>Maximum Object Height</td>
<td>25 cm</td>
</tr>

<tr>
<td>5</td>
<td>Camera Resolution</td>
<td>Minimum 12 MP</td>
</tr>

<tr>
<td>6</td>
<td>Objects Scanned at Once</td>
<td>1</td>
</tr>

<tr>
<td>7</td>
<td>Scanning Accuracy</td>
<td>1 mm</td>
</tr>

<tr>
<td>8</td>
<td>Maximum Scanning Time</td>
<td>3 minutes</td>
</tr>

</table>

</div>

</body>
</html>