<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Dr. Muhammad Baba Nguru | Official Biography</title>

<style>

/* =========================
   GENERAL SETTINGS
========================= */

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

:root {
    --green: #071f19;
    --green2: #103c2e;
    --gold: #d7b46a;
    --white: #ffffff;
    --gray: #b8c5bf;
}

body {
    background: var(--green);
    color: white;
    font-family: Georgia, serif;
    overflow-x: hidden;
}

a {
    text-decoration: none;
    color: inherit;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}

section {
    padding: 100px 0;
    scroll-margin-top: 75px;
}

.section-title {
    font-size: clamp(32px, 5vw, 48px);
    margin-bottom: 20px;
}

.gold {
    color: var(--gold);
}

.subtitle {
    color: var(--gold);
    font-family: Arial, sans-serif;
    letter-spacing: 3px;
    font-size: 12px;
    margin-bottom: 18px;
    text-transform: uppercase;
}

.description {
    color: var(--gray);
    font-family: Arial, sans-serif;
    line-height: 1.9;
    font-size: 15px;
}


/* =========================
   NAVIGATION
========================= */

nav {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 1000;
    background: rgba(7,31,25,.96);
    backdrop-filter: blur(15px);
    border-bottom: 1px solid rgba(215,180,106,.2);
}

.nav-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 75px;
}

.logo {
    font-size: 17px;
    color: var(--gold);
    font-weight: bold;
}

.nav-links {
    display: flex;
    gap: 22px;
    align-items: center;
}

.nav-links a {
    font: 12px Arial, sans-serif;
    color: #ddd;
    transition: .3s;
}

.nav-links a:hover {
    color: var(--gold);
}

.menu-btn {
    display: none;
    background: none;
    border: none;
    color: var(--gold);
    font-size: 27px;
}


/* =========================
   HERO SECTION
========================= */

.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    background:
    radial-gradient(circle at 80% 30%, #1a5943, transparent 40%),
    linear-gradient(130deg,#061b15,#103c2e);

    position: relative;
    overflow: hidden;
    padding-top: 100px;
}

.hero-content {
    display: grid;
    grid-template-columns: 1.1fr .9fr;
    align-items: center;
    gap: 60px;
}

.hero h1 {
    font-size: clamp(42px, 6vw, 75px);
    line-height: 1.05;
    margin-bottom: 25px;
}

.hero-text {
    font: 16px/1.9 Arial, sans-serif;
    color: #d0dcd5;
    max-width: 550px;
    margin-bottom: 30px;
}

.hero-image {
    width: 100%;
    max-width: 440px;
    height: 560px;
    object-fit: cover;
    border: 2px solid var(--gold);
    box-shadow: 20px 20px 0 rgba(215,180,106,.12);
}

.hero-btn {
    display: inline-block;
    background: var(--gold);
    color: var(--green);
    padding: 16px 30px;
    font: bold 12px Arial;
    letter-spacing: 2px;
    transition: .3s;
}

.hero-btn:hover {
    background: white;
    transform: translateY(-4px);
}


/* =========================
   ABOUT SECTION
========================= */

.about {
    background: #f5f1e8;
    color: #14271f;
}

.about .description {
    color: #526057;
}

.about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 60px;
    align-items: center;
}

.about-image {
    width: 100%;
    height: 450px;
    object-fit: cover;
}

.info-box {
    margin-top: 25px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.info {
    padding: 18px;
    background: white;
    border-left: 3px solid var(--gold);
}

.info strong {
    display: block;
    font: 12px Arial;
    color: #777;
    margin-bottom: 8px;
}

.info span {
    font-size: 15px;
}


/* =========================
   EDUCATION
========================= */

.education {
    background: var(--green2);
}

.education-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 20px;
    margin-top: 40px;
}

.education-card {
    padding: 30px;
    border: 1px solid rgba(215,180,106,.35);
    background: rgba(255,255,255,.04);
    transition: .3s;
}

.education-card:hover {
    transform: translateY(-5px);
    border-color: var(--gold);
}

.education-card h3 {
    color: var(--gold);
    margin-bottom: 12px;
    font-size: 20px;
}

.education-card p {
    font: 14px/1.8 Arial;
    color: #d0dcd5;
}


/* =========================
   CAREER
========================= */

.career {
    background: #f5f1e8;
    color: #14271f;
}

.career .description {
    color: #526057;
}

.timeline {
    border-left: 2px solid var(--gold);
    margin-top: 40px;
    padding-left: 30px;
}

