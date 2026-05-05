portfolio
index.html<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Portfolio</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Arial', sans-serif;
    }

    body {
      background: #ffffff;
      color: #111;
      line-height: 1.6;
    }

    header {
      display: flex;
      justify-content: space-between;
      padding: 20px 50px;
      border-bottom: 1px solid #ddd;
    }

    header h1 {
      font-size: 20px;
      letter-spacing: 2px;
    }

    nav a {
      margin-left: 20px;
      text-decoration: none;
      color: #111;
      font-size: 14px;
      transition: 0.3s;
    }

    nav a:hover {
      opacity: 0.6;
    }

    .hero {
      height: 90vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
    }

    .hero h2 {
      font-size: 48px;
      margin-bottom: 10px;
    }

    .hero p {
      color: #555;
      margin-bottom: 20px;
    }

    .btn {
      padding: 10px 25px;
      border: 1px solid #111;
      text-decoration: none;
      color: #111;
      transition: 0.3s;
    }

    .btn:hover {
      background: #111;
      color: #fff;
    }

    section {
      padding: 80px 50px;
      max-width: 1000px;
      margin: auto;
    }

    .about, .projects {
      margin-bottom: 60px;
    }

    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .project-card {
      border: 1px solid #ddd;
      padding: 20px;
      transition: 0.3s;
    }

    .project-card:hover {
      transform: translateY(-5px);
      border-color: #111;
    }

    footer {
      text-align: center;
      padding: 20px;
      border-top: 1px solid #ddd;
      font-size: 14px;
      color: #777;
    }
  </style>
</head>
<body>

  <header>
    <h1>PORTFOLIO</h1>
    <nav>
      <a href="#">Home</a>
      <a href="#about">About</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <div class="hero">
    <h2>Hello, I'm Zaya</h2>
    <p>Creative student • IT learner • Dreamer</p>
    <a href="#projects" class="btn">View My Work</a>
  </div>

  <section id="about" class="about">
    <h2>About Me</h2>
    <p>
      I'm a student who loves creativity, design, and technology. 
      I enjoy learning new things and expressing myself through digital projects.
    </p>
  </section>

  <section id="projects" class="projects">
    <h2>Projects</h2>
    <div class="projects-grid">
      <div class="project-card">
        <h3>Project One</h3>
        <p>Short description of your project.</p>
      </div>
      <div class="project-card">
        <h3>Project Two</h3>
        <p>Short description of your project.</p>
      </div>
      <div class="project-card">
        <h3>Project Three</h3>
        <p>Short description of your project.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>Contact</h2>
    <p>Email: your@email.com</p>
  </section>

  <footer>
    <p>© 2026 Zaya. All rights reserved.</p>
  </footer>

</body>
</html>
                                           
