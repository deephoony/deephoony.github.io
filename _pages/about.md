---
layout: about
permalink: /

profile:
  align: right
  image: chang-hoon-jeong.jpg
  image_circular: true
  more_info:

selected_papers: false
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

<style>
  .post article {
    --global-theme-color: #0b3d91;
    --global-hover-color: #062c6e;
  }

  html[data-theme="dark"] .post article {
    --global-theme-color: #58a6ff;
    --global-hover-color: #79b8ff;
  }

  .profile-links {
    margin: 0 0 1.1rem;
    font-size: 0.95em;
  }

  .profile-links a {
    display: inline-block;
    margin: 0 1.2rem 0.4rem 0;
    color: var(--global-theme-color);
    text-decoration: none;
    white-space: nowrap;
  }

  .profile-links a:hover {
    color: var(--global-hover-color);
    text-decoration: underline;
  }

  .profile-links i {
    margin-right: 0.45em;
    font-size: 1.05em;
  }

  .pub-marker {
    display: inline-block;
    width: 0.68em;
    height: 0.68em;
    margin-right: 0.38em;
    border-radius: 50%;
    vertical-align: 0.06em;
  }

  .pub-conference {
    background: #c97979;
  }

  .pub-journal {
    background: #c5a654;
  }

  .pub-workshop {
    background: #6f9b7e;
  }

  .pub-book {
    background: #6d90b8;
  }

  .pub-review {
    background: #9a7cad;
  }

  .pub-note {
    font-size: 0.85em;
    opacity: 0.75;
    margin-top: -0.4rem;
  }

  .page-toc {
    display: flex;
    flex-wrap: wrap;
    gap: 0.45rem 1.2rem;
    margin: 1.8rem 0 0.5rem;
    padding-top: 0.9rem;
    border-top: 1px solid var(--global-divider-color);
    font-size: 0.95em;
  }

  .page-toc a {
    color: var(--global-theme-color);
    text-decoration: none;
  }

  .page-toc a:hover {
    color: var(--global-hover-color);
    text-decoration: underline;
  }

  .post article h2 {
    scroll-margin-top: 5rem;
  }

  @media (prefers-reduced-motion: no-preference) {
    html {
      scroll-behavior: smooth;
    }
  }
</style>

<div class="profile-links">
  <a href="mailto:kevinjeong@snu.ac.kr"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email</a>
  <a href="{{ '/assets/pdf/chang-hoon-jeong-cv.pdf' | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-file-pdf" aria-hidden="true"></i>CV</a>
  <a href="https://scholar.google.com/citations?user=osu6srUAAAAJ"><i class="fa-brands fa-google-scholar" aria-hidden="true"></i>Google Scholar</a>
  <a href="https://github.com/deephoony"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a>
  <a href="https://www.linkedin.com/in/chang-hoon-jeong-71b536139/"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
</div>

