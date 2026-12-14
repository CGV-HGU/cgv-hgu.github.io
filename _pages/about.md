---
layout: about
title: about
permalink: /

subtitle: Computer Graphics and Vision Lab @ <a href='https://handong.edu/'>Handong Global University</a>.

profile:
  align: right
  image: CGV_editedlogo.png
  image_circular: false
  more_info: >

video: assets/video/CGV_edited1_EscapeNav.mp4
additional_video: assets/video/CGV_edited2_MotionAmp.mp4
third_video: assets/video/CGV_edited3_IsaacSimAntarctic.mp4

video_title: ESCAPE Nav
additional_video_title: Motion Amplification
third_video_title: Antarctic Simulation in Isaac Sim

# Articles
articles:
  - title: "한동대, 남극 탐사·작업용 휴머노이드 로봇 개발 참여"
    source: "경북도민일보"
    date: "2026.11.30"
    image: "assets/img/article/article-1.jpg"
    url: "https://www.hidomin.com/news/articleView.html?idxno=731711"

  - title: "한동대·지엠디소프트, CCTV 한 장으로 물체 크기 측정…제품화까지"
    source: "경북도민일보"
    date: "2026.09.15"
    image: "assets/img/article/article-2.jpg"
    url: "https://www.hidomin.com/news/articleView.html?idxno=721231"

selected_papers: false
social: false

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<!-- About -->

<h2>About</h2>

<p>
The CGV Lab at Handong Global University advances spatial intelligence through computer vision, computer graphics, and robotics. Our research focuses on autonomous robot navigation in unstructured environments, realistic simulation for autonomous system development and validation, and intelligent visual analysis for understanding physical events and geometric properties of the real world.
</p>


<!-- Mission + Articles -->

<div class="mission-articles-layout">

  <section class="mission-content">

    <h2>Mission</h2>

    <ul>
      <li>Develop reliable autonomous navigation technologies for robots operating in complex and unstructured environments.</li>

      <li>Build realistic simulation environments for the development, testing, and validation of autonomous robotic systems.</li>

      <li>Advance intelligent visual analysis technologies for physical event detection, geometric measurement, and spatial understanding.</li>
    </ul>

  </section>


  <section class="articles-section">

    <h2>Articles</h2>

    <div class="article-list">

      {% for article in page.articles %}

        <a class="article-card"
           href="{{ article.url }}"
           target="_blank"
           rel="noopener noreferrer">

          <img class="article-thumbnail"
               src="{{ article.image | relative_url }}"
               alt="{{ article.title }}">

          <div class="article-info">

            <div class="article-title">
              {{ article.title }}
            </div>

            <div class="article-meta">
              {{ article.source }}{% if article.date %} · {{ article.date }}{% endif %}
            </div>

          </div>

        </a>

      {% else %}

        <p class="article-empty">
          Research-related news and articles will be added here.
        </p>

      {% endfor %}

    </div>

  </section>

</div>


<!-- Lab at a Glance -->

<section class="lab-videos">

  <h2>Lab at a Glance</h2>

  <div class="lab-video-grid">

    <div class="lab-video-item">

      {% include video.liquid path=page.video class="img-fluid rounded z-depth-1" controls=true autoplay=false loop=false muted=false width="100%" %}

      <div class="lab-video-caption">
        {{ page.video_title }}
      </div>

    </div>


    <div class="lab-video-item">

      {% include video.liquid path=page.additional_video class="img-fluid rounded z-depth-1" controls=true autoplay=false loop=false muted=false width="100%" %}

      <div class="lab-video-caption">
        {{ page.additional_video_title }}
      </div>

    </div>


    <div class="lab-video-item">

      {% include video.liquid path=page.third_video class="img-fluid rounded z-depth-1" controls=true autoplay=false loop=false muted=false width="100%" %}

      <div class="lab-video-caption">
        {{ page.third_video_title }}
      </div>

    </div>

  </div>

</section>


<!-- Research Areas -->

<h2>Research Areas</h2>

<div class="research-areas">

  <div class="research-item">

    <div class="research-text">

      <h5>
        <span class="research-dot"></span>
        Autonomous Robot Navigation & Spatial Intelligence
      </h5>

      <p>
        Unstructured Environments, Terrain Understanding,
        Traversability Estimation, Localization,
        Path Planning & Control
      </p>

    </div>

    <div class="research-image">
      <img src="/assets/img/about/1.jpg"
           alt="Autonomous Robot Navigation">
    </div>

  </div>


  <div class="research-item">

    <div class="research-text">

      <h5>
        <span class="research-dot"></span>
        3D Reconstruction & Robotic Simulation
      </h5>

      <p>
        Neural Rendering, Digital Twins, Physics-based Simulation,
        Autonomous Navigation Testing & Validation
      </p>

    </div>

    <div class="research-image">
      <img src="/assets/img/about/2.jpg"
           alt="3D Reconstruction & Robotic Simulation">
    </div>

  </div>


  <div class="research-item">

    <div class="research-text">

      <h5>
        <span class="research-dot"></span>
        Computer Vision & Intelligent Visual Analysis
      </h5>

      <p>
        Collision Detection, Motion Analysis & Magnification,
        Image-based Measurement, Object Dimension Estimation
      </p>

    </div>

    <div class="research-image">
      <img src="/assets/img/about/3.jpg"
           alt="Computer Vision & Intelligent Visual Analysis">
    </div>

  </div>

</div>
