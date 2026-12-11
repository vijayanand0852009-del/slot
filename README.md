# Ex03 Time Table
## Date:11/12/2026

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
        <title>project</title>
    </head>
    <body>
        <h2>VIJAY ANAND(26012791)</h2>
        <img src="c:\Users\acer\Downloads\sec-logo-01as.png" alt="c:\Users\acer\Downloads\sec-logo-01as.png" height="15%" width="70%" align="center">

        <table bgcolor="YELLOW" border="5px" align="center" height="30%" width="70%">
            <caption align="center">MY TIMETABLE _VIJAY ANAND(26012791)</caption>
            <tr bgcolor="blue">
                <th>Day/Time</th>
                <th>MON</th>
                <th>TUE</th>
                <th>WED</th>
                <th>THU</th>
                <th>FRI</th>
            </tr>
            <tr>
                <th bgcolor="blue">8-9.30</th>
                <td>PY</td>
                <td>CL</td>
                <td>FREE</td>
                <td>CA</td>
                <td>FWAD</td>
            </tr>
            <tr>
                <th bgcolor="blue">9.45-11.15</th>
                <td>FREE</td>
                <td>PY</td>
                <td>FWAD</td>
                <td>CA</td>
                <td>CDS</td>
            </tr>
            <tr>
                <th bgcolor="blue">12-1</th>
                <td colspan="5">LUNCH</td>
            </tr>
            <tr>
                <th bgcolor="blue">1-2.45</th>
                <td colspan="2">FREE</td>
                <td>EDM</td>
                <td>CDS</td>
                <td>FWAD</td>
            </tr>
            <tr>
                <th bgcolor="blue">3-4.30</th>
                <td colspan="2">FREE</td>
                <td>EDM</td>
                <td>CA</td>
                <td>CL</td>
            </tr>
        </table>

        <table border="5px" align="center" height="30%" width="70%">
            <tr>
                <th>S.NO</th>
                <td>Subject Code</td>
                <td>Subject name</td>
            </tr>
            <tr>
                <th>1</th>
                <td>19AI414</td>
                <td>FWAD (Web Application)</td>
            </tr>
            <tr>
                <th>2</th>
                <td>19A301</td>
                <td>PY (Python)</td>
            </tr>
            <tr>
                <th>3</th>
                <td>19CS305</td>
                <td>CA</td>
            </tr>
            <tr>
                <th>4</th>
                <td>19CS418</td>
                <td>CL (Cyber Law)</td>
            </tr>
            <tr>
                <th>5</th>
                <td>19AI302</td>
                <td>EDM</td>
            </tr>
            <tr>
                <th>6</th>
                <td>260ODJ031</td>
                <td>CDS</td>
            </tr>
        </table>
    </body>
</html>
```

## OUTPUT
![alt text](<Screenshot (10).png>)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