I am a Ph.D. candidate in the Department of [Computer Science and Engineering](https://cse.snu.ac.kr/en) at [Seoul National University](https://en.snu.ac.kr/index.html), advised by [Byoung-Tak Zhang](https://bi.snu.ac.kr/members/byoung-tak-zhang.html).

My research focuses on how reinforcement-learning agents can learn to learn. That involves building useful task representations, generalizing across tasks, and adapting quickly to unfamiliar environments. I am especially interested in meta-reinforcement learning and offline reinforcement learning, where I study task representations that stay reliable as the task changes. I also have a strong interest in continual reinforcement learning and out-of-distribution generalization.

Before beginning my Ph.D., I worked as a researcher at the [AI Institute of Seoul National University (AIIS)](https://aiis.snu.ac.kr/eng/index_new.php) and received my B.S. in Computer Science and Engineering from [Dongguk University](https://www.dongguk.edu/eng/main).

Outside research, I play tennis 🎾 and Go ⚫⚪, and I am a big fan of [Carlos Alcaraz](https://www.instagram.com/carlitosalcarazz/) in tennis and [Shin Jin-seo](https://en.wikipedia.org/wiki/Shin_Jin-seo) in Go. If you enjoy either game and would like to play, please feel free to reach out. I would be happy to meet you on the court or over the board! 😊

<nav class="page-toc" aria-label="On this page">
  <a href="#research-interests">Research Interests</a>
  <a href="#selected-publications">Selected Publications</a>
  <a href="#teaching-experience">Teaching Experience</a>
  <a href="#academic-service">Academic Service</a>
</nav>

## Research Interests

- Meta-reinforcement learning
- Offline reinforcement learning
- Generalization in reinforcement learning
- Continual reinforcement learning
- Out-of-distribution generalization

## Selected Publications

<p>
  <strong>
    <span class="pub-marker pub-book" role="img" aria-label="Book"></span>1 Book ·
    <span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>5 Conferences ·
    <span class="pub-marker pub-journal" role="img" aria-label="Journal"></span>1 Journal ·
    <span class="pub-marker pub-workshop" role="img" aria-label="Workshop"></span>3 Workshops ·
    <span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>6 Under Review
  </strong>
</p>

<div class="publications">
  <ol class="bibliography">
    <li>
      <div class="title"><span class="pub-marker pub-book" role="img" aria-label="Book"></span>Meta-Learning for Everyone: Building Few-Shot Learning Models and Fast Reinforcement Learning Agents with PyTorch</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Seung-Hyun Lee, Dongmin Lee, Luna Sung-eun Jang, <a href="https://www.seungjaeryanlee.com/">Seungjae Ryan Lee</a>, and Seungje Yoon; reviewed by <a href="https://sites.google.com/view/sungjoon-choi/home?authuser=0">Sungjoon Choi</a></div>
      <div class="periodical"><em>Wikibooks</em>, 2022</div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://wikibook.co.kr/metalearning/" role="button">Book</a><a class="btn btn-sm z-depth-0" href="https://github.com/dongminlee94/meta-learning-for-everyone" role="button">Code</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>What In-Context Reinforcement Learners Infer About Unseen Tasks</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin<sup>*</sup>, Hanwool Sul<sup>*</sup>, Luna Sung-eun Jang<sup>*</sup>, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>International Conference on Learning Representations (ICLR)</em>, 2027</div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://arxiv.org/pdf/2612.32402" role="button">PDF</a><a class="btn btn-sm z-depth-0" href="https://github.com/deephoony/hullsnap" role="button">Code</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>Why Subspace Protection Needs a Fixed Rank and Neuron Recycling in Task-Free Continual Learning</div>
      <div class="author">Kisung Shin, <strong>Chang-Hoon Jeong</strong>, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>International Conference on Learning Representations (ICLR)</em>, 2027</div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>Reframing Video Inverse Tone Mapping as Blind Posterior Inference via Latent Luminance Supervision</div>
      <div class="author">Hanwool Sul, <strong>Chang-Hoon Jeong</strong>, Kisung Shin, Bomseok Park, Donghoon Cha, Hansl von Kwon, Ku DoHyung, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>AAAI Conference on Artificial Intelligence (AAAI)</em>, 2027 (Oral Presentation)</div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://arxiv.org/pdf/2611.15146" role="button">PDF</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning</div>
      <div class="author">Kisung Shin, <strong>Chang-Hoon Jeong</strong>, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>AAAI Conference on Artificial Intelligence (AAAI)</em>, 2027</div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://arxiv.org/pdf/2612.22921" role="button">PDF</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-conference" role="img" aria-label="Conference"></span>Pessimistic Latent Task-aware Optimization for Robust Offline Meta-Reinforcement Learning</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Conference on Neural Information Processing Systems (NeurIPS)</em>, 2026</div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://arxiv.org/abs/2610.15428" role="button">PDF</a><a class="btn btn-sm z-depth-0" href="https://github.com/deephoony/plato" role="button">Code</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-journal" role="img" aria-label="Journal"></span>Drift-Gated Ensemble Pessimism for Offline Meta-Reinforcement Learning Robust to Behavior-Policy Shift</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Journal of KIISE (JOK)</em>, 2026</div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-workshop" role="img" aria-label="Workshop"></span>Blind Spots of Quality Metrics for Unobserved Regions in SDR-to-HDR Video</div>
      <div class="author">Hanwool Sul, <strong>Chang-Hoon Jeong</strong>, Kisung Shin, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>WACV 2027 Workshop WVAQ</em></div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://openreview.net/pdf?id=nD7vpz1hdA" role="button">PDF</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-workshop" role="img" aria-label="Workshop"></span>Sign and Magnitude: Two Aspects of Parameter Drift in Continual Learning</div>
      <div class="author">Kisung Shin, <strong>Chang-Hoon Jeong</strong>, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><a href="https://openreview.net/group?id=NeurIPS.cc/2026/Workshop/CL4FMAgents/Authors&amp;referrer=%5BHomepage%5D(%2F)"><em>NeurIPS 2026 Workshop CL4FMAgents</em></a></div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://openreview.net/pdf?id=UBL0WZFVWy" role="button">PDF</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-workshop" role="img" aria-label="Workshop"></span>C<sup>3</sup>: Contrastive Learning for Cross-domain Correspondence in Few-shot Image Generation</div>
      <div class="author"><a href="https://komkmm.github.io/">Hyuk-Gi Lee</a>, <a href="https://heilaboratory.github.io/team/gckang">Gi-Cheon Kang</a>, <strong>Chang-Hoon Jeong</strong>, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><a href="https://ctrlgenworkshop.github.io/"><em>NeurIPS 2021 Workshop CtrlGen</em></a></div>
      <div class="links"><a class="btn btn-sm z-depth-0" href="https://ctrlgenworkshop.github.io/camready/40/CameraReady/NIPS_Workshop_camera_ready.pdf" role="button">PDF</a></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>Exploratory Prompting for In-Context Reinforcement Learning</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Luna Sung-eun Jang, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>Decision Diversity Should Match Linguistic Ambiguity: Distributional Alignment for Offline Meta-Reinforcement Learning</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>LiBRA: Lightweight Latent Bracketing for HDR Video Generation</div>
      <div class="author">Hanwool Sul, <strong>Chang-Hoon Jeong</strong>, Kisung Shin, Donghoon Cha, Bomseok Park, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>Out-of-Distribution Failure in Offline Meta-Reinforcement Learning: Diagnosis and Test-Time Remedy</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin<sup>*</sup>, Hanwool Sul<sup>*</sup>, Luna Sung-eun Jang<sup>*</sup>, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>Understanding Loss of Plasticity Through Unit Activity and Weight-Mean Drift</div>
      <div class="author">Kisung Shin, <strong>Chang-Hoon Jeong</strong>, Hanwool Sul, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
    <li>
      <div class="title"><span class="pub-marker pub-review" role="img" aria-label="Under Review"></span>Latent-Conservative Optimization for Robust Offline Meta-Reinforcement Learning</div>
      <div class="author"><strong>Chang-Hoon Jeong</strong>, Kisung Shin, <a href="https://yeonjisong.github.io/">Yeon-Ji Song</a>, and <a href="https://bi.snu.ac.kr/members/byoung-tak-zhang.html">Byoung-Tak Zhang</a><sup>&dagger;</sup></div>
      <div class="periodical"><em>Under Review</em></div>
    </li>
  </ol>
</div>

<p class="pub-note"><sup>*</sup>Equal contribution as co-second authors. <sup>&dagger;</sup>Corresponding author.</p>

## Teaching Experience

- **Instructor** · Introduction to Artificial Intelligence, Duksung Women's University (Fall 2024)
- **Instructor** · Reinforcement Learning, Samsung Electronics Research (July 2018 – January 2019)
- **Teaching Assistant** · Artificial Intelligence, Seoul National University (Spring 2022, Spring 2023)
- **Teaching Assistant** · Data Structure, Dongguk University (Spring 2019)
- **Teaching Assistant** · Machine Learning, Dongguk University (Spring 2018)

## Academic Service

- **Reviewer** · Conference on Neural Information Processing Systems (NeurIPS)
- **Reviewer** · IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)
