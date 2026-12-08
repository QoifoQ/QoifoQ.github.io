---
layout: archive
title: "Publications"
description: "Peer-reviewed publications, preprints, and invited conference presentations by Yiqi Lin in high-dimensional statistics, causal inference, and machine learning."
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

## <i class="fas fa-book-open section-icon" aria-hidden="true"></i> Peer-Reviewed Publications

<p class="small"><sup>*</sup> Equal authorship statement</p>

<ul class="pub-list">
  <li class="pub-item pub-item--featured">
    <div class="pub-title">On the Instrumental Variable Estimation with Many Weak and Invalid Instruments <span class="venue-badge"><i class="fas fa-star" aria-hidden="true"></i> JRSSB</span></div>
    <div class="pub-authors"><strong>Yiqi Lin</strong>, Frank Windmeijer, Xinyuan Song, Qingliang Fan</div>
    <div class="pub-venue"><em>Journal of the Royal Statistical Society: Series B</em>, 2024, 86(4): 1068–1088.</div>
    <div class="pub-summary">Proposes a surrogate sparsest penalized approach and the WIT estimator for robust causal inference with many weak and invalid instrumental variables.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/WIT_JRSSB.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="{{ base_path }}/_pages/talk/WIT_Slide.pdf"><i class="fas fa-desktop" aria-hidden="true"></i> Slides</a>
      <a class="pub-btn" href="https://github.com/QoifoQ/WIT"><i class="fab fa-github" aria-hidden="true"></i> Code</a>
      <a class="pub-btn" href="https://doi.org/10.1093/jrsssb/qkae025"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-wit')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-wit" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-wit-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-wit-pre" class="bib-pre">@article{lin2024instrumental,
  title={On the instrumental variable estimation with many weak and invalid instruments},
  author={Lin, Yiqi and Windmeijer, Frank and Song, Xinyuan and Fan, Qingliang},
  journal={Journal of the Royal Statistical Society Series B: Statistical Methodology},
  volume={86},
  number={4},
  pages={1068--1088},
  year={2024},
  doi={10.1093/jrsssb/qkae025}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">GAHMN: A Generative Approach for High-Dimensional Mediation Analysis <span class="venue-badge">AAAI-26 Oral</span></div>
    <div class="pub-authors">Jiaming Zhang, <strong>Yiqi Lin</strong>, Rou Zhang, Xinyuan Song, Hanwen Ning</div>
    <div class="pub-venue"><em>Proceedings of the AAAI Conference on Artificial Intelligence</em>, 2026, 40(33): 28247–28255.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/GAHMN_AAAI26.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="https://doi.org/10.1609/aaai.v40i33.40052"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-gahmn')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-gahmn" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-gahmn-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-gahmn-pre" class="bib-pre">@inproceedings{zhang2026gahmn,
  title={GAHMN: A Generative Approach for High-Dimensional Mediation Analysis},
  author={Zhang, Jiaming and Lin, Yiqi and Zhang, Rou and Song, Xinyuan and Ning, Hanwen},
  booktitle={Proceedings of the AAAI Conference on Artificial Intelligence},
  volume={40},
  number={33},
  pages={28247--28255},
  year={2026},
  doi={10.1609/aaai.v40i33.40052}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">Bayesian Order Selection in Heterogeneous Hidden Markov Models <span class="venue-badge--subtle">JCGS</span></div>
    <div class="pub-authors">Yudan Zou, <strong>Yiqi Lin</strong>, Xinyuan Song</div>
    <div class="pub-venue"><em>Journal of Computational and Graphical Statistics</em>, 2024, 33(1): 15–24.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/BHMM.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/Bayes-HMM.pdf"><i class="fas fa-desktop" aria-hidden="true"></i> Slides</a>
      <a class="pub-btn" href="https://www.tandfonline.com/doi/full/10.1080/10618600.2023.2231055"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-jcgs')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-jcgs" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-jcgs-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-jcgs-pre" class="bib-pre">@article{zou2024bayesian,
  title={Bayesian order selection in heterogeneous hidden Markov models},
  author={Zou, Yudan and Lin, Yiqi and Song, Xinyuan},
  journal={Journal of Computational and Graphical Statistics},
  volume={33},
  number={1},
  pages={15--24},
  year={2024},
  doi={10.1080/10618600.2023.2231055}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">Generative Adversarial Mediation Network: A Novel Generative Learning Approach to Causal Mediation Analysis <span class="venue-badge--subtle">KBS</span></div>
    <div class="pub-authors">Jiaming Zhang, <strong>Yiqi Lin</strong>, Xinyuan Song, Hanwen Ning</div>
    <div class="pub-venue"><em>Knowledge-Based Systems</em>, 2023, 282: 111117.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/GAMn.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="https://www.sciencedirect.com/science/article/pii/S0950705123008675"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-kbs')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-kbs" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-kbs-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-kbs-pre" class="bib-pre">@article{zhang2023generative,
  title={Generative adversarial mediation network: A novel generative learning approach to causal mediation analysis},
  author={Zhang, Jiaming and Lin, Yiqi and Song, Xinyuan and Ning, Hanwen},
  journal={Knowledge-Based Systems},
  volume={282},
  pages={111117},
  year={2023}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">Order Selection for Regression-Based Hidden Markov Model <span class="venue-badge--subtle">JMVA</span></div>
    <div class="pub-authors"><strong>Yiqi Lin</strong>, Xinyuan Song</div>
    <div class="pub-venue"><em>Journal of Multivariate Analysis</em>, 2022, 192: 105061.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/JMVA.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="{{ base_path }}/_pages/talk/JMVA-slide.pdf"><i class="fas fa-desktop" aria-hidden="true"></i> Slides</a>
      <a class="pub-btn" href="https://www.sciencedirect.com/science/article/pii/S0047259X22000707"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-jmva')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-jmva" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-jmva-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-jmva-pre" class="bib-pre">@article{lin2022order,
  title={Order selection for regression-based hidden Markov model},
  author={Lin, Yiqi and Song, Xinyuan},
  journal={Journal of Multivariate Analysis},
  volume={192},
  pages={105061},
  year={2022}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">A Remark About a Learning Risk Lower Bound</div>
    <div class="pub-authors">Man Fung Leung, <strong>Yiqi Lin</strong>, Nicolas Wicker</div>
    <div class="pub-venue"><em>Communications in Statistics - Theory and Methods</em>, 2022.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/RiskLowerBound.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="https://www.tandfonline.com/eprint/JKS2KEBYTWTRPIVIXHHJ/full?target=10.1080/03610926.2022.2076114"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-cstm')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-cstm" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-cstm-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-cstm-pre" class="bib-pre">@article{leung2022remark,
  title={A remark about a learning risk lower bound},
  author={Leung, Man Fung and Lin, Yiqi and Wicker, Nicolas},
  journal={Communications in Statistics - Theory and Methods},
  year={2022},
  doi={10.1080/03610926.2022.2076114}
}</pre>
    </div>
  </li>

  <li class="pub-item">
    <div class="pub-title">Fast QLB Algorithm and Hypothesis Tests in Logistic Model for Ophthalmologic Bilateral Correlated Data</div>
    <div class="pub-authors"><strong>Yiqi Lin<sup>*</sup></strong>, Yushun Zhang<sup>*</sup>, Guoliang Tian, Changxin Ma</div>
    <div class="pub-venue"><em>Journal of Biopharmaceutical Statistics</em>, 2021, 31(1): 91–107.</div>
    <div class="pub-links">
      <a class="pub-btn" href="{{ base_path }}/_pages/paper/JBS.pdf"><i class="fas fa-file-pdf" aria-hidden="true"></i> PDF</a>
      <a class="pub-btn" href="{{ base_path }}/_pages/talk/JBS_myslide.pdf"><i class="fas fa-desktop" aria-hidden="true"></i> Slides</a>
      <a class="pub-btn" href="https://www.tandfonline.com/eprint/CXPFQYYVHIJP8MVUCHZW/full?target=10.1080/10543406.2020.1814794"><i class="fas fa-external-link-alt" aria-hidden="true"></i> Journal</a>
      <button type="button" class="pub-btn" onclick="toggleBib('bib-jbs')"><i class="fas fa-quote-right" aria-hidden="true"></i> Cite</button>
    </div>
    <div id="bib-jbs" class="bib-box" hidden>
      <div class="bib-header">
        <span>BibTeX</span>
        <button type="button" class="bib-copy-btn" onclick="copyBib('bib-jbs-pre', this)"><i class="fas fa-copy" aria-hidden="true"></i> Copy</button>
      </div>
      <pre id="bib-jbs-pre" class="bib-pre">@article{lin2021fast,
  title={Fast QLB algorithm and hypothesis tests in logistic model for ophthalmologic bilateral correlated data},
  author={Lin, Yiqi and Zhang, Yushun and Tian, Guoliang and Ma, Changxin},
  journal={Journal of Biopharmaceutical Statistics},
  volume={31},
  number={1},
  pages={91--107},
  year={2021},
  doi={10.1080/10543406.2020.1814794}
}</pre>
    </div>
  </li>
