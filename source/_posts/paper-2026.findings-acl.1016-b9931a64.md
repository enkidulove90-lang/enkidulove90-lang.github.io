---

title: "Mitigating Hallucinations in VLMs: Enhancing Visual Attention via Head-Wise Perturbation"

date: "2027-01-02"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "视觉语言模型", "幻觉缓解", "注意力头扰动", "视觉引导训练", "多模态"]

slug: "paper-2026.findings-acl.1016-b9931a64"

description: "HWP：头级均匀噪声扰动+视觉引导损失，跨架构缓解VLM幻觉"

authors: "Zhenghua Wang；Yixin Wu；Feiran Zhang；Qi Qian；Changze Lv；Xuanjing Huang；Xiaoqing Zheng"

location_type: "Affiliation"

affil_city: ["Shanghai"]

corresponding_city: "Shanghai"

affiliation_name: "College of Computer Science and Artificial Intelligence, Fudan University"

---

本文发现VLM幻觉不仅源于视觉注意力不足，还源于注意力头激活失衡：幻觉样本视觉头激活弱、非视觉头激活强。作者提出HWP，在多头注意力输出上乘以均匀分布采样的头级缩放因子，并仅对原图与随机噪声图logit差异最大的视觉token计算损失，配合LoRA微调。在LLaVA-v1.5-7B/13B与Qwen2.5-VL-7B上，COCO-Caption、POPE、MME均取得一致提升。

