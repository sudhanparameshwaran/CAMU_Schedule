# Ex08 CAMU Schedule using Bootstrap
## Date:06.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
    <head>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
  <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
        <title> My schedule</title>

    </head>
    <body>
        <center>
            <img src="sec-logo.png" width="1100" height="200">
                <h1>My schedule-Sudhan.P(26019297)</h1>

        </center>
        <table class="table table-striped bg-info">
        <thead >
            <tr>
                <th>DAY/TIME</th>
                <th>MONDAY</th>
                <th>TUESDAY</th>
                <th>WEDNESDAY</th>
                <th>THURSDAY</th>
                <th>FRIDAY</th>
                <th>SATURDAY</th>
            </tr>
        </thead>
        <tbody >
            <tr>
                <td>8.00 -- 9.30</td>
                <td>FREE</td>
                <td>MATH-AI </td>
                <td>MATH-AI</td>
                <td>PY</td>
                <td>MATH-AI</td>
                <td>FREE</td>
            </tr>
            <tr>
                  <td>9.45 -- 11.15</td>
                  <td>PY</td>  
                  <td>FWAD</td>
                  <td>FREE</td>
                  <td>PS</td>
                  <td>FWAD</td>
                  <td>DE</td>
            </tr>
            <tr> 
                  <td>11.30 -- 12.15</td>
                  <td>Mentor class</td>
                  <td>FREE</td>
                  <td>Mentor class</td>
                  <td>Mentor class</td>
                  <td>Mentor class</td>
                  <td>Mentor class</td>

            </tr>
            <tr>
                <td>12.15 -- 1.15</td>
                <td>lunch</td>
                <td>lunch</td>
                <td>lunch</td>
                <td>lunch</td>
                <td>lunch</td>
                <td>lunch</td>
             </tr>
             <tr>
                <td>1.15 -- 2.45</td>
                <td>FWAD</td>
                <td>DE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>PS</td>

             </tr>
             <tr>
                <td>3.00 -- 4.30</td>
                <td>FREE</td>
                <td>PY</td>
                <td>BEEE</td>
                <td>FREE</td>
                <td>FREE</td>
                <td>FREE</td>
             </tr>
        
        </tbody>
        </table>
        <br>
        <table class="table table-border bg-success">
          <thead class="bg-info">
            <tr>
                <th>S.NO.</th>
                <th>SUBJECT CODE</th>
                <th>SUBJECT NAME</th>
            </tr>
          </thead>
          <tbody >
            <tr>
                <td>1</td>
                <td>19AI414</td>
                <td>Fundamental of web application(FWAD)</td>
            </tr>
            <tr>
                  <td>2</td>
                  <td>19AI220</td>
                  <td>Mathematics for Artificial intelligence(MATH-AI)</td> 
            </tr>
            <tr>
                 <td>3</td>
                 <td>19EE404</td>
                 <td>Digital Electronic(DE)</td>

            </tr>
            <tr>
                  <td>4</td>
                  <td>26ODJ131</td>
                  <td>Public Speaking(PS)</td> 
            </tr>
            <tr>
                 <td>5</td>
                 <td>19CS305</td>
                 <td>Python Programming(PY)</td>  
            </tr>
            <tr>
                 <td>6</td>
                 <td>19AI414</td>
                 <td>Basic Electrical, Electronics and Measurement Engineering(BEE)</td>  
            </tr>
          </tbody>
    </table>
    </body>
</html>

```

## OUTPUT:

![alt text](image.png)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