</ul>

## <i class="fas fa-file-alt section-icon" aria-hidden="true"></i> Preprints &amp; Ongoing Research

<ul class="news-list">
  <li><span class="news-badge">Preprint</span> On the estimation of endogenous treatment effects without classical (linearly) valid instruments.</li>
  <li><span class="news-badge">Preprint</span> Causal mediation analysis with multiple mediators and censored outcomes by GAN approach.</li>
  <li><span class="news-badge">Ongoing</span> Factor-based debiased Lasso: high-dimensional inference under dense precision matrix.</li>
</ul>

## <i class="fas fa-microphone section-icon" aria-hidden="true"></i> Invited Presentations

<ul class="news-list">
  <li><span class="news-badge">2023</span> International Chinese Statistical Association (ICSA) China Conference, Chengdu, China. <a class="pub-btn" style="margin-left: 0.4em; vertical-align: baseline;" href="{{ base_path }}/_pages/talk/ICSA_Pre_Yiqi.pdf"><i class="fas fa-desktop" aria-hidden="true"></i> Slides</a></li>
  <li><span class="news-badge">2022–2023</span> Science Faculty Postgraduate Research Day, CUHK, Hong Kong.</li>
  <li><span class="news-badge">2022</span> 5th International Conference on Econometrics and Statistics (EcoSta 2022), Kyoto, Japan.</li>
  <li><span class="news-badge">2021</span> 4th International Conference on Econometrics and Statistics (EcoSta 2021), Hong Kong.</li>
  <li><span class="news-badge">2019</span> 13th International Conference on Computational and Financial Econometrics (CFE 2019), London, U.K.</li>
</ul>

<script>
  function toggleBib(id) {
    var el = document.getElementById(id);
    if (!el) return;
    el.hidden = !el.hidden;
  }

  function copyBib(preId, btn) {
    var pre = document.getElementById(preId);
    if (!pre) return;
    var text = pre.textContent;
    function done() {
      var orig = btn.innerHTML;
      btn.innerHTML = '<i class="fas fa-check" aria-hidden="true"></i> Copied';
      setTimeout(function () { btn.innerHTML = orig; }, 1500);
    }
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).then(done).catch(function () {
        fallbackCopy(text);
        done();
      });
    } else {
      fallbackCopy(text);
      done();
    }
  }

  function fallbackCopy(text) {
    var ta = document.createElement("textarea");
    ta.value = text;
    ta.style.position = "fixed";
    ta.style.opacity = "0";
    document.body.appendChild(ta);
    ta.select();
    try { document.execCommand("copy"); } catch (e) {}
    document.body.removeChild(ta);
  }
</script>
