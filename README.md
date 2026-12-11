# Ex08 CAMU Schedule using Bootstrap
## Date:11.12.2026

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
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CAMU Schedule</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="d-flex flex-column min-vh-100 bg-light">
  <!-- Navigation bar -->
  <nav class="navbar navbar-expand-md navbar-dark bg-primary">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#">CAMU Schedule</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
              data-bs-target="#menu" aria-controls="menu" aria-expanded="false"
              aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="menu">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link active" href="#timetable">Timetable</a></li>
        </ul>
      </div>
    </div>
  </nav>
  <!-- Main content -->
  <main class="container my-4 flex-grow-1" id="timetable">
    <h1 class="h3 text-center mb-2">Daily Class Timetable</h1>
    <p class="text-center text-muted mb-4">B.Tech Artificial Intelligence and Data Science, First Year</p>
    <div class="table-responsive shadow-sm">
      <table class="table table-bordered table-striped table-hover text-center align-middle bg-white mb-0">
        <thead class="table-dark">
          <tr>
            <th scope="col">Period</th>
            <th scope="col">Time</th>
            <th scope="col">Subject</th>
            <th scope="col">Faculty</th>
            <th scope="col">Room</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">1</th>
            <td class="text-nowrap">08:00 - 08:50</td>
            <td>Engineering Mathematics</td>
            <td>Faculty A</td>
            <td>101</td>
          </tr>
          <tr>
            <th scope="row">2</th>
            <td class="text-nowrap">08:50 - 09:40</td>
            <td>Python Programming</td>
            <td>Faculty B</td>
            <td>102</td>
          </tr>
          <tr class="table-warning">
            <td colspan="5" class="fw-semibold">Break (09:40 - 10:00)</td>
          </tr>
          <tr>
            <th scope="row">3</th>
<td class="text-nowrap">10:00 - 10:50</td>
<td>Engineering Physics</td>
<td>Faculty C</td>
<td>103</td>
</tr>
<tr>
<th scope="row">4</th>
<td class="text-nowrap">10:50 - 11:40</td>
<td>Public Speaking</td>
<td>Faculty D</td>
<td>104</td>
</tr>
<tr class="table-warning">
<td colspan="5" class="fw-semibold">Lunch (11:40 - 12:30)</td>
</tr>
<tr>
<th scope="row">5</th>
<td class="text-nowrap">12:30 - 01:20</td>
<td>Web Technology Lab</td>
<td>Faculty E</td>
<td>Lab 1</td>
</tr>
<tr>
<th scope="row">6</th>
<td class="text-nowrap">01:20 - 02:10</td>
<td>Web Technology Lab</td>
<td>Faculty E</td>
<td>Lab 1</td>
</tr>
</tbody>
</table>
</div>
</main>
<!-- Footer -->
<footer class="bg-dark text-white text-center py-3">
<p class="mb-0">Designed by Deepesh G S</p>
</footer>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
~~~

## OUTPUT:
![alt text](<Screenshot 2026-12-11 205318.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
