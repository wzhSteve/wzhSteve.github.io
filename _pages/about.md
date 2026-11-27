---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span class="anchor" id="about-me"></span>

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign scholarBadgeUrl = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}


<!-- ==================== STYLE ==================== -->

<style>

#lang-switcher {
  margin: 6px 0 30px 0;
  padding-bottom: 10px;
  border-bottom: 1px solid #e8e8e8;
  font-size: 0.88rem;
}

#lang-switcher button {
  border: none;
  background: transparent;
  padding: 0;
  margin-right: 16px;
  cursor: pointer;
  font-family: inherit;
  font-size: inherit;
}

#lang-switcher button:hover {
  color: #1769aa !important;
}


/* ==================== Profile ==================== */

.profile-subtitle {
  margin-top: -2px;
  margin-bottom: 18px;
  color: #555;
  font-size: 1.02rem;
}

.profile-text {
  max-width: 850px;
  line-height: 1.8;
}

.profile-links {
  margin-top: 18px;
  margin-bottom: 5px;
  font-size: 0.92rem;
}

.profile-links a {
  margin-right: 14px;
}


/* ==================== News ==================== */

.news-item {
  margin-bottom: 9px;
  line-height: 1.65;
}

.news-date {
  display: inline-block;
  width: 70px;
  color: #1769aa;
  font-weight: 600;
}


/* ==================== Research ==================== */

.research-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin: 20px 0 10px 0;
}

.research-card {
  padding: 17px 18px;
  background: #f7f9fb;
  border: 1px solid #e9edf0;
  border-radius: 5px;
}

.research-card h3 {
  margin-top: 0 !important;
  margin-bottom: 9px !important;
  font-size: 1rem !important;
}

.research-card p {
  margin-bottom: 8px;
  color: #555;
  font-size: 0.88rem;
  line-height: 1.65;
}

.research-card ul {
  margin-top: 7px;
  padding-left: 18px;
}

.research-card li {
  margin-bottom: 3px;
  font-size: 0.84rem;
}


/* ==================== Publications ==================== */

.pub-item {
  margin: 0 0 21px 0;
  padding: 0 0 17px 14px;
  border-left: 2px solid #e5e9ed;
}

.pub-item:hover {
  border-left-color: #1769aa;
}

.pub-venue {
  display: inline-block;
  margin-bottom: 5px;
  padding: 2px 7px;
  border-radius: 3px;
  background: #eef4f8;
  color: #1769aa;
  font-size: 0.74rem;
  font-weight: 700;
}

.pub-authors {
  margin-bottom: 3px;
  color: #555;
  font-size: 0.88rem;
}

.pub-title {
  font-size: 0.93rem;
  line-height: 1.55;
}

.pub-journal {
  margin-top: 3px;
  color: #777;
  font-size: 0.82rem;
  font-style: italic;
}


/* ==================== Timeline ==================== */

.timeline-item {
  margin-bottom: 26px;
  padding-left: 15px;
  border-left: 2px solid #e5e9ed;
}

.timeline-title {
  margin-bottom: 2px;
  font-size: 1rem;
  font-weight: 650;
}

.timeline-role {
  margin-bottom: 2px;
  color: #555;
  font-size: 0.9rem;
}

.timeline-date {
  margin-bottom: 8px;
  color: #888;
  font-size: 0.82rem;
  font-style: italic;
}


/* ==================== Collaboration ==================== */

.collaboration-box {
  margin-top: 10px;
  padding: 16px 20px;
  border-left: 3px solid #1769aa;
  background: #f7f9fb;
}


/* ==================== Headings ==================== */

#about-en h2,
#about-zh h2 {
  margin-top: 48px;
  padding-bottom: 8px;
  border-bottom: 1px solid #e8e8e8;
}

#about-en h3,
#about-zh h3 {
  margin-top: 27px;
}


/* ==================== Mobile ==================== */

@media (max-width: 700px) {

  .research-grid {
    grid-template-columns: 1fr;
  }

  .profile-links a {
    display: inline-block;
    margin-bottom: 6px;
  }

  .news-date {
    width: 62px;
  }

}


