---
layout: archive
title: "Publications"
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

<sup>\*</sup> Equal authorship statement

## Ongoing Project
- - -

* Factor-based debiased Lasso: high-dimensional inference under dense precision matrix.

## Preprint 
- - -
* On the estimation of endogenous treatment effects without classical (linearly) valid instruments.
* Causal mediation analysis with multiple mediators and censored outcomes by GAN approach.


## Publications
- - -
* GAHMN: A Generative Approach for High-Dimensional Mediation Analysis. <u>The 40th Annual AAAI Conference on Artificial Intelligence (AAAI-26 Oral)</u>, 2026, Jiaming Zhang, **Yiqi Lin**, Rou Zhang, Xinyuan Song, Hanwen Ning.

* On the instrumental variable estimation with many weak and invalid instruments. <u>Journal of the Royal Statistical Society: Series B</u>, 2024, **Yiqi Lin**, Frank Windmeijer, Xinyuan Song, Qingliang Fan. [[pdf]({{ base_path }}/_pages/paper/WIT_JRSSB.pdf) + [slide]({{ base_path }}/_pages/talk/WIT_Slide.pdf) + [code](https://github.com/QoifoQ/WIT) + [html](https://doi.org/10.1093/jrsssb/qkae025)]

* Bayesian order selection in heterogeneous hidden Markov models. <u>Journal of Computational and Graphical Statistics</u>, 2023, Yudan Zou, **Yiqi Lin**, Xinyuan Song. [[pdf]({{ base_path }}/_pages/paper/BHMM.pdf) + [slide]({{ base_path }}/_pages/paper/Bayes-HMM.pdf) + [html](https://www.tandfonline.com/doi/full/10.1080/10618600.2023.2231055)]

* Generative adversarial mediation network: A novel generative learning approach to causal mediation analysis. <u>Knowledge-Based Systems</u>, 2023, Jiaming Zhang, **Yiqi Lin**, Xinyuan Song, Hanwen Ning. [[pdf]({{ base_path }}/_pages/paper/GAMn.pdf) + [html](https://www.sciencedirect.com/science/article/pii/S0950705123008675)]

* Order selection for regression-based hidden Markov model. <u>Journal of Multivariate Analysis</u>, 2022, **Yiqi Lin**, Xinyuan Song. [[pdf]({{ base_path }}/_pages/paper/JMVA.pdf) + [slide]({{ base_path }}/_pages/talk/JMVA-slide.pdf) + [html](https://www.sciencedirect.com/science/article/pii/S0047259X22000707)]

* A remark about a learning risk lower bound. <u>Communications in Statistics - Theory and Methods</u>, 2022, Man Fung Leung, **Yiqi Lin**, Nicolas Wicker. [[pdf]({{ base_path }}/_pages/paper/RiskLowerBound.pdf) + [html](https://www.tandfonline.com/eprint/JKS2KEBYTWTRPIVIXHHJ/full?target=10.1080/03610926.2022.2076114)]

* Fast QLB algorithm and hypothesis tests in logistic model for ophthalmologic bilateral correlated data. <u>Journal of Biopharmaceutical Statistics</u>, 2020, **Yiqi Lin\***, Yushun Zhang\*, Guoliang Tian, Changxin Ma. [[pdf]({{ base_path }}/_pages/paper/JBS.pdf) + [slide]({{ base_path }}/_pages/talk/JBS_myslide.pdf) + [html](https://www.tandfonline.com/eprint/CXPFQYYVHIJP8MVUCHZW/full?target=10.1080/10543406.2020.1814794)]

## Invited Presentations
- - -
- 2023 International Chinese Statistical Association (ICSA) China Conference, Chengdu, China.
- 2022–2023 Science Faculty Postgraduate Research Day, CUHK, Hong Kong.
- 5th International Conference on Econometrics and Statistics (EcoSta 2022), Kyoto, Japan.
- 4th International Conference on Econometrics and Statistics (EcoSta 2021), Hong Kong.
- 13th International Conference on Computational and Financial Econometrics (CFE 2019), London, U.K.