> [论文](https://aclanthology.org/2026.findings-acl.1016/)

## 研究背景与问题

视觉语言模型把视觉编码器、跨模态投影器与大语言模型拼接，在视觉问答、具身交互与工具型智能体上表现突出，但其骨干仍是预训练语言模型，推理时常常过度依赖语言先验而忽视图像证据，输出与视觉事实不符的幻觉文本。现有缓解路线各有代价：数据层面依赖大量人工标注，模型层面依赖手工启发式或静态先验重分配注意力，输出层面的对比解码计算开销大且需精细调参。作者进一步观察到，幻觉不仅源于视觉注意力不足，还源于注意力头激活失衡：少数视觉头关注图像token，多数头权重接近零，而幻觉样本中视觉头激活被削弱、非视觉头被过度激活。这一机制性发现提示，让更多注意力头参与视觉处理可能比单纯增强视觉信号更根本，因此值得在训练阶段引入新的正则化手段。

## 方法：头级均匀噪声扰动加视觉token引导损失

输入为图像与文本指令，输出为模型生成的文本。HWP在Transformer每一层的多头注意力中，为每个注意力头采样一个来自均匀分布U(-a,a)的噪声标量，加1后作为该头输出的缩放系数，替代标准dropout的伯努利二值掩码，从而以连续有界噪声鼓励更多头参与视觉处理并保持梯度稳定。训练时，模型分别以原图和随机噪声图作为视觉输入，计算每个文本token的logit差异作为视觉敏感度，取敏感度最高的前β% token作为“视觉token”，仅在这些token上计算任务损失，并用LoRA微调以保留预训练通用能力。

### 注意力头激活失衡诊断

作者在POPE幻觉查询上可视化从问题标记到所有图像token的平均注意力分数，发现只有少数注意力头对图像token有显著权重，多数头接近零，模型处于“视觉忽视”状态。进一步按平均视觉注意力把注意力头分为top-k视觉头与最低的非视觉头，并用各头输出的L2范数作为激活强度代理，对比忠实样本与幻觉样本，发现幻觉样本在视觉头上激活更低、在非视觉头上激活更高，说明幻觉由激活向缺乏视觉根基的头偏移驱动。

### 头级连续均匀噪声扰动

标准dropout等价于从伯努利分布采样的乘性噪声，会突然将整个头输出置零，易造成训练不稳定。HWP把多头注意力输出改写为各头输出乘以头级缩放因子λ_h后拼接再经W^O投影，并令λ=1+a·ε、ε~U(-1,1)，其中a控制扰动强度。当a=1且ε取Rademacher分布时退化为标准dropout。作者选择有界均匀噪声而非高斯或二值噪声，是因为它既能提供足够方差正则化注意力，又避免极端激活离群值，使优化更平滑、梯度方差更低。

### 视觉引导的token选择损失

为让注意力头优先关注视觉证据而非语言捷径，作者构造与原图同尺寸的随机噪声图，每个像素独立从离散均匀分布U{0,...,255}采样，作为无信息视觉基线。对每个文本token计算原图与噪声图条件下的logit差δ_i，δ_i越大表示该token越依赖视觉信息。取δ_i的(1-β)分位数为阈值τ，选出δ_i>τ的token集合V作为视觉token，损失只在V上计算平均任务损失，从而把优化集中在真正受视觉内容影响的token上。

### LoRA微调保持通用能力

为避免视觉引导训练破坏预训练知识库、导致通用能力退化，HWP全程采用LoRA进行参数高效微调，而非全参数更新。实验统一使用LoRA秩r=256、缩放因子α=128，学习率2×10^-5，训练一个epoch，噪声强度a固定为0.10，视觉token选择阈值设为第50百分位。该设计使方法可在不同规模与架构的VLM上以较低算力复现，同时保留模型原有的多任务通用性。

![](/images/7a3b115f655f1954d927a232c4e0eee9.png)

给出HWP整体流程：每个注意力头采样U(-a,a)噪声标量加1后乘到头输出，并按原图与随机噪声图的logit差异选出视觉token计算损失。读者应关注噪声注入位置与视觉token选择两条主线如何配合。

## 实验：跨三种VLM架构与五类幻觉基准一致提升

### 数据集与 Benchmark

- COCO-Caption：MS COCO 2014验证集，用CHAIR_s与CHAIR_i评估生成式对象幻觉，英文图像描述

- POPE：每个采样设置3,000样本，含Random/Popular/Adversarial三种负采样，二分类对象存在性判断

- MME：粗粒度感知子集，含Existence/Count/Position/Color四任务，每子任务30图×2问答共60对

- MMMU与MMMU-Pro：多学科开放与多选问答，报告微平均准确率，用于评估通用能力

- 训练数据：Visual Genome衍生的21.5k样本视觉语言指令微调数据集

### 实验方法

主实验在LLaVA-v1.5-7B、LLaVA-v1.5-13B与Qwen2.5-VL-7B-Instruct三个基座上进行，统一用LoRA（r=256，α=128）、学习率2×10^-5、单epoch在21.5k VG指令数据上训练，噪声强度a=0.10，视觉token阈值取第50百分位，生成用beam search（beam width=5，最大长度256）。对比基线包括Vanilla、Vanilla SFT（同数据同LoRA但不加噪声与视觉损失）、VCD（扩散噪声步900、对比强度1.0、β=0.1）与SPIN（按论文推荐的任务与模型特定层范围、α与γ配置）。消融覆盖噪声强度、token选择比例、解码策略（Greedy/Random）与不同基座规模，提示词模板见附录B。

### 实验指标与参数设置

**评测指标**：CHAIR_s：含至少一个幻觉物体的句子占比，越低越好；CHAIR_i：生成物体中被判定为幻觉的比例，越低越好；POPE Acc与F1：对象存在性二分类的准确率与F1，越高越好；MME Score：各子任务Acc与Acc+之和，越高越好；MMMU micro-averaged accuracy：按类别样本数加权的微平均准确率

**参数设置**：LoRA秩r=256，缩放因子α=128；学习率2×10^-5；训练1个epoch；噪声强度a=0.10；视觉token选择阈值第50百分位；beam search宽度5；最大生成长度256；VCD噪声步900、对比强度1.0、β=0.1；SPIN按任务与模型设定层范围、α与γ。

### 实验结果与分析

在COCO-Caption上，HWP在LLaVA-v1.5-7B把CHAIR_s从最强基线SPIN的26.8降到20.0、CHAIR_i从7.2降到5.3，平均从17.0降到12.7；在13B上CHAIR_s从29.4降到18.2、平均从18.9降到12.2；Qwen2.5-VL-7B上平均从18.9降到16.2，说明生成式幻觉显著减少。POPE上HWP在三种采样设置下均取得最高Acc与F1，例如13B在Adversarial/Popular/Random上Acc为83.7/87.3/90.4，高于SPIN的83.2/86.8/89.7；7B在Adversarial上Acc 83.7、F1 83.1。MME上13B的Count从146.7升至155.0、Position从110.0升至125.0、Color从145.0升至175.0，7B的Color从155.0升至165.0。图1总结POPE三设置下准确率与F1平均提升2.1与1.6点。提升原因在于噪声扰动让更多注意力头参与视觉处理，视觉token损失把优化集中在真正依赖图像的token上，从而削弱语言先验主导的幻觉。

表3在LLaVA-v1.5-13B上比较Greedy与Random两种解码策略：Greedy下HWP把Count从125.0提到153.3、Position从95.0提到120.0、Color从160.0提到175.0；Random下Count从108.0提到125.0、Position从90.0提到101.7、Color从140.0提到156.7，说明增益并非来自解码策略，而是训练阶段机制本身。

![](/images/cd8fde1765b3fdeee1e4e588c547d0d8.png)

![](/images/bae3fffe57da7c3e12f3ebfd797b9221.png)

## 论文总结：从头级噪声扰动看幻觉治理

与其只做对比解码或手工抑制非视觉头，不如在训练时用连续乘性噪声让更多注意力头参与视觉处理，并把损失集中在视觉敏感token上，成本低且跨架构稳定。

## References

Jing Bi, Junjia Guo, Yunlong Tang, Lianggong Bruce Wen, Zhang Liu, Bingjie Wang, and Chenliang Xu. 2025. **Unveiling visual perception in language models: An attention head analysis approach**. In Proceedings of the Computer Vision and Pattern Recognition Conference, pages 4135–4144.

Cong Chen, Mingyu Liu, Chenchen Jing, Yizhou Zhou, Fengyun Rao, Hao Chen, Bo Zhang, and Chunhua Shen. 2025a. **[Perturbollava: Reducing multimodal hallucinations with perturbative visual train ing](https://arxiv.org/abs/2503.06486)**. arXiv preprint arXiv:2503.06486.

Kaiyuan Chen, Shuangyu Xie, Zehan Ma, Pannag R Sanketi, and Ken Goldberg. 2025b. **[Robo2vlm: Visual question answering from large-scale in-thewild robot manipulation datasets](https://arxiv.org/abs/2505.15517)**. arXiv preprint arXiv:2505.15517.

Jingyuan Deng, and Yujiu Yang. 2025. **[Maskcd: Mitigat ing lvlm hallucinations by image head masked contrastive decoding](https://arxiv.org/abs/2510.02790)**. arXiv preprint arXiv:2510.02790.

Chaoyou Fu, Peixian Chen, Yunhang Shen, Yulei Qin, Mengdan Zhang, Xu Lin, Jinrui Yang, Xiawu Zheng, Ke Li, Xing Sun, and 1 others. 2023. **[Mme: A comprehensive evaluation benchmark for multimodal large language models](https://arxiv.org/abs/2306.13394)**. arXiv preprint arXiv:2306.13394.

Aarti Ghatkesar, Uddeshya Upadhyay, and Ganesh Venkatesh. 2025. **[Looking beyond language priors: Enhancing visual comprehension and attention in multimodal models](https://arxiv.org/abs/2505.05626)**. arXiv preprint arXiv:2505.05626.

**Edward J Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang,**.

Weizhu Chen, and 1 others. 2022. **Lora: Low-rank adaptation of large language models. ICLR, 1(2):3**.

Seil Kang, Jinyeong Kim, Junhyeok Kim, and Seong Jae Hwang. 2025. **[See what you are told: Visual attention sink in large multimodal models](https://arxiv.org/abs/2503.03321)**. arXiv preprint arXiv:2503.03321.

Jinyeong Kim, Seil Kang, Jiwoo Park, Junhyeok Kim, and Seong Jae Hwang. 2025. **[Interpreting attention heads for image-to-text information flow in large vision-language models](https://arxiv.org/abs/2509.17588)**. arXiv preprint arXiv:2509.17588.

Goro Kobayashi, Tatsuki Kuribayashi, Sho Yokoi, and Kentaro Inui. 2020. **Attention is not only a weight: Analyzing transformers with vector norms**. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 7057–7075.

Ranjay Krishna, Yuke Zhu, Oliver Groth, Justin Johnson, Kenji Hata, Joshua Kravitz, Stephanie Chen, Yannis Kalantidis, Li-Jia Li, David A Shamma, and 1 others. 2017. **Visual genome: Connecting language and vision using crowdsourced dense image annotations. International journal of computer vision, 123(1):32–73**.

Yi-Lun Lee, Yi-Hsuan Tsai, and Wei-Chen Chiu. 2024. **[Delve into visual contrastive decoding for hallucination mitigation of large vision-language models](https://arxiv.org/abs/2412.06775)**. arXiv preprint arXiv:2412.06775.

Sicong Leng, Hang Zhang, Guanzheng Chen, Xin Li, Shijian Lu, Chunyan Miao, and Lidong Bing. 2024. **Mitigating object hallucinations in large visionlanguage models through visual contrastive decod ing**. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 13872–13882.

Yifan Li, Yifan Du, Kun Zhou, Jinpeng Wang, Wayne Xin Zhao, and Ji-Rong Wen. 2023. **[Evaluating object hallucination in large vision-language models](https://arxiv.org/abs/2305.10355)**. arXiv preprint arXiv:2305.10355.

Yinan Li, and Fang Liu. 2016. **[Whiteout: Gaussian adaptive noise regularization in deep neural networks](https://arxiv.org/abs/1612.01490)**. arXiv preprint arXiv:1612.01490.

Xiaoyu Liang, Jiayuan Yu, Lianrui Mu, Jiedong Zhuang, Jiaqi Hu, Yuchen Yang, Jiangnan Ye, Lu Lu, Jian Chen, and Haoji Hu. 2024. **Mitigating hallucination in visual-language models via re-balancing contrastive decoding**. In Chinese Conference on Pattern Recognition and Computer Vision (PRCV), pages 482–496. Springer.

Min Lin, Xiwen Liang, Bingqian Lin, Liu Jingzhi, Zijian Jiao, Kehan Li, Yuhan Ma, Yuecheng Liu, Shen Zhao, Yuzheng Zhuang, and 1 others. 2025. **[Echovla: Robotic vision-language-action model with synergistic declarative memory for mobile manipulation](https://arxiv.org/abs/2511.18112)**. arXiv preprint arXiv:2511.18112.

Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C Lawrence Zitnick. 2014. **Microsoft coco: Common objects in context**. In European conference on computer vision, pages 740–755. Springer.

Haotian Liu, Chunyuan Li, Qingyang Wu, and Yong Jae Lee. 2023. **Visual instruction tuning**. Advances in neural information processing systems, 36:34892– 34916.

Yang Liu, Xinshuai Song, Kaixuan Jiang, Weixing Chen, Jingzhou Luo, Guanbin Li, and Liang Lin. 2024. **[Meia: Multimodal embodied perception and interaction in unknown environments](https://arxiv.org/abs/2402.00290)**. arXiv preprint arXiv:2402.00290.

Eric Nalisnick, Anima Anandkumar, and Padhraic Smyth. 2015. **[A scale mixture perspective of multiplicative noise in neural networks](https://arxiv.org/abs/1506.03208)**. arXiv preprint arXiv:1506.03208.

Anna Rohrbach, Lisa Anne Hendricks, Kaylee Burns, Trevor Darrell, and Kate Saenko. 2018. **Object hallucination in image captioning**. In Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing, pages 4035–4045.

Pritam Sarkar, Sayna Ebrahimi, Ali Etemad, Ahmad Beirami, Sercan Ö Arık, and Tomas Pfister. 2024. **[Mitigating object hallucination in mllms via dataaugmented phrase-level alignment](https://arxiv.org/abs/2405.18654)**. arXiv preprint arXiv:2405.18654.

Sreetama Sarkar, Yue Che, Alex Gavin, Peter Anthony Beerel, and Souvik Kundu. 2025. **Mitigating hallucinations in vision-language models through image guided head suppression**. In Proceedings ofthe 2025 Conference on Empirical Methods in Natural Language Processing, pages 12492–12511.

Xu Shen, Xinmei Tian, Tongliang Liu, Fang Xu, and Dacheng Tao. 2017. **Continuous dropout**. IEEE transactions on neural networks and learning systems, 29(9):3926–3937.

Nitish Srivastava, Geoffrey Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov. 2014. **Dropout: a simple way to prevent neural networks from overfitting. The journal of machine learning research, 15(1):1929–1958**.

Feilong Tang, Chengzhi Liu, Zhongxing Xu, Ming Hu, Zile Huang, Haochen Xue, Ziyang Chen, Zelin Peng, Zhiwei Yang, Sijin Zhou, and 1 others. 2025. **Seeing far and clearly: Mitigating hallucinations in mllms with attention causal decoding**. In Proceedings of the Computer Vision and Pattern Recognition Conference, pages 26147–26159.

Gemma Team, Aishwarya Kamath, Johan Ferret, Shreya Pathak, Nino Vieillard, Ramona Merhej, Sarah Perrin, Tatiana Matejovicova, Alexandre Ramé, Morgane Rivière, and 1 others. 2025. **[Gemma 3 technical report](https://arxiv.org/abs/2503.19786)**. arXiv preprint arXiv:2503.19786.

Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Łukasz Kaiser, and Illia Polosukhin. 2017. **Attention is all you need**. Advances in neural information processing systems, 30.

Jiahui Wang, Zuyan Liu, Yongming Rao, and Jiwen Lu. 2025. **[Sparsemm: Head sparsity emerges from visual concept responses in mllms](https://arxiv.org/abs/2506.05344)**. arXiv preprint arXiv:2506.05344.

Peng Wang, Shuai Bai, Sinan Tan, Shijie Wang, Zhihao Fan, Jinze Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, and 1 others. 2024. **[Qwen2- vl: Enhancing vision-language model’s perception of the world at any resolution](https://arxiv.org/abs/2409.12191)**. arXiv preprint arXiv:2409.12191.

Haoran Wei, Yaofeng Sun, and Yukun Li. 2025. **[Deepseek-ocr: Contexts optical compression](https://arxiv.org/abs/2510.18234)**. arXiv preprint arXiv:2510.18234.

Sangmin Woo, Donguk Kim, Jaehyuk Jang, Yubin Choi, and Changick Kim. 2025. **Don’t miss the forest for the trees: Attentional vision calibration for large vision language models**. In Findings ofthe Association for Computational Linguistics: ACL 2025, pages 1927–1951.

Jingkang Yang, Yuhao Dong, Shuai Liu, Bo Li, Ziyue Wang, Haoran Tan, Chencheng Jiang, Jiamu Kang, Yuanhan Zhang, Kaiyang Zhou, and 1 others. 2024a. **Octopus: Embodied vision-language programmer from environmental feedback**. In European conference on computer vision, pages 20–38. Springer.

Yi Yang, Jiaxuan Sun, Siqi Kou, Yihan Wang, and Zhijie Deng. 2025. **[Lohovla: A unified vision-languageaction model for long-horizon embodied tasks](https://arxiv.org/abs/2506.00411)**. arXiv preprint arXiv:2506.00411.

Yijun Yang, Tianyi Zhou, Kanxue Li, Dapeng Tao, Lusong Li, Li Shen, Xiaodong He, Jing Jiang, and Yuhui Shi. 2024b. **Embodied multi-modal agent trained by an llm from a parallel textworld**. In Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, pages 26275–26285.

Xiang Yue, Yuansheng Ni, Kai Zhang, Tianyu Zheng, Ruoqi Liu, Ge Zhang, Samuel Stevens, Dongfu Jiang, Weiming Ren, Yuxuan Sun, and 1 others. 2024. **Mmmu: A massive multi-discipline multimodal understanding and reasoning benchmark for expert agi**. In Proceedings ofthe IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 9556– 9567.

**## A Benchmark Details**.

**COCO-Caption CHAIR (Rohrbach et al., 2018) evaluates hallucination at both the instance and sentence levels. The instance-level metric, CHAIR , measures the fraction of object mentions generated by the model that do not appear in the ground-truth annotations:**.

**$$ \operatorname{CHAIR} _ {i} = \frac {\left| \{\text { hallucinated   objects } \} \right|}{\left| \{\text { all   objects   mentioned } \} \right|}.\tag{11} $$**.

**In contrast, the sentence-level metric, $\mathrm { C H A I R } _ { s } .$ measures the proportion of sentences that contain at least one hallucinated object:**.

**$$ \mathrm{CHAIR} _ {s} = \frac {\left| \{\text {sentences with hallucinated objects} \} \right|}{\left| \{\text {all sentences} \} \right|}\tag{12} $$**.

**Together, CHAIR<sub>i</sub> and CHAIR<sub>s</sub> provide complementary perspectives on hallucination behavior, capturing both the overall frequency of hallucinated object mentions and their distribution across sentences**.

**POPE The POPE dataset (Li et al., 2023) is designed to evaluate object hallucination in visionlanguage models under controlled negative sampling. It provides three distinct configurations, which progressively increase in difficulty:**.

**• Random: Negative objects are sampled uniformly from categories that are not present in the image. This setting provides a relatively easy baseline, as the sampled objects are generally unrelated to the visual content**.

**• Popular: Negative objects are selected from high-frequency categories in the dataset that are absent from the image. This setting challenges the model’s reliance on language priors, as it may be biased toward predicting common objects even when they are not visually present**.

**• Adversarial: Negative objects are chosen to be semantically related to objects present in the image but are themselves absent. This setting presents the hardest challenge, testing the model’s ability to avoid hallucinating contextually plausible but visually unsupported objects**.

**For each setting, the POPE test set contains 3, 000 samples. We report both accuracy and F1 score**.

**MME The coarse-grained recognition subset of the MME benchmark (Fu et al., 2023) evaluates VLMs on their ability to understand general objectlevel properties within an image. This subset consists of four perception-oriented tasks:**.

**• Existence: Determine whether a particular object is present in the image**.

**• Position: Assess the model’s understanding of spatial relationships by identifying the location of an object within the image, such as top-left, center, or relative to other objects**.

**• Color: Evaluate the model’s recognition of object attributes by predicting the color of a specified object**.

**• Count: Measure the model’s ability to enumerate instances of a specific object category within an image**.

**Images are sampled from COCO (Lin et al., 2014), but the instruction-answer pairs are manually constructed. Even if the model has encountered these COCO images during pretraining, these specific instruction-answer pairs are not included in its training set. For each subtask (existence, count, color, position), 30 images are selected, and for each image, two instruction-answer pairs are provided, resulting in 60 pairs per subtask. This design ensures that models must understand the instructions and reason over visual content to infer correct answers, rather than relying on memorization**.

**## B Prompt Templates**.


