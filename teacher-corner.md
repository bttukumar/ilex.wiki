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
    }
    
    section p {
      margin-bottom: 10px;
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
      animation: animateBackground 20s linear infinite;
      background-image: url("file:///C:/Users/admin/Pictures/2023_02_16_19_30_IMG_0004.JPG");
      background-size: cover;
    }
    
    @keyframes animateBackground {
      0% {
        background-position: 0 0;
      }
      100% {
        background-position: 200% 0;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>iLex Public School</h1>
  </header>
  
  <section id="admissions">
    <h2>Admissions</h2>
    <p>Welcome to iLex Public School! We offer admissions for students of all levels. Apply now to join our educational community.</p>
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
    <p>Access resources, lesson plans, and important information exclusively for our dedicated teachers.</p>
  </section>
  
  <footer>
    <p>&copy; 2023 iLex Public School. All rights reserved.</p>
  </footer>
  
  <div class="background-animation"></div>
</body>
</html>
