---
layout: about
title: 主页
permalink: /zh/
lang: zh
subtitle:  自动驾驶专家 | AI 研究员

profile:
  align: right
  image: portrait.jpeg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Email: chenyuanpengcyp@gmail.com</p>
    <p>微信: chenyuanpeng24</p>
    <p>上海，中国</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---


## 🔭 关于我

我是**陈远鹏**，资深算法专家与团队负责人，长期从事自动驾驶感知与决策系统的研发和量产部署。我关注车辆如何在有限的算力下实时理解周围环境，判断何时该减速、让行或继续前进。

我主导了 [FastBEV++](https://github.com/ymlab/advanced-fastbev)（IROS 2026）的研发与开源，让鸟瞰图（BEV）感知模型在低功耗车规芯片上实时运行。我还带领团队构建了 [SADrive](https://arxiv.org/abs/2611.35809) 数据集。我们用真实驾驶片段评估模型能否随路况变化调整动作，以及在不同环境中遇到相似路况时能否作出一致的反应。

在视频生成方面，我和合作者通过 [EasyVFX](https://github.com/mayuelala/EasyVFX)（SIGGRAPH 2026）探索如何降低视频特效生成的计算成本。在 [GuideStar](https://arxiv.org/html/2612.46257)（AAAI 2027）中，我们让同一个自回归视频模型能够根据深度图、草图等不同输入控制画面布局。

### 研究愿景

一段行车视频只记录了一种可能。驶近人行横道时，如果车辆早一秒减速，等待过街的行人会不会更早迈出第一步？行人的反应又会怎样影响车辆接下来的动作？

我希望把真实驾驶数据与可控视频生成结合起来，构建能模拟这种双向互动的世界模型。借助闭环仿真，我想检验视觉-语言-动作（VLA）模型能否预判自身动作的后果，并根据其他交通参与者的反应及时调整决策。我的长期目标是让这些模型在量产车的算力和时延限制下安全运行。

### 重点经历

- **可控视频生成**　我们的论文 [GuideStar](https://arxiv.org/html/2612.46257) 已被 **AAAI 2027** 录用。GuideStar 在自回归视频生成的每个阶段，将深度图、草图等引导信号与当前的时间片段和空间分辨率对齐。
- **真实驾驶数据集**　作为 [SADrive](https://arxiv.org/abs/2611.35809) 项目负责人，我带领团队从 237 小时的实车行驶数据中选取了 2,942 个片段，用于评估模型能否根据路况变化调整驾驶动作。
- **面向量产的 BEV 感知架构**：主导并开源 [FastBEV++](https://github.com/ymlab/advanced-fastbev)，该工作被 IROS 2026 录用，在低功耗车规级 SoC 上实现实时推理，并支持无自定义算子的跨平台部署。
- **系统级工程落地**：从零到一推进统一感知系统的方案设计、模型优化、部署适配与量产验证。
- **视觉语言驾驶智能**：带领团队获得 PRCV 2024 DriveLM 挑战赛一等奖，将多模态大模型用于驾驶场景理解与决策推理。
- **边缘端 VLM 高效推理**：开源 [EdgeFM](https://github.com/windog-labs/edge-fm-x)，面向视觉语言模型的边缘端大模型高效推理引擎。
- **资源高效的视觉生成**：研发并开源 [EasyVFX](https://github.com/mayuelala/EasyVFX)，通过频域驱动解耦实现资源高效的 VFX 生成，该工作已被 SIGGRAPH 2026 录用。
- **硬件感知优化**：通过量化感知训练、模型压缩和部署友好的网络设计，提升车端推理效率。

## 🌟 研究兴趣

- **自动驾驶**：VLA 模型、端到端自动驾驶系统、BEV 感知、多模态场景理解
- **世界模型与仿真**：动态场景建模、生成式仿真、高效视觉生成、闭环评测、大规模强化学习
- **可部署 AI**：边缘端多模态大模型推理优化、模型压缩、量化部署、面向硬件的算法设计

## 📚 学术成果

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
   开源项目：[github.com/ymlab/advanced-fastbev](https://github.com/ymlab/advanced-fastbev)
5. **EdgeFM: Efficient Edge Inference for Vision-Language Models**
   开源项目：[github.com/windog-labs/edge-fm-x](https://github.com/windog-labs/edge-fm-x)
6. **EasyVFX: Frequency-Driven Decoupling for Resource-Efficient VFX Generation** (SIGGRAPH 2026)
   开源项目：[github.com/mayuelala/EasyVFX](https://github.com/mayuelala/EasyVFX)
7. **Precise Drive with VLM: First Prize Solution for PRCV 2024 DriveLM Challenge**
   B. Huang, S. Wang, Y. Chen, Y. Wu, H. Song, Z. Ding, et al.
8. **RTN: Reparameterized Ternary Network** (AAAI 2020)
   Y. Li, X. Dong, S. Q. Zhang, H. Bai, Y. Chen, W. Wang