.timeline-item {
    position: relative;
    margin-bottom: 35px;
}

.timeline-item::before {
    content: "";
    position: absolute;
    width: 13px;
    height: 13px;
    background: var(--gold);
    border-radius: 50%;
    left: -38px;
    top: 5px;
}

.timeline-item h3 {
    font-size: 21px;
    margin-bottom: 10px;
}

.timeline-item p {
    font: 14px/1.8 Arial;
    color: #526057;
}


/* =========================
   ISLAMIC KNOWLEDGE
========================= */

.islamic {
    background:
    radial-gradient(circle at center,#164b38,transparent 70%),
    var(--green);
}

.islamic-grid {
    display: grid;
    grid-template-columns: repeat(3,1fr);
    gap: 20px;
    margin-top: 40px;
}

.islamic-card {
    text-align: center;
    padding: 35px 20px;
    background: rgba(255,255,255,.05);
    border: 1px solid rgba(215,180,106,.3);
}

.islamic-card .icon {
    font-size: 35px;
    color: var(--gold);
    margin-bottom: 20px;
}

.islamic-card h3 {
    color: var(--gold);
    margin-bottom: 15px;
}

.islamic-card p {
    font: 14px/1.8 Arial;
    color: var(--gray);
}


/* =========================
   CONTRIBUTIONS
========================= */

.contributions {
    background: #f5f1e8;
    color: #14271f;
}

.contribution-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 20px;
    margin-top: 35px;
}

.contribution-card {
    padding: 30px;
    background: white;
    border-bottom: 3px solid var(--gold);
}

.contribution-card h3 {
    margin-bottom: 15px;
}

.contribution-card p {
    font: 14px/1.8 Arial;
    color: #526057;
}


/* =========================
   GALLERY
========================= */

.gallery {
    background: var(--green2);
}

.gallery-grid {
    display: grid;
    grid-template-columns: repeat(2,1fr);
    gap: 25px;
    margin-top: 40px;
}

.gallery-item {
    height: 400px;
    overflow: hidden;
    border: 1px solid var(--gold);
    cursor: pointer;
}

.gallery-item img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: .5s;
}

.gallery-item:hover img {
    transform: scale(1.06);
}


/* =========================
   CONTACT
========================= */

.contact {
    text-align: center;
    background:
    radial-gradient(circle at center,#164b38,transparent 70%),
    var(--green);
}

.contact-box {
    max-width: 650px;
    margin: 40px auto 0;
    padding: 40px;
    border: 1px solid var(--gold);
    background: rgba(255,255,255,.04);
}

.contact-box p {
    font: 15px/2 Arial;
    color: var(--gray);
}


/* =========================
   FOOTER
========================= */

footer {
    padding: 35px 0;
    text-align: center;
    border-top: 1px solid rgba(215,180,106,.2);
    background: #04140f;
}

footer p {
    font: 12px/2 Arial;
    color: #999;
}


/* =========================
   ANIMATIONS
========================= */

.reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: .8s ease;
}

.reveal.visible {
    opacity: 1;
    transform: translateY(0);
}


/* =========================
   MOBILE RESPONSIVENESS
========================= */

@media(max-width:850px) {

    .menu-btn {
        display: block;
    }

    .nav-links {
        display: none;
        position: absolute;
        top: 75px;
        left: 0;
        width: 100%;
        background: #071f19;
        padding: 25px;
        flex-direction: column;
        align-items: flex-start;
        gap: 22px;
    }

    .nav-links.open {
        display: flex;
    }

    .hero-content,
    .about-grid {
        grid-template-columns: 1fr;
        gap: 35px;
    }

    .hero {
        padding: 120px 0 60px;
    }

    .hero-image {
        height: 400px;
        max-width: 350px;
    }

    .education-grid,
    .contribution-grid {
        grid-template-columns: 1fr;
    }

    .islamic-grid {
        grid-template-columns: 1fr;
    }

    .gallery-grid {
        grid-template-columns: 1fr;
    }

    .gallery-item {
        height: 350px;
    }

    .info-box {
        grid-template-columns: 1fr 1fr;
    }

    section {
        padding: 75px 0;
    }

}

</style>
</head>

<body>


<!-- NAVIGATION -->

<nav>

<div class="container nav-content">

<div class="logo">
DR. MUHAMMAD BABA
</div>

<button class="menu-btn" onclick="toggleMenu()">☰</button>

<div class="nav-links" id="navLinks">

