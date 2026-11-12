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

## Conference

<img align="top" width="600" src="/images/cosmio-figure4.png" alt="COSMIO examples of galaxy observations and cross-survey imputation" />

[**COSMIO: A Benchmark for Cross-Survey Modality Imputation**](https://arxiv.org/abs/2611.04139)
<br>
Dichang Zhang, Yixuan Shao, Jiaqi Deng, **Jiali Cui**, Haotian Yin, Yuanpeng Liu, Xiang Gao, Zhiqiang Lao, Heather Yu, Simon Birrer, Dimitris Samaras <br>
*Advances in Neural Information Processing Systems* ***(NeurIPS)***, 2026 (accepted)

---

<img align="top" width="600" src="/images/galaxy-morphology-figure1.png" alt="VLM-teacher framework for galaxy morphology classification" />

[**A General-Purpose VLM Can Teach an Astronomy Foundation Model to Better Recognize Galaxy Morphology**](https://arxiv.org/abs/2608.02300)
<br>
Dichang Zhang, Jiaqi Deng, Yixuan Shao, Yuanpeng Liu, **Jiali Cui**, Zhiqiang Lao, Heather Yu, Liang Peng, Simon Birrer, Dimitris Samaras <br>
*ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)*, 2026 (accepted)

---

<img align="top" width="600" src="/images/where-to-learn-figure2.png" alt="Reconstruction error and geometry-aware saliency heatmaps on a 3D frame-shaped model" />

[**Where to Learn Matters: Feature-Aware Sampling for Neural SDF Reconstruction**](https://doi.org/10.1145/3799825.3818745)
<br>
Haotian Yin, Jiaxing Zhang, Zhiqiang Lao, Yu Guo, Yuanpeng Liu, **Jiali Cui**, Heather Yu, Przemyslaw Musialski <br>
*ACM SIGGRAPH Posters*, 2026 (accepted)

---

<img align="top" width="600" src="/images/github-nips-2023-2.png" />

[**Learning Energy-based Model via Dual-MCMC Teaching**](https://jcui1224.github.io/dual-MCMC-proj/)
<br>
**Jiali Cui**, Tian Han <br> 
*In Advances in Neural Information Processing Systems* ***(NeurIPS)***, 2023

---

<img align="top" width="600" src="/images/github-iccv-2023.png" />

[**Learning Hierarchical Features with Joint Latent Space Energy-Based Prior**](https://jcui1224.github.io/hierarchical-representation-ebm-proj/)
<br>
**Jiali Cui**, Ying Nian Wu, Tian Han <br> 
*IEEE/CVF International Conference on Computer Vision* ***(ICCV)***, 2023

---

<img align="top" width="600" src="/images/github-cvpr-2023.jpg" />

[**Learning Joint Latent Space EBM Prior Model for Multi-layer Generator**](https://jcui1224.github.io/hierarchical-joint-ebm-proj/)
<br>
**Jiali Cui**, Ying Nian Wu, Tian Han <br> 
*IEEE Conference on Computer Vision and Pattern Recognition* ***(CVPR)***, 2023

## WorkShop

[**Semi-supervised Learning by Latent Space Energy-Based Model of Symbol-Vector Coupling**](https://arxiv.org/pdf/2010.09359.pdf)
<br>
Bo Pang, Erik Nijkamp, **Jiali Cui**, Tian Han, Ying Nian Wu <br> 
*Workshop on I Can’t Believe It’s Not Better (ICBINB) @ NeurIPS*, 2020