[data-section], #about-me { scroll-margin-top: 5rem; }
#about-en h2, #about-zh h2 { margin-top: 1.6rem; }
#lang-switcher { display: flex; gap: 4px; padding-bottom: 12px; margin-bottom: 1.35rem; }
#lang-switcher button { margin: 0; padding: 5px 12px; border-radius: 4px; color: #475569; }
#lang-switcher button[aria-pressed="true"] { color: #145887; background: #eaf3fa; font-weight: 700; }
.paper-tools { display: flex; align-items: flex-end; flex-wrap: wrap; gap: .65rem; padding: .85rem 1rem; margin: 1rem 0; background: #f5f8fa; border-radius: 5px; }
.paper-tools[hidden], .pub-item[hidden], .paper-group[hidden] { display: none; }
.paper-tools label { display: grid; gap: .25rem; margin: 0; font-size: .8rem; font-weight: 600; }
.paper-tools label:first-child { flex: 1 1 12rem; min-width: 0; }
.paper-tools input, .paper-tools select, .paper-tools button { box-sizing: border-box; height: 2.35rem; margin: 0; padding: .4rem .65rem; border: 1px solid #aabac4; border-radius: 4px; background: #fff; color: #253b49; font: inherit; }
.paper-tools input { min-width: 0; width: 100%; }
.paper-tools button { cursor: pointer; font-size: .83rem; }
.paper-tools button:disabled { opacity: .55; cursor: default; }
.paper-count { flex-basis: 100%; color: #405766; font-size: .8rem; }
.pub-title a { color: #165d88; text-decoration: underline; text-underline-offset: .15em; }

</style>


<!-- ==================== LANGUAGE SWITCHER ==================== -->

<div id="lang-switcher">

<button type="button" aria-controls="about-en" aria-pressed="true" id="btn-en">
English
</button>

<button type="button" aria-controls="about-zh" aria-pressed="false" id="btn-zh">
中文
</button>

</div>


<!-- ========================================================= -->
<!-- ======================== ENGLISH ========================= -->
<!-- ========================================================= -->

<div id="about-en" lang="en" markdown="1">

# Zehao Wang

<div class="profile-subtitle">
<strong>Third-year Ph.D. Student in Software Engineering, Tianjin University</strong>
</div>

<div class="profile-text">
I study how to make <strong>LLM agents and multi-agent systems more reliable</strong>. I trace failures back to the decisions that caused them and study how agents can use execution feedback to revise their plans. My work on risk control applies a related idea to user behavior sequences, identifying patterns that help explain why an account is flagged.
</div>

---

<h2 id="news" data-section="news">News</h2>

<div class="news-item">
<span class="news-date">2026.08</span>
Our work on failure reasoning in LLM-based multi-agent systems was accepted to <strong>EMNLP 2026</strong>.
</div>

<div class="news-item">
<span class="news-date">2026.05</span>
Our work on epistemic calibration in LLM-based multi-agent planning was accepted to <strong>ICML 2026</strong>.
</div>

<div class="news-item">
<span class="news-date">2026.01</span>
Our work on illicit account detection based on user behavior sequences was accepted to <strong>WWW 2026</strong>.
</div>

<div class="news-item">
<span class="news-date">2026</span>
Continuing research on <strong>reliable and self-improving LLM agents</strong>.
</div>


---

<h2 id="publications" data-section="publications">Publications</h2>

<div class="paper-tools" hidden>
  <label>Search publications<input type="search" class="paper-search" placeholder="Title, author, or venue"></label>
  <label>Year<select class="paper-year"><option value="">All years</option></select></label>
  <button type="button" class="paper-clear">Clear filters</button>
  <span class="paper-count" role="status"></span>
</div>


<div class="paper-group">
<h3>LLM Agents &amp; Multi-Agent Systems</h3>

<div class="pub-item">

<span class="pub-venue">EMNLP 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang, Shilong Jin, Junjie Chen, Yanghua Xiao.
</div>

<div class="pub-title">
<a href="https://aclanthology.org/2026.emnlp-main.1887/"><em>DCFA: Dual-view Causal-inspired Attribution for Failure Reasoning in LLM-based Multi-agent Systems.</em></a>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">ICML 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Shilong Jin, Zhao Cao, Lanjun Wang.
</div>

<div class="pub-title">
<a href="https://proceedings.mlr.press/v306/wang26ct.html"><em>When Planning Fails Despite Correct Execution: On Epistemic Calibration for LLM-Based Multi-Agent Systems.</em></a>
</div>

</div>


</div>

<div class="paper-group">
<h3>Trustworthy AI &amp; Risk Control</h3>

<div class="pub-item">

<span class="pub-venue">WWW 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang, Fuxia Guo, Yanjie Dong.
</div>

<div class="pub-title">
<a href="https://doi.org/10.1145/3774904.3792401"><em>Pattern-aware Illicit Account Detection based on User Behavior Sequences.</em></a>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">DASFAA 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang.
</div>

<div class="pub-title">
<em>NK-GAD: Neighbor Knowledge-Enhanced Unsupervised Graph Anomaly Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">MIR 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang.
</div>

<div class="pub-title">
<em>Reasoning-targeted Jailbreak Attacks on Large Reasoning Models via Semantic Triggers and Psychological Framing.</em>
</div>

<div class="pub-journal">
Machine Intelligence Research.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TIFS 2025</span>

<div class="pub-authors">
Jin Fan, Zheyu Wang, <strong>Zehao Wang</strong>, Jiajun Yang, Huifeng Wu, Jia Wu.
</div>

<div class="pub-title">
<em>Enhancing GCN Robustness Against Structural Attacks via Adaptive Spectrum Filtering.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Information Forensics and Security.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">Neurocomputing 2025</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong><sup>★</sup>, Feiwei Qin, Huifeng Wu, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>A distribution feature extracting network with dual correlation for long sequence time-series forecasting.</em>
</div>

<div class="pub-journal">
★ Corresponding Author
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TAI 2024</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Jin Fan, Huifeng Wu, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>Representing Multi-view Time-series Graph Structures for Multivariate Long-term Time-series Forecasting.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Artificial Intelligence.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">CIKM 2024</span>

<div class="pub-authors">
Lanjun Wang, <strong>Zehao Wang</strong>, Le Wu, An-An Liu.
</div>

<div class="pub-title">
<em>Bots Shield Fake News: Adversarial Attack on User Engagement-based Fake News Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">FGCS 2023</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Huifeng Wu, Jin Fan, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>A robust feature reinforcement framework for heterogeneous graphs neural networks.</em>
</div>

<div class="pub-journal">
Future Generation Computer Systems.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">Neural Networks 2023</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong>, Huifeng Wu, Danfeng Sun, Jia Wu, Xin Lu.
</div>

<div class="pub-title">
<em>An Adversarial Time-Frequency Reconstruction Network for Unsupervised Anomaly Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TETC 2022</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong>, Danfeng Sun, Huifeng Wu.
</div>

<div class="pub-title">
<em>Sepformer-based Models: More Efficient Models for Long Sequence Time-Series Forecasting.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Emerging Topics in Computing.
</div>

</div>
</div>

---

<h2 id="research" data-section="research">Research</h2>

My research is organized around a central question:

> **How can LLM agents become more reliable and continuously improve from their own experience?**

<div class="research-grid">

<div class="research-card">

<h3>Reliable LLM Agents</h3>

<p>
I study agent reliability from a <strong>decision-centric and epistemic perspective</strong>, focusing on whether agents possess and appropriately use the knowledge required for reliable decisions.
</p>

<ul>
<li>Epistemic calibration</li>
<li>Decision reliability</li>
<li>Reliable planning & execution</li>
<li>Failure diagnosis & attribution</li>
</ul>

</div>

<div class="research-card">

<h3>Self-Improving Agents</h3>

<p>
I investigate how agents can <strong>learn from interaction, experience, and failures</strong>
rather than relying solely on static prompts or external supervision.
</p>

<ul>
<li>Agent reinforcement learning</li>
<li>Long-horizon trajectories</li>
<li>Credit assignment</li>
<li>Self-evolving agents</li>
</ul>

</div>


<div class="research-card">

<h3>Trustworthy AI</h3>

<p>
  I work on trustworthy AI and intelligent risk-control systems, where <strong>behavioral modeling, reasoning, and anomaly detection</strong> intersect.
</p>


<ul>
<li>Risk reasoning & intervention</li>
<li>LLM safety & robustness</li>
<li>Graph & temporal anomaly detection</li>
<li>Illicit-account detection</li>
</ul>

</div>

</div>


---

<h2 id="research-projects" data-section="research-projects">Research Projects</h2>

### Reliable Multi-Agent Systems

Developing methods to improve the reliability of LLM-based multi-agent systems through **epistemic calibration, failure attribution, hierarchical intervention, and structured reasoning**.

### Self-Evolving Agent Systems

Exploring **online knowledge evolution and agent reinforcement learning** to enable agents to learn useful decision knowledge from interaction and continuously improve their behavior.

### AI Risk Control

Applying **LLM reasoning, behavioral modeling, graph learning, and anomaly detection** to intelligent risk detection and intervention in real-world systems.


---

<h2 id="honors-and-awards" data-section="honors-and-awards">Honors &amp; Awards</h2>

- **National Scholarship**, Ministry of Education of China, **2023**
- **Huawei Scholarship**, **2023**
- **Silver Award**, China International College Students' Innovation and Entrepreneurship Competition, **International Track, 2024**


---

<h2 id="research-grants" data-section="research-grants">Research Grants &amp; Leadership</h2>

- **Principal Investigator**, General Research Project, Zhejiang Provincial Department of Education, **2022–2023**
- **Principal Investigator**, Zhejiang Province Xinmiao Talent Program, **2023–2024**

---

<h2 id="experience" data-section="experience">Research &amp; Industry Experience</h2>

<div class="timeline-item">

<div class="timeline-title">
Huawei / FusionServer Research Institute
</div>

<div class="timeline-role">
<strong>Research / System Architect</strong>
</div>

<div class="timeline-date">
2025.11 – Present
</div>

<ul>
<li>Research on reliable LLM-based multi-agent systems.</li>
<li>Agent failure diagnosis, attribution, and system-level reliability.</li>
<li>Multi-agent workflow design and evaluation.</li>
<li>Research translation toward large-scale enterprise AI systems.</li>
</ul>

</div>


<div class="timeline-item">

<div class="timeline-title">
Tencent WeChat / Tencent Rhino-Bird Research Program
</div>

<div class="timeline-role">
<strong>Student Lead — Intelligent Risk Control Research Project</strong>
</div>

<div class="timeline-date">
2024.11 – 2025.08
</div>

<ul>
<li>Led the overall research and technical development.</li>
<li>User behavior modeling and illicit-account detection.</li>
<li>Behavioral sequence analysis and anomaly detection.</li>
<li>Core technical development, experimental evaluation, and project delivery.</li>
<li>Project received <strong>Excellent Project Completion (Top 25%)</strong>.</li>
</ul>

</div>


---

<h2 id="education" data-section="education">Education</h2>

<div class="timeline-item">

<div class="timeline-title">
Tianjin University
</div>

<div class="timeline-role">
<strong>Ph.D. Student in Software Engineering</strong>
</div>

<div class="timeline-date">
2024.09 – 2028.06
</div>

</div>


<div class="timeline-item">

<div class="timeline-title">
Hangzhou Dianzi University
</div>

<div class="timeline-role">
<strong>M.S. in Computer Technology</strong>
</div>

<div class="timeline-date">
2021.09 – 2024.06
</div>

</div>


<div class="timeline-item">

<div class="timeline-title">
Xidian University
</div>

<div class="timeline-role">
<strong>B.Eng. in Communication Engineering</strong>
</div>

<div class="timeline-date">
2016.09 – 2020.06
</div>

</div>


---

<h2 id="collaboration" data-section="collaboration">Research Collaboration</h2>

<div class="collaboration-box">

I am interested in research collaborations on:

- LLM agents and multi-agent systems
- Agent reinforcement learning
- Reliable and trustworthy AI
- Agent reasoning and decision making
- Self-improving and self-evolving agents

If you are interested in discussing research ideas or potential collaboration, <a href="mailto:wzhrslh@gmail.com">email me</a>.

</div>


</div>


<!-- ========================================================= -->
<!-- ========================== 中文 ========================== -->
<!-- ========================================================= -->

<div id="about-zh" lang="zh-CN" markdown="1" style="display:none;">

# 王则昊

<div class="profile-subtitle">
<strong>天津大学软件工程博士三年级研究生</strong>
</div>

<div class="profile-text">
我研究<strong>大语言模型智能体与多智能体系统的可靠性</strong>，关注执行轨迹中的两个问题：哪一步决策导致了失败？智能体如何利用反馈修正后续计划？在风险控制中，我也从用户行为序列中挖掘模式，用以解释账户被识别为异常的原因。
</div>

---

<h2 id="zh-news" data-section="news">最新动态</h2>

<div class="news-item">
<span class="news-date">2026.08</span>
关于 LLM-based Multi-Agent Systems 失败推理的工作被 <strong>EMNLP 2026</strong> 接收。
</div>

<div class="news-item">
<span class="news-date">2026.05</span>
关于 LLM-based Multi-Agent Systems 认知校准的工作被 <strong>ICML 2026</strong> 接收。
</div>

<div class="news-item">
<span class="news-date">2026.01</span>
关于用户行为序列与黑产账户检测的工作被 <strong>WWW 2026</strong> 接收。
</div>

<div class="news-item">
<span class="news-date">2026</span>
持续开展<strong>可靠、自我改进型 LLM Agent</strong>相关研究。
</div>


---

<h2 id="zh-publications" data-section="publications">论文发表</h2>

<div class="paper-tools" hidden>
  <label>搜索论文<input type="search" class="paper-search" placeholder="题名、作者或发表场所"></label>
  <label>年份<select class="paper-year"><option value="">全部年份</option></select></label>
  <button type="button" class="paper-clear">清除筛选</button>
  <span class="paper-count" role="status"></span>
</div>


<div class="paper-group">
<h3>LLM Agents &amp; Multi-Agent Systems</h3>

<div class="pub-item">

<span class="pub-venue">EMNLP 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang, Shilong Jin, Junjie Chen, Yanghua Xiao.
</div>

<div class="pub-title">
<a href="https://aclanthology.org/2026.emnlp-main.1887/"><em>DCFA: Dual-view Causal-inspired Attribution for Failure Reasoning in LLM-based Multi-agent Systems.</em></a>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">ICML 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Shilong Jin, Zhao Cao, Lanjun Wang.
</div>

<div class="pub-title">
<a href="https://proceedings.mlr.press/v306/wang26ct.html"><em>When Planning Fails Despite Correct Execution: On Epistemic Calibration for LLM-Based Multi-Agent Systems.</em></a>
</div>

</div>


</div>

<div class="paper-group">
<h3>Trustworthy AI &amp; Risk Control</h3>

<div class="pub-item">

<span class="pub-venue">WWW 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang, Fuxia Guo, Yanjie Dong.
</div>

<div class="pub-title">
<a href="https://doi.org/10.1145/3774904.3792401"><em>Pattern-aware Illicit Account Detection based on User Behavior Sequences.</em></a>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">DASFAA 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang.
</div>

<div class="pub-title">
<em>NK-GAD: Neighbor Knowledge-Enhanced Unsupervised Graph Anomaly Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">MIR 2026</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Lanjun Wang.
</div>

<div class="pub-title">
<em>Reasoning-targeted Jailbreak Attacks on Large Reasoning Models via Semantic Triggers and Psychological Framing.</em>
</div>

<div class="pub-journal">
Machine Intelligence Research.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TIFS 2025</span>

<div class="pub-authors">
Jin Fan, Zheyu Wang, <strong>Zehao Wang</strong>, Jiajun Yang, Huifeng Wu, Jia Wu.
</div>

<div class="pub-title">
<em>Enhancing GCN Robustness Against Structural Attacks via Adaptive Spectrum Filtering.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Information Forensics and Security.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">Neurocomputing 2025</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong><sup>★</sup>, Feiwei Qin, Huifeng Wu, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>A distribution feature extracting network with dual correlation for long sequence time-series forecasting.</em>
</div>

<div class="pub-journal">
★ Corresponding Author
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TAI 2024</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Jin Fan, Huifeng Wu, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>Representing Multi-view Time-series Graph Structures for Multivariate Long-term Time-series Forecasting.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Artificial Intelligence.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">CIKM 2024</span>

<div class="pub-authors">
Lanjun Wang, <strong>Zehao Wang</strong>, Le Wu, An-An Liu.
</div>

<div class="pub-title">
<em>Bots Shield Fake News: Adversarial Attack on User Engagement-based Fake News Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">FGCS 2023</span>

<div class="pub-authors">
<strong>Zehao Wang</strong>, Huifeng Wu, Jin Fan, Danfeng Sun, Jia Wu.
</div>

<div class="pub-title">
<em>A robust feature reinforcement framework for heterogeneous graphs neural networks.</em>
</div>

<div class="pub-journal">
Future Generation Computer Systems.
</div>

</div>


<div class="pub-item">

<span class="pub-venue">Neural Networks 2023</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong>, Huifeng Wu, Danfeng Sun, Jia Wu, Xin Lu.
</div>

<div class="pub-title">
<em>An Adversarial Time-Frequency Reconstruction Network for Unsupervised Anomaly Detection.</em>
</div>

</div>


<div class="pub-item">

<span class="pub-venue">TETC 2022</span>

<div class="pub-authors">
Jin Fan, <strong>Zehao Wang</strong>, Danfeng Sun, Huifeng Wu.
</div>

<div class="pub-title">
<em>Sepformer-based Models: More Efficient Models for Long Sequence Time-Series Forecasting.</em>
</div>

<div class="pub-journal">
IEEE Transactions on Emerging Topics in Computing.
</div>

</div>
</div>

---

<h2 id="zh-research" data-section="research">研究方向</h2>

我的研究围绕一个核心问题展开：

> **如何让 LLM Agent 做出更加可靠的决策，并能够从自身经验中持续学习和改进？**

<div class="research-grid">

<div class="research-card">

<h3>Reliable LLM Agents</h3> 

<p>
  从决策与认知（epistemic）视角研究 LLM Agent 的可靠性，重点关注智能体是否拥有并能够正确使用支撑可靠决策所需的知识。
</p>


<ul>
<li>认知校准与决策可靠性</li>
<li>Agent Planning 与 Execution 可靠性</li>
<li>Agent Failure Diagnosis 与 Attribution</li>
</ul>

</div>


<div class="research-card">

<h3>Self-Improving Agents</h3>

<p>
研究智能体如何从交互、经验和失败中学习，而不是完全依赖静态 Prompt 或外部监督。
</p>

<ul>
<li>Agent Reinforcement Learning</li>
<li>长程 Agent Trajectory 探索</li>
<li>Credit Assignment 与策略学习</li>
<li>Self-improving / Self-evolving Agents</li>
</ul>

</div>


<div class="research-card">

<h3>Trustworthy AI & 风险控制</h3>

<p>
研究可信人工智能与智能风险控制，重点关注行为建模、推理与异常检测的结合。
</p>

<ul>
<li>风险推理与智能干预</li>
<li>LLM 安全与对抗鲁棒性</li>
<li>图与时序异常检测</li>
<li>黑产账户与恶意用户检测</li>
</ul>

</div>

</div>


---

<h2 id="zh-research-projects" data-section="research-projects">研究项目</h2>

### Reliable Multi-Agent Systems

研究通过**认知校准、失败归因、分级干预与结构化推理**提升 LLM-based Multi-Agent Systems 可靠性的方法。

### Self-Evolving Agent Systems

研究 **Online Knowledge Evolution 与 Agent Reinforcement Learning**，使智能体能够从交互过程中积累有效的决策知识，并持续改进自身行为。

### AI Risk Control

结合 **LLM 推理、用户行为建模、图学习与异常检测**，研究面向真实场景的智能风险识别与干预。


---

<h2 id="zh-honors-and-awards" data-section="honors-and-awards">荣誉与奖励</h2>

- **国家奖学金**，教育部，**2023**
- **华为奖学金**，**2023**
- **中国国际大学生创新大赛（原“互联网+”）国际赛道银奖**，**2024**


---

<h2 id="zh-research-grants" data-section="research-grants">科研项目与科研领导力</h2>

- **项目主持人（Principal Investigator）**，浙江省教育厅一般科研项目，**2022–2023**
- **项目主持人（Principal Investigator）**，浙江省新苗人才计划，**2023–2024**

---

<h2 id="zh-experience" data-section="experience">科研与产业经历</h2>

<div class="timeline-item">

<div class="timeline-title">
华为 / 超聚变中央研究院
</div>

<div class="timeline-role">
<strong>Research / System Architect</strong>
</div>

<div class="timeline-date">
2025.11 – Present
</div>

<ul>
<li>可靠 LLM-based Multi-Agent Systems 研究。</li>
<li>Agent Failure Diagnosis、Attribution 与系统可靠性研究。</li>
<li>Multi-Agent Workflow 设计与系统评估。</li>
<li>面向企业级 AI 系统的研究成果转化。</li>
</ul>

</div>


<div class="timeline-item">

<div class="timeline-title">
腾讯微信 / 腾讯犀牛鸟科研项目
</div>

<div class="timeline-role">
<strong>学生负责人（Student Lead）— 智能风控研究项目</strong>
</div>

<div class="timeline-date">
2024.11 – 2025.08
</div>

<ul>
<li>负责项目整体科研工作与技术方案设计。</li>
<li>开展黑产账户检测与用户行为建模研究。</li>
<li>设计并实现用户行为序列分析与异常检测方法。</li>
<li>负责核心技术开发、实验验证与项目成果交付。</li>
<li>项目获腾讯犀牛鸟<strong>优秀结项，位列前 25%</strong>。</li>
</ul>

</div>


---

<h2 id="zh-education" data-section="education">教育经历</h2>

<div class="timeline-item">

<div class="timeline-title">
天津大学
</div>

<div class="timeline-role">
<strong>软件工程博士</strong>
</div>

<div class="timeline-date">
2024.09 – 2028.06
</div>

</div>


<div class="timeline-item">

<div class="timeline-title">
杭州电子科技大学
</div>

<div class="timeline-role">
<strong>计算机技术硕士</strong>
</div>

<div class="timeline-date">
2021.09 – 2024.06
</div>

</div>


<div class="timeline-item">

<div class="timeline-title">
西安电子科技大学
</div>

<div class="timeline-role">
<strong>通信工程学士</strong>
</div>

<div class="timeline-date">
2016.09 – 2020.06
</div>

</div>


---

<h2 id="zh-collaboration" data-section="collaboration">学术合作</h2>

<div class="collaboration-box">

欢迎围绕以下方向进行学术交流与合作：

- LLM Agents 与 Multi-Agent Systems
- Agent Reinforcement Learning
- Reliable & Trustworthy AI
- Agent Reasoning 与 Decision Making
- Self-Improving / Self-Evolving Agents

如果你对相关研究方向感兴趣，欢迎<a href="mailto:wzhrslh@gmail.com">发邮件与我联系</a>。

</div>


</div>


<!-- ======================== SCRIPT ========================== -->

<script>
(function () {
  const languages = ['en', 'zh'];
  const panels = languages.map(lang => document.getElementById('about-' + lang));
  const state = { query: '', year: '' };
  const legacy = { '-news': 'news', '-publications': 'publications', '-honors-and-awards': 'honors-and-awards', '-educations': 'education', '-internships': 'experience' };
  const navZh = { 'about-me': '关于我', news: '动态', publications: '论文', research: '研究', experience: '经历', education: '教育', collaboration: '合作' };
  const menuLinks = Array.from(document.querySelectorAll('.masthead a[href*="#"]'));
  const originalLabels = menuLinks.map(link => link.textContent.trim());

  function normalize(text) {
    return text.toLowerCase().replace(/\s+/g, ' ').trim();
  }

  const filters = panels.map(panel => {
    const controls = panel.querySelector('.paper-tools');
    const search = controls.querySelector('input');
    const year = controls.querySelector('select');
    const clear = controls.querySelector('button');
    const status = controls.querySelector('[role="status"]');
    const years = new Set();
    const groups = Array.from(panel.querySelectorAll('.paper-group'), group => {
      const papers = Array.from(group.querySelectorAll('.pub-item'), item => {
        const venue = item.querySelector('.pub-venue').textContent;
        const match = venue.match(/\b(?:19|20)\d{2}\b/);
        const published = match ? match[0] : '';
        if (published) years.add(published);
        return { item, published, text: normalize(item.textContent) };
      });
      return { group, papers };
    });
    Array.from(years).sort().reverse().forEach(value => year.add(new Option(value, value)));

    function render() {
      const words = normalize(state.query).split(' ').filter(Boolean);
      search.value = state.query;
      year.value = state.year;
      let count = 0;
      for (const { group, papers } of groups) {
        let matches = 0;
        for (const { item, published, text } of papers) {
          const show = (!state.year || state.year === published) && words.every(word => text.includes(word));
          item.hidden = !show;
          if (show) matches++;
        }
        group.hidden = matches === 0;
        count += matches;
      }
      clear.disabled = !state.query && !state.year;
      status.textContent = panel.lang === 'en'
        ? (count ? count + (count === 1 ? ' publication' : ' publications') : 'No matching publications.')
        : (count ? '共 ' + count + ' 篇论文' : '没有符合条件的论文。');
    }
    search.addEventListener('input', () => { state.query = search.value; render(); });
    year.addEventListener('change', () => { state.year = year.value; render(); });
    clear.addEventListener('click', () => { state.query = ''; state.year = ''; render(); search.focus(); });
    controls.hidden = false;
    return render;
  });

  function setLanguage(lang) {
    const active = lang === 'zh' ? 1 : 0;
    panels.forEach((panel, i) => {
      panel.style.display = i === active ? 'block' : 'none';
      panel.querySelectorAll('[data-section]').forEach(heading => {
        heading.id = (i === active ? '' : languages[i] + '-') + heading.dataset.section;
      });
      document.getElementById('btn-' + languages[i]).setAttribute('aria-pressed', String(i === active));
    });
    document.documentElement.lang = panels[active].lang;
    menuLinks.forEach((link, i) => {
      const key = link.hash.slice(1);
      if (navZh[key] && originalLabels[i] !== 'Homepage') {
        link.textContent = active ? navZh[key] : originalLabels[i];
      }
    });
    filters[active]();
    try { localStorage.setItem('aboutLang', lang); } catch (e) {}
  }
  languages.forEach(lang => document.getElementById('btn-' + lang).addEventListener('click', () => setLanguage(lang)));
  let lang = 'en';
  try { if (localStorage.getItem('aboutLang') === 'zh') lang = 'zh'; } catch (e) {}
  setLanguage(lang);
  const key = location.hash.slice(1);
  if (Object.prototype.hasOwnProperty.call(legacy, key)) {
    history.replaceState(null, '', '#' + legacy[key]);
  }
  const target = document.getElementById(location.hash.slice(1));
  if (target) requestAnimationFrame(() => target.scrollIntoView());
})();
</script>