<a href="#home">HOME</a>
<a href="#about">ABOUT</a>
<a href="#education">EDUCATION</a>
<a href="#islamic">ISLAMIC KNOWLEDGE</a>
<a href="#career">CAREER</a>
<a href="#contributions">CONTRIBUTIONS</a>
<a href="#gallery">GALLERY</a>
<a href="#contact">CONTACT</a>

</div>

</div>

</nav>


<!-- HERO -->

<section class="hero" id="home">

<div class="container hero-content">

<div class="reveal">

<p class="subtitle">
A Scholar • An Educator • A Mentor
</p>

<h1>
Dr. Muhammad
<br>
<span class="gold">Baba Nguru</span>
</h1>

<p class="hero-text">

Welcome to the official digital biography of Dr. Muhammad Baba Nguru.

Discover his educational journey, academic career, Islamic scholarship and contributions to society.

</p>

<a href="#about" class="hero-btn">
DISCOVER HIS JOURNEY →
</a>

</div>


<!-- FIRST PHOTOGRAPH -->

<div class="reveal">

<img
src="dr-muhammad-baba.jpg"
class="hero-image"
alt="Dr Muhammad Baba Nguru">

</div>

</div>

</section>


<!-- ABOUT -->

<section class="about" id="about">

<div class="container about-grid">

<div class="reveal">

<p class="subtitle">HIS BIOGRAPHY</p>

<h2 class="section-title">
About <span class="gold">Dr. Muhammad Baba</span>
</h2>

<p class="description">

Dr. Muhammad Baba is an Arabic scholar and educator born in Nguru, Yobe State, Nigeria.

He has attained advanced academic qualifications in Arabic studies from Bayero University, Kano, and the University of Maiduguri.

His educational journey includes Islamic studies and primary education at institutions in Nguru.

</p>

<div class="info-box">

<div class="info">
<strong>DATE OF BIRTH</strong>
<span>11 September 1975</span>
</div>

<div class="info">
<strong>PLACE OF BIRTH</strong>
<span>Nguru</span>
</div>

<div class="info">
<strong>STATE OF ORIGIN</strong>
<span>Yobe State</span>
</div>

<div class="info">
<strong>NATIONALITY</strong>
<span>Nigerian</span>
</div>

<div class="info">
<strong>MARITAL STATUS</strong>
<span>Married</span>
</div>

<div class="info">
<strong>SEX</strong>
<span>Male</span>
</div>

</div>

</div>


<div class="reveal">

<img
src="dr-muhammad-baba-reading.jpg"
class="about-image"
alt="Dr Muhammad Baba Nguru">

</div>

</div>

</section>


<!-- EDUCATION -->

<section class="education" id="education">

<div class="container">

<p class="subtitle">ACADEMIC EXCELLENCE</p>

<h2 class="section-title">
Educational <span class="gold">Background</span>
</h2>

<p class="description">
His academic journey and educational qualifications.
</p>

<div class="education-grid reveal">

<div class="education-card">
<h3>Ph.D. in Arabic</h3>
<p>Bayero University, Kano (BUK)</p>
</div>

<div class="education-card">
<h3>M.Sc. in Arabic</h3>
<p>Bayero University, Kano (BUK)</p>
</div>

<div class="education-card">
<h3>B.A. in Arabic</h3>
<p>University of Maiduguri</p>
</div>

<div class="education-card">
<h3>Senior Islamic Studies Certificate</h3>
<p>
Government Higher Islamic College, Nguru.<br>
Grade: Merit.
</p>
</div>

<div class="education-card">
<h3>First School Leaving Certificate</h3>
<p>
Institute of Anwaril Islam Primary School, Nguru.
</p>
</div>

</div>

</div>

</section>


<!-- ISLAMIC KNOWLEDGE -->

<section class="islamic" id="islamic">

<div class="container">

<p class="subtitle">KNOWLEDGE AND SCHOLARSHIP</p>

<h2 class="section-title">
Islamic <span class="gold">Knowledge</span>
</h2>

<p class="description">
A section dedicated to his Islamic studies and scholarly activities.
</p>

<div class="islamic-grid reveal">

<div class="islamic-card">

<div class="icon">۞</div>

<h3>Islamic Studies</h3>

<p>
His Islamic educational background and studies.
</p>

</div>

<div class="islamic-card">

<div class="icon">✦</div>

<h3>Teachers and Scholars</h3>

<p>
Names of teachers and scholars who contributed to his learning will be added here.
</p>

</div>

<div class="islamic-card">

<div class="icon">✧</div>

<h3>Specialisation</h3>

