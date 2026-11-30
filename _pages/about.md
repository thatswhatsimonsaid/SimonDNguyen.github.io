---
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>

/* =========================================
   About Page Styling
   ========================================= */

.about-page {
  --about-accent: #315b80;
  --about-muted: #697580;
  --about-border: #dce2e8;
  --about-light: #eef3f8;
  line-height: 1.7;
}

/* Job market banner */
.about-page .job-market {
  background: var(--about-light);
  border: 1px solid #c5d5e3;
  border-left: 4px solid var(--about-accent);
  border-radius: 6px;
  padding: 20px 24px;
  margin-bottom: 28px;
}

.about-page .job-market-title {
  font-size: 1.1em;
  font-weight: 700;
  color: var(--about-accent);
  margin-bottom: 8px;
}

.about-page .job-market p {
  font-size: 0.9em;
  margin: 0 0 14px;
}

/* Contact buttons */
.about-page .contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.about-page .contact-links a {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 5px 12px;
  border: 1px solid var(--about-accent);
  border-radius: 5px;
  color: var(--about-accent);
  font-size: 0.8em;
  font-weight: 600;
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}

.about-page .contact-links a:hover {
  background: var(--about-accent);
  color: white;
}

/* Introduction */
.about-page .about-intro {
  font-size: 1em;
  line-height: 1.75;
}

/* Section headings */
.about-page .section-heading {
  font-size: 1.35em;
  margin-top: 1.7em;
  margin-bottom: 0.6em;
  padding-bottom: 0.5em;
  border-bottom: 2px solid var(--about-border);
}

/* Research interests */
.about-page .research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 14px 0;
}

.about-page .research-tag {
  display: inline-block;
  background: var(--about-light);
  color: var(--about-accent);
  border-radius: 5px;
  padding: 4px 9px;
  font-size: 0.75em;
  font-weight: 500;
}

/* Experience cards */
.about-page .experience-card {
  display: grid;
  grid-template-columns: 90px minmax(0, 1fr);
  gap: 22px;
  padding: 20px 0;
  border-bottom: 1px solid var(--about-border);
  align-items: start;
}

.about-page .experience-card:last-child {
  border-bottom: none;
}

/* Company and university monograms */
.about-page .organization-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 84px;
  height: 84px;
  border-radius: 8px;
  background: #ffffff;
  padding: 8px;
  box-sizing: border-box;
}

.about-page .organization-logo img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

/* Experience text */
.about-page .organization-name {
  font-size: 1.1em;
  font-weight: 700;
  margin: 0 0 3px;
}

.about-page .organization-name a {
  color: inherit;
  text-decoration: none;
}

.about-page .organization-name a:hover {
  color: var(--about-accent);
}

.about-page .position-title {
  font-size: 0.95em;
  font-weight: 600;
  margin-bottom: 4px;
}

.about-page .position-date {
  color: var(--about-muted);
  font-size: 0.8em;
  margin-bottom: 8px;
}

.about-page .position-description {
  font-size: 0.9em;
  line-height: 1.65;
  margin: 0;
}

/* Mobile layout */
@media (max-width: 600px) {
  .about-page .experience-card {
    grid-template-columns: 65px minmax(0, 1fr);
    gap: 14px;
  }

  .about-page .organization-logo {
    width: 60px;
    height: 60px;
  }

  .about-page .job-market {
    padding: 16px;
  }
}

</style>


