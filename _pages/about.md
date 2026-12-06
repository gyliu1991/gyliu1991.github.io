---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
  /* 全局二级标题：克制优雅的留白与极细分割线 */
  .page__content h2 {
    margin-top: 2.2em;
    padding-bottom: 6px;
    border-bottom: 1px solid #e6ebf1;
    color: #243b53;
    font-weight: 600;
  }

  /* 1. 淡雅轻胶囊标签（浅底 + 低饱和深字 + 极细描边） */
  .badge {
    display: inline-block;
    padding: 1px 7px;
    font-size: 0.74em;
    font-weight: 600;
    border-radius: 4px;
    margin-right: 4px;
    vertical-align: middle;
    letter-spacing: 0.2px;
  }
  /* 顶会/顶刊/角色：淡雾蓝 */
  .badge-venue {
    background-color: #eef3f8;
    color: #334e68;
    border: 1px solid #d5e1ed;
  }
  /* CCF-A / 核心头衔：莫兰迪绛红（保留重点但不刺眼） */
  .badge-ccf {
    background-color: #fcf2f2;
    color: #9e3a3a;
    border: 1px solid #f0d8d8;
  }
  /* 一区/高引/特等奖：暖雅琥珀棕 */
  .badge-top {
    background-color: #fbf6ec;
    color: #8f5f28;
    border: 1px solid #ede0c8;
  }
  /* 年份/次级标签：素雅灰蓝 */
  .badge-soft {
    background-color: #f4f6f8;
    color: #52606d;
    border: 1px solid #e2e8f0;
  }

  /* 2. 新闻动态滚动框：极淡灰底 + 雾霾蓝细边 */
  .news-box {
    max-height: 220px;
    overflow-y: auto;
    padding: 14px 18px;
    margin-bottom: 28px;
    background-color: #f9fafb;
    border-left: 3px solid #627d98;
    border-radius: 4px;
    font-size: 0.92em;
    line-height: 1.65;
    color: #334e68;
  }

