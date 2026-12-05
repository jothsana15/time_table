# Ex04 Time Table
# Date:
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
```
<!DOCTYPE html>
<html>
<head>
<title>Slot Time Table</title>
</head>
<body>
<h2>SLOT TIME TABLE</h2>
<table border="1">
<tr>
<th>Day</th>
<th>8-10</th>
<th>10-12</th>
<th>12-1</th>
<th>1-3</th>
<th>3-5</th>
</tr>
<tr>
<td>Monday</td>
<td>Free Slot</td>
<td>Web App</td>
<td rowspan="6">Lunch</td>
<td>Python</td>
<td>Free Slot</td>
</tr>
</table>
</body>
</html>
```
# OUTPUT
<img width="1068" height="802" alt="Screenshot 2026-12-03 194125" src="https://github.com/user-attachments/assets/ed3daa81-e34e-449f-9f9e-5c07779b7c17" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
