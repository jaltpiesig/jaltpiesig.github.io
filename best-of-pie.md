---
layout: default
title: Best of PIE SIG
permalink: /best-of-pie/
---

<!-- Custom CSS matching index.md and about.md -->
<style>
  :root {
    --pie-heading-dark: #8a48b8;    /* Darkened lilac/purple for headings */
    --pie-purple-pink: #e28cb9;     /* Purple-pink accent */
    --pie-light-lilac: #e3daf5;     /* Light lilac text inside dark boxes */
    --pie-lilac-hover: #ffffff;
  }

  body {
    background-color: var(--bg-lavender, #F4F3F7);
  }

  /* Sloped hero container matching index.md */
  .sloped-box-top {
    position: relative;
    background-color: var(--primary-navy, #1C2B36) !important;
    clip-path: polygon(0 0, 100% 12px, 100% 100%, 0 calc(100% - 12px));
    padding: 35px 25px 40px 25px;
    margin-bottom: 30px;
    border-bottom: 4px solid;
    border-image: linear-gradient(to right, var(--pie-heading-dark), var(--pie-purple-pink)) 1;
  }

  .sloped-box-top .hero-brand-graphic {
    display: flex;
    align-items: flex-start;
    justify-content: flex-end;
    border-left: 1px solid rgba(255, 255, 255, 0.15);
    padding-left: 20px;
    flex: 0 0 auto;
  }

  .sloped-box-top .hero-banner-logo {
    width: auto;
    height: auto;
    max-width: 100%;
    object-fit: contain;
    display: block;
  }

  @media (max-width: 768px) {
    .sloped-box-top .hero-brand-graphic {
      align-items: flex-start;
      justify-content: flex-start;
      border-left: none;
      border-top: 1px solid rgba(255, 255, 255, 0.15);
      padding-left: 0;
      padding-top: 15px;
      width: 100%;
    }

    .sloped-box-top .hero-banner-logo {
      width: auto;
      height: auto;
      max-width: 140px;
      max-height: 80px;
      object-fit: contain;
    }
  }

  .heading-serif {
    font-family: "Playfair Display", "Georgia", "Times New Roman", serif;
    color: var(--pie-heading-dark);
    font-size: 1.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  /* Navigation Pills matching about dark style */
  .category-nav-btn {
    background-color: var(--primary-navy, #1C2B36);
    color: #ffffff;
    padding: 10px 18px;
    border-radius: 4px;
    text-decoration: none;
    font-weight: bold;
    font-size: 0.85rem;
    transition: background-color 0.2s ease, color 0.2s ease;
  }

  .category-nav-btn:hover {
    background-color: var(--burgundy-accent, #7A0C2E);
    color: #ffffff;
  }

  .award-link {
    color: var(--pie-heading-dark);
    font-weight: bold;
    text-decoration: underline;
    transition: color 0.2s ease;
  }

  .award-link:hover {
    color: var(--pie-purple-pink);
  }
</style>

<!-- Top Hero Sloped Dark Box -->
<div class="sloped-box-top">
  <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 20px;">
    <!-- Left Intro Text -->
    <div style="flex: 1 1 300px; max-width: 650px;">
      <h1 style="color: #ffffff; font-size: 2rem; margin-bottom: 12px; font-weight: bold; margin-top: 0;">BEST OF PIE SIG</h1>
      <p style="color: var(--pie-light-lilac); font-size: 1rem; line-height: 1.6; margin: 0;">
        Celebrating outstanding presentations, performances, and scholarly contributions by our SIG members.
      </p>
    </div>

    <!-- Right Brand Graphic -->
    <div class="hero-brand-graphic">
      <img src="{{ '/assets/images/logo.png' | relative_url }}" alt="PIE SIG Logo" class="hero-banner-logo">
    </div>
  </div>
</div>

<!-- Intro Description Box (Resting on page background) -->
<div style="margin-bottom: 30px; padding: 0 5px;">
  <p style="font-size: 0.98rem; line-height: 1.6; color: var(--text-dark, #222222); margin: 0;">
    PIE SIG has been giving awards for over 10 years to PIE SIG presenters who have demonstrated excellence in their presentations. Some of these individuals and their contributions have been recognised through <a href="https://jalt.org/main/best-jalt" target="_blank" rel="noopener" class="award-link">JALT’s Michele Steele Best of JALT Awards</a> and some through our own PIE SIG Best Presentation, Best Performance, and Best Student Performance awards.
  </p>
</div>

<!-- Category Navigation -->
<div style="display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 35px;">
  <a href="#best-of-jalt" class="category-nav-btn">PIE SIG Best of JALT</a>
  <a href="#pie-sig-awards" class="category-nav-btn">PIE SIG Presentation & Performance Awards</a>
</div>

<!-- 1. PIE SIG BEST OF JALT -->
<section id="best-of-jalt" style="margin-bottom: 45px; padding: 0 5px;">
  <h2 class="heading-serif" style="margin-bottom: 20px;">
    PIE SIG BEST OF JALT
  </h2>

  <div style="display: flex; flex-direction: column; gap: 15px;">

    <!-- 2019 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2019</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block; margin-bottom: 4px;">Chhayankdhar Singh Rathore</strong>
      <p style="font-size: 0.92rem; margin: 0;">
        <a href="https://researchmap.jp/ChhayankdharRathore/presentations/30030370" target="_blank" rel="noopener" class="award-link">Two-day process drama workshop</a>
      </p>
    </div>

    <!-- 2018 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2018</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block; margin-bottom: 4px;">Yoko Morimoto (November, 2018)</strong>
      <p style="font-size: 0.92rem; color: #444; margin: 0;">
        5 Drama-inspired mini activities backed by neuroscience
      </p>
    </div>

    <!-- 2017 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2017</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block; margin-bottom: 4px;">Vivien Bussinguer-Khavari</strong>
      <p style="font-size: 0.92rem; color: #444; margin: 0;">
        Games can be serious & debates can be fun
      </p>
    </div>

    <!-- 2015 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2015</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block; margin-bottom: 4px;">Matthew Barbee</strong>
      <p style="font-size: 0.92rem; color: #444; margin: 0;">
        Defending drama in the L2 classroom: Building bonds between teachers and administrators
      </p>
    </div>

    <!-- 2013 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2013</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block;">Aya Kawakami and Dawn Kobayashi</strong>
    </div>

    <!-- 2012 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.8rem; background: var(--primary-navy, #1C2B36); color: #ffffff; padding: 3px 10px; border-radius: 4px; font-weight: bold; display: inline-block; margin-bottom: 8px;">2012</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block; margin-bottom: 4px;">Harry Harris</strong>
      <p style="font-size: 0.92rem; color: #444; margin: 0;">
        Debate for the needs of the second language classroom
      </p>
    </div>

  </div>
</section>

<!-- 2. PIE SIG PRESENTATION AND PERFORMANCE AWARDS -->
<section id="pie-sig-awards" style="margin-bottom: 35px; padding: 0 5px;">
  <h2 class="heading-serif" style="margin-bottom: 20px;">
    PIE SIG PRESENTATION AND PERFORMANCE AWARDS
  </h2>

  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px;">
    
    <!-- Best Performance 2019 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.85rem; color: var(--pie-heading-dark); font-weight: bold; display: block; margin-bottom: 6px;">PIE SIG Best Performance 2019</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block;">Vivian Bussinguer-Khavari and Kim Rockell</strong>
    </div>

    <!-- Best Student Performance 2019 -->
    <div style="border-bottom: 1px solid rgba(138, 72, 184, 0.2); padding-bottom: 15px;">
      <span style="font-size: 0.85rem; color: var(--pie-heading-dark); font-weight: bold; display: block; margin-bottom: 6px;">PIE SIG Best Student Performance 2019</span>
      <strong style="color: var(--text-dark, #222222); font-size: 1.1rem; display: block;">Japan Coast Guard Academy</strong>
    </div>

  </div>
</section>