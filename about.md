---
layout: page
title: About Me
description: Mathematics, code, and my next chapter in San Francisco.
excerpt: "Irish mathematics graduate moving to San Francisco in January 2027, seeking a paid data science, machine learning or AI internship from 1 February."
background: '/img/bg-about.jpg'
---

<style>
  .about-intro { display: flex; align-items: center; gap: 1.5rem; margin-bottom: 2rem; }
  .about-portrait { width: 140px; height: auto; flex: 0 0 140px; border-radius: 8px; }
  .about-intro p { margin: 0; }
  .about-opportunity { padding: 1.5rem; margin: 2rem 0; background: #f3f7f8; border-left: 4px solid #0085a1; }
  .about-opportunity h2 { margin-top: 0; }
  .about-opportunity p:last-child { margin-bottom: 0; }
  .about-skills > div { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 2fr); gap: 1.25rem; padding: 1rem 0; border-bottom: 1px solid #e3e7e9; }
  .about-skills dt { font-weight: 700; }
  .about-skills dd { margin: 0; }
  .about-contact { display: flex; flex-wrap: wrap; gap: 0.75rem 1.5rem; margin: 1.5rem 0 2rem; }
  .about-contact a { text-decoration: underline; text-underline-offset: 3px; }
  @media (max-width: 575px) {
    .about-intro { flex-direction: column; align-items: flex-start; }
    .about-portrait { flex-basis: auto; width: 120px; }
    .about-skills > div { grid-template-columns: minmax(0, 1fr); gap: 0.4rem; }
  }
</style>

<div class="about-intro">
  <img class="about-portrait" src="{{ '/img/Personal%20image.jpg' | relative_url }}" alt="Louis Finegan">
  <p>I'm Louis, an Irish mathematics graduate, programmer, and tutor. I enjoy taking a question, working out how to approach it mathematically, and writing code to explore the answer. Making sense of the results is what interests me most.</p>
</div>

<section class="about-opportunity" aria-labelledby="next-chapter">
  <h2 id="next-chapter">My next chapter: San Francisco</h2>
  <p>I'm moving to San Francisco in January 2027 and looking for a paid, onsite or hybrid internship in data science, machine learning, or AI, starting from <strong>1 February 2027</strong>. I want to bring my mathematics and programming experience to a team working on practical problems, contribute to useful projects, and learn from the people around me.</p>
  <p>I'm taking part in the <strong>J-1 Intern Work and Travel programme, with IENA as my visa sponsor</strong>, so I do not require an employer to sponsor my visa.</p>
  <p>If your team is hiring, or you know someone I should speak to in the Bay Area, I'd love to <a href="mailto:louis.m.finegan@gmail.com">hear from you</a>.</p>
</section>

## What I bring to a team

My research, personal projects, and work experience have helped me develop four critical skills that I want to build on in my next role.

<dl class="about-skills">
  <div>
    <dt>Building and evaluating models</dt>
    <dd>In my personal <a href="https://github.com/Louis-Finegan/NYC-Airbnb-Price-Prediction">Airbnb price prediction project</a>, I compared models and feature sets using mean absolute error. I enjoy testing assumptions and checking whether a model improves predictions on unseen data, so its results can support informed decisions.</dd>
  </div>
  <div>
    <dt>Solving problems with code</dt>
    <dd>From preparing cosmological simulation initial conditions to <a href="https://github.com/Louis-Finegan/Convection-Diffusion-Models-Finite-Difference-Method-Python3">modelling convection and diffusion</a>, I've used programming to turn mathematical ideas into experiments. I bring that approach to breaking down unfamiliar problems and finding workable solutions.</dd>
  </div>
  <div>
    <dt>Checking the details</dt>
    <dd>During my Systems QA placement at New Ireland Assurance, part of Bank of Ireland Group, I carried out manual and regression testing and documented issues. That experience taught me to examine unexpected behaviour, communicate problems clearly, and check that changes work as intended.</dd>
  </div>
  <div>
    <dt>Explaining the results</dt>
    <dd>Teaching mathematics at TU Dublin and Maynooth has taught me to adapt an explanation to the person in front of me. I use the same care in presenting technical work: explain the approach, make the findings understandable, and be clear about the limitations.</dd>
  </div>
</dl>

Python is my main language, including NumPy, pandas, SciPy, Matplotlib, and scikit-learn. I also work with PyTorch, C, R, SQL, Git, and Linux, alongside Excel and tools such as Jira and Confluence.

## The mathematics behind my work

I hold a **Master of Science in Mathematical Science, on the Mathematical Physics track, from Maynooth University** and a **Bachelor of Science (Honours) in Mathematical Sciences from TU Dublin**, both with First Class Honours. At TU Dublin, I received the **John M. Forde Medal** for finishing top of my class and the **Faculty Academic Excellence Award**.

My undergraduate research used [probabilistic models and neural networks](https://github.com/Louis-Finegan/Statistical-and-Neural-Networks-for-Modelling-Multisensory-Behaviour) to study how people combine sensory information. My master's thesis, *Generation of Initial Conditions for Primordial Black Hole Abundant Cosmologies*, involved preparing initial conditions for simulations of universes containing primordial black holes. Both projects gave me experience connecting a scientific question to a computational model and interpreting what that model can tell us.

## Why I write and teach

I currently tutor at TU Dublin's Mathematics Learning Centre and previously taught tutorials and supported students at Maynooth University. I enjoy identifying where someone's understanding breaks down and helping them work through it.

This website gives me another way to do that. I write about mathematics and physics because I enjoy communicating ideas and showing how they connect to the world, whether through the heat equation, the expansion of the universe, or my Artemis II trajectory calculations.

As I prepare for San Francisco, I want to keep building, writing, and meeting people who share that curiosity. I'm keen to find a team where I can contribute, develop my skills, and excel in work that makes good use of mathematics and code.

<nav class="about-contact" aria-label="Connect with Louis">
  <a href="mailto:louis.m.finegan@gmail.com">Email me</a>
  <a href="https://www.linkedin.com/in/louis-m-finegan/">Connect on LinkedIn</a>
  <a href="https://github.com/Louis-Finegan">Explore my GitHub</a>
  <a href="{{ '/posts' | relative_url }}">Read my writing</a>
</nav>
