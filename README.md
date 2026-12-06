# Ex02 Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Slot Time Table</title>
  <style>
    :root {
      --navy: #14325c;
      --text: #1f2933;
      --muted: #5f6b7a;
      --border: #cfd6df;
      --band: #f3f6fa;
      --free: #fafbfc;
      --lunch: #eef1f5;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: "Segoe UI", Arial, Helvetica, sans-serif;
      color: var(--text);
      background: #ffffff;
      line-height: 1.35;
    }

    header {
      background: var(--navy);
      color: #ffffff;
      padding: 10px 32px;
      display: flex;
      justify-content: center;
      gap: 20px;
    }
    header img {
      height: 52px;
      width: auto;
      background: #ffffff;
      padding: 4px 8px;
      border-radius: 4px;
      display: block;
    }
    header h1 { margin: 0; font-size: 1.25rem; font-weight: 600; }
    header p { margin: 0; font-size: 0.82rem; opacity: 0.85; }

    main { max-width: 1100px; margin: 0 auto; padding: 16px 24px 12px; }

    h2 {
      font-size: 1rem;
      color: var(--navy);
      margin: 0 0 8px;
      padding-bottom: 4px;
      border-bottom: 2px solid var(--navy);
    }
    section + section { margin-top: 16px; }

    .details {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px 24px;
      background: var(--band);
      border: 1px solid var(--border);
      padding: 8px 16px;
      margin: 0 0 16px;
    }
    .details dt { font-size: 0.72rem; color: var(--muted); margin: 0; }
    .details dd { margin: 0; font-weight: 600; font-size: 0.92rem; }

    .scroll { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; }
    th, td {
      border: 1px solid var(--border);
      padding: 6px 8px;
      text-align: center;
      font-size: 0.85rem;
    }
    thead th { background: var(--navy); color: #ffffff; font-weight: 600; }
    tbody th { background: var(--band); color: var(--navy); text-align: left; }
    .slots { min-width: 780px; }
    .free { background: var(--free); color: var(--muted); }
    .lunch { background: var(--lunch); color: var(--muted); font-style: italic; }

    .subjects td:first-child, .subjects th:first-child { width: 70px; }
    .subjects td:nth-child(3), .subjects th:nth-child(3) { text-align: left; }

    footer {
      border-top: 1px solid var(--border);
      padding: 8px 24px;
      text-align: center;
      font-size: 0.75rem;
      color: var(--muted);
    }

    @media (max-width: 700px) {
      .details { grid-template-columns: repeat(2, 1fr); }
    }
  </style>
</head>
<body>

  <header>
    <img src="logo.png" alt="Saveetha Engineering College logo">
    <div>
      <h1>Saveetha Engineering College</h1>
      <p>Department of Artificial Intelligence and Data Science</p>
    </div>
  </header>

  <main>

    <dl class="details">
      <div><dt>Name</dt><dd>Samhitha N</dd></div>
      <div><dt>Register Number</dt><dd>26017264</dd></div>
      <div><dt>Branch</dt><dd>B.Tech AI&amp;DS</dd></div>
      <div><dt>Year</dt><dd>First Year</dd></div>
    </dl>

    <section>
      <h2>Slot Time Table</h2>
      <div class="scroll">
        <table class="slots">
          <thead>
            <tr>
              <th>Day / Time</th>
              <th>8:00 – 9:30</th>
              <th>9:45 – 11:15</th>
              <th>11:30 – 12:15</th>
              <th>12:15 – 1:00</th>
              <th>1:15 – 2:45</th>
              <th>3:00 – 4:30</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <th scope="row">Monday</th>
              <td>Python</td><td>FWAD</td><td>Math</td>
              <td class="lunch">Lunch Break</td><td>EDM</td><td class="free">Free Slot</td>
            </tr>
            <tr>
              <th scope="row">Tuesday</th>
              <td>CLC</td><td>Python</td><td>FWAD</td>
              <td class="lunch">Lunch Break</td><td>Math</td><td class="free">Free Slot</td>
            </tr>
            <tr>
              <th scope="row">Wednesday</th>
              <td>EDM</td><td>BEEE</td><td>Python</td>
              <td class="lunch">Lunch Break</td><td>CLC</td><td class="free">Free Slot</td>
            </tr>
            <tr>
              <th scope="row">Thursday</th>
              <td>Math</td><td>FWAD</td><td>BEEE</td>
              <td class="lunch">Lunch Break</td><td>Python</td><td class="free">Free Slot</td>
            </tr>
            <tr>
              <th scope="row">Friday</th>
              <td>FWAD</td><td>EDM</td><td>CLC</td>
              <td class="lunch">Lunch Break</td><td>BEEE</td><td class="free">Free Slot</td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <section>
      <h2>Subject List</h2>
      <div class="scroll">
        <table class="subjects">
          <thead>
            <tr><th>S.No</th><th>Subject Code</th><th>Subject Name</th></tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>19AI301</td><td>Python Programming (Python)</td></tr>
            <tr><td>2</td><td>19AI414</td><td>Fundamentals of Web Application Development (FWAD)</td></tr>
            <tr><td>3</td><td>19MA201</td><td>Calculus and Matrix Algebra (Math)</td></tr>
            <tr><td>4</td><td>19AI302</td><td>Engineering Design and Modelling (EDM)</td></tr>
            <tr><td>5</td><td>19CS418</td><td>Cyber Law and Compliance (CLC)</td></tr>
            <tr><td>6</td><td>19EE305</td><td>Basic Electrical, Electronic and Measurement (BEEE)</td></tr>
          </tbody>
        </table>
      </div>
    </section>

  </main>

  <footer>Slot Time Table, Saveetha Engineering College</footer>

</body>
</html>

```

## OUTPUT

![alt text]({4C7B1C52-3697-4175-81E7-A90F29A63A1E}.png)

## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
