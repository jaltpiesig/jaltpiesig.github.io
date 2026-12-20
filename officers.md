---
layout: default
title: Meet the Officers
permalink: /officers/
---

<!-- Custom Styling matching publications.md & index.md design system -->
<style>
  :root {
    --pie-heading-dark: #8a48b8;    /* Darkened lilac/purple for headings */
    --pie-purple-pink: #e28cb9;     /* Purple-pink accent */
    --pie-light-lilac: #e3daf5;     /* Light lilac text inside dark boxes */
  }

  body {
    background-color: var(--bg-lavender, #F4F3F7);
  }

  /* Sloped hero container matching publications.md / index.md */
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

  .officer-avatar-main {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid rgba(138, 72, 184, 0.25);
    flex-shrink: 0;
  }

  .officer-avatar-sub {
    width: 70px;
    height: 70px;
    border-radius: 50%;
    object-fit: cover;
    border: 2px solid rgba(138, 72, 184, 0.25);
    margin: 0 auto 10px auto;
    display: block;
  }

  .officer-card-content {
    flex: 1;
  }

  .officer-card-wrapper {
    display: flex;
    gap: 20px;
    align-items: flex-start;
    background: #ffffff;
    border: 1px solid rgba(138, 72, 184, 0.18);
    border-radius: 8px;
    padding: 22px;
    box-shadow: 0 2px 6px rgba(0,0,0,0.02);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }

  .officer-card-wrapper:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(138, 72, 184, 0.1);
    border-color: var(--pie-heading-dark);
  }

  .officer-subcard {
    background: #ffffff;
    border: 1px solid rgba(138, 72, 184, 0.18);
    border-radius: 8px;
    padding: 15px;
    text-align: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.02);
    transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  }

  .officer-subcard:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 16px rgba(138, 72, 184, 0.1);
    border-color: var(--pie-heading-dark);
  }

  .heading-serif {
    font-family: "Playfair Display", "Georgia", "Times New Roman", serif;
    color: var(--pie-heading-dark);
    font-size: 1.5rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  @media (max-width: 600px) {
    .officer-card-wrapper {
      flex-direction: column;
      align-items: center;
      text-align: center;
    }
  }
</style>

<!-- Top Hero Sloped Dark Box (Matching publications.md) -->
<div class="sloped-box-top">
  <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 20px;">
    <!-- Left Intro Text -->
    <div style="flex: 1 1 300px; max-width: 650px;">
      <h1 style="color: #ffffff; font-size: 2rem; margin-bottom: 12px; font-weight: bold; margin-top: 0;">MEET THE OFFICERS</h1>
      <p style="color: var(--pie-light-lilac); font-size: 1rem; line-height: 1.6; margin: 0;">
        Get to know the dedicated team behind the JALT Performance in Education Special Interest Group.
      </p>
    </div>

    <!-- Right Brand Graphic -->
    <div class="hero-brand-graphic">
      <img src="{{ '/assets/images/logo.png' | relative_url }}" alt="PIE SIG Logo" class="hero-banner-logo">
    </div>
  </div>
</div>

<!-- Core Officers Section -->
<h2 class="heading-serif" style="margin-top: 10px; margin-bottom: 20px;">CORE OFFICERS</h2>

<!-- Detailed Bios Grid (Single Column with Left Circular Profile Picture) -->
<div class="officers-bio-grid" style="display: grid; grid-template-columns: 1fr; gap: 20px; margin-bottom: 35px;">

  <!-- Darren Kinsman (President) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/kinsman.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Darren Kinsman" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">DARREN KINSMAN</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 12px; margin-top: 0;">PIE President</h3>
      <p style="font-size: 0.9rem; line-height: 1.6; color: #333; margin: 0;">
        Darren has been teaching in Japan since 1998. Originally from eastern Canada, he earned his bachelor’s degree in political science followed by a bachelor’s degree in education with training in educational drama from renown Canadian playwright and educator Ilkay Silk. After teaching in Japan for some years, he returned to Canada to get his CELTA certification and later a Master of Arts degree.
      </p>
      <p style="font-size: 0.9rem; line-height: 1.6; color: #333; margin-top: 10px; margin-bottom: 0;">
        Over his career, he has taught at language schools, and a private high school, where he instructed students in both drama and choral singing in addition to traditional subjects. He currently teaches at the university level and is a Member-at-Large for JALT Sendai Chapter. He has written articles on drama, choral English, and the use of portfolios in the writing classroom. He has given numerous talks on the topic of drama in the language classroom at local, national, and international conferences.
      </p>
    </div>
  </div>

  <!-- Ariel Tabak (Program Chair) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/tabak.jpg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Ariel Tabak" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">ARIEL TABAK</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 0; margin-top: 0;">Program Chair</h3>
    </div>
  </div>

  <!-- Philip Head (Publications Chair) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/head.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Philip Head" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">PHILIP HEAD</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 0; margin-top: 0;">Publication Chair, Publication Editor, &amp; Journal Editor</h3>
    </div>
  </div>

  <!-- Ashley Ford-Mihashi (Publicity) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/ford-mihashi.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Ashley Ford-Mihashi" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">ASHLEY FORD-MIHASHI</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 0; margin-top: 0;">Assistant Publicity Chair</h3>
    </div>
  </div>

  <!-- James Higa (Treasurer) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/higa.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="James Higa" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">JAMES HIGA</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 0; margin-top: 0;">Treasurer</h3>
    </div>
  </div>

  <!-- David Kluge (Membership Chair + Co-Conferences Chair + other roles) -->
  <div class="officer-card-wrapper">
    <img src="{{ site.baseurl }}/assets/images/officers/kluge.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="David Kluge" class="officer-avatar-main">
    <div class="officer-card-content">
      <h2 style="color: var(--pie-heading-dark); font-size: 1.25rem; font-weight: bold; margin-bottom: 2px; margin-top: 0;">DAVID KLUGE</h2>
      <h3 style="color: var(--primary-navy, #1C2B36); font-size: 0.95rem; font-weight: bold; margin-bottom: 12px; margin-top: 0;">PIE Founder, Membership Chair, Oral Interpretation Chair, Debate Chair, Co-Conferences Chair</h3>
      <p style="font-size: 0.9rem; line-height: 1.6; color: #333; margin: 0;">
        David Kluge (Chukyo University, Adjunct Professor) has been teaching English for 43 years (35 at Japanese universities) and has been involved in Performance in Education (PIE) for 54 years. He is the founder and former president of the JALT Performance in Education SIG. His interests also include Computer-Assisted Language Learning (He was a founding officer of the JALT CALL SIG), cooperative learning, composition, and oral communication, having written textbooks and edited collections on these topics and on PIE.
      </p>
    </div>
  </div>

</div>

<!-- Compact Additional Officers Directory Grid -->
<h2 class="heading-serif" style="margin-top: 35px; margin-bottom: 20px;">ADDITIONAL OFFICERS & ROLES</h2>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 15px; margin-bottom: 35px;">

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/bergman.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Kevin Bergman" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">KEVIN BERGMAN</strong>
    <span style="font-size: 0.85rem; color: #555;">Vice President &amp; Drama Chair</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/rockell.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Kim Rockell" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">KIM ROCKELL</strong>
    <span style="font-size: 0.85rem; color: #555;">Music Chair</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/gallagher.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Anthony Brian Gallagher" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">ANTHONY BRIAN GALLAGHER</strong>
    <span style="font-size: 0.85rem; color: #555;">Assistant Program Chair</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/strickland.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Zach Strickland" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">ZACH STRICKLAND</strong>
    <span style="font-size: 0.85rem; color: #555;">PIE Drama Chair</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/diaz.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Max Diaz" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">MAX DIAZ</strong>
    <span style="font-size: 0.85rem; color: #555;">Web Administrator</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/bussinguer-khavari.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Vivian Bussinguer-Khavari" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">VIVIAN BUSSINGUER-KHAVARI</strong>
    <span style="font-size: 0.85rem; color: #555;">Co-Conferences Chair</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/saiki.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Yukari Saiki" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">YUKARI SAIKI</strong>
    <span style="font-size: 0.85rem; color: #555;">Translator / Japanese Language Coordinator</span>
  </div>

  <div class="officer-subcard">
    <img src="{{ site.baseurl }}/assets/images/officers/rees.jpeg" onerror="this.onerror=null; this.src='data:image/svg+xml;utf8,<svg xmlns=\'http://www.w3.org/2000/svg\' viewBox=\'0 0 24 24\' fill=\'%238a48b8\'><path d=\'M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z\'/></svg>'; this.style.backgroundColor='#e3daf5';" alt="Gordon Rees" class="officer-avatar-sub">
    <strong style="color: var(--pie-heading-dark); display: block; font-size: 1rem;">GORDON REES</strong>
    <span style="font-size: 0.85rem; color: #555;">Social Events Chair &amp; Co-Conferences Chair</span>
  </div>

</div>