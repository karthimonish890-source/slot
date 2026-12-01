# Ex03 Time Table
## Date:1/12/2026
## reg no: 26012370

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
<head>
    <title>Weekly Class Timetable</title>
</head>

<body>

<center>
    <img src="/static/logo.png" height="100" width="540">
</center>
<p>ODD-JUNIOR | 2026–2027 | Monday to Saturday</p>

<table class="session">

<tr>
<th>SESSION</th>
<th>TIME</th>
</tr>

<tr>
<td><b>Session 1</b></td>
<td>8:00 AM – 9:30 AM</td>
</tr>

<tr>
<td><b>Session 2</b></td>
<td>9:45 AM – 11:15 AM</td>
</tr>

<tr>
<td><b>Session 3</b></td>
<td>1:15 PM – 2:45 PM</td>
</tr>

<tr>
<td><b>Session 4</b></td>
<td>3:00 PM – 4:30 PM</td>
</tr>

</table>

<table>

<tr>
<th>DAY</th>
<th>SUBJECTS (as shown in the shared timetable)</th>
</tr>

<tr>
<td class="day">Monday</td>
<td class="subjects">
Python Programming<br>
Engineering Design and Modelling
</td>
</tr>

<tr>
<td class="day">Tuesday</td>
<td class="subjects">
Python Programming<br>
Fundamentals of Web Application Development<br>
Engineering Design and Modelling
</td>
</tr>

<tr>
<td class="day">Wednesday</td>
<td class="subjects">
Python Programming<br>
Fundamentals of Web Application Development
</td>
</tr>

<tr>
<td class="day">Thursday</td>
<td class="subjects">
Communicative English<br>
Statistics and Numerical Methods
</td>
</tr>

<tr>
<td class="day">Friday</td>
<td class="subjects">
Statistics and Numerical Methods<br>
Basic Electrical, Electronics and Measurement Engineering
</td>
</tr>

<tr>
<td class="day">Saturday</td>
<td class="subjects">
Communicative English
</td>
</tr>

</table>

</body>
</html>


```

## OUTPUT

![alt text](<Screenshot 2026-12-01 175839.png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
