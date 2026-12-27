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

<h1 id="about-me">About Me</h1>

I am a PhD student at [Tsinghua University](https://www.tsinghua.edu.cn/), working to advance AGI by improving *how multimodal large language models understand the world*. My research focuses on [Multimodal Reasoning (RL)](#publications-reasoning), [AI Agents](#publications-agents), and [Visual Representation](#publications-representation). Previously, I conducted research at the [Massachusetts Institute of Technology (MIT)](https://www.mit.edu/) and earned my B.S. in Electronic Engineering from [Sun Yat-sen University](https://www.sysu.edu.cn/).

I have been researching large language models since 2022. I previously served as CTO and Co-founder of [Beijing OneXOne Tech Co., Ltd.](https://baike.baidu.com/item/%E5%8C%97%E4%BA%AC%E4%B8%80%E5%B9%B3%E6%96%B9%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8/65017368), a Series A-funded startup, where I led the development of Hibug (an early SOTA coding LLM) and Shizhe (an education-focused MLLM). Related products were later acquired by Xueda Education (a publicly listed company).

Since 2024, I have interned at [Microsoft Research Asia (MSRA)](https://www.microsoft.com/en-us/research/lab/microsoft-research-asia/), [ByteDance](https://www.bytedance.com/zh/) (筋斗云人才计划), [Tencent Hunyuan](https://hy.tencent.com/) (青云人才计划), and [Meituan LongCat](https://longcat.chat/) (北斗人才计划), mainly working on post-training for large language models, especially reinforcement learning.

I have authored 40+ papers, including 20+ publications in CCF-A conferences/journals and 15+ first-author papers.

I am open to collaborations and job opportunities. Feel free to reach out at [czq23@mails.tsinghua.edu.cn](mailto:czq23@mails.tsinghua.edu.cn).

<h1 id="news">News</h1>

- *2026.12:* 🎉 Release technical report <a href="/#report-llava-ov25"><em>LLaVA-OneVision-2.5</em></a>.
- *2026.12:* 🎉 Release technical report <a href="/#report-zgcm-1-5"><em>ZGCM-1.5</em></a>.
- *2026.12:* 🎉 1 paper (<a href="/#paper-4dthinker">4DThinker</a>) has been accepted by **ICLR 2027**.
- *2026.10:* 🎉 Release technical report <a href="/#report-youtu-parsing-omni"><em>Youtu-Parsing-Omni</em></a>.
- *2026.09:* 🎉 4 papers (<a href="/#paper-meow-omni">Meow-Omni 1</a>, <a href="/#paper-a-grae">A-GRAE</a>, <a href="/#paper-evidence-rl">Evidence-RL</a>, <a href="/#paper-vum">VUM</a>) have been accepted by **NeurIPS 2026**.
- *2026.08:* 🎉 1 paper (<a href="/#paper-stable-mm-r1">Stable-MM-R1</a>) has been accepted by **EMNLP 2026**.
- *2026.08:* 🎉 1 paper (<a href="/#paper-nfr">NFR</a>) has been accepted by **Computer Graphics Forum**.
- *2026.06:* 🎉 1 paper (<a href="#paper-spamem">SpaMEM</a>) has been accepted by **ECCV 2026**.
- *2026.05:* 🎉 Release technical report <a href="/#report-llava-ov2"><em>LLaVA-OneVision-2.0</em></a>.
- *2026.05:* 🎉 4 papers (<a href="/#paper-omnivideo-r1">OmniVideo-R1</a>, <a href="/#paper-gtasr">GTASR</a>, <a href="/#paper-reasoning-vla">Reasoning-VLA</a>, <a href="/#paper-l2-vmas">L²-VMAS</a>) have been accepted by **ICML 2026**.
- *2026.04:* 🎉 Release technical report <a href="/#report-script-a-video"><em>Script-a-Video</em></a> in Tencent Hunyuan Team.
<!-- - *2026.04:* 🎉 Release comprehensive survey <a href="/#latent-space"><em>The Latent Space</em></a>. -->
- *2026.02:* 🎉 3 papers (<a href="/#paper-3dthinker">3DThinker</a>, <a href="/#paper-mact">MACT</a> (<span class="distinction">Highlight</span>), <a href="/#paper-vismem">VisMem</a>) have been accepted by **CVPR 2026**.
- *2026.01:* 🎉 1 paper (<a href="/#paper-vif">ViF</a>) has been accepted by **ICLR 2026**.
- *2025.11:* 🎉 2 papers (<a href="/#paper-sifthinker">SIFThinker</a>, <a href="/#paper-childbench">ChildBench</a> (<span class="distinction">Oral</span>)) have been accepted by **AAAI 2026**.
- *2025.09:* 🎉 Release technical report <a href="/#report-llava-ov15"><em>LLaVA-OneVision-1.5</em></a>.
- *2025.06:* 🎉 1 paper (<a href="/#paper-visrl">VisRL</a>) has been accepted by **ICCV 2025**.
- *2025.04:* 🎉 1 paper has been accepted by CVPRW 2025 (<span class="distinction">Highlight</span>).
- *2025.03:* 🎉 1 paper (<a href="/#paper-dv-matcher">DV-Matcher</a>) has been accepted by **CVPR 2025**.
- &#46;&#46;&#46;&#46;
{: #news-items}

<h1 id="technical-report">Technical Report</h1>

<h2 class="report-category" id="foundation-models">Foundation Models</h2>

<span class='anchor' id='report-llava-ov25'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Report</div>
      <a href="images/ov25.png" aria-label="Enlarge the LLaVA-OneVision-2.5 diagram">
        <img src="images/ov25.png" width="841" height="551" alt="LLaVA-OneVision-2.5 Adaptive Peak-Canvas overview">
      </a>
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence</div>
    <div class='paper-authors'>LMMs-Lab · <strong>Zhangquan Chen</strong></div>
    <div class='paper-venue'>Technical report, 2026</div>
    <div class='paper-links'>
      <a href="https://evolvinglmms-lab.github.io/LLaVA-OneVision-2.5/"><i class="fas fa-home"></i> Project page</a>
      <a href="https://arxiv.org/pdf/2612.38897"><i class="fas fa-file-pdf"></i> Paper</a>
      <a href="https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2.5"><i class="fab fa-github"></i> Code</a>
      <a href="https://huggingface.co/collections/lmms-lab-encoder/llava-onevision-25"><i class="fas fa-cube"></i> Model</a>
      <a href="https://huggingface.co/datasets/mvp-lab/LLaVA-OneVision-2.5-Streaming-Data"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='report-zgcm-1-5'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <a href="images/zgcm-1.5-overview.png" aria-label="Enlarge the ZGCM-1.5 overview">
        <img src="images/zgcm-1.5-overview.png" width="1266" height="694" alt="ZGCM-1.5 benchmark results and training overview">
      </a>
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training</div>
    <div class='paper-authors'>ZGCM Team · <strong>Zhangquan Chen</strong> (Core Contributor)</div>
    <div class='paper-venue'>Technical report, 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2612.09708"><i class="fas fa-file-pdf"></i> Paper</a>
      <a href="https://zgcagi.github.io/ZGCM-1.5"><i class="fas fa-home"></i> Project Page</a>
      <a href="https://huggingface.co/papers/2612.09708"><i class="fas fa-newspaper"></i> HF Daily Paper</a>
      <a href="https://github.com/zgcagi/ZGCM-1.5"><i class="fab fa-github"></i> GitHub</a>
      <a href="https://huggingface.co/zgcagi/ZGCM-1.5-27B"><i class="fas fa-cube"></i> Model</a>
      <a href="https://huggingface.co/datasets/zgcagi/ZGCM-1.5-Data"><i class="fas fa-database"></i> Data</a>
    </div>
  </div>
</div>

<span class='anchor' id='report-llava-ov2'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Report</div>
      <img src='images/ov2.png' alt="LLaVA-OneVision-2" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>LLaVA-OneVision-2: Towards Next-Generation Perceptual Intelligence</div>
    <div class='paper-authors'>LMMs-Lab · <strong>Zhangquan Chen</strong></div>
    <div class='paper-venue'>Technical report, 2026</div>
    <div class='paper-links'>
      <a href="https://evolvinglmms-lab.github.io/LLaVA-OneVision-2/"><i class="fas fa-home"></i> Project page</a>
      <span class="link-sep">|</span>
      <a href="https://arxiv.org/pdf/2605.25979"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/EvolvingLMMs-Lab/LLaVA-OneVision-2"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/lmms-lab-encoder/LLaVA-OneVision-2-8B-Instruct"><i class="fas fa-cube"></i> Model</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/mvp-lab/LLaVA-OneVision-2-Data"><i class="fas fa-database"></i> Dataset</a>
      <span class="link-sep">|</span>
      <a href="https://mp.weixin.qq.com/s/dechFptcXCvF30mfmC3dWA"><i class="fab fa-weixin"></i> Media</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/spaces/FeilongTang/OneVision-Encoder-Codec-View"><i class="fas fa-rocket"></i> Playground</a>
    </div>
  </div>
</div>

<span class='anchor' id='report-llava-ov15'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Report</div>
      <img src='images/llava1d5.png' alt="LLaVA-OneVision-1.5" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>LLaVA-OneVision-1.5: Fully Open Framework for Democratized Multimodal Training</div>
    <div class='paper-authors'>LMMs-Lab · <strong>Zhangquan Chen</strong></div>
    <div class='paper-venue'>Technical report, 2025</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2509.23661"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/lmms-lab/LLaVA-OneVision-1.5-8B-Instruct"><i class="fas fa-cube"></i> Model</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/mvp-lab/LLaVA-OneVision-1.5-Mid-Training-85M"><i class="fas fa-database"></i> Dataset</a>
      <span class="link-sep">|</span>
      <a href="https://mp.weixin.qq.com/s/t0oflHZOVU_73zzq2PCLSw"><i class="fab fa-weixin"></i> Media</a>
    </div>
  </div>
</div>

<h2 class="report-category" id="omni-modal-parsing">Omni-Modal Parsing</h2>

<span class='anchor' id='report-youtu-parsing-omni'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Report</div>
      <img src='images/youtu.jpg' alt="Youtu-Parsing-Omni" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Youtu-Parsing-Omni: One Encoder, One Schema, Every Modality</div>
    <div class='paper-authors'>Tencent Youtu Team · Yunhang Shen†, <strong>Zhangquan Chen</strong>†, Xiaotian Li†, Zhongpeng Cai†, Qing Zhou, Zekai Zhang, Kun Zhang, Zezhong Wu, Jian Hu, Haihan Gao, Heting Gao, Xin Li, Yinsong Liu, Deqian Jiang, Di Yin, Haoyu Cao, Xing Sun, et al.</div>
    <div class='paper-venue'>(† equal contribution) Technical report, 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2610.39301"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/TencentCloudADP/youtu-parsing/tree/main/youtu_parsing_omni"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/tencent/Youtu-Parsing-Omni"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

<span class='anchor' id='report-script-a-video'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Report</div>
      <img src='images/mtss.png' alt="Script-a-Video" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Script-a-Video: Deep Structured Audio-visual Captions via Factorized Streams and Relational Grounding</div>
    <div class='paper-authors'><strong>Tencent Hunyuan Team</strong> · <strong>Zhangquan Chen</strong> (Core Contributor)</div>
    <div class='paper-venue'>Technical report, 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2604.11244"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://mp.weixin.qq.com/s/A6N2-cAo-ddCAGNKo7L7OA"><i class="fab fa-weixin"></i> Media</a>
    </div>
  </div>
</div>

<h1 id="publications">Selected Publications</h1>

<!-- <p style="font-size: 0.9em; color: #666; margin-bottom: 1em;">† Equal contribution</p> -->
<div class="publication-tabs research-tabs" role="tablist" aria-label="Publication categories">
  <button type="button" role="tab" id="tab-reasoning" aria-controls="publications-reasoning" aria-selected="true" tabindex="0"><i class="fas fa-brain" aria-hidden="true"></i>Multimodal Reasoning</button>
  <button type="button" role="tab" id="tab-agents" aria-controls="publications-agents" aria-selected="false" tabindex="-1"><i class="fas fa-robot" aria-hidden="true"></i>AI Agents</button>
  <button type="button" role="tab" id="tab-representation" aria-controls="publications-representation" aria-selected="false" tabindex="-1"><i class="fas fa-layer-group" aria-hidden="true"></i>Visual Representation</button>
</div>

<div id="publications-reasoning" class="publication-panel" role="tabpanel" aria-labelledby="tab-reasoning" tabindex="0">

<span class='anchor' id='paper-4dthinker'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICLR</div>
      <img src='images/4dthinker.png' alt="4DThinker" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>4DThinker: Thinking with 4D Imagery for Dynamic Spatial Understanding</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Manyuan Zhang, Xinlei Yu, Xiang An, Bo Li, Xin Xie, ZiDong Wang, Mingze Sun, Shuang Chen, Hongyu Li, Xiaobin Hu, Ruqi Huang</div>
    <div class='paper-venue'>International Conference on Learning Representations (<strong>ICLR</strong>), 2027</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2605.05997"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/4DThinker"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/jankin123/4DThinker-3B"><i class="fas fa-cube"></i> Model</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/jankin123/4DThinker-Training-Data"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-sifthinker'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">AAAI</div>
      <img src='images/sifthinker.png' alt="SIFThinker" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>SIFThinker: Spatially-Aware Image Focus for Visual Reasoning</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Ruihui Zhao, Chuwei Luo, Mingze Sun, Xinlei Yu, Yangyang Kang, Ruqi Huang</div>
    <div class='paper-venue'>AAAI Conference on Artificial Intelligence (<strong>AAAI</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2508.06259"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/SIFThinker"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/jankin123/SIF-50K"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-3dthinker'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">CVPR</div>
      <img src='images/3dthinker.png' alt="3DThinker" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Think with 3D: Geometric Imagination Grounded Spatial Reasoning from Limited Views</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Manyuan Zhang, Xinlei Yu, Xufang Luo, Mingze Sun, Zihao Pan, Yan Feng, Peng Pei, Xunliang Cai, Ruqi Huang</div>
    <div class='paper-venue'>Computer Vision and Pattern Recognition (<strong>CVPR</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2510.18632"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/3DThinker"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://mp.weixin.qq.com/s/wMJ2KGBnEbDze0hoS4hCaQ"><i class="fab fa-weixin"></i> Media</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/jankin123/3DThinker-10K"><i class="fas fa-database"></i> Dataset</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/jankin123/3DThinker-Mindcube"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-omnivideo-r1'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICML</div>
      <img src='images/omnivideo-r1.png' alt="OmniVideo-R1" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>OmniVideo-R1: Reinforcing Audio-visual Reasoning with Query Intention and Modality Attention</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Jiale Tao, Ruihuang Li, Yihao Hu, Ruitao Chen, Zhantao Yang, Xinlei Yu, Haodong Jing, Manyuan Zhang, Shuai Shao, Biao Wang, Qinglin Lu, Ruqi Huang</div>
    <div class='paper-venue'>International Conference on Machine Learning (<strong>ICML</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2602.05847"><i class="fas fa-file-pdf"></i> Paper</a>
      <!-- <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/OmniVideo-R1"><i class="fab fa-github"></i> Code</a> -->
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/jankin123/OmniVideo-R1"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-visrl'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICCV</div>
      <img src='images/visrl.png' alt="VisRL" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>VisRL: Intention-Driven Visual Perception via Reinforced Reasoning</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Xufang Luo, Dongsheng Li</div>
    <div class='paper-venue'>International Conference on Computer Vision (<strong>ICCV</strong>) & CVPRW <strong>Highlight</strong>, 2025</div>
    <div class='paper-links'>
      <a href="https://tsinghua88.github.io/visrl.github.io/"><i class="fas fa-home"></i> Project page</a>
      <span class="link-sep">|</span>
      <a href="https://openaccess.thecvf.com/content/ICCV2025/papers/Chen_VisRL_Intention-Driven_Visual_Perception_via_Reinforced_Reasoning_ICCV_2025_paper.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/VisRL"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-a-grae'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">NeurIPS</div>
      <img src='images/a-grae.png' alt="A-GRAE" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Unveiling Implicit Advantage Symmetry: Why GRPO Struggles with Exploration and Difficulty Adaptation</div>
    <div class='paper-authors'>Zhiqi Yu†, <strong>Zhangquan Chen</strong>†, Mengting Liu, Heye Zhang, Liangqiong Qu</div>
    <div class='paper-venue'>(† equal contribution) Neural Information Processing Systems (<strong>NeurIPS</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://yu7-code.github.io/A-GRAE-web/"><i class="fas fa-home"></i> Project page</a>
      <span class="link-sep">|</span>
      <a href="https://arxiv.org/pdf/2602.05548"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/HKU-HealthAI/A-GRAE"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-spamem'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ECCV</div>
      <img src='images/spamem.png' alt="SpaMEM" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>SpaMEM: Benchmarking Dynamic Spatial Reasoning via Perception-Memory Integration in Embodied Environments</div>
    <div class='paper-authors'>Chih-Ting Liao, Xi Xiao, Chunlei Meng, <strong>Zhangquan Chen</strong>, Yitong Qiao, Weilin Zhou, Tianyang Wang, Xu Zheng, Xin Cao</div>
    <div class='paper-venue'>European Conference on Computer Vision (<strong>ECCV</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2604.22409"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/mill-ct-liao/SpaMEM"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-vismem'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">CVPR</div>
      <img src='images/vismem.png' alt="VisMem" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>VisMem: Latent Vision Memory Unlocks Potential of Vision-Language Models</div>
    <div class='paper-authors'>Xinlei Yu, Chengming Xu, Guibin Zhang, <strong>Zhangquan Chen</strong>, Yudong Zhang, Yongbo He, Peng-Tao Jiang, Jiangning Zhang, Xiaobin Hu, Shuicheng Yan</div>
    <div class='paper-venue'>Computer Vision and Pattern Recognition (<strong>CVPR</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2511.11007"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/YU-deep/VisMem"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-evidence-rl'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">NeurIPS</div>
      <img src='images/evidence-rl.png' alt="Evidence-RL" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Evidence-RL: Towards Evidence-intensive Visual Reasoning</div>
    <div class='paper-authors'>Haojie Huang, Xinlei Yu, Chengming Xu, <strong>Zhangquan Chen</strong>, Cheng Yang, Qingdong He, Yu Yang, Jiangning Zhang, Xiaobin Hu</div>
    <div class='paper-venue'>Neural Information Processing Systems (<strong>NeurIPS</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2608.08021"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-childbench'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">AAAI</div>
      <img src='images/childbench.png' alt="ChildBench" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Easy for Children, Hard for AI: The Limits of Multimodal LLMs in Early Childhood Learning</div>
    <div class='paper-authors'>Jingping Liu, Xueyan Wu, Hanxuan Chen, Ziyan Liu, <strong>Zhangquan Chen</strong>, Ronghao Chen, Huacan Wang</div>
    <div class='paper-venue'>AAAI Conference on Artificial Intelligence (<strong>AAAI Oral</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://ojs.aaai.org/index.php/AAAI/article/download/40479/44440"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/Jderder/ChildBench"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-stable-mm-r1'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">EMNLP</div>
      <img src='images/stablemm.png' alt="Stable-MM-R1" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Stable-MM-R1: Anchoring Multimodal Reasoning Dynamics via Entropy-Guided Stratification</div>
    <div class='paper-authors'>Yimeng Ye, Shawn Chen, Wenxuan Huang, Manyuan Zhang, Kaituo Feng, <strong>Zhangquan Chen</strong>, Jiayu Chen, Yucheng Zhou, Yicheng Xiao, ZhiYuan Feng, Tianyu Shi</div>
    <div class='paper-venue'>Conference on Empirical Methods in Natural Language Processing (<strong>EMNLP</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2609.07148"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-selfthinker'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/selfthinker.png' alt="SelfThinker" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>SelfThinker: Self-Evolving Reasoning via Reliability-Verified Intrinsic Visual Thoughts</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Ruqi Huang</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2610.40115"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/SelfThinker"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/jankin123/SelfThinker"><i class="fas fa-database"></i> Dataset</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/jankin123/SelfThinker-7B"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-spatial-opsd'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/spatial-opsd.png' alt="Spatial-OPSD" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Spatial-OPSD: Self-Improving Spatial Reasoning via Label-Free Self-Distillation</div>
    <div class='paper-authors'>Zhenyu Liu†, <strong>Zhangquan Chen</strong>†, Keyi Chen, Mingze Sun, Xiang An, Haodong Jing, Ruqi Huang</div>
    <div class='paper-venue'>(† equal contribution) arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2609.37055"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/vermouth599/Spatial-OPSD"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-worldmodel'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/mentalmap.png' alt="Do LLMs Build World Models From Text?" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Do LLMs Build World Models From Text? A Multilingual Diagnostic of Spatial Reasoning</div>
    <div class='paper-authors'>Zhikai Pan, Chih-Ting Liao, Chunrui Liu, Xi Xiao, Yitong Qiao, Chunlei Meng, <strong>Zhangquan Chen</strong>, Xin Cao</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2605.28277"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

</div>

<div id="publications-agents" class="publication-panel" role="tabpanel" aria-labelledby="tab-agents" tabindex="0">

<span class='anchor' id='paper-mact'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">CVPR</div>
      <img src='images/visualdoc.png' alt="MACT" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Visual Document Understanding and Reasoning: A Multi-Agent Collaboration Framework with Agent-Wise Adaptive Test-Time Scaling</div>
    <div class='paper-authors'>Xinlei Yu, Chengming Xu, <strong>Zhangquan Chen</strong>, Yudong Zhang, Shilin Lu, Cheng Yang, Jiangning Zhang, Shuicheng Yan, Xiaobin Hu</div>
    <div class='paper-venue'>Computer Vision and Pattern Recognition (<strong>CVPR Highlight</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2508.03404"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-reasoning-vla'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICML</div>
      <img src='images/reasonvla.png' alt="Reasoning-VLA" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Reasoning-VLA: A Fast and General Vision-Language-Action Reasoning
    Model for Autonomous Driving</div>
    <div class='paper-authors'>Dapeng Zhang, Zhenlong Yuan, <strong>Zhangquan Chen</strong>, Chih-Ting Liao, Yinda Chen, Fei Shen, Qingguo Zhou, Tat-Seng Chua</div>
    <div class='paper-venue'>International Conference on Machine Learning (<strong>ICML</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2511.19912"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-l2-vmas'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICML</div>
      <img src='images/dualagent.png' alt="L²-VMAS" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Dual Latent Memory for Visual Multi-agent System</div>
    <div class='paper-authors'>Xinlei Yu, Chengming Xu, <strong>Zhangquan Chen</strong>, Bo Yin, Cheng Yang, Yongbo He, Yihao Hu, Jiangning Zhang, Cheng Tan, Xiaobin Hu, Shuicheng Yan</div>
    <div class='paper-venue'>International Conference on Machine Learning (<strong>ICML</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2602.00471"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/YU-deep/L2-VMAS"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-vif'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICLR</div>
      <img src='images/vif.png' alt="ViF" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Visual Multi-Agent System: Mitigating Hallucination Snowballing via Visual Flow</div>
    <div class='paper-authors'>Xinlei Yu, Chengming Xu, Guibin Zhang, Yongbo He, <strong>Zhangquan Chen</strong>, Zhucun Xue, Jiangning Zhang, Yue Liao, Xiaobin Hu, Yu-Gang Jiang, Shuicheng Yan</div>
    <div class='paper-venue'>International Conference on Learning Representations (<strong>ICLR</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2509.21789"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/YU-deep/ViF"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-haprl'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/hrprl.png' alt="HaPRL" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>HaPRL: Human-Anchored Process Reinforcement Learning for Visual Search Agent</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Yaoxin Niu, Xiang An, Mingze Sun, Zhumei Wang, Chih-Ting Liao, Hongkun Cao, Ruqi Huang</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2609.37190"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/zhangquanchen/HAPRL"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-cua-master'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/cuamaster.png' alt="CUA-Master" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>CUA-Master: Scaling Computer-use Agents through Open-World Recursive Improvements</div>
    <div class='paper-authors'>Xinlei Yu, Gen Li, Ji Zhao, <strong>Zhangquan Chen</strong>, Congcong Wang, Shuai Dong, Zelin Peng, Yuqi Xu, Hongrui Wu, Kaiwen Tuo, Cheng Yang, Kaituo Feng, Yifan Wu, Jiayi Zhang, Dongming Wu, Wenqi Shao, Jiaqi Wang, Xiangyu Yue</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://xlyu0106.github.io/CUA-Master/"><i class="fas fa-home"></i> Project page</a>
      <span class="link-sep">|</span>
      <a href="https://arxiv.org/pdf/2611.03126"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/xlyu0106/CUA-Master"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/yxl66666/CUAMaster-27B"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/evofsm.png' alt="EvoFSM" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>EvoFSM: Controllable Self-Evolution for Deep Research with Finite State Machines</div>
    <div class='paper-authors'>Shuo Zhang, Chaofa Yuan, Ryan Guo, Xiaomin Yu, Rui Xu, <strong>Zhangquan Chen</strong>, Zinuo Li, Zhi Yang, Shuhao Guan, Zhenheng Tang, Sen Hu, Liwen Zhang, Ronghao Chen, Huacan Wang</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2601.09465"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-skillgenbench'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/skillbench.png' alt="SkillGenBench" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>SkillGenBench: Benchmarking Skill Generation Pipelines for LLM Agents</div>
    <div class='paper-authors'>Yifan Zhou, Zhentao Zhang, Ziming Cheng, Shuo Zhang, Qizhen Lan, <strong>Zhangquan Chen</strong>, Zhi Yang, Qianyu Xu, Ronghao Chen, Huacan Wang, Sen Hu</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2605.18693"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/QuantaAlpha/SkillGenBench"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-onesearch-vl'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/onesearch.png' alt="OneSearch-VL" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>OneSearch-VL: Unified Multimodal Deep Research Agent for Image and Video</div>
    <div class='paper-authors'>Hongyu Li, Manyuan Zhang, Kaituo Feng, Shu Chen, Dian Zheng, Hao Li, Hao Yu, <strong>Zhangquan Chen</strong>, Zoey Guo, Ray Zhang, Shaofei Huang, Tianrui Hui, Linjiang Huang, Si Liu</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2610.12419"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/appletea233/OneSearch-VL"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/OneSearch-VL/OneSearch-VL-8B"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-histprune-gui'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/guinav.png' alt="HistPrune-GUI" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Where and How to Prune: An Empirical Study of Visual Token Pruning for GUI Agent Navigation</div>
    <div class='paper-authors'>Daiqiang Li, Zihao Pan, Zeyu Zhang, Xuyang Liu, Shijia Xu, Ronghao Chen, Huacan Wang, Honggang Chen, Linfeng Zhang, <strong>Zhangquan Chen</strong>, Haiyun Jiang</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2603.26041"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/Daiqiang-Li/HistPrune-GUI"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/lidaiqiang/HistPrune-GUI/tree/main"><i class="fas fa-cube"></i> Model</a>
    </div>
  </div>
</div>

</div>

<div id="publications-representation" class="publication-panel" role="tabpanel" aria-labelledby="tab-representation" tabindex="0">

<span class='anchor' id='paper-nfr'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">CGF</div>
      <img src='images/nfr.gif' alt="NFR" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>NFR: Neural Feature-Guided Non-Rigid Shape Registration</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Puhua Jiang, Mingze Sun, Ruqi Huang</div>
    <div class='paper-venue'>Computer Graphics Forum (<strong>CGF</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2505.22445"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/rqhuang88/NFR"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-dv-matcher'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">CVPR</div>
      <img src='images/dv-matcher.png' alt="DV-Matcher" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>DV-Matcher: Deformation-based Non-Rigid Point Cloud Matching Guided by Pre-trained Visual Features</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Puhua Jiang, Ruqi Huang</div>
    <div class='paper-venue'>Computer Vision and Pattern Recognition (<strong>CVPR</strong>), 2025</div>
    <div class='paper-links'>
      <a href="https://openaccess.thecvf.com/content/CVPR2025/papers/Chen_DV-Matcher_Deformation-based_Non-rigid_Point_Cloud_Matching_Guided_by_Pre-trained_Visual_CVPR_2025_paper.pdf"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/rqhuang88/DV-Matcher"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://drive.google.com/drive/folders/1CK9qihI2yyxkuXsxSHqzTRhLdTk8qghn"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-three-phases-lora'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICANN</div>
      <img src='images/threephase.png' alt="Three-Phases-LORA" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>A Three-Phases-LORA Finetuned Hybrid LLM Integrated with Strong Prior Module in the Education Context</div>
    <div class='paper-authors'><strong>Zhangquan Chen</strong>, Chunjiang Liu, Haobin Duan</div>
    <div class='paper-venue'>International Conference on Artificial Neural Networks, 2024</div>
    <div class='paper-links'>
      <a href="https://link.springer.com/chapter/10.1007/978-3-031-72344-5_16"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-meow-omni'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">NeurIPS</div>
      <img src='images/meow-omni.png' alt="Meow-Omni 1" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Meow-Omni 1: A Multimodal Large Language Model for Feline Ethology</div>
    <div class='paper-authors'>Jucheng Hu†, <strong>Zhangquan Chen</strong>†, Yulin Chen, Chengjie Hong, Liang Zhou, Tairan Wang, Sifei Li, Giulio Zhu, Feng Zhou, Yiheng Zeng, Suorong Yang, Dongzhan Zhou</div>
    <div class='paper-venue'>(† equal contribution) Neural Information Processing Systems (<strong>NeurIPS</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2605.09152"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/smgjch/Meow-Omni-1"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/smgjch/Meow-Omni-1"><i class="fas fa-cube"></i> Model</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/smgjch/Meow-Omni-1-Base"><i class="fas fa-cube"></i> Base Model</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/smgjch/meow-10k"><i class="fas fa-database"></i> Dataset</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/smgjch/MeowBench"><i class="fas fa-vial"></i> Benchmark</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-gtasr'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">ICML</div>
      <img src='images/gtasr.png' alt="GTASR" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Joint Geometric and Trajectory Consistency Learning for One-Step Real-World Super-Resolution</div>
    <div class='paper-authors'>Chengyan Deng, <strong>Zhangquan Chen</strong>, Li Yu, Kai Zhang, Xue Zhou, Wang Zhang</div>
    <div class='paper-venue'>International Conference on Machine Learning (<strong>ICML</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2602.24240"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/Blazedengcy/GTASR"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-omnizoo'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">Chinagraph</div>
      <img src='images/topology.png' alt="OmniZoo" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Topology-Agnostic Animal Motion Generation from Text Prompt</div>
    <div class='paper-authors'>Keyi Chen, Mingze Sun, Zhenyu Liu, <strong>Zhangquan Chen</strong>, Ruqi Huang</div>
    <div class='paper-venue'><strong>Chinagraph</strong>, 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2512.10352"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-vum'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">NeurIPS</div>
      <img src='images/vum.png' alt="VUM" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>VUM: Visual Unified Model for Image Generation and Perception</div>
    <div class='paper-authors'>Zidong Wang, Yiyuan Zhang, Xiaoyu Yue, Xiangyuan Xue, <strong>Zhangquan Chen</strong>, Manyuan Zhang, Wanli Ouyang</div>
    <div class='paper-venue'>Neural Information Processing Systems (<strong>NeurIPS</strong>), 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2611.40327"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/WZDTHU/VUM"><i class="fab fa-github"></i> Code</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-evivit'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/evivit.png' alt="EviViT" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>EviViT: Evidence-Adaptive Vision Transformers for Fine-Grained Perception</div>
    <div class='paper-authors'>Yaoxin Niu†, <strong>Zhangquan Chen</strong>†, Yang Zhang, Xinlei Yu, Xiang An, Zhumei Wang, Chih-Ting Liao, Hongkun Cao, Ruqi Huang</div>
    <div class='paper-venue'>(† equal contribution) arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2609.37123"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/YXNiu/EviViT"><i class="fab fa-github"></i> Code</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/datasets/YXNiu/Human-Search-Traces"><i class="fas fa-database"></i> Dataset</a>
    </div>
  </div>
</div>

<span class='anchor' id='latent-space'></span>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/latentsurvey.png' alt="The Latent Space survey" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>The Latent Space: Foundation, Evolution, Mechanism, Ability, and Outlook</div>
    <div class='paper-authors'>Xinlei Yu†, <strong>Zhangquan Chen</strong>†, Yongbo He†, Tianyu Fu†, Cheng Yang†, Chengming Xu†, Yue Ma†, Xiaobin Hu†, Zhe Cao, Jie Xu, Guibin Zhang, Jiale Tao, Jiayi Zhang, Siyuan Ma, Kaituo Feng, Haojie Huang, Youxing Li, Ronghao Chen, Huacan Wang, Chenglin Wu, Zikun Su, Xiaogang Xu, Kelu Yao, Kun Wang, Chen Gao, Yue Liao, Ruqi Huang, Tao Jin, Zhucun Xue, Cheng Tan, Jiangning Zhang, Wenqi Ren, Yanwei Fu, Yong Liu, Yu Wang, Xiangyu Yue, Yu-Gang Jiang, Shuicheng Yan</div>
    <div class='paper-venue'>(† equal contribution) arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2604.02029"><i class="fas fa-file-pdf"></i> Paper</a>
      <span class="link-sep">|</span>
      <a href="https://github.com/YU-deep/Awesome-Latent-Space"><i class="fab fa-github"></i> Repository</a>
      <span class="link-sep">|</span>
      <a href="https://huggingface.co/papers/2604.02029"><i class="fas fa-newspaper"></i> Hugging Face</a>
      <span class="link-sep">|</span>
      <a href="https://mp.weixin.qq.com/s/6Fini_pAUyB7B5R6GIdfAQ"><i class="fab fa-weixin"></i> Media</a>
    </div>
  </div>
</div>

<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <img src='images/calmars.png' alt="CALMARS" style="width: 160px; max-height: 200px; object-fit: contain;">
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>Adversarial Robustness for Unified Multi-Modal Encoders via Efficient Calibration</div>
    <div class='paper-authors'>Chih-Ting Liao, <strong>Zhangquan Chen</strong>, Chunlei Meng, Tzu-Yu Huang, Xin Cao, Xu Zheng</div>
    <div class='paper-venue'>arXiv 2025</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2505.11895"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

<span class='anchor' id='paper-univia'></span>
<div class='paper-box'>
  <div class='paper-box-image'>
    <div class='paper-image-wrap'>
      <div class="badge">arXiv</div>
      <a href="images/univia.png" aria-label="Enlarge the UniVIA architecture diagram">
        <img src="images/univia.png" width="826" height="330" alt="UniVIA architecture for offline and streaming video understanding">
      </a>
    </div>
  </div>
  <div class='paper-box-text'>
    <div class='paper-title'>UniVIA: A Unified Video Intelligence Architecture for Offline Understanding and Duplex Streaming Interaction</div>
    <div class='paper-authors'>Weisong Liu, Zheng Chang, Yin Xie, Feilong Tang, <strong>Zhangquan Chen</strong>, Xiang An, Xiangru Chen, Zheyu Yang, Ziyong Feng, Jiankang Deng, Zhaoxiang Zhang</div>
    <div class='paper-venue'>arXiv 2026</div>
    <div class='paper-links'>
      <a href="https://arxiv.org/pdf/2612.24193v2"><i class="fas fa-file-pdf"></i> Paper</a>
    </div>
  </div>
</div>

</div>

<span class="anchor" id="internships"></span>
<h2 id="experience">Experience</h2>

<div class="experience-logos">
  <img src="images/msra.png" alt="Microsoft Research Asia" height="35">
  <img src="images/bytedance.png" alt="ByteDance" height="32">
  <img src="images/hunyuan.png" alt="Tencent Hunyuan" height="40">
  <img src="images/longcat.png" alt="Meituan LongCat" height="38">
  <img src="images/qq.png" alt="QQ" height="38">
  <img src="images/youtu.webp" alt="Tencent YouTu Lab" height="70">
</div>

- **May 2026 – Present:** [Tencent](https://www.tencent.com/en-us/) · Research Intern (**青云人才计划**) · YouTu Lab Shennong Research Center
- **Dec 2025 – Apr 2026:** [Tencent](https://www.tencent.com/en-us/) · Research Intern (**青云人才计划**) · **Hunyuan** Multimodal LLM Group
- **Aug 2025 – Dec 2025:** [Meituan](https://www.meituan.com/) · Research Intern (**北斗人才计划**) · M17 **LongCat** Foundation Model Group
- **Apr 2025 – Aug 2025:** [ByteDance](https://www.bytedance.com/zh/) · Research Intern (**筋斗云人才计划**) · Multimodal LLM Content Understanding Group
- **Dec 2024 – Mar 2025:** [Microsoft Research Asia](https://www.microsoft.com/en-us/research/lab/microsoft-research-asia-zh-cn/) · Research Intern (Rising Star Award) · AI/ML Group
- **May 2024 – Aug 2024:** [Tencent](https://www.tencent.com/en-us/) · Research Intern · QQ Multimodal LLM Group
- **2022 – 2024:** [Beijing OneXOne Tech Co., Ltd.](https://baike.baidu.com/item/%E5%8C%97%E4%BA%AC%E4%B8%80%E5%B9%B3%E6%96%B9%E7%A7%91%E6%8A%80%E6%9C%89%E9%99%90%E5%85%AC%E5%8F%B8/65017368) · Chief Technology Officer (**CTO**) and **Co-founder**
{: .experience-list}

<h1 id="education">Education</h1>

<div class="education-item">
  <div class="education-logo"><img src="images/tsinghua.png" alt="Tsinghua University"></div>
  <div class="education-text"><strong>Sep 2026–2027:</strong> <strong>Ph.D.</strong>, Data Science and Information Technology, <a href="https://www.tsinghua.edu.cn/"><strong class="distinction">Tsinghua University (THU)</strong></a>, Beijing, China.</div>
</div>
<div class="education-item">
  <div class="education-logo"><img src="images/tsinghua.png" alt="Tsinghua University"></div>
  <div class="education-text"><strong>Sep 2023–Jun 2026:</strong> M.Sc. → Ph.D., Data Science and Information Technology, <a href="https://www.tsinghua.edu.cn/"><strong class="distinction">Tsinghua University (THU)</strong></a>, Beijing, China.</div>
</div>
<div class="education-item">
  <div class="education-logo"><img src="images/sysu.png" alt="Sun Yat-sen University"></div>
  <div class="education-text"><strong>Sep 2019–Jun 2023:</strong> B.Sc., Electronic Information Science and Technology, <a href="https://www.sysu.edu.cn/">Sun Yat-sen University</a>, Guangzhou, China · <strong>Rank 2/123</strong></div>
</div>

<h1 id="honors-and-awards">Honors and Awards</h1>

<div class="publication-tabs" role="tablist" aria-label="Honors and Awards categories">
  <button type="button" role="tab" id="tab-scholarships" aria-controls="panel-scholarships" aria-selected="true" tabindex="0">Scholarship Awards</button>
  <button type="button" role="tab" id="tab-competitions" aria-controls="panel-competitions" aria-selected="false" tabindex="-1">Academic Competitions</button>
  <button type="button" role="tab" id="tab-recognitions" aria-controls="panel-recognitions" aria-selected="false" tabindex="-1">Honor Recognitions</button>
</div>

<div id="panel-scholarships" class="publication-panel" role="tabpanel" aria-labelledby="tab-scholarships" tabindex="0" markdown="1">

- <strong class="distinction">Ph.D. National Scholarship (2026)</strong>
- **Undergraduate National Scholarship (2022)**
- Tsinghua University Scholarship (2025)
- Shanghai Institute of Organic Chemistry, CAS Scholarship (2020)
- Sun Yat-sen University Outstanding Undergraduate Scholarship (2020, 2021, 2022)
- Sun Yat-sen University Discipline Competition Scholarship

</div>

<div id="panel-competitions" class="publication-panel" role="tabpanel" aria-labelledby="tab-competitions" tabindex="0" markdown="1">

- **Outstanding Winner (<span class="distinction">1st globally</span>, Top 0.03%), 7th SW International College Mathematical Modeling Competition (2022)**
- **First Prize, National College Mathematical Modeling Competition (2020)**
- Second Prize, 12th National College Mathematics Competition (2020)
- Second Prize, Asia-Pacific Mathematical Modeling Competition (2021)
- Honorable Mention, American Mathematical Contest in Modeling (2021)
- Second Prize, National CYC Cup Mathematical Modeling Competition (2022)
- Third Prize, Programming Competition (2020)

</div>

<div id="panel-recognitions" class="publication-panel" role="tabpanel" aria-labelledby="tab-recognitions" tabindex="0" markdown="1">

- **Sun Yat-sen University Outstanding Graduate**
- **Sun Yat-sen University Outstanding Graduation Thesis (Rank 1)**
- Sun Yat-sen University Outstanding Role Model
- Sun Yat-sen University Outstanding League Member (2020, 2021)
- Suzhou Innovation and Entrepreneurship Leading Talent
- Microsoft Research Asia Rising Star Award (Top 10%)

</div>

<span class='anchor' id='professional-academic-activities'></span>
<span class="anchor" id="experience-and-service"></span>
<h1 id="programs-and-service">Programs and Service</h1>

<div class="publication-tabs" role="tablist" aria-label="Programs and Service categories">
  <button type="button" role="tab" id="tab-talent" aria-controls="panel-talent" aria-selected="true" tabindex="0">Talent Programs</button>
  <button type="button" role="tab" id="tab-degrees" aria-controls="panel-degrees" aria-selected="false" tabindex="-1">Research &amp; Degrees</button>
  <button type="button" role="tab" id="tab-services" aria-controls="panel-services" aria-selected="false" tabindex="-1">Services</button>
</div>

<div id="panel-talent" class="publication-panel" role="tabpanel" aria-labelledby="tab-talent" tabindex="0">
<ul class="talent-list">
  <li>Tencent Qingyun Top Talent Program <span lang="zh">腾讯青云人才计划</span></li>
  <li>ByteDance Seed Large Model Talent Program (Internship) <span lang="zh">Seed大模型人才计划（实习）</span></li>
  <li>Alibaba Star Talent Program <span lang="zh">阿里巴巴阿里星人才计划</span></li>
  <li>Huawei Top Minds <span lang="zh">华为Topminds天才少年</span></li>
  <li>ByteDance Jindouyun Top Talent Program (Internship) <span lang="zh">字节筋斗云人才计划（实习）</span></li>
  <li>JD.com Top Young Technical Genius (TGT) Program <span lang="zh">京东TGT人才计划</span></li>
  <li>ByteDance Frontier Talent Program (Singapore) <span lang="zh">字节跳动前沿人才计划（新加坡）</span></li>
  <li>Meituan Beidou Top Talent Program (Internship) <span lang="zh">美团北斗人才计划（实习）</span></li>
  <li>Xiaohongshu RedStar <span lang="zh">小红书 RedStar</span></li>
  <li>ModelBest “Ahead Four” Top Talent Program (Internship) <span lang="zh">面壁前进四人才计划（实习）</span></li>
  <li>Zhuoyu Navigator Talent Program <span lang="zh">卓驭领航者人才计划</span></li>
  <li>OPPO OStar <span lang="zh">OPPO OStar 人才计划</span></li>
</ul>
</div>

<div id="panel-degrees" class="publication-panel" role="tabpanel" aria-labelledby="tab-degrees" tabindex="0" markdown="1">

- Research Intern, [**Massachusetts Institute of Technology (MIT)**](https://www.mit.edu/), Remote.
- **Minor in Chemistry** (Rank 1), Sun Yat-sen University

</div>

<div id="panel-services" class="publication-panel" role="tabpanel" aria-labelledby="tab-services" tabindex="0" markdown="1">

<span class='anchor' id='services'></span>

- **Reviewer:** ICML, NeurIPS, ICLR, AAAI, CVPR, ECCV and other top-tier conferences/journals in computer vision and machine learning.
- **Teaching Assistant:** Computational Photography, Tsinghua University (Spring 2026); Digital Image and Video Processing, Tsinghua University (Fall 2026).

</div>

{% include publication-tabs.html %}

<h1 id="visitor-stats">Visitor Statistics</h1>

Tracking started in 2026-02.

{% include visitor-stats.html %}
