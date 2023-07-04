<!DOCTYPE html>
<html>
<head>
  <title>iLex Public School</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f5f5f5;
      overflow: hidden;
    }
    
    header {
      background-color: red;
      color: #fff;
      padding: 10px;
      text-align: center;
    }
    
    h1 {
      font-size: 32px;
      font-weight: bold;
    }
    
    section {
      padding: 20px;
    }
    
    section h2 {
      font-weight: bold;
      color: white;
      font-size: 24px;
    }
    
    section p {
      margin-bottom: 10px;
      color: white;
      font-size: 16px;
    }
    
    footer {
      background-color: #333;
      color: #fff;
      padding: 10px;
      text-align: center;
    }
    
    .background-animation {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      z-index: -1;
      animation: animateBackground 10s linear infinite;
      background-image: url("file:///C:/Users/admin/Pictures/2023_02_16_19_30_IMG_0004.JPG"), url("file:///C:/Users/admin/Pictures/2023_02_17_09_11_IMG_0005.JPG");
      background-size: cover;
    }
    
    @keyframes animateBackground {
      0% {
        background-position: 0 0, 0 0;
      }
      25% {
        background-position: 200% 0, 0 0;
      }
      50% {
        background-position: 200% 0, 200% 0;
      }
      75% {
        background-position: 0 0, 200% 0;
      }
      100% {
        background-position: 0 0, 0 0;
      }
    }
    
    .form-container {
      display: flex;
      flex-direction: row;
      align-items: center;
      justify-content: center;
    }
    
    .form-container label {
      display: inline-block;
      width: 120px;
      font-weight: bold;
      margin-right: 10px;
    }
    
    .form-container input {
      width: 200px;
      margin-bottom: 10px;
    }
  </style>
</head>
<body>
  <header>
    <h1>iLex Public School</h1>
  </header>
  
  <section id="admissions">
    <h2>Admissions</h2>
    <form class="form-container">
      <label for="student-name">Student's Name:</label>
      <input type="text" id="student-name" name="student-name" required>
      <br>
      <label for="parent-name">Parent's Name:</label>
      <input type="text" id="parent-name" name="parent-name" required>
      <br>
      <label for="village">Village:</label>
      <input type="text" id="village" name="village" required>
      <br>
      <label for="scheduled-date">Scheduled Date:</label>
      <input type="date" id="scheduled-date" name="scheduled-date" required>
      <br>
      <label for="contact-no">Contact No:</label>
      <input type="tel" id="contact-no" name="contact-no" pattern="[0-9]{10}" required>
      <br>
      <input type="submit" value="Submit">
    </form>
  </section>
  
  <section id="examinations">
    <h2>Examinations</h2>
    <p>Stay updated with our examination schedule. Prepare yourself for upcoming tests and excel in your studies.</p>
  </section>
  
  <section id="results">
    <h2>Results</h2>
    <p>Check your examination results online. We believe in providing transparent and accurate assessments.</p>
  </section>
  
  <section id="teacher-corner">
    <h2>Teacher's Corner</h2>
    <form class="form-container">
      <label for="teacher-name">Teacher's Name:</label>
      <input type="text" id="teacher-name" name="teacher-name" required>
      <br>
      <label for="class-teacher">Class Teacher:</label>
      <input type="text" id="class-teacher" name="class-teacher" required>
      <br>
      <label for="subject-teacher">Subject Teacher:</label>
      <input type="text" id="subject-teacher" name="subject-teacher" required>
      <br>
      <input type="submit" value="Submit">
    </form>
  </section>
  
  <footer>
    <p>&copy; 2023 iLex Public School. All rights reserved.</p>
  </footer>
  
  <div class="background-animation"></div>
</body>
</html>