<div class="about-page" markdown="0">

  <!-- =====================================
       JOB MARKET BANNER
       ===================================== -->

  <div class="job-market">

    <div class="job-market-title">
      <i class="fas fa-briefcase" aria-hidden="true"></i>
      Open to Industry Opportunities
    </div>

    <p>
      I am currently on the industry job market, seeking
      <strong>Data Scientist, Applied Scientist, and
      Research Scientist</strong> positions for 2027.
      I would love to connect!
    </p>

    <div class="contact-links">

      <a href="https://www.linkedin.com/in/thatswhatsimonsaid/"
         target="_blank" rel="noopener noreferrer">
        <i class="fab fa-linkedin" aria-hidden="true"></i>
        LinkedIn
      </a>

      <a href="mailto:simondn@uw.edu">
        <i class="fas fa-envelope" aria-hidden="true"></i>
        Email
      </a>

      <a href="https://thatswhatsimonsaid.github.io/SimonDNguyen.github.io/files/Resume.pdf"
         target="_blank" rel="noopener noreferrer">
        <i class="fas fa-file-alt" aria-hidden="true"></i>
        Resume
      </a>

    </div>

  </div>


  <!-- =====================================
       RESEARCH INTRODUCTION
       ===================================== -->

  <div class="about-intro">

    <p>
      I am a <strong>Ph.D. candidate in Statistics at the
      University of Washington</strong>, advised by
      <a href="https://thmccormick.github.io/">
        Tyler H. McCormick</a>.
      I expect to graduate in March 2027.
    </p>

    <p>
      My research lies at the intersection of
      <strong>statistical machine learning</strong> and
      <strong>decision-making under uncertainty</strong>.
      I develop methods that leverage model multiplicity,
      uncertainty quantification, and sequential learning
      to improve the efficiency, reliability, and
      interpretability of machine learning systems.
    </p>

  </div>


  <!-- =====================================
       RESEARCH INTERESTS
       ===================================== -->

  <strong>Research Interests</strong>

  <div class="research-tags">
    <span class="research-tag">Active Learning</span>
    <span class="research-tag">Reinforcement Learning</span>
    <span class="research-tag">Statistical Machine Learning</span>
    <span class="research-tag">Rashomon Sets</span>
    <span class="research-tag">Uncertainty Quantification</span>
    <span class="research-tag">Algorithmic Stability</span>
    <span class="research-tag">Causal Inference</span>
  </div>


  <!-- =====================================
       INDUSTRY EXPERIENCE
       ===================================== -->

  <h2 class="section-heading">Industry Experience</h2>

  <!-- Google -->

  <div class="experience-card">

    <div class="organization-logo">
      <img src="/SimonDNguyen.github.io/images/logos/google.svg"
          alt="Google">
    </div>

    <div>

      <div class="organization-name">
        <a href="https://www.google.com/">Google</a>
      </div>

      <div class="position-title">
        Business Data Scientist Intern
      </div>

      <div class="position-date">
        Summer 2026 · Sales and Applied AI
      </div>

      <p class="position-description">
        Developed reinforcement learning approaches for
        next-best-action recommendation systems, exploring
        sequential decision-making strategies to recommend
        bundles of actions.
      </p>

    </div>

  </div>


  <!-- Center for Naval Analyses -->

  <div class="experience-card">

    <div class="organization-logo">
      <img src="/SimonDNguyen.github.io/images/logos/cna.png"
          alt="Center for Naval Analyses">
    </div>

    <div>

      <div class="organization-name">
        <a href="https://www.cna.org/">
          Center for Naval Analyses
        </a>
      </div>

      <div class="position-title">
        Data Science Intern
      </div>

      <div class="position-date">
        Summer 2025
      </div>

      <p class="position-description">
        Worked on operational forecasting and decision-support
        problems, including aircraft parts demand forecasting
        and large language model-based wargaming applications.
      </p>

    </div>

  </div>


  <!-- =====================================
       EDUCATION
       ===================================== -->

  <h2 class="section-heading">Education</h2>

  <!-- University of Washington -->

  <div class="experience-card">

    <div class="organization-logo">
      <img src="/SimonDNguyen.github.io/images/logos/washington.svg"
          alt="University of Washington">
    </div>

    <div>

      <div class="organization-name">
        <a href="https://stat.uw.edu/">
          University of Washington
        </a>
      </div>

      <div class="position-title">
        Ph.D. in Statistics
      </div>

      <div class="position-date">
        Expected March 2027 · Seattle, WA
      </div>

      <p class="position-description">
        Advisor:
        <a href="https://thmccormick.github.io/">
          Tyler H. McCormick</a>.
      </p>

    </div>

  </div>


  <!-- University of Michigan -->

  <div class="experience-card">

    <div class="organization-logo">
      <img src="/SimonDNguyen.github.io/images/logos/michigan.svg"
          alt="University of Michigan">
    </div>

    <div>

      <div class="organization-name">
        <a href="https://lsa.umich.edu/stats">
          University of Michigan
        </a>
      </div>

      <div class="position-title">
        M.S. in Statistics
      </div>

      <div class="position-date">
        Ann Arbor, MI
      </div>

      <p class="position-description">
        Advisers:
       <a href="https://lsa.umich.edu/stats/people/faculty/bbh.html">
        Ben B. Hansen</a> and
       <a href="https://d3c.isr.umich.edu/person/daniel-almirall/">
          Daniel Almirall</a>.

        Supported by the
        <a href="https://rackham.umich.edu/funding/rackham-merit-fellowship-program/">
          Rackham Merit Fellowship</a>
        through the
        <a href="https://lsa.umich.edu/stats/masters_students/mastersprograms/bridge-stats-masters-program.html">
          Statistics Bridge Master's Program</a>.
      </p>

    </div>

  </div>

  <!-- University of California, Irvine -->

  <div class="experience-card">

    <div class="organization-logo">
      <img src="/SimonDNguyen.github.io/images/logos/uci.svg"
           alt="University of California, Irvine">
    </div>

    <div>

      <div class="organization-name">
        <a href="https://uci.edu/">
          University of California, Irvine
        </a>
      </div>

      <div class="position-title">
        B.S. in Mathematics
        <br>
        B.A. in Economics
      </div>

      <p class="position-description">
        Minor in Statistics
      </p>

      <div class="position-date">
        Irvine, CA
      </div>

    </div>

  </div>

</div>