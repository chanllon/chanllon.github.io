---
layout: page
permalink: /publications/
title: Publications
description:
years: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019]
nav: true
---

<style>
/* Match Research's standard list typography and spacing. */
.publications { margin-top: 0; }
.publications .bibliography-year { margin: 0 0 0.5rem; }
.publications ol.bibliography { list-style: disc outside; padding-left: 40px; margin: 0 0 1rem; }
.publications ol.bibliography > li { font-size: inherit; line-height: inherit; margin-bottom: 0; }
.publications .publication-entry { font-size: inherit; line-height: inherit; }
</style>

[[Google scholar](https://scholar.google.com/citations?hl=zh-CN&user=v4JiSqsAAAAJ)] | [[DBLP](https://dblp.org/pid/61/7717.html)] | [[View by topic](https://chanllon.github.io/research/)]

#### Preprints

- <strong style="font-weight: 700 !important;">Reproducible Vision-Language Models Meet Concepts Out of Pre-Training.</strong> Ziliang Chen, Xin Huang, Xiaoxuan Fan, Keze Wang, Yuyu Zhou, <strong style="font-weight: 700 !important;">Quanlong Guan</strong>, Liang Lin. [[arxiv](https://arxiv.org/)]
- <strong style="font-weight: 700 !important;">Automatic Verification of Linear Integer Planning Programs via Forgetting in LIAUPF.</strong> Liangda Fang, Shikang Chen, Xiaoman Wang, Xiaoyou Lin, Chenyi Zhang, Qingliang Chen, <strong style="font-weight: 700 !important;">Quanlong Guan</strong>∗, Kaile Su†.
- [[Doi](https://dl.acm.org/doi/abs/10.1145/3511808.3557096)] [[code](https://github.com/chanllon)]

#### Selected Papers

<div class="publications">

{% for y in page.years %}
  <h5 class="bibliography-year">[{{ y }}]</h5>

   {% bibliography -f pubs -q @*[year={{ y }}]* %}
{% endfor %}

</div>
