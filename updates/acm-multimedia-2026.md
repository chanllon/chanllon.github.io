---
layout: page
title: "团队水下图像增强研究成果发表于国际顶级会议ACM Multimedia 2026（CCF A类）"
permalink: /updates/acm-multimedia-2026/
---

发布日期：2026-12-15

<style>
.scholat-article { font-family: "Microsoft YaHei", sans-serif; font-size: 16px; line-height: 1.8; overflow-wrap: anywhere; }
.scholat-article p { margin: 0 0 0.8em; text-align: justify; }
.scholat-article .update-image-group { text-align: center; text-indent: 0; margin: 1.1em 0 1.4em; }
.scholat-article img { max-width: 100%; height: auto; }
</style>

<div class="scholat-article">
<p style="text-indent: 2em">团队在高效水下图像增强方向取得研究进展，论文《Unlocking Binarized Underwater Image Enhancement with Calibration and Compensation》发表于第34届 ACM 国际多媒体会议（ACM Multimedia 2026）。ACM Multimedia 是多媒体领域的国际顶级学术会议，被中国计算机学会（CCF）列为A类国际学术会议，涵盖图像与视频处理、多模态学习、媒体理解等研究方向。本届会议于2026年11月10日至14日在巴西里约热内卢举行。</p>
<p class="update-image-group"><img alt="ACM Multimedia 2026 会议标识" src="{{ "/assets/img/updates/acm-multimedia-2026/image-01.png" | relative_url }}" width="552" /></p>
<p><strong>论文题目：</strong>Unlocking Binarized Underwater Image Enhancement with Calibration and Compensation</p>
<p><strong>中文译名：</strong>通过校准与补偿实现高效二值化水下图像增强</p>
<p><strong>论文概述：</strong>水下图像受光吸收与散射影响，普遍存在色彩失真、对比度不足和细节模糊等问题。现有深度学习方法虽然能够改善图像质量，但较高的计算与存储开销限制了其在资源受限设备上的应用。二值神经网络通过将权重和激活量化为1比特，为降低计算成本提供了途径，但直接应用于水下图像增强时，容易因特征分布偏移和量化信息损失而导致增强质量下降。</p>
<p style="text-indent: 2em">针对上述问题，团队提出二值化水下图像增强网络 BU-Net，构建“先校准、后补偿”的特征处理机制：在量化前，通过自适应分布偏移模块（ADS）动态调整特征分布，缓解水下偏色引起的量化失衡；在量化后，通过统计补偿模块（SCM），利用量化前特征的均值与标准差信息补偿幅值损失，改善色彩、对比度与纹理恢复。同时，设计适配二值网络的采样策略（BFS），结合像素重排与二值卷积，降低上下采样环节的计算开销。</p>
<p style="text-indent: 2em">研究在 UIEB、LSUI、EUVP 和 U45 四个公开数据集上开展验证。实验结果表明，BU-Net 在增强质量与计算效率之间取得了良好平衡。其中，轻量版本 BU-Net-L 在 UIEB 数据集上的综合评分达到83.33，较二值化对比方法 BBCU 提高8.20分；对于256×256输入图像，按论文统一折算口径计算，其计算量为1.84G FLOPs，与所比较的二值化方法基本相当。性能版本 BU-Net-P 在三个配对基准上的综合评分均超过论文中参与比较的全精度方法。该研究为资源受限场景下的高质量水下图像增强提供了新的技术路径。</p>
</div>

[返回 Updates]({{ "/updates/" | relative_url }})
