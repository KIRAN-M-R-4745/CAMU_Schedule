# Ex08 CAMU Schedule using Bootstrap
## Date:7/12/2026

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
        <title>SLOT DETAILS</title>
        <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/css/bootstrap.min.css">
        <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.7.1/jquery.min.js"></script>
        <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.4.1/js/bootstrap.min.js"></script>
    </head>
    <body>
        <h1 class="text-warning">SLOT TIME TABLE-KIRAN(26016835)</h1>
        <table class="table table-bordered table-hover">  
        <tr class="bg-success ">
            <th >DAT/TIME</th>
            <th >MONDAY</th>
            <th >TUESDAY</th>
            <th >WEDNESDAY</th> 
            <th >THURSDAY</th>
            <th >FRIDAY</th>
            <th >SATURDAY</th>
        
        </tr>  
        <tr class="bg-warning">
            <th >8-9:30</th>
            <td >STATS</td>
            <td >FREE SLOT</td>
            <td >STATS</td>
            <td >PYTHON</td>
            <td >PYTHON</td>
            <td >CA</td>
        </tr> 
        <tr class="bg-success">
            <th >9:45-11:15</th>
            <td >PYTHON</td>
            <td >FWAP</td>
            <td >FREE SLOT</td>
            <td >CA</td>
            <td >FWAP</td>
            <td >BEEE</td>
        </tr>
        <tr class="bg-info">
             <th >11:15-1:15</th>
             <td >LUNCH BREAK</td>
          

        </tr>
        <tr class="bg-warning">
             <th >1:15-2:45</th>
             <td >FWAP</td>
             <td >DE</td>
             <td >FREE SLOT</td>
             <td >EDM</td>
             <td >FREE SLOT</td>
             <td >DE</td>

        </tr>
        <tr class="bg-primary">
             <th >3-4:30</th>
             <td >FREE SLOT</td>
             <td >FREE SLOT</td>
             <td >EDM</td>
             <td >FREE SLOT</td>
             <td >FREE SLOT</td>
             <td >FREE SLOT</td>

        </tr>
        </table>
        <table class="table table-bordered table-dark table-hover">
            <tr class="bg-danger">
             <th>S.NO</th>
             <th>SUBJECT CODE</th>
             <th>SUBJECT NAME</th>
           
            </tr>
            <tr class="bg-info">
             <th>1.</th>
             <td>19MA211</td>
             <td>Statistics and Numerical Methods(STATS)</td>
            </tr>
            <tr class="bg-danger">
             <th>2.</th>
             <td>19AI302</td>
             <td> Engineering Design and Modelling(EDM)</td>
            </tr>
            <tr class="bg-warning">
             <th>3.</th>
             <td>19AI414</td>
             <td>Fundamentals of Web Application Development(FWAP)</td>
            </tr>
            <tr class="bg-primary">
             <th>4.</th>
             <td>19EE305</td>
             <td>Basic Electrical, Electronics and Measurement Engineering(BEEE)</td>
            </tr>

            <tr class="bg-success">
             <th>5.</th>
             <td>19AI301 </td>
             <td>Python Programming(PYTHON)</td>
            </tr>
            <tr class="bg-info">
             <th>6.</th>
             <td>19EE404</td>
             <td>Digital Electronics(DE)</td>
            </tr>
            <tr class="bg-warning">
             <th>7.</th>
             <td>19CS305 </td>
             <td>Computer Architecture(CA)</td>
            </tr>
        </table>
    </body>

</html>
```

## OUTPUT:
![alt text](<Screenshot (39).png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
