---
title: "Research"
author_profile: true
redirect_from:
  - /talks.html
---

<style>
/* =========================================
   Research Page Styling
   ========================================= */

.research-page {
  --research-accent: #315b80;
  --research-muted: #697580;
  --research-border: #dce2e8;
  --research-light: #eef3f8;
}

/* Research introduction */
.research-page .research-intro {
  font-size: 1em;
  line-height: 1.7;
  margin-bottom: 1em;
}

/* Section headings */
.research-page .research-heading {
  font-size: 1.4em;
  margin-top: 1.8em;
  margin-bottom: 0.3em;
  padding-bottom: 0.5em;
  border-bottom: 2px solid var(--research-border);
}

/* Research cards */
.research-page .research-card {
  display: grid;
  grid-template-columns: minmax(135px, 28%) minmax(0, 1fr);
  gap: 24px;
  padding: 28px 0;
  border-bottom: 1px solid var(--research-border);
  align-items: start;
}

/* Research thumbnails */
.research-page .research-figure {
  min-width: 0;
  margin: 0;
}

.research-page .research-figure img,
.research-page .research-figure svg {
  display: block;
  width: 100%;
  height: auto;
  border-radius: 8px;
}

.research-page .figure-caption {
  text-align: center;
  color: var(--research-muted);
  font-size: 0.72em;
  margin-top: 8px;
}

/* Paper titles and metadata */
.research-page .paper-title {
  font-size: 1.15em;
  line-height: 1.4;
  font-weight: 700;
  margin: 0 0 8px;
  padding: 0;
  border: none;
}

.research-page .paper-venue {
  color: var(--research-accent);
  font-size: 0.83em;
  font-weight: 600;
  margin-bottom: 10px;
}

.research-page .paper-description {
  font-size: 0.9em;
  line-height: 1.65;
  margin: 10px 0 12px;
}

/* Research topic tags */
.research-page .research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 10px 0 14px;
}

.research-page .research-tag {
  display: inline-block;
  background: var(--research-light);
  color: var(--research-accent);
  border-radius: 5px;
  padding: 4px 9px;
  font-size: 0.72em;
  font-weight: 500;
  line-height: 1.5;
}

/* Paper and code buttons */
.research-page .paper-links {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 12px 0;
}

.research-page .paper-links a {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  border: 1px solid var(--research-accent);
  border-radius: 5px;
  color: var(--research-accent);
  font-size: 0.8em;
  font-weight: 600;
  text-decoration: none;
  transition: background 0.2s, color 0.2s;
}

.research-page .paper-links a:hover {
  background: var(--research-accent);
  color: white;
}

/* Expandable abstracts */
.research-page .paper-abstract {
  margin-top: 12px;
  font-size: 0.85em;
}

.research-page .paper-abstract summary {
  color: var(--research-muted);
  font-weight: 500;
  cursor: pointer;
}

.research-page .paper-abstract summary:hover {
  color: var(--research-accent);
}

.research-page .abstract-text {
  margin-top: 12px;
  padding: 4px 0 4px 14px;
  border-left: 3px solid var(--research-border);
  line-height: 1.7;
}

.research-page .abstract-text p {
  margin: 0 0 10px;
}

/* Mobile responsiveness */
@media (max-width: 600px) {
  .research-page .research-card {
    grid-template-columns: 1fr;
    gap: 14px;
    padding: 22px 0;
  }

  .research-page .research-figure {
    max-width: 280px;
    margin: 0 auto;
  }

  .research-page .paper-title {
    font-size: 1.1em;
  }
}
</style>