<p>
His areas of Islamic knowledge and specialisation.
</p>

</div>

</div>

</div>

</section>


<!-- CAREER -->

<section class="career" id="career">

<div class="container">

<p class="subtitle">PROFESSIONAL EXPERIENCE</p>

<h2 class="section-title">
Professional <span class="gold">Career</span>
</h2>

<p class="description">
His professional experience includes educational and academic positions.
</p>

<div class="timeline reveal">

<div class="timeline-item">
<h3>Class Teacher</h3>
<p>Educational service and classroom teaching.</p>
</div>

<div class="timeline-item">
<h3>Assistant Headmaster</h3>
<p>School administration and educational responsibilities.</p>
</div>

<div class="timeline-item">
<h3>Headmaster</h3>
<p>Listed as his present headmaster position in the supplied information.</p>
</div>

<div class="timeline-item">
<h3>Assistant Lecturer</h3>
<p>Academic teaching experience.</p>
</div>

<div class="timeline-item">
<h3>Lecturer I and Lecturer II</h3>
<p>Academic and teaching experience.</p>
</div>

<div class="timeline-item">
<h3>Senior Lecturer</h3>
<p>Senior academic position.</p>
</div>

</div>

</div>

</section>


<!-- CONTRIBUTIONS -->

<section class="contributions" id="contributions">

<div class="container">

<p class="subtitle">HIS CONTRIBUTIONS</p>

<h2 class="section-title">
Leadership, Da'awah & <span class="gold">Research</span>
</h2>

<div class="contribution-grid reveal">

<div class="contribution-card">

<h3>Da'awah Activities</h3>

<p>
Details of his Islamic propagation activities and community contributions will be presented here.
</p>

</div>

<div class="contribution-card">

<h3>Leadership and Achievements</h3>

<p>
His verified leadership positions, appointments, awards and accomplishments will be added here.
</p>

</div>

<div class="contribution-card">

<h3>Research Project</h3>

<p>
Role of Institute of Anwarul Islam in the Development of Arabic Language in Nguru.
</p>

</div>

<div class="contribution-card">

<h3>Personal Interests</h3>

<p>
Reading and watching news.
</p>

</div>

</div>

</div>

</section>


<!-- GALLERY -->

<section class="gallery" id="gallery">

<div class="container">

<p class="subtitle">PHOTOGRAPHIC COLLECTION</p>

<h2 class="section-title">
Photo <span class="gold">Gallery</span>
</h2>

<p class="description">
A collection of photographs documenting moments from his journey.
</p>

<div class="gallery-grid reveal">

<div class="gallery-item">
<img
src="dr-muhammad-baba.jpg"
alt="Dr Muhammad Baba Nguru">
</div>

<div class="gallery-item">
<img
src="dr-muhammad-baba-reading.jpg"
alt="Dr Muhammad Baba Nguru reading">
</div>

</div>

</div>

</section>


<!-- CONTACT -->

<section class="contact" id="contact">

<div class="container">

<p class="subtitle">GET IN TOUCH</p>

<h2 class="section-title">
Contact <span class="gold">Information</span>
</h2>

<p class="description">
For professional and official correspondence.
</p>

<div class="contact-box">

<p>
<strong class="gold">Email</strong><br>
muhammadbabanguru@gmail.com
</p>

<p>
<strong class="gold">Phone</strong><br>
08032921339
</p>

<p>
<strong class="gold">Location</strong><br>
Nguru, Yobe State, Nigeria.
</p>

</div>

</div>

</section>


<!-- FOOTER -->

<footer>

<div class="container">

<p class="gold">
DR. MUHAMMAD BABA NGURU
</p>

<p>
A Digital Biography
</p>

<p>
© 2026 All Rights Reserved.
</p>

</div>

</footer>


<!-- JAVASCRIPT -->

<script>

// MOBILE MENU

function toggleMenu() {

document.getElementById("navLinks")
.classList.toggle("open");

}


// CLOSE MOBILE MENU AFTER CLICKING

document.querySelectorAll(".nav-links a")
.forEach(link => {

link.addEventListener("click", function() {

document.getElementById("navLinks")
.classList.remove("open");

});

});


// SCROLL ANIMATIONS

const observer = new IntersectionObserver(entries => {

entries.forEach(entry => {

if(entry.isIntersecting) {

entry.target.classList.add("visible");

}

});

}, {

threshold: 0.1

});


document.querySelectorAll(".reveal")
.forEach(element => {

observer.observe(element);

});

</script>

</body>
</html>