/* 3. 研究方向卡片：三列等高网格 */
  .research-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 12px;
    margin-bottom: 16px;
  }
  @media (max-width: 768px) {
    .research-grid {
      grid-template-columns: 1fr; /* 手机端自动变竖排 */
    }
  }
  .research-card {
    background-color: #f9fafb;
    border: 1px solid #e6ebf1;
    border-top: 3px solid #627d98; /* 改成顶部淡雾蓝细边，更适合并排 */
    border-radius: 6px;
    padding: 14px 16px;
    line-height: 1.55;
    font-size: 0.88em;
    color: #486581;
  }
  .research-title {
    font-weight: 600;
    color: #243b53;
    margin-bottom: 8px;
    font-size: 1.02em;
    line-height: 1.35;
  }

  /* 4. 论文 & 通用信息卡片 */
  .pub-item, .info-item {
    margin-bottom: 14px;
    padding-left: 14px;
    border-left: 2px solid #e2e8f0;
    line-height: 1.55;
  }
  .pub-title, .info-title { font-weight: 600; color: #1e293b; }
  .pub-authors, .info-sub { font-size: 0.89em; color: #64748b; margin-top: 2px; }
  .pub-venue { font-size: 0.89em; color: #475569; margin-top: 2px; }

  /* 5. 学术服务分组条（已含向右缩进） */
  .service-row {
    margin-bottom: 10px;
    padding-left: 14px;
    border-left: 2px solid #e2e8f0;
    line-height: 1.65;
    font-size: 0.93em;
    color: #334e68;
  }
  .service-label {
    font-weight: 600;
    color: #243b53;
  }
</style>




I am an Assistant Professor at the School of Electronic Information and Communications, Huazhong University of Science and Technology (HUST), and a recipient of the MOE Overseas Postdoctoral Talent Introduction Program (教育部海外博士后引才专项计划项目入选者（回国工作层次）). Prior to joining HUST, I was a Postdoctoral Researcher at Simon Fraser University (SFU), Canada, working with Prof. Jiangchuan Liu (IEEE Fellow, Fellow of The Canadian Academy of Engineering). I received my Ph.D. (2021) and B.E. (2015) from HUST, advised by Prof. Hongbo Jiang (Member of Academia Europaea, IET Fellow) and Prof. Chen Wang.

My research focuses on Trustworthy AI, LLM/Agent Security, and Machine Unlearning. I have published extensively in top-tier venues including ACM CCS, ICML, ACM KDD, CVPR, ACL Findings, IEEE TIFS, and IEEE TDSC, with over 2,300 citations on Google Scholar. I am recognized among the World's Top 2% Scientists (Stanford/Elsevier, 2026), and am a member of IEEE, ACM, CAAI, and CCF. I also serve on the CAAI Technical Committee on AI and Security, and act as a Guest Editor and regular reviewer for leading venues such as USENIX Security, CVPR, ICML, ICLR, AAAI, NeurIPS, ICML, CVPR, IEEE TDSC, and IEEE TMC. 

What’s New
====
<div class="news-box" markdown="1">
[11/2026] Our project funded by the National Natural Science Foundation of China (NSAF Joint Program, No. U2630218, 01/2027–12/2030) got approved, where I will serve as CO-Investigator!

[10/2026] Our paper “Manipulating Multimodal Neurons: A Semantically Guided Adversarial Attack Against Open-Vocabulary Object Detection” got accepted in IEEE TDSC! Congrats to Liangbo! 

[10/2026] I was named among the World's Top 2% Scientists (2026) by Stanford University/Elsevier!

[8/2026] Our paper “Black-Box Membership Inference Attacks against Contrastive Learning via Aggressive Data Augmentations” got accepted in IEEE TDSC! Congrats to Zixiong! 

[5/2026] Our paper “Fingerprinting Pre-trained Encoders under Arbitrary Downstream Fine-Tuning via Adversarial Shifting” got accepted in [ICML](http://icml.cc/virtual/2026/poster/61297) !

[5/2026] Our paper “Info-Driven Zero-Cost Proxy: Rethinking Vision Transformer Architecture Evaluation via Information Quantification” got accepted in [IJCAI](https://2026.ijcai.org/) !

[3/2026] I was invited to serve as a Technical Program Committee member for IWCMC 2026. 

[12/2025] I was elected as a member of the technical committee on Artificial Intelligence and Security, Chinese Association for Artificial Intelligence (CAAI). 

[11/2025] Our paper “Breaking the Boundary Barrier: Robust Model Fingerprinting via Unlearnable Examples in Model-Parameter Space” got accepted in [ACM KDD](https://openreview.net/forum?id=L7bC0l9C0K) !

[10/2025] We won the Grand Prize in the AI Special Track at the Challenge Cup hosted by the Central Committee of CYLC (第十九届挑战杯揭榜挂帅擂台赛“人工智能领域”主擂台赛特等奖)!

[8/2025] I was invited to serve as a Program Committee member for [AAAI-26](https://aaai.org/conference/aaai/aaai-26/).


[8/2025] Undergraduate student I supervised qualified for the final of the 1st National College Student Artificial Intelligence Security Competition 2025 with the project “Synthetic Audio Detection Based on Environmental Background Noise”. 

[5/2025] Our paper “From Expansion to Retraction: Long-tailed Machine Unlearning via Boundary Manipulation” got accepted in [ACM KDD](https://kdd2025.kdd.org/) !

[5/2025] Our paper “Decoupling Memories, Muting Neurons: Towards Practical Machine Unlearning for Large Language Models” got accepted in [ACL Findings](https://2025.aclweb.org/) !

[4/2025] Our paper “Poisoning as a Post-Protection: Mitigating Membership Privacy Leakage From Gradient and Prediction of Federated Models” got accepted in [IEEE TDSC](https://gyliu1991.github.io/) !

[3/2025] Our paper “Prototype Surgery: Tailoring Neural Prototypes via Soft Labels for Efficient Machine Unlearning” got accepted in [ACM CCS](https://www.sigsac.org/ccs/CCS2025/) 2025!
</div>


Research Areas
====
My research aims to build **trustworthy, privacy-preserving, and resilient AI systems**, with a current focus on three interconnected pillars:

<div class="research-grid">
  <div class="research-card">
    <div class="research-title">Machine Unlearning &amp; Privacy for Foundation Models</div>
    Developing scalable, utility-preserving unlearning for LLMs, VLMs, and federated systems, including token-level selective and cross-scale transferable unlearning.
  </div>

  <div class="research-card">
    <div class="research-title">Trustworthy &amp; Secure AI Agents</div>
    Investigating privacy and security vulnerabilities in modern AI pipelines, including inference-time membership inference, agent memory poisoning, and multimodal robustness.
  </div>

  <div class="research-card">
    <div class="research-title">Model IP Protection &amp; Content Authenticity</div>
    Designing embedding-free, black-box model fingerprinting for IP protection, alongside cross-level synthetic audio (deepfake) detection for LLM-driven generative models.
  </div>
</div>




Selected Publications
====
*(Full list available on [Publications](/publications/) and [Google Scholar](https://scholar.google.com/citations?user=S-wWZmwAAAAJ). `*` denotes Corresponding Author.)*

<div class="pub-item">
  <span class="badge badge-venue">ICML 2026</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="pub-title">Fingerprinting Pre-trained Encoders under Arbitrary Downstream Fine-Tuning via Adversarial Shifting</span>
  <div class="pub-authors">Tianlong Xu, Zixiong Wang, Lishuai Hou, <b>Gaoyang Liu*</b>, Chen Wang, Xiaoyi Fan</div>
  <div class="pub-venue"><i>International Conference on Machine Learning (ICML)</i>, 2026.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">IEEE TDSC 2026</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="badge badge-top">CAS Q1 TOP</span>
  <span class="pub-title">Manipulating Multimodal Neurons: A Semantically Guided Adversarial Attack Against Open-Vocabulary Object Detection</span>
  <div class="pub-authors">Liangbo Hou, Zishan Nie, <b>Gaoyang Liu</b>, Yuhao Zhang, Zhenkai Yang, Xinyi Yang, Kai Peng</div>
  <div class="pub-venue"><i>IEEE Transactions on Dependable and Secure Computing (TDSC)</i>, 2026.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">IEEE TDSC 2026</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="badge badge-top">CAS Q1 TOP</span>
  <span class="pub-title">Black-Box Membership Inference Attacks against Contrastive Learning via Aggressive Data Augmentations</span>
  <div class="pub-authors">Zixiong Wang, Lishuai Hou, <b>Gaoyang Liu*</b>, Jianfeng Lu, Desheng Wang, Ahmed M. Abdelmoniem, Chen Wang</div>
  <div class="pub-venue"><i>IEEE Transactions on Dependable and Secure Computing (TDSC)</i>, 2026.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">ACM CCS 2025</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="pub-title">Prototype Surgery: Tailoring Neural Prototypes via Soft Labels for Efficient Machine Unlearning</span>
  <div class="pub-authors"><b>Gaoyang Liu</b>, Xijie Wang, Zixiong Wang, Chen Wang, Ahmed M. Abdelmoniem, Desheng Wang</div>
  <div class="pub-venue"><i>ACM Conference on Computer and Communications Security (CCS)</i>, 2025.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">ACM KDD 2025</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="pub-title">Breaking the Boundary Barrier: Robust Model Fingerprinting via Unlearnable Examples in Model-Parameter Space</span>
  <div class="pub-authors">Tianlong Xu, Zixiong Wang, <b>Gaoyang Liu*</b>, Jian Chen, Ahmed M. Abdelmoniem, Chen Wang</div>
  <div class="pub-venue"><i>ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)</i>, 2025.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">ACM KDD 2025</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="pub-title">From Expansion to Retraction: Long-tailed Machine Unlearning via Boundary Manipulation</span>
  <div class="pub-authors">Min Chen, Weizhuo Gao, <b>Gaoyang Liu*</b>, Chen Wang, Ahmed M. Abdelmoniem, Kai Peng</div>
  <div class="pub-venue"><i>ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD)</i>, 2025.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">IEEE TDSC 2025</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="badge badge-top">CAS Q1 TOP</span>
  <span class="pub-title">Poisoning as a Post-Protection: Mitigating Membership Privacy Leakage From Gradient and Prediction of Federated Models</span>
  <div class="pub-authors"><b>Gaoyang Liu*</b>, Tianlong Xu, Yang Yang, Ahmed M. Abdelmoniem, Chen Wang, Jiangchuan Liu</div>
  <div class="pub-venue"><i>IEEE Transactions on Dependable and Secure Computing (TDSC)</i>, 2025.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">NeurIPS 2024</span>
  <span class="badge badge-ccf">CCF-A</span>
  <span class="pub-title">United We Stand, Divided We Fall: Fingerprinting Deep Neural Networks via Adversarial Trajectories</span>
  <div class="pub-authors">Tianlong Xu, Chen Wang, <b>Gaoyang Liu*</b>, Yang Yang, Kai Peng, Wei Liu</div>
  <div class="pub-venue"><i>Advances in Neural Information Processing Systems (NeurIPS)</i>, 2024.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">Nature MI 2024</span>
  <span class="badge badge-top">Nature Portfolio</span>
  <span class="pub-title">Shielding Sensitive Medical Imaging Data</span>
  <div class="pub-authors"><b>Gaoyang Liu</b>, Chen Wang, Tian Xia</div>
  <div class="pub-venue"><i>Nature Machine Intelligence (News &amp; Views)</i>, 2024.</div>
</div>

<div class="pub-item">
  <span class="badge badge-venue">IWQoS 2021</span>
  <span class="badge badge-top">500+ Citations</span>
  <span class="badge badge-top">Pioneering Work in Federated Unlearning</span>
  <span class="pub-title">FedEraser: Enabling Efficient Client-Level Data Removal From Federated Learning Models</span>
  <div class="pub-authors"><b>Gaoyang Liu</b>, Xiaoqiang Ma, Yang Yang, Chen Wang, Jiangchuan Liu</div>
  <div class="pub-venue"><i>IEEE/ACM International Symposium on Quality of Service (IWQoS)</i>, 2021.</div>
</div>




Research Grants
===
<div class="info-item">
  <span class="badge badge-venue">Task Co-Investigator</span>
  <span class="badge badge-soft">2027 – 2029</span>
  <span class="info-title">National Natural Science Foundation of China (NSFC) – NSAF Joint Program</span>
  <div class="info-sub">Grant No. U2630218</div>
</div>

<div class="info-item">
  <span class="badge badge-venue">PI</span>
  <span class="badge badge-soft">2026 – 2028</span>
  <span class="info-title">National Natural Science Foundation of China (NSFC) – Youth Program</span>
  <div class="info-sub">Grant No. 62506138</div>
</div>

<div class="info-item">
  <span class="badge badge-venue">PI</span>
  <span class="badge badge-soft">2025 – 2027</span>
  <span class="info-title">Key R&amp;D Program of Hubei Province (International Science &amp; Technology Cooperation)</span>
  <div class="info-sub">Grant No. 2025EHA033</div>
</div>

Honors & Student Supervision
===
<div class="info-item">
  <span class="badge badge-venue">2026</span>
  <span class="info-title">World's Top 2% Scientists</span>
  <div class="info-sub">Stanford University / Elsevier</div>
</div>

<div class="info-item">
  <span class="badge badge-venue">Talent Program</span>
  <span class="info-title">MOE Overseas Postdoctoral Talent Introduction Program</span>
  <div class="info-sub">教育部海外博士后引才专项计划项目入选者（回国工作层次）</div>
</div>

<div class="info-item">
  <span class="badge badge-venue">2025 · Advisor</span>
  <span class="info-title">National Grand Prize, AI Special Track, 19th "Challenge Cup" National Competition</span>
  <div class="info-sub">第十九届“挑战杯”揭榜挂帅擂台赛人工智能领域主擂台赛特等奖</div>
</div>

<div class="info-item">
  <span class="badge badge-venue">2025 · Advisor</span>
  <span class="info-title">National Finalist, 1st National College Student Artificial Intelligence Security Competition</span>
</div>




Academic Services
====
<div class="service-row">
  <span class="service-label">Guest Editor:</span> Special Issue on <i>"Trustworthy AI for Large Models and Security Systems"</i>, electronic. (CAS Q3)
</div>

<div class="service-row">
  <span class="service-label">Technical Committee:</span> Member, Technical Committee on Artificial Intelligence and Security, Chinese Association for Artificial Intelligence (CAAI), 2025 – Present.
</div>

<div class="service-row">
  <span class="service-label">Senior Program Committee (SPC):</span>
  <span class="badge badge-ccf">AAAI 2027</span>
</div>

<div class="service-row">
  <span class="service-label">Program Committee (PC):</span>
  <span class="badge badge-ccf">USENIX Security 2026</span>
  <span class="badge badge-venue">AAAI 2026</span>
  <span class="badge badge-venue">CVPR 2026</span>
  <span class="badge badge-soft">IWCMC 2026</span>
</div>

<div class="service-row">
  <span class="service-label">Session Chair:</span>
  IEEE ICCT 2026 (Zhuhai, China) · IEEE/CIC ICCC 2026 (Wuhan, China)
</div>

<div class="service-row">
  <span class="service-label">Regular Reviewer:</span><br>
  • <i>Conferences:</i> NeurIPS, ICML, CVPR, ACM KDD, ACM MM, *ACL / ARR<br>
  • <i>Journals:</i> IEEE TDSC, IEEE TMC
</div>

<div class="service-row">
  <span class="service-label">Professional Memberships:</span> Member of IEEE, ACM, CAAI, and CCF.
</div>

Invited Talks
===
<div class="info-item">
  <span class="badge badge-soft">Oct. 2026</span>
  <span class="badge badge-venue">Invited Speaker</span>
  <span class="info-title">2026 IEEE 26th International Conference on Communication Technology (IEEE ICCT 2026)</span>
  <div class="info-sub">Zhuhai, China</div>
</div>

<div class="info-item">
  <span class="badge badge-soft">Jun. 2025</span>
  <span class="badge badge-venue">Invited Talk</span>
  <span class="info-title">Research on Efficient Unlearning Mechanisms for Training Data in AI Models (人工智能模型中训练数据高效遗忘机制的研究)</span>
  <div class="info-sub">School of Artificial Intelligence, Hubei University, Wuhan, China</div>
</div>

<div class="info-item">
  <span class="badge badge-soft">Jan. 2024</span>
  <span class="badge badge-venue">Invited Speaker</span>
  <span class="info-title">2024 10th International Conference on Computing and Data Engineering (ICCDE 2024)</span>
  <div class="info-sub">Bangkok, Thailand</div>
</div>


Prospective Students
====
Our lab has several open research positions for prospective graduate students (Ph.D./Master programs) and undergraduate research interns. We are looking for self-motivated students to work together on various exciting projects. If you are interested, please drop me an email with your CV via email:  
  - Primary: [liugaoyang@hust.edu.cn](mailto:liugaoyang@hust.edu.cn)  
  - Alternative: [gaoyangliu2020@gmail.com](mailto:gaoyangliu2020@gmail.com) 


