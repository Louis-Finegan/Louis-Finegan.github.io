---
layout: page
title: About Me
description: Mathematics, physics, and the next chapter.
excerpt: "Louis Finegan on mathematics, physics, coding projects, and a move to San Francisco in January 2027."
background: '/img/bg-about.jpg'
---

<style>
  .about-portrait { display: block; width: 100%; height: auto; margin-bottom: 1.5rem; border-radius: 8px; }
  .about-box { padding: 1.5rem; margin: 2rem 0; background: #f3f7f8; border: 1px solid #e3e7e9; border-left: 4px solid #0085a1; border-radius: 0 8px 8px 0; }
  .about-box h2 { margin-top: 0; }
  .about-box p:last-child { margin-bottom: 0; }
  .about-projects { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.25rem; margin: 1.5rem 0 2rem; }
  .about-project { padding: 1.25rem; border: 1px solid #e3e7e9; border-top: 3px solid #0085a1; border-radius: 0 0 8px 8px; }
  .about-project h3 { margin-top: 0; font-size: 1.25rem; line-height: 1.4; }
  .about-project p { margin: 1rem 0 0; }
  .about-contact { display: flex; flex-wrap: wrap; gap: 0.75rem 1.5rem; margin: 1.5rem 0 2rem; padding-top: 1.25rem; border-top: 1px solid #e3e7e9; }
  .about-contact a { text-decoration: underline; text-underline-offset: 3px; }
  @media (max-width: 575px) {
    .about-projects { grid-template-columns: minmax(0, 1fr); }
  }
</style>

<img class="about-portrait" src="{{ '/img/Personal%20image.jpg' | relative_url }}" alt="Louis Finegan">

I am an Irish graduate with a First Class Honours Master of Science in Mathematical Physics from [Maynooth University](https://www.maynoothuniversity.ie/) and a [First Class Honours Bachelor of Science in Mathematics and Statistics](https://www.tudublin.ie/explore/faculties-and-schools/computing-digital-data/mathematics-and-statistics/news/the-class-of-2025-graduates.php) from [TU Dublin](https://www.tudublin.ie/). Throughout my studies, I developed a strong foundation in applied mathematics and theoretical physics, exploring areas including cosmology, quantum field theory, fluid mechanics, relativity, statistics, differential equations, numerical analysis and machine learning. I also studied pure mathematics, with interests in ring and field theory, group theory, differential geometry, and real analysis.

I am a passionate learner and enjoy research in Applied Mathematics. Beyond my studies, I have found a real passion for teaching as a tutor at Maynooth University. I enjoy the challenge of identifying gaps in a student's understanding and breaking down problems so they become clear and approachable.

<section class="about-box" aria-labelledby="next-chapter">
  <h2 id="next-chapter">My next chapter: San Francisco</h2>
  <p>In January 2027, I'll be moving to San Francisco. I'm looking forward to living somewhere new, meeting people, and finding out where my interest in mathematics and programming takes me next.</p>
  <p>I'll be taking part in the <a href="https://travel.state.gov/content/dam/visas/exchange-visitor/Intern-Work-Travel-Program-Irish-1-19-2024.pdf">J-1 Intern Work and Travel programme</a>, which gives Irish students and recent graduates the opportunity to gain professional experience in their field of study and experience life in the United States for up to <strong>12 months</strong>. The internship follows a structured training plan agreed with the host company and approved by the programme sponsor.</p>
  <p>My visa sponsorship is arranged through <strong>IENA</strong>, so a host company would not need to sponsor my visa. I'm looking for a paid data science, machine learning, or AI internship, available from <strong>1 February 2027</strong>. If you're working on something interesting in the Bay Area, or know of an opportunity, I'd love to <a href="mailto:louis.m.finegan@gmail.com">get in touch</a>.</p>
</section>

## What I've been working on

A lot of my projects start with something I want to understand. Sometimes that's a physical process I can simulate; other times it's a question I can explore with data. Here are a few I've been working on.

<div class="about-projects">
  <article class="about-project">
    <h3><a href="https://github.com/Louis-Finegan/NYC-Airbnb-Price-Prediction">Airbnb prices in New York</a></h3>
    <p>What can the details of an Airbnb listing tell us about its price? I've been exploring this with regression models, random forests, and gradient boosting, comparing which models and features give the lowest mean absolute error.</p>
  </article>
  <article class="about-project">
    <h3><a href="https://github.com/Louis-Finegan/Convection-Diffusion-Models-Finite-Difference-Method-Python3">Watching equations evolve</a></h3>
    <p>I've used finite-difference methods to solve convection and diffusion equations in Python. Animating the solutions lets me watch how a quantity spreads or moves, and connect the differential equation to the behaviour it describes.</p>
  </article>
  <article class="about-project">
    <h3><a href="https://github.com/Louis-Finegan/Orbital-Manoeuvres">Exploring orbital motion</a></h3>
    <p>Alongside my Artemis II blog posts, I've simulated orbital transfers in C and plotted the trajectories in Python. I enjoy being able to follow a calculation through to a picture of the motion.</p>
  </article>
  <article class="about-project">
    <h3><a href="https://github.com/Louis-Finegan/Statistical-and-Neural-Networks-for-Modelling-Multisensory-Behaviour">How we combine our senses</a></h3>
    <p>My undergraduate dissertation explored how people combine sights and sounds. I compared statistical models of audiovisual integration with artificial neural networks, bringing probability and machine learning together around a question about human perception.</p>
  </article>
</div>

<section class="about-box" aria-labelledby="research-interests">
  <h2 id="research-interests">Research interests</h2>
  <p>My master's research focused on generating cosmological initial conditions for models containing primordial black holes, using modified input power spectra with GenetIC. It brought together my interests in cosmology, numerical methods, and scientific computing.</p>
  <p>I'm also interested in fluid dynamics, differential equations, and statistical modelling. I like moving between the mathematics of a problem and what I can learn by computing or visualising a solution.</p>
</section>

## Writing things through

This website is where I work through ideas in mathematics and physics and share what I learn. Writing gives me a reason to slow down, understand each step, and think about how to explain it to someone else.

My posts range from the heat equation and the expansion of the universe to orbital mechanics. I often write code or make a visualisation alongside an explanation, because seeing the results can make an abstract idea much easier to understand.

<nav class="about-contact" aria-label="Connect with Louis">
  <a href="mailto:louis.m.finegan@gmail.com">Email me</a>
  <a href="https://www.linkedin.com/in/louis-m-finegan/">Connect on LinkedIn</a>
  <a href="https://github.com/Louis-Finegan">Explore my GitHub</a>
  <a href="{{ '/posts' | relative_url }}">Read my writing</a>
</nav>
