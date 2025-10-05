<h1 align="center">MoMoE: Mixture of Moderation Experts Framework for AI-Assisted Online Governance</h1>
<p align="center">Agam Goyal,  Xianyang Zhan, Yilun Chen, Koustuv Saha, Eshwar Chandrasekharan</p>
<p align="center">University of Illinois Urbana-Champaign</p>
<!-- <p align="center"><sup>*</sup> Equal Contribution </p> -->
<p align="center">
  <a href="https://arxiv.org/pdf/2505.14483" alt="ArXiv">
        <img src="https://img.shields.io/badge/Preprint-arXiv-blue.svg" /></a>
</p>

<p align="center">
  <img src ="images/momoe_framework.jpg"  width="1000"/>
</p>

This repository contains the code for the paper:

> Agam Goyal, Xianyang Zhan, Yilun Chen, Koustuv Saha, Eshwar Chandrasekharan. 2025. MoMoE: Mixture of Moderation Experts Framework for AI-Assisted Online Governance. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, Suzhou, China. Association for Computational Linguistics.

In this paper we introduce MoMoE, a modular and scalable framework for AI-assisted online content moderation that integrates both community-specialized and norm-violation small language model experts. The design, built around four operators (Allocate, Predict, Aggregate, and Explain), enables strong predictive performance on unseen communities while providing concise, human-readable explanations to support transparency and trust. Extensive experiments on 30 target subreddits show that MoMoE matches or outperforms strong fine-tuned baselines without per-community training, with community experts excelling in similar domains and norm-violation experts offering steadier cross-domain performance. The modularity and explainability of MoMoE make it a promising and extensible approach for trustworthy human-AI governance.

## Cite:

```
@inproceedings{goyal-etal-2025-momoe,
    title = "MoMoE: Mixture of Moderation Experts Framework for AI-Assisted Online Governance",
    author = "Goyal, Agam  and Zhan, Xianyang and Chen, Yilun and Saha, Koustuv and Chandrasekharan, Eshwar",
    booktitle = "Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2025",
    address = "Suzhou, China",
    publisher = "Association for Computational Linguistics",
    url = "https://arxiv.org/pdf/2505.14483"
}
```