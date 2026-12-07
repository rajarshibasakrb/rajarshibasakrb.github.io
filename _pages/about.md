---
layout: about
title: About
permalink: /
subtitle: >
  CS PhD Student at <a href="https://umbc.edu/">University of Maryland Baltimore County</a><br>
  <br>
  <span style="font-size: 0.95rem; opacity: 0.85;">
  Office: ITE Building, Room 201B (General)<br>
  ITE Building, Room 340 (Office Hours)<br>
  Email: <a href="mailto:rbasak1@umbc.edu">rbasak1@umbc.edu</a>
  </span>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Computer Science and Electrical Engineering</p>
    <p>UMBC ITE Building, Room 201B</p>
    <p>1000 Hilltop Rd</p>
    <p>Baltimore, MD 21250</p>
    <p>rbasak1@umbc.edu</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 5 # leave blank to include all the blog posts
---

I am a 3rd year Computer Science PhD student at <a href="https://umbc.edu/">University of Maryland Baltimore County</a> where I am advised by <a href="https://donengel.com/">Don Engel</a> in the Engel-Lab research group.

My research interests include 
* reliable generation and evaluation of **synthetic/simulated data** and **differential privacy**,
* investigating and bridging the gap between **sim-to-real** in various domains and modalities, and
* exploring how **noise injection** affects model training and inference
in computer vision and signal processing, with emphasis on **AI4Physics** and **AI4Science**.

Before starting my PhD, in reverse chronological order, I received my MS in Computer Science from <a href="https://www.colorado.edu/">University of Colorado Boulder (CU-Boulder)</a>, my M.Sc. in Physics from <a href="https://www.iitm.ac.in/">Indian Institute of Technology Madras (IIT Madras)</a>, and my B.Sc. in Physics from <a href="https://presiuniv.ac.in/web/">Presidency College</a>.

Outside of research and science, I enjoy doing photography (mostly street and nature photography, and a bit of wildlife and portrait photography) and indulging in music (singing and playing the acoustic guitar, and listening to various genres of music). Being and embracing the outdoors (hiking, going on trails, exploring cities/downtowns by foot or just taking short quiet walks in the neighborhood) is something I can't live without - which is why I prefer bright sunny weather compared to damp, overcast and/or rainy weather and climates. I also practice meditation and more recently started writing (articles on general topics). 

### Education (most recent first)
* **Ph.D. in Computer Science**, <a href="https://umbc.edu/">University of Maryland Baltimore County (UMBC)</a> *(2024 - Present)*
* **MS in Computer Science**, <a href="https://www.colorado.edu/">University of Colorado Boulder (CU-Boulder)</a> *(2016 - 2018)*
* **M.Sc. in Physics**, <a href="https://www.iitm.ac.in/">Indian Institute of Technology Madras (IIT Madras)</a> *(2010 - 2012)*
* **B.Sc. in Physics**, <a href="https://presiuniv.ac.in/web/">Presidency College</a> *(2007 - 2010)*

{% comment %}
Link to your social media connections, too. This theme is set up to use [Font Awesome icons](https://fontawesome.com/) and [Academicons](https://jpswalsh.github.io/academicons/), like the ones below. Add your Facebook, Twitter, LinkedIn, Google Scholar, or just disable all of them.
{% endcomment %}

<style>
  /* Set body font to Verdana */
  body, 
  .post-header, 
  .post-title, 
  .post-description, 
  .post-content, 
  article {
    font-family: Verdana, Geneva, Tahoma, sans-serif !important;
  }

  /* Ensure the social container aligns to the left */
  .social {
    text-align: left !important;
  }

  /* Flush-left header matching h2/h3 styling */
  .social::before {
    content: "Connect & Profiles";
    display: block;
    text-align: left !important;
    font-size: 1.5rem;
    font-weight: 700;
    margin-top: 2rem;
    margin-bottom: 0.8rem;
    margin-left: 0 !important;
    padding-left: 0 !important;
    letter-spacing: -0.02em;
    color: var(--global-text-color);
  }

  /* Keep the icons left-aligned */
  .social .contact-icons {
    font-size: 1.35rem !important;
    display: flex !important;
    justify-content: flex-start !important;
    gap: 0.75rem;
    align-items: center;
    padding-left: 0 !important;
    margin-left: 0 !important;
  }
  .social .contact-icons a:hover {
    transform: translateY(-2px);
  }
  .social .contact-note {
    font-size: 0.85rem !important;
  }

  /* 2. Reserve a dedicated right lane & stick photo on scroll (Desktop / Tablet) */
  @media (min-width: 577px) {
    /* Define right-lane dimensions in one place */
    .post {
      --profile-width: 30%;
      --profile-gap: 2.25rem;
      --profile-lane: calc(var(--profile-width) + var(--profile-gap));
      overflow: visible !important;
    }

    /* Allow sticky positioning by ensuring parent containers don't clip */
    .post article {
      overflow: visible !important;
    }

    /* Keep header, bio, education, news/announcements, and social strictly in the left lane */
    .post .post-header,
    .post article > :not(.profile) {
      width: calc(100% - var(--profile-lane)) !important;
      max-width: calc(100% - var(--profile-lane)) !important;
      margin-left: 0 !important;
      margin-right: auto !important;
      box-sizing: border-box !important;
    }

    /* Target the profile wrapper directly */
    .post .profile {
      position: -webkit-sticky !important; /* Safari */
      position: sticky !important;         /* Dynamic sticky on scroll */
      top: 5rem !important;                /* Distance from navbar when scrolling */
      width: var(--profile-width) !important;
      margin-top: -12.5rem !important;     /* Pulls image up past the 4-line subtitle */
      margin-bottom: 1.5rem !important;
      margin-left: 0 !important;
      margin-right: 0 !important;
      float: right !important;
      z-index: 10;
    }

    /* Style the office/dept text below the photo */
    .post .profile .more-info {
      font-size: 0.82rem;
      line-height: 1.35;
      margin-top: 0.5rem;
    }
  }

  /* 3. Mobile screen display: unstick and reset to full width */
  @media (max-width: 576px) {
    .post .profile {
      position: static !important;
      float: none !important;
      width: 100% !important;
      margin: 1rem auto !important;
      text-align: center;
    }
  }
</style>
