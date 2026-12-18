---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html

---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# 👴 About Me

I am currently a second-year Ph.D. student at Fudan University. My research interest mainly includes **AI Agent**, **Reinforcement Learning**, **Diffusion**, **Computer Vision**. [My CV](https://yjyddq.github.io/files/resume.pdf) 📄

**Email** 📧: <u>yangjingyi946@gmail.com</u> or <u>yangjingyi@mail.ustc.edu.cn</u> or <u>jingyiyang25@m.fudan.edu.cn</u>

😀 <b><span style="color:pink;">Please feel free to contact me for communication and collaboration.</span></b>


<h1 id='news'>🔥 News</h1>
<style>
  .scrollable {
    max-height: 260px; /* 设置最大高度 */
    overflow-y: scroll; /* 设置垂直滚动条 */
  }
</style>

<div class="scrollable">
  <ul>
    <li><strong>2026.12.17</strong>: 1 paper (<b>ρ-𝙴𝙾𝚂</b>) was accepted to ICLR 2027 (First Author).</li>
    <li><strong>2026.09.25</strong>: 1 paper (<b>ToolCUA</b>) was accepted to NeurIPS 2026.</li>
    <li><strong>2026.08.26</strong>: 1 paper (<b>VGAU-Diag</b>) was accepted to EMNLP 2026 main conference (Co-First Author).</li>
    <li><strong>2026.07.22</strong>: We (AntGroup) released <b>LLaDA2.2</b>: Enabling Agentic Diffusion Language Models via Levenshtein Editing!</li>
    <li><strong>2026.07.08</strong>: 1 paper (<b>DARE</b>) was accepted to COLM 2026 (First Author).</li>
    <li><strong>2026.03.25</strong>: We (InternLM) release the <b>WildClawBench</b>, a hard, practical, end-to-end evaluation for AI agents (OpenClaw like) — in the wild.</li>
    <li><strong>2026.01.26</strong>: 2 papers (<b>CANON</b> and <b>Misevolve</b>) were accepted to ICLR 2026.</li>
    <li><strong>2025.09.18</strong>: 1 paper (<b>RiOSWorld</b>) was accepted to NeurIPS 2025 (First Author).</li>
    <li><strong>2025.06.26</strong>: 1 paper was accepted to IEEE TIFS (First Author).</li>
    <li><strong>2025.06.26</strong>: 1 paper was accepted to ICCV 2025 (First Author).</li>
    <li><strong>2025.01.22</strong>: 1 paper was accepted to ICLR 2025 (First Author).</li>
    <li><strong>2024.07.04</strong>: 1 paper was accepted to ECAI 2024 (First Author), selected as an Oral 🎉🎉🎉.</li>
  </ul>
</div>


<h1 id='research-topics'>📝 Research Topics</h1>

#### Post-Training
- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``Tech Report``</span> [LLaDA2.2: Enabling Agentic Diffusion Language Models via Levenshtein Editing](https://github.com/inclusionAI/LLaDA2.X/blob/main/LLaDA2_2_tech_report.pdf). AntGroup

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``COLM 2026``</span> [DARE: Diffusion Large Language Models Alignment and Reinforcement Executor](https://arxiv.org/pdf/2604.04215) --- *an efficient rl training framework for diffusion large language models (<span style="color:red;">based on verl</span>) integrated various dLLM-tailored rl algorithms*. **Jingyi Yang**<sup>*</sup> <sup>‡</sup>, Yuxian Jiang<sup>*</sup>, Xuhao Hu<sup>*</sup>, Jing Shao<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ICLR 2026``</span> [Conditional Advantage Estimation for Reinforcement Learning in Large Reasoning Models](https://arxiv.org/pdf/2509.23962). Guanxu Chen, Yafu Li, Yuxian Jiang, Chen Qian, Qihan Ren, **Jingyi Yang**, Yu Cheng, Dongrui Liu, Jing Shao<sup>†</sup>


#### General Agents & Computer-Use Agent & Self-Evolving Agent
- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``NeurIPS 2026``</span> [ToolCUA: Towards Optimal GUI-Tool Path Orchestration for Computer Use Agents](https://arxiv.org/pdf/2605.12481). Xuhao Hu<sup>*</sup>, Xi Zhang<sup>*</sup>, Haiyang Xu<sup>†</sup>, Kyle Qiao1, Jingyi Yang, Xuanjing Huang, Jing Shao, Ming Yan<sup>†</sup>, Jieping Ye

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ArXiv``</span> [WildClawBench: Hard, practical, end-to-end evaluation for AI agents — in the wild](https://arxiv.org/pdf/2605.10912). Shuangrui Ding<sup>‡</sup>, Xuanlang Dai<sup>*</sup>, Long Xing<sup>*</sup>, Shengyuan Ding, Ziyu Liu, **Jingyi Yang**, Penghui Yang, Zhixiong Zhang, Xilin Wei, Yubo Ma, Haodong Duan, Jing Shao, Jiaqi Wang, Dahua Lin, Kai Chen, Yuhang Zang<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``NeurIPS 2025``</span> [RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents](https://arxiv.org/pdf/2506.00618). **Jingyi Yang**<sup>*</sup> <sup>‡</sup>, Shuai Shao<sup>*</sup>, Dongrui Liu, Jing Shao<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ICLR 2026``</span> [Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents](https://arxiv.org/pdf/2509.26354). Shuai Shao, Qihan Ren, Chen Qian, Boyi Wei, Dadi Guo, **Jingyi Yang**, Xinhao Song, Linfeng Zhang, Weinan Zhang, Dongrui Liu, Jing Shao<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ArXiv``</span> [µ-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents](https://arxiv.org/pdf/2611.34920). Qihao Lin, Guanxu Chen, Shuhang Zheng, Xiaoya Lu, **Jingyi Yang**, Terumi Chiba, Wenyi Yu, Chao Zhang, Zhuan Shi, Jing Shao<sup>†</sup>


#### Diffusion Large Language Model
- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ICLR 2027``</span> [ρ-𝙴𝙾𝚂: Training-free Bidirectional Variable-Length Control for Masked Diffusion LLMs](https://arxiv.org/pdf/2601.22527). **Jingyi Yang**, Yuxian Jiang, Jing Shao<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ArXiv``</span> [Taming Masked Diffusion Language Models via Consistency Trajectory Reinforcement Learning with Fewer Decoding Step](https://arxiv.org/pdf/2509.23924). **Jingyi Yang**, Guanxu Chen, Xuhao Hu, Jing Shao<sup>†</sup>


#### Computer Vision & Face & Video
- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``EMNLP 2026``</span> [When Does Visual Generation Help Visual Understanding in Unified Multimodal Models?](https://aclanthology.org/2026.emnlp-main.383.pdf). Yubo Zhu<sup>*</sup>, Zhehan Kan<sup>*</sup>, **Jingyi Yang**<sup>*</sup>, Miaolin Chen, Jinbo Xing, Kai Zhu<sup>†</sup>, Zijian Wang, Sheng Zhong, Wei Tong

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ICLR 2025``</span> [Kronecker Mask and Interpretive Prompts are Language-Action Video Learners](https://arxiv.org/pdf/2502.03549). **Jingyi Yang**<sup>*</sup>, Zitong Yu<sup>*</sup>, Xiuming Ni, Jia He, Hui Li<sup>†</sup>

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ICCV 2025``</span> [DADM: Dual Alignment of Domain Modality for Face Anti-Spoofing](https://arxiv.org/pdf/2503.00429). **Jingyi Yang**<sup>*</sup>, Xun Lin<sup>*</sup>, Zitong Yu<sup>†</sup>, Liepiao Zhang, Xin Liu, Hui Li, Xiaochen Yuan, Xiaochun Cao

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``IEEE TIFS``</span> [G<sup>2</sup>V<sup>2</sup>former: Graph Guided Video Vision Transformer for Face Anti-Spoofing](https://arxiv.org/abs/2408.07675). **Jingyi Yang**, Zitong Yu<sup>†</sup>, Jia He, Xiuming Ni, Liepiao Zhang, Hui Li<sup>†</sup>, Xiaochun Cao

- <span style="background-color: #003366; color: white; padding: 1px 4px; font-size: 12px;">``ECAI 2024 Oral``</span> [Generalized Face Anti-spoofing via Finer Domain Partition and Disentangling Liveness-irrelevant Factors](https://arxiv.org/abs/2407.08243). **Jingyi Yang**, Zitong Yu, Xiuming Ni, Jia He, Hui Li<sup>†</sup>


<h1 id='selected-publications'>📖 Selected Publications (* Equal Contribution, ‡ Project Leader, † Corresponding Author)</h1>

<style>
  .tag {
    display: inline-block;
    background-color: #0073e6;
    color: rgb(33, 32, 32);
    padding: 3px 7px;
    border-radius: 15px;
    font-size: 0.8em;
    margin-right: 5px;
   }
  .tag-fas {
    background-color: #bde0fe;
  }
  .tag-mm {
    background-color: #ffc800;
  }
  .tag-video {
    background-color: #ffc8dd;
  }
  .tag-dllm {
    background-color: #cdb4db;
  }
  .tag-rl {
    background-color: #a2d2ff;
  }
  .tag-cua {
    background-color: #d8f060;
  }
</style>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Tech Report</div><img src='../images/LLaDA2_2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[LLaDA2.2: Enabling Agentic Diffusion Language Models via Levenshtein Editing](https://github.com/inclusionAI/LLaDA2.X/blob/main/LLaDA2_2_tech_report.pdf)
<div class="tags" data-tags="dllm"></div>
AntGroup

<br>
<a href="https://github.com/inclusionAI/">**ProjectPage**</a> / <a href="https://github.com/inclusionAI/LLaDA2.X">**Code**</a> <img src="https://img.shields.io/github/stars/inclusionAI/LLaDA2.X?style=flat-square&logo=github&label=Stars"/> / 
<a href="https://huggingface.co/inclusionAI/LLaDA2.2-mini">**LLaDA2.2-mini**</a> <a href="https://huggingface.co/inclusionAI/LLaDA2.2-flash">**LLaDA2.2-flash**</a> <img src="https://img.shields.io/badge/🤗%20HuggingFace-Collections-yellow"/> <a href="https://huggingface.co/api/models/inclusionAI/LLaDA2.2-mini?expand=downloads&expand=downloadsAllTime">**LLaDA-mini DownloadsAllTime**</a> <a href="https://huggingface.co/api/models/inclusionAI/LLaDA2.2-flash?expand=downloads&expand=downloadsAllTime">**LLaDA-flash DownloadsAllTime**</a>
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ArXiv</div><img src='../images/lobster_battle.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[WildClawBench: Hard, practical, end-to-end evaluation for AI agents — in the wild](https://github.com/InternLM/WildClawBench)
<div class="tags" data-tags="cua"></div>
Shuangrui Ding<sup>‡</sup>, Xuanlang Dai<sup>*</sup>, Long Xing<sup>*</sup>, Shengyuan Ding, Ziyu Liu, **Jingyi Yang**, Penghui Yang, Zhixiong Zhang, Xilin Wei, Yubo Ma, Haodong Duan, Jing Shao, Jiaqi Wang, Dahua Lin, Kai Chen, Yuhang Zang<sup>†</sup>

<br>
<a href="https://internlm.github.io/WildClawBench/">**ProjectPage**</a> / <a href="https://github.com/InternLM/WildClawBench">**Code**</a> <img src="https://img.shields.io/github/stars/InternLM/WildClawBench?style=flat-square&logo=github&label=Stars"/> / 
<a href="https://huggingface.co/datasets/internlm/WildClawBench">**Benchmarks**</a> <img src="https://img.shields.io/badge/🤗%20HuggingFace-Datasets-yellow"/> <a href="https://huggingface.co/api/datasets/internlm/WildClawBench?expand=downloads&expand=downloadsAllTime">**DownloadsAllTime**</a>
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">COLM 2026</div><img src='../images/DARE_logo.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DARE: Diffusion Large Language Models Alignment and Reinforcement Executor](https://arxiv.org/pdf/2604.04215)
<div class="tags" data-tags="dllm,rl"></div>
**Jingyi Yang**<sup>*</sup>, YuXian Jiang<sup>*</sup>, Xuhao Hu<sup>*</sup>, Shuang Cheng, Biqing Qi, Jing Shao<sup>†</sup>

<br>
<a href="https://github.com/yjyddq/DARE">**Code**</a> <img src="https://img.shields.io/github/stars/yjyddq/DARE?style=flat-square&logo=github&label=Stars"/> 
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='../images/rho_EOS.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[ρ-𝙴𝙾𝚂: Training-free Bidirectional Variable-Length Control for Masked Diffusion LLMs](https://arxiv.org/pdf/2601.22527)
<div class="tags" data-tags="dllm"></div>
**Jingyi Yang**, Yuxian Jiang, Jing Shao<sup>†</sup>

<br>
<a href="https://github.com/yjyddq/rho-EOS">**Code**</a> <img src="https://img.shields.io/github/stars/yjyddq/rho-EOS?style=flat-square&logo=github&label=Stars"/> 
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ArXiv</div><img src='../images/EOSER_ASS_RL.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Taming Masked Diffusion Language Models via Consistency Trajectory Reinforcement Learning with Fewer Decoding Step](https://arxiv.org/pdf/2509.23924)
<div class="tags" data-tags="dllm,rl"></div>
**Jingyi Yang**, Guanxu Chen, Xuhao Hu, Jing Shao<sup>†</sup>

<br>
<a href="https://github.com/yjyddq/EOSER-ASS-RL">**Code**</a> <img src="https://img.shields.io/github/stars/yjyddq/EOSER-ASS-RL?style=flat-square&logo=github&label=Stars"/> / 
<a href="https://mp.weixin.qq.com/s/O1e5zmkTPu8cNnCrMPUmTQ">**机器之心**</a> 
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='../images/RiOSWorld.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RiOSWorld: Benchmarking the Risk of Multimodal Computer-Use Agents](https://arxiv.org/pdf/2506.00618)
<div class="tags" data-tags="cua"></div>
**Jingyi Yang**<sup>*</sup> <sup>‡</sup>, Shuai Shao<sup>*</sup>, Dongrui Liu, Jing Shao<sup>†</sup>

<br>
<a href="https://yjyddq.github.io/RiOSWorld.github.io/">**ProjectPage**</a> /
<a href="https://github.com/yjyddq/RiOSWorld">**Code**</a> <img src="https://img.shields.io/github/stars/yjyddq/RiOSWorld?style=flat-square&logo=github&label=Stars"/> / 
<a href="https://huggingface.co/datasets/JY-Young/RiOSWorld">**Benchmarks**</a> <img src="https://img.shields.io/badge/🤗%20HuggingFace-Datasets-yellow"/> <a href="https://huggingface.co/api/datasets/JY-Young/RiOSWorld?expand=downloads&expand=downloadsAllTime">**DownloadsAllTime**</a> /
<a href="https://mp.weixin.qq.com/s/YCg6FZG2Csz0W1fxvG3eMg">**机器之心**</a> 
<details>
  <summary>Demo</summary>
  <video controls width="100%">
    <source src="https://raw.githubusercontent.com/yjyddq/yjyddq.github.io/main/videos/RiOSWorld_demo.mp4" type="video/mp4">
  </video>
</details>
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICCV 2025</div><img src='../images/DADM.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DADM: Dual Alignment of Domain Modality for Face Anti-Spoofing](https://arxiv.org/pdf/2503.00429)
<div class="tags" data-tags="fas,mm"></div>
**Jingyi Yang**<sup>*</sup>, Xun Lin<sup>*</sup>, Zitong Yu<sup>†</sup>, Liepiao Zhang, Xin Liu, Hui Li, Xiaochen Yuan, Xiaochun Cao

<br>
<a href="https://github.com/yjyddq/DADM">**Code**</a> <img src="https://img.shields.io/github/stars/yjyddq/DADM?style=flat-square&logo=github&label=Stars"/>
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2025</div><img src='../images/CLAVER.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Kronecker Mask and Interpretive Prompts are Language-Action Video Learners](https://arxiv.org/pdf/2502.03549)
<div class="tags" data-tags="video,mm"></div>
**Jingyi Yang**<sup>*</sup>, Zitong Yu<sup>*</sup>, Xiuming Ni, Jia He, Hui Li<sup>†</sup>

<br>
<a href="https://github.com/yjyddq/CLAVER">**Code**</a>
<br>

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">IEEE TIFS</div><img src='../images/GVformer.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[G<sup>2</sup>V<sup>2</sup>former: Graph Guided Video Vision Transformer for Face Anti-Spoofing](https://arxiv.org/abs/2408.07675)
<div class="tags" data-tags="fas,video,mm"></div>
**Jingyi Yang**, Zitong Yu<sup>†</sup>, Jia He, Xiuming Ni, Liepiao Zhang, Hui Li<sup>†</sup>, Xiaochun Cao

</div>
</div>

---

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ECAI 2024 Oral 🎉</div><img src='../images/DLIF.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Generalized Face Anti-spoofing via Finer Domain Partition and Disentangling Liveness-irrelevant Factors](https://arxiv.org/abs/2407.08243)
<div class="tags" data-tags="fas"></div>
**Jingyi Yang**, Zitong Yu, Xiuming Ni, Jia He, Hui Li<sup>†</sup>

<br>
<a href="https://github.com/yjyddq/DLIF">**Code**</a>
<details>
  <summary>Demo</summary>
  <video controls width="100%">
    <source src="https://raw.githubusercontent.com/yjyddq/yjyddq.github.io/main/videos/fas.mp4" type="video/mp4">
  </video>
</details>
<br>

</div>
</div>


<h1 id='honors-and-awards'>🎖 Honors and Awards</h1>

- *2020, 2021, 2022* Excellent Student Scholarship - First Prize (2%) twice, Third Prize (10%) once
- *2022* Outstanding Graduates of Dalian City
- *2021* Competition Specific Scholarship
- *2021* The Mathematical Contest in Modeling (MCM)/Interdisciplinary Contest in Modeling (ICM) Honorable Mention
- *2019* The 11th National College Student Mathematics Competition Liaoning Province - Third Prize
- *2019* The 28th Dalian College Student Mathematics Competition - First Prize


<h1 id='academic-services'>💻 Academic Service</h1>

- Reviewer of International Conference on Machine Learning 2027
- Reviewer of Transactions on Machine Learning Research (TMLR)
- Reviewer of International Conference on Learning Representations 2027
- Reviewer of Association for the Advancement of Artificial Intelligence 2027
- Reviewer of Conference on Language Modeling 2026
- Reviewer of International Conference on Machine Learning 2026
- Reviewer of International Conference on Learning Representations 2026
- Reviewer of International Conference on Learning Representations 2025
- Reviewer of IEEE International Joint Conference on Biometrics (IJCB) Multimodal Human Behavior Understanding & Generation 2024

<div style="width: 800px; height: 800px; margin: 0 auto; display: flex; justify-content: center; text-align: center;">
    <script type="text/javascript" id="clustrmaps" src="//clustrmaps.com/map_v2.js?d=etQgFBMwXmN9SCKnUHbRL9wr8n4MjpFP-KVHLoOB74o&cl=ffffff&w=a"></script>
</div>

<!-- Definations for tags -->
<script>
  // 预定义标签的名称和简称
  const tagsMap = {
    'fas': { name: 'Face Anti-Spoofing', class: 'tag-fas' },
    'video': { name: 'Video Understanding', class: 'tag-video' },
    'mm': { name: 'Multi-Modal Learning', class: 'tag-mm' },
    'dllm': { name: 'Diffusion Large Language Model', class: 'tag-dllm' },
    'rl': { name: 'Reinforcement Learning', class: 'tag-rl' },
    'cua': { name: 'Computer-Use Agent', class: 'tag-cua' },
  };

  // 渲染标签并为不同标签分配不同的CSS类
  document.querySelectorAll('.tags').forEach(tagDiv => {
    const tagAbbreviations = tagDiv.getAttribute('data-tags').split(',');
    tagAbbreviations.forEach(abbreviation => {
      if (tagsMap[abbreviation]) {
        const tagElement = document.createElement('span');
        tagElement.classList.add('tag', tagsMap[abbreviation].class);
        tagElement.textContent = tagsMap[abbreviation].name;
        tagDiv.appendChild(tagElement);
      }
    });
  });
</script>