<div class="research-page" markdown="0">

  <!-- =====================================
       RESEARCH INTRODUCTION
       ===================================== -->

  <div class="research-intro">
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

  <div class="research-tags">
    <span class="research-tag">Active Learning</span>
    <span class="research-tag">Reinforcement Learning</span>
    <span class="research-tag">Model Uncertainty</span>
    <span class="research-tag">Rashomon Sets</span>
    <span class="research-tag">Algorithmic Stability</span>
    <span class="research-tag">Causal Inference</span>
  </div>

  <h2 class="research-heading">Selected Research</h2>


  <!-- =====================================
       PROJECT 1: WiGS
       ===================================== -->

  <article class="research-card">

    <div class="research-figure">
      <img src="/SimonDNguyen.github.io/images/research/wigs.svg"
          alt="Adaptive sampling">

      <div class="figure-caption">
        Adaptive sampling
      </div>
    </div>

    <div class="research-content">

      <h3 class="paper-title">
        Reinforcement Learning-Driven Active Learning
        for Regression
      </h3>

      <div class="paper-venue">
        Preprint · 2026
      </div>

      <p class="paper-description">
        We develop a reinforcement learning–driven active 
        learning framework that dynamically selects the 
        most informative data for model training, improving 
        predictive accuracy while reducing labeling costs 
        across diverse datasets.
      </p>

      <div class="research-tags">
        <span class="research-tag">Reinforcement Learning</span>
        <span class="research-tag">Active Learning</span>
        <span class="research-tag">Regression</span>
      </div>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2603.10435">
          <i class="fas fa-file-alt" aria-hidden="true"></i>
          Paper
        </a>
        <a href="https://github.com/thatswhatsimonsaid/WeightedGreedySampling">
          <i class="fab fa-github" aria-hidden="true"></i>
          Code
        </a>
      </div>

      <details class="paper-abstract">
        <summary>Read full abstract</summary>
        <div class="abstract-text">
          <p>
            Active learning for regression reduces labeling
            costs by selecting the most informative samples.
            Improved Greedy Sampling is a prominent method
            that balances feature-space diversity and
            output-space uncertainty using a static,
            multiplicative rule. We propose Weighted improved
            Greedy Sampling (WiGS), which replaces this
            framework with a dynamic, additive criterion.
            We formulate weight selection as a reinforcement
            learning problem, enabling an agent to adapt the
            exploration-investigation balance throughout
            learning. Experiments on 18 benchmark datasets
            and a synthetic environment show WiGS outperforms
            iGS and other baseline methods in both accuracy
            and labeling efficiency, particularly in domains
            with irregular data density where the baseline's
            multiplicative rule ignores high-error samples
            in dense regions.
          </p>
        </div>
      </details>

    </div>

  </article>


  <!-- =====================================
       PROJECT 2: REAL
       ===================================== -->

  <article class="research-card">

    <div class="research-figure">
      <img src="/SimonDNguyen.github.io/images/research/real.svg"
          alt="Rashomon model multiplicity">

      <div class="figure-caption">
        Model multiplicity
      </div>
    </div>

    <div class="research-content">

      <h3 class="paper-title">
        Rashomon-Based Active Learning for
        Interpretability and Efficiency
      </h3>

      <div class="paper-venue">
        Conference on Uncertainty in Artificial Intelligence
        (UAI), 2026
      </div>

      <p class="paper-description">
        We introduce an interpretable active learning 
        framework that leverages the full set of 
        near-optimal decision trees (the Rashomon set)
        to identify the most informative training examples, 
        reducing data-labeling costs and improving learning 
        efficiency, particularly in noisy environments.
      </p>

      <div class="research-tags">
        <span class="research-tag">Rashomon Sets</span>
        <span class="research-tag">Active Learning</span>
        <span class="research-tag">PAC-Bayes</span>
        <span class="research-tag">Interpretability</span>
      </div>

      <div class="paper-links">
        <a href="https://proceedings.mlr.press/v337/nguyen26a.html">
          <i class="fas fa-file-alt" aria-hidden="true"></i>
          Paper
        </a>
        <a href="https://github.com/thatswhatsimonsaid/RashomonActiveLearning">
          <i class="fab fa-github" aria-hidden="true"></i>
          Code
        </a>
      </div>

      <details class="paper-abstract">
        <summary>Read full abstract</summary>
        <div class="abstract-text">
          <p>
            Active learning reduces labeling costs by querying
            samples to maximize information gain. A dominant
            framework, Query-by-Committee, typically relies
            on <em>perturbation-based diversity</em> by inducing
            model disagreement through random feature
            subsetting or data blinding. While this approximates
            one notion of epistemic uncertainty, it sacrifices
            direct characterization of the plausible hypothesis
            space.
          </p>
          <p>
            We propose the complementary approach:
            <strong>Rashomon Ensembled Active Learning
            (REAL)</strong>, which constructs a committee by
            exhaustively enumerating the <em>Rashomon</em> Set
            of all near-optimal models. To address functional
            redundancy within this set, we adopt a Probably
            Approximately Correct-Bayesian framework using
            a <em>Gibbs</em> posterior to weigh committee
            members by their empirical risk.
          </p>
          <p>
            Leveraging recent algorithmic advances, we exactly
            enumerate this set for the class of sparse decision
            trees. Across synthetic and established active
            learning baselines, REAL outperforms randomized
            ensembles, particularly in moderately noisy
            environments where it leverages expanded model
            multiplicity to achieve faster convergence.
          </p>
        </div>
      </details>

    </div>

  </article>


  <!-- =====================================
       PROJECT 3: ALGORITHMIC STABILITY
       ===================================== -->

  <article class="research-card">

    <div class="research-figure">
      <img src="/SimonDNguyen.github.io/images/research/stability.svg"
          alt="Decision boundary stability">

      <div class="figure-caption">
        Decision boundaries
      </div>
    </div>

    <div class="research-content">

      <h3 class="paper-title">
        Evaluating Ensemble Methods for Algorithmic
        Stability Under Data Perturbations
      </h3>

      <div class="paper-venue">
        2026
      </div>

      <p class="paper-description">
        We investigate when subbagging and ensembling the set
        of near-optimal models (the Rashomon set) stabilizes 
        classifiers, demonstrating that ensembling can 
        counterintuitively destabilize already-stable
        prediction algorithms.
      </p>

      <div class="research-tags">
        <span class="research-tag">Algorithmic Stability</span>
        <span class="research-tag">Ensemble Learning</span>
        <span class="research-tag">Rashomon Sets</span>
      </div>

      <div class="paper-links">
        <a href="https://arxiv.org/abs/2611.33375">
          <i class="fas fa-file-alt" aria-hidden="true"></i>
          Paper
        </a>
      </div>

      <details class="paper-abstract">
        <summary>Read full abstract</summary>
        <div class="abstract-text">
          <p>
            Standard classification algorithms often exhibit
            sensitivity near decision boundaries, which can
            compound instability that already exists from
            overfitting to a subset of high-influence samples.
            Ensembling is commonly used to stabilize
            classifiers, but we show that it can destabilize
            those that are already stable.
          </p>
          <p>
            The well-established practice of subbagging can
            yield substantial improvements in stability,
            as we validate in the cause-of-death classification
            setting. However, its effect depends on the
            perturbation level, and for stable classifiers
            the finite number of bags introduces destabilizing
            Monte Carlo noise that shrinks only slowly as
            the number of bags grows. This instability can
            be mitigated, though, by the recently proposed
            inflated argmax, which allows for multi-class
            predictions in ambiguous cases.
          </p>
          <p>
            We further examine the extent to which the
            Rashomon set, the collection of distinct models
            that achieve near-optimal predictive performance,
            can reduce instability by leveraging predictive
            multiplicity rather than resampling. We find that
            the Rashomon ensemble can stabilize unstable
            classifiers, but requires sufficient predictive
            multiplicity, which is not guaranteed. It is a
            promising direction, but not currently a general
            substitute for subbagging.
          </p>
          <p>
            Our results are consistent with an influence
            equalization interpretation of why these ensemble
            approaches stabilize unstable classifiers,
            although their failures on stable classifiers
            appear to have distinct sources.
          </p>
        </div>
      </details>

    </div>

  </article>


  <!-- =====================================
       PROJECT 4: OPTIMAL FULL MATCHING
       ===================================== -->

  <article class="research-card">

    <div class="research-figure">
      <img src="/SimonDNguyen.github.io/images/research/matching.svg"
          alt="Treated-control optimal matching">

      <div class="figure-caption">
        Constrained optimal match
      </div>
    </div>

    <div class="research-content">

      <h3 class="paper-title">
        Optimal Full Matching Under a New Constraint
        on the Sharing of Controls
      </h3>

      <p class="paper-description">
        We develop a constrained propensity score matching
        algorithm that limits excessive sharing of control
        units, improving effective sample size and covariate 
        balance in data-scarce observational clinical studies.
      </p>

      <div class="research-tags">
        <span class="research-tag">Causal Inference</span>
        <span class="research-tag">Optimization</span>
        <span class="research-tag">Observational Studies</span>
      </div>

      <div class="paper-links">
        <a href="/SimonDNguyen.github.io/files/ICHPS_Presentation.pdf"
          target="_blank" rel="noopener noreferrer">
          <i class="fas fa-file-powerpoint" aria-hidden="true"></i>
          Presentation
        </a>
      </div>

      <details class="paper-abstract">
        <summary>Read full abstract</summary>
        <div class="abstract-text">
          <p>
            Health policy researchers are often interested
            in the causal effect of a medical treatment in
            situations where randomization is not possible.
            Full matching on the propensity score
            (<a href="https://www.tandfonline.com/doi/abs/10.1080/10618600.1993.10474623">Gu &amp; Rosenbaum, 1993</a>)
            aims to emulate random assignment by placing
            observations with similar estimated propensity
            scores into sets with either one treated unit
            and one or more control units or one control
            unit and multiple treated units.
          </p>
          <p>
            Sets of the second type, with treatment units
            forced to share a comparison unit, can be
            unhelpful from the perspective of statistical
            efficiency. The sharing of controls is often
            needed to achieve experiment-like arrangements,
            but optimal full matching is known to exaggerate
            the number of many-one matches that are necessary,
            generating lopsided matched sets and smaller
            effective sample sizes
            (<a href="https://www.tandfonline.com/doi/abs/10.1198/016214504000000647">Hansen, 2004</a>).
          </p>
          <p>
            In this work, we introduce an enhancement of the
            <a href="https://www.tandfonline.com/doi/abs/10.1198/106186006X137047">Hansen and Klopfer (2006)</a>
            optimal full matching algorithm that counteracts
            this exaggeration by enabling analysis to permit
            treatment units to share a control while limiting
            the number that are permitted to do so. The result
            is a more well-balanced matching structure that
            prioritizes 1:1 pairs as opposed to matches with
            lopsided, many-to-one configurations of matched
            sets.
          </p>
          <p>
            This enhanced optimal full matching is then
            illustrated in a pilot study on the effects of
            Extracorporeal Membrane Oxygenation (ECMO) for
            treatment of pediatric acute respiratory distress
            syndrome. Within this data-scarce pilot study,
            the existing methods for limiting the sharing
            of controls have already resulted in an increased
            effective sample size. The present enhancement
            provides an additional benefit to both effective
            sample size and covariate balance.
          </p>
        </div>
      </details>

    </div>

  </article>

</div>