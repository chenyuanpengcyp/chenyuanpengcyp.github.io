---
layout: about
title: Yuanpeng Chen 
permalink: /
lang: en
keywords:
  - Yuanpeng Chen
  - Vision-Language-Action
  - Autonomous Driving

profile:
  align: right
  image: portrait.jpeg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Email: chenyuanpengcyp@gmail.com</p>
    <p>WeChat: chenyuanpeng24</p>
    <p>Shanghai, China</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

## 🔭 About Me

I’m **Yuanpeng Chen**, a senior algorithm expert and team lead. I develop and deploy perception and decision-making systems for production vehicles. I study how a vehicle can use its limited onboard computing power to interpret its surroundings in real time and decide when to slow down, yield, or proceed.

I led the development and open-source release of [FastBEV++](https://github.com/ymlab/advanced-fastbev) (IROS 2026), a bird’s-eye view (BEV) perception model that runs in real time on low-power automotive chips. I also led the team that built [SADrive](https://arxiv.org/abs/2611.35809), a dataset of real driving clips. We use it to test whether models adapt their actions as road conditions change and respond consistently to similar conditions across different environments.

My collaborators and I also study how to make video generation more efficient and controllable. In [EasyVFX](https://github.com/mayuelala/EasyVFX) (SIGGRAPH 2026), we explored how to reduce the cost of generating visual effects. In [GuideStar](https://arxiv.org/html/2612.46257) (AAAI 2027), we showed how depth maps, sketches, and other spatial cues can guide a single autoregressive video model.

### Research Vision

A driving video shows just one way an encounter unfolded. If a car had slowed down a second earlier at a crosswalk, would a waiting pedestrian have stepped off the curb sooner? How would that have affected the car’s next move?

I want to combine real driving data with controllable video generation to build world models that capture these two-way interactions. In closed-loop simulation, I’d use them to test whether vision-language-action (VLA) models can anticipate the consequences of their actions and adapt as other road users respond. My goal is for these systems to make safe decisions in real time on production vehicle hardware.

### Key Highlights

- **Controllable video generation** — Our paper [GuideStar](https://arxiv.org/html/2612.46257) was accepted to **AAAI 2027**. GuideStar aligns spatial cues such as depth maps and sketches with the time segment and resolution of each stage of autoregressive video generation.
- **Real-world driving data** — I led the [SADrive](https://arxiv.org/abs/2611.35809) project. We selected 2,942 clips from 237 hours of real-world driving to test how models respond to changing road conditions.
- **Production-oriented BEV perception**: Architected and open-sourced [FastBEV++](https://github.com/ymlab/advanced-fastbev), a deployable BEV perception framework accepted to IROS 2026 that reaches real-time performance on low-power automotive SoCs and supports a "OneModel" cross-platform deployment strategy without custom operators.
- **System-level engineering**: Led unified perception systems from early-stage research to production validation, covering model design, optimization, and deployment.
- **Vision-language driving intelligence**: Led the team that won First Prize in the PRCV 2024 DriveLM Challenge, applying InternVL-6B, LoRA, and RLHF techniques to driving-scene understanding and decision reasoning.
- **Efficient edge inference for VLMs**: Open-sourced [EdgeFM](https://github.com/windog-labs/edge-fm-x), an efficient edge inference engine for vision-language models.
- **Resource-efficient visual generation**: Developed and open-sourced [EasyVFX](https://github.com/mayuelala/EasyVFX), a frequency-driven decoupling method for resource-efficient VFX generation, accepted to SIGGRAPH 2026.
- **Hardware-aware optimization**: Improved inference efficiency on automotive platforms through quantization-aware training, model compression, and deployment-oriented network design.


## 🌟 Research Interests

- **Autonomous Driving**: VLA models, end-to-end driving systems, BEV perception, and multi-modal scene understanding
- **World Models & Simulation**: Dynamic scene modeling, generative simulation, efficient visual generation, closed-loop evaluation, and scalable reinforcement learning
- **Deployable AI**: Edge inference for large multi-modal models, model compression, quantization, and hardware-aware algorithm design


## 📚 Academic Achievements

1. **[GuideStar: Architecture-Native Spatial Guidance for Space-Time Autoregression Video Generation](https://arxiv.org/html/2612.46257)** (AAAI 2027)<br>
   S. Mo, Y. Chen, J. Tang, Y. Ma.<br>
   [arXiv:2612.46257](https://arxiv.org/abs/2612.46257)
2. **[Changing Environments, Grounded Decisions: SADrive, A Real-World Driving Dataset for Scene-Action Association Learning](https://arxiv.org/abs/2611.35809)** (arXiv 2026)<br>
   P. Chen, Y. Chen, H. Song, S. Mo, S. Zhang, T. Zhao, X. An, Z. Ling, Y. Wang.<br>
   [arXiv:2611.35809](https://arxiv.org/abs/2611.35809)
3. **[Rethinking Text-Based Image Retrieval in Specific Domain](https://arxiv.org/abs/2608.10524)** (arXiv 2026)<br>
   J. Tan, S. Yang, Y. Chen, J. Wang, N. Ye, C. Xing, L. Jia.<br>
   [arXiv:2608.10524](https://arxiv.org/abs/2608.10524)
4. **FastBEV++: Fast by Algorithm, Deployable by Design** (IROS 2026)
   Y. Chen, H. Song, W. Tao, S. Mo, S. Zhang, X. Hua, T. Zhao. arXiv:2512.08237
   Open-source project: [github.com/ymlab/advanced-fastbev](https://github.com/ymlab/advanced-fastbev)
5. **EdgeFM: Efficient Edge Inference for Vision-Language Models**
   Open-source project: [github.com/windog-labs/edge-fm-x](https://github.com/windog-labs/edge-fm-x)
6. **EasyVFX: Frequency-Driven Decoupling for Resource-Efficient VFX Generation** (SIGGRAPH 2026)
   Open-source project: [github.com/mayuelala/EasyVFX](https://github.com/mayuelala/EasyVFX)
7. **Precise Drive with VLM: First Prize Solution for PRCV 2024 DriveLM Challenge**
   B. Huang, S. Wang, Y. Chen, Y. Wu, H. Song, Z. Ding, et al.
8. **RTN: Reparameterized Ternary Network** (AAAI 2020)
   Y. Li, X. Dong, S. Q. Zhang, H. Bai, Y. Chen, W. Wang
