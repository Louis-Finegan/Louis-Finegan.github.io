---
layout: page
title: Projects
description: My work in mathematics, computing and data.
background: '/img/bg-post.jpg'
permalink: /projects/
---

<style>
  .project-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1.25rem; margin: 1.5rem 0 2rem; }
  .project-card { padding: 1.25rem; border: 1px solid #e3e7e9; border-top: 3px solid #0085a1; border-radius: 0 0 8px 8px; overflow-wrap: break-word; }
  .project-featured { grid-column: 1 / -1; }
  .project-card h3 { margin-top: 0; font-size: 1.25rem; line-height: 1.4; }
  .project-card p { margin: 1rem 0 0; }
  .project-links { display: flex; flex-wrap: wrap; gap: .75rem 1.5rem; }
  .project-links a { text-decoration: underline; text-underline-offset: 3px; }
  @media (max-width: 575px) {
    .project-grid { grid-template-columns: minmax(0, 1fr); }
  }
</style>

A lot of my projects start with something I want to understand. Sometimes that's a physical process I can simulate; other times it's a question I can explore with data.

<div class="project-grid">
  <article class="project-card project-featured">
    <h3><a href="https://github.com/Louis-Finegan/ScoutReachFlow">ScoutReachFlow</a></h3>
    <p>I built ScoutReachFlow during my search for graduate training opportunities in the United States. It is an open-source workflow for opportunity scouting, company research and outreach, with independent review and control over what is sent.</p>
    <p class="project-links"><a href="https://louis-finegan.github.io/ScoutReachFlow/">Documentation</a><a href="https://github.com/Louis-Finegan/ScoutReachFlow/releases/latest">Latest release</a></p>
  </article>
  <article class="project-card">
    <h3><a href="https://github.com/Louis-Finegan/NYC-Airbnb-Price-Prediction">Predicting Airbnb prices in New York City</a></h3>
    <p>What can the details of an Airbnb listing tell us about its price? I've been exploring this with regression models, random forests, and gradient boosting, comparing which models and features give the lowest mean absolute error.</p>
  </article>
  <article class="project-card">
    <h3><a href="https://github.com/Louis-Finegan/Convection-Diffusion-Models-Finite-Difference-Method-Python3">Diffusion-Convection Equation</a></h3>
    <p>I've used finite-difference methods to solve convection and diffusion equations in Python. Animating the solutions lets me watch how a quantity spreads or moves, and connect the differential equation to the behaviour it describes.</p>
  </article>
  <article class="project-card">
    <h3><a href="https://github.com/Louis-Finegan/Orbital-Manoeuvres">Exploring orbital motion</a></h3>
    <p>Alongside my Artemis II blog posts, I've simulated orbital transfers in C and plotted the trajectories in Python. I enjoy being able to follow a calculation through to a picture of the motion.</p>
  </article>
  <article class="project-card">
    <h3><a href="https://github.com/Louis-Finegan/Statistical-and-Neural-Networks-for-Modelling-Multisensory-Behaviour">Artificial Neural Networks applied to Multisensory Behaviour</a></h3>
    <p>My undergraduate dissertation explored how people combine sights and sounds. I compared statistical models of audiovisual integration with artificial neural networks, bringing probability and machine learning together around a question about human perception.</p>
  </article>
</div>
