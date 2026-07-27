[Uploading favicon.ico…]()
# CV<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" type="text/css" href="style.css">
  <link rel="icon" href="favicon.ico">
  <title>CV Reza Adithya</title>
</head>

<body>

  <div class="left-container">

    <div class="photo-contact">
      <img src="CV remove bg.jpg" class="photo">
      <h1>Contact Me:</h1>
      <a href="mailto:rezzaadithya@gmail.com">
        <button class="button">Email</button>
      </a>

      <a onclick="window.open('https://wa.link/283tun')"></a>

      <a href="https://wa.link/283tun">
        <button class="button">WhatsApp</button>
      </a>
    </div>

  </div>



  <div class="right-container">

    <div class="top-bar">
      <a href="" class="title">Curriculum Vitae</a>
      <div class="list-menu">
        <a href="#about" class="menu">about</a>
        <a href="#experience" class="menu">resume</a>
        <a href="#contact" class="menu">contact</a>
      </div>
    </div>

    <div id="profile">
      <h1>Reza Adithya</h1>
      <h2>Informatics Student</h2>
    </div>

    <div id="about">
      <h2>About</h2>
      <p>Active Informatics student with a strong passion for software development, web technologies, and
        problem-solving.
        Experienced in building academic and personal projects using modern programming languages and frameworks. A fast
        learner
        who is adaptable, detail-oriented, and eager to continuously improve technical and interpersonal skills.
        Committed to
        contributing effectively in collaborative environments while gaining hands-on experience to support professional
        growth
        in the technology industry.</p>
    </div>

    <div id="experience">
      <h2>Experience</h2>
      <br>
      <h3>July 2025-September 2025</h3>
      <h3>PT Digital Teknologi Indonesia</h3>
      <p>Developed and maintained responsive web applications using HTML, CSS, JavaScript, and Laravel.
        Collaborated with the development team to implement new features and improve application performance.
        Integrated RESTful APIs to support dynamic data processing.
        Conducted testing, debugging, and bug fixing to ensure application stability.
        Participated in daily meetings and project discussions using Agile methodologies.</p>
      <br>
      <h3>February 2025-June 2025</h3>
      <h3>Academic Project - Full Stack Web Developer</h3>
      <p>Designed and developed a full-stack web application as part of an academic project.
        Built database structures using MySQL and implemented CRUD functionality.
        Developed responsive user interfaces with Bootstrap and JavaScript.
        Worked collaboratively in a team using Git and GitHub for version control.
        Presented project outcomes and technical documentation to lecturers.</p>
      <br>
      <h3>January 2025-Present</h3>
      <h3>Freelance Web Developer</h3>
      <p>Developed company profile and portfolio websites for clients.
        Customized website layouts based on client requirements.
        Optimized website performance and mobile responsiveness.
        Provided maintenance and technical support after project deployment.</p>
    </div>

    <div id="achievements">
      <h2>Achievements</h2>
      <li>Awarded 2nd Place in a National Web Development Competition by designing and developing an innovative
        web-based
        solution.</li>
      <li>Successfully completed professional training in Web Development, covering HTML, CSS, JavaScript, PHP/Laravel,
        and MySQL.</li>
      <li>Successfully developed a full-stack web application as a final academic project with complete CRUD
        functionality,
        authentication, and responsive design.</li>
      <li>Participated in a 24-hour Hackathon, collaborating with a multidisciplinary team to develop an innovative
        technology
        solution.</li>

    </div>

    <div id="contact">
      <h2>Contact</h2>
      <p><b>Phone:</b> +6281388914640</p>
      <p><b>Email:</b> rezzaadithya@gmail.com</p>
      <p><b>Address:</b> Cengkareng, West Jakarta</p>

    </div>

    <div id="footer">
      <h4>@ 2025 by Reza Adithya</h4>
    </div>

  </div>
</body>

</html>
body {
  margin: 0;
  padding: 0;
}

.left-container {
  position: fixed;
  width: 400px;
  height: 100vh;
  background-color: grey;
}

.photo-contact {
  position: absolute;
  top: 100px;
  text-align: center;
}

.photo {
  width: 50%;
  border-radius: 50%;
}

.button {
  width: 50%;
  background-color: white;
  border-radius: 14px;
  margin-bottom: 14px;
  font-size: 1.1rem;
  font-weight: bold;
  padding: 10px;
}

.button:hover {
  background-color: black;
  color: white;
  transition: 1s;
}

.right-container {
  position: absolute;
  left: 400px;
}

.top-bar {
  padding-top: 50px;
  padding-left: 100px;
}

.title {
  font-style: italic;
  font-size: 1.3rem;
}

.list-menu {
  float: right;
  padding-right: 50px;
}

.menu {
  font-size: 1.1rem;
  padding: 0 15px;
}

a {
  text-decoration: none;
  color: black;
}

#profile {
  padding-top: 100px;
  padding-left: 100px;
}

#about {
  padding-top: 100px;
  padding-left: 100px;
  padding-right: 100px;
}

#experience {
  padding-top: 210px;
  padding-left: 100px;
}

#achievements {
  padding-top: 250px;
  padding-left: 100px;
}

#contact {
  padding-top: 250px;
  padding-left: 100px;
}

#footer {
  padding-top: 250px;
  text-align: center;
}

p, li {
  line-height: 200%;
}
