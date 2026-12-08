---
permalink: /
title: ""
excerpt: "Yiqi Lin — Quantitative Researcher at Qube Research & Technologies (QRT) and Ph.D. in Statistics from CUHK."
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

# <i class="fas fa-user section-icon" aria-hidden="true"></i> About me

I am Yiqi Lin (林亦麒), a Quantitative Researcher at [Qube Research & Technologies (QRT)](https://www.qube-rt.com/) in Hong Kong, where I focus on systematic quantitative strategies across multiple asset classes and trading horizons from intraday to mid/low frequency.

Prior to joining QRT, I earned my Ph.D. in [Statistics](https://www.sta.cuhk.edu.hk/default.aspx) from [The Chinese University of Hong Kong](https://www.cuhk.edu.hk), advised by [Prof. Xinyuan Song](https://www.sta.cuhk.edu.hk/peoples/xysong/) (Department of Statistics) and co-advised by [Prof. Qingliang Fan](https://www.econ.cuhk.edu.hk/econ/en-gb/people/faculty?view=faculty&id=qlfan) (Department of Economics). During my doctoral studies, I was also a Visiting Researcher at the [Department of Statistics](https://www.stats.ox.ac.uk/), [University of Oxford](https://www.ox.ac.uk/), where I collaborated with [Prof. Frank Windmeijer](https://www.stats.ox.ac.uk/people/frank-windmeijer/) on causal inference with instrumental variables.

## <i class="fas fa-compass section-icon" aria-hidden="true"></i> Research Interests

<div class="interest-tags">
  <span class="interest-tag"><i class="fas fa-layer-group" aria-hidden="true"></i> High-Dimensional Statistics</span>
  <span class="interest-tag"><i class="fas fa-project-diagram" aria-hidden="true"></i> Causal Inference</span>
  <span class="interest-tag"><i class="fas fa-brain" aria-hidden="true"></i> Machine Learning</span>
  <span class="interest-tag"><i class="fas fa-microchip" aria-hidden="true"></i> Deep Learning</span>
  <span class="interest-tag"><i class="fas fa-sliders-h" aria-hidden="true"></i> Optimization</span>
  <span class="interest-tag"><i class="fas fa-chart-line" aria-hidden="true"></i> Bayesian Statistics</span>
</div>

Broadly, I aim to develop principled statistical and machine learning methods grounded in *reliable theoretical guarantees, strong empirical performance, and efficient practical algorithms*; I also focus on understanding and building diverse predictive models for multi-asset return prediction in real-world financial markets.

## <i class="fas fa-bullhorn section-icon" aria-hidden="true"></i> News

<ul class="news-list">
  <li class="news-item--featured"><span class="news-badge">Sep 2024</span> My research paper <a href="{{ base_path }}/_pages/paper/WIT_JRSSB.pdf"><strong>On the instrumental variable estimation with many weak and invalid instruments</strong></a> was published in <a class="venue-badge" href="https://doi.org/10.1093/jrsssb/qkae025"><i class="fas fa-star" aria-hidden="true"></i> JRSSB</a>.</li>
  <li><span class="news-badge">2026</span> Our paper <a href="{{ base_path }}/_pages/paper/GAHMN_AAAI26.pdf"><strong>GAHMN: A Generative Approach for High-Dimensional Mediation Analysis</strong></a> was accepted for an <strong>Oral</strong> presentation at <a class="venue-badge" href="https://doi.org/10.1609/aaai.v40i33.40052">AAAI-26 Oral</a>.</li>
  <li><span class="news-badge">Aug 2022</span> I was honored to receive the <strong>Research Achievement Award</strong> from the Department of Statistics at CUHK.</li>
</ul>

<div class="home-bottom-grid">
  <div>
    <h2><i class="fas fa-address-card section-icon" aria-hidden="true"></i> Contact Info</h2>
    <div class="contact-card">
      <div class="contact-row">
        <i class="fas fa-envelope contact-icon" aria-hidden="true"></i>
        <div><strong>Email:</strong> <a href="mailto:YiqiLIN@link.cuhk.edu.hk">YiqiLIN@link.cuhk.edu.hk</a></div>
      </div>
      <div class="contact-row">
        <i class="fas fa-building contact-icon" aria-hidden="true"></i>
        <div><strong>Office:</strong> 25th Floor, Central Tower, 28 Queen's Road Central, Hong Kong</div>
      </div>
    </div>
  </div>
  <div>
    <h2><i class="fas fa-globe section-icon" aria-hidden="true"></i> Visitors</h2>
    <div class="visitor-map-card">
      <div class="visitor-map-inner">
        <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?cl=e5e7eb&w=a&t=n&d=dMMiS-auPux7nsJBv0s0ldBaWXyKqa0zKJGovw_BTqE&co=ffffff&cmo=a51417&cmn=a51417&ct=333333"></script>
      </div>
    </div>
  </div>
</div>

<script>
  (function () {
    var tries = 0;
    var timer = setInterval(function () {
      var el = document.getElementById("mapmyvisitors-widget");
      if (el) {
        if (!el.getAttribute("aria-label")) {
          el.setAttribute("aria-label", "Visitor location map on MapMyVisitors");
        }
        clearInterval(timer);
      } else if (++tries > 20) {
        clearInterval(timer);
      }
    }, 250);
  })();
</script>
