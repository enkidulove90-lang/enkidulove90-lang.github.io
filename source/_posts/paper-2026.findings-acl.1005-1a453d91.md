---

title: "G-LoRA: Global-Local Decoupled Low-Rank Adaptation"

date: "2026-12-30"

year: "2026"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "LoRA", "参数高效微调", "低秩适配", "秩分配", "大语言模型"]

slug: "paper-2026.findings-acl.1005-1a453d91"

description: "G-LoRA：全局-局部解耦的低秩适配，实现更新矩阵内部的异构秩分配"

authors: "Jiahao Xiong；Yihong Huang；Yihe Liu；Xianming Hu；Hongbo Zhao；Kai Zhang"

location_type: "Affiliation"

affil_city: ["Shanghai"]

corresponding_city: "Shanghai"

affiliation_name: "School of Computer Science and Technology, East China Normal University"

---

G-LoRA将每个权重更新矩阵分解为覆盖全矩阵的低秩全局适配器与聚焦高重要性子块的高秩局部适配器，用一阶泰勒近似的梯度-权重乘积动态重排行列并逐阶段收缩局部区域。理论分析给出其有效秩上下界，实验在常识推理、数学推理与代码生成上平均准确率最高提升2.7%绝对点。

> [论文](https://aclanthology.org/2026.findings-acl.1005/)

## 研究背景与问题

大语言模型落地需要针对下游任务微调，但全参微调算力开销巨大，参数高效微调成为主流替代方案，其中LoRA以低秩分解近似权重更新矩阵而广受采用。近期工作开始关注参数预算的差异化分配：AdaLoRA等自适应方法认识到不同更新矩阵贡献不等，因而为各矩阵分配不同秩；稀疏微调方法则只更新重要权重子集。然而前者只在矩阵之间做粗粒度分配，无法刻画单个更新矩阵内部参数重要性的异质性；后者虽能捕捉矩阵内差异，却依赖额外预热阶段获取梯度重要性估计，峰值显存接近全参微调。因此，如何在避免额外计算开销的前提下，在单个更新矩阵内部实现差异化秩预算分配，成为值得研究的问题。

## 方法：全局-局部解耦的矩阵内异构秩分配

G-LoRA把每个权重更新矩阵拆成两部分：全局适配器G-Adapter以较低秩覆盖整个矩阵，捕捉整体参数交互；局部适配器L-Adapter聚焦由重要性重排聚拢的高重要性子块，并分配更高秩。训练中先用一阶泰勒近似的梯度-权重乘积估计参数重要性，据此对行列排序，使关键参数集中到左上角子块，随后逐阶段将局部区域缩小为原来的四分之一并同步提高局部秩，被替换的更新合并回冻结残差矩阵。最终输出为冻结残差权重、全局低秩更新与局部低秩更新之和。

### 全局适配器与尾部奇异值初始化

G-Adapter采用标准低秩形式ΔW_global=G_A G_B，秩为(1-α)r，作用于整个权重矩阵。为避免干扰预训练权重W_0的主导谱成分，先对W_0做SVD，用尾部（低能量）奇异分量初始化G_A与G_B，并从W_0中减去该部分得到冻结残差矩阵W_res。这样既保留了全局更新能力，又显式区分高能量与低能量知识方向，降低初始化对预训练表示的破坏。

### 一阶泰勒重要性估计与行列重排

局部适配器需要定位关键子块，论文用一阶泰勒展开近似参数重要性：将参数置零视为扰动δW=-W，损失变化近似为梯度与权重的乘积，重要性定义为|∇_W L·W|，同时反映损失敏感度与权重幅度。由于无法直接获取完整更新矩阵的梯度，实际对低秩因子L_A、L_B与其梯度的逐元素乘积取行/列ℓ2范数作为重要性指标，并据此argsort得到下一阶段的行列置换索引，把高重要性参数聚拢到左上角子块。

### 局部适配器逐阶段收缩与SVD重初始化

L-Adapter初始覆盖整个权重矩阵，之后每阶段把可训练区域缩小为原来的四分之一，同时把局部秩提高为2^i αr。每阶段先将当前局部更新按逆置换合并回冻结残差矩阵，再按新置换重排，使关键子块集中于左上角；随后对该子矩阵做SVD，用前r_l个高能量奇异分量初始化下一阶段的L_A与L_B，并把剩余部分并入冻结残差。当更新所选区域所需参数达到或超过该区域全参微调所需时，局部适配器转为全参微调并停止收缩。为降低重复SVD开销，还提供随机化SVD变体。

### 有效秩上下界理论分析

论文给出命题：若全局更新矩阵G秩为r，局部更新矩阵L为m/4×n/4且秩为4r（要求m,n≥16r），将L零填充到与G同维后相加，所得ΔW=G+L_new的秩满足3r≤rank(ΔW)≤5r。这说明在相同参数预算下，全局-局部解耦结构可获得高于标准LoRA的有效秩；当局部区域仅覆盖矩阵的十六分之一时，有效秩约为标准LoRA的1.5至2.5倍，且局部区域越小增益越明显。

![](/images/66d3313f7b138a756d1f53d6c233cc8a.png)

该图展示G-LoRA的整体结构：G-Adapter在权重空间上提供全局更新，L-Adapter聚焦局部关键区域并为其分配更高秩。读者应关注两个适配器在权重矩阵上的作用范围差异，以及局部子块如何获得更高秩。

## 实验：三大任务多模型规模全面超越LoRA及其变体

### 数据集与 Benchmark

- 常识推理：BoolQ、PIQA、SIQA、ARC-C、ARC-E、OBQA、HellaSwag、Winogrande共8个英文数据集

- 数学推理：GSM8K等数学推理基准（LLaMA2-7B上评测）

- 代码生成：代码生成基准（与常识、数学任务并列评测）

- 基座模型：LLaMA2-7B、LLaMA2-13B、LLaMA3-8B

### 实验方法

主实验在LLaMA2-7B、LLaMA2-13B与LLaMA3-8B上，与LoRA、DoRA、PiSSA、RoSA、RaSA、GraLoRA、MiLoRA、DenseLoRA等基线在相同可训练参数预算下对比，报告各数据集准确率与平均值。训练遵循先前工作设置，采用10个epoch、重初始化频率为2；附录另给出3个epoch、重初始化频率为1的短训练设置，以及通过梯度累积把有效全局batch增至16的对比。消融与补充实验包括与稀疏微调SpIEL在可比参数预算下的比较、不同训练轮数的影响，以及随机化SVD变体与精确SVD变体的对比。所有实验在单张NVIDIA A6000 GPU上完成。

### 实验指标与参数设置

**评测指标**：准确率（Accuracy）：各下游任务上的预测正确率，按数据集分别报告并取平均；平均准确率（Avg）：8个常识推理数据集准确率的算术平均；可训练参数量（Params）：用于验证各方法在相同参数预算下比较

**参数设置**：主实验训练10个epoch，重初始化频率为2；短训练设置3个epoch、重初始化频率为1；有效全局batch size可增至16（梯度累积）；局部区域每阶段缩小为原来的四分之一，局部秩按2^i αr增长；全局适配器秩为(1-α)r。

### 实验结果与分析

在LLaMA2-7B上，G-LoRA_svd以8.39M可训练参数取得79.6%平均准确率，高于LoRA的77.8%、PiSSA的78.7%与RoSA的78.6%，相对最强基线提升约0.9个百分点；随机化SVD变体为79.5%，几乎无损。LLaMA2-13B上G-LoRA_svd达82.7%，高于GraLoRA的81.8%与MiLoRA的81.6%；LLaMA3-8B上同样领先。跨常识推理、数学推理与代码生成三类任务，平均准确率最高提升2.7%绝对点。作者认为增益来自在固定参数预算下把更高秩分配给矩阵内高重要性子块，从而提升更新矩阵的有效秩与表达能力。

与稀疏微调SpIEL在可比参数预算下对比，G-LoRA在数学推理任务上取得71.8%对69.6%的+2.2%提升，说明低秩子空间约束优于结构化稀疏更新；训练轮数从3增至10时各方法排名不变且G-LoRA优势扩大（70.2%→71.8%）；batch size增至16时排名仍不变，G-LoRA保持领先。

![](/images/75cbc16f8402cef82d4723af6fa47f6e.png)

![](/images/02ed3e7db66ee252070a34b9de2efd55.png)

![](/images/18b0407ba1d1592bad7cffc4ed73db62.png)

![](/images/89c5471f6f6bfa5defe229e036e0abb2.png)

![](/images/d1349e6a40132ce6ad92aaa36d3abf99.png)

## 论文总结：矩阵内异构秩分配的新范式

在固定参数预算下，把秩预算向矩阵内高重要性子块倾斜比均匀分配秩更有效，且可通过梯度-权重乘积低成本定位关键子块。

## References

Josh Achiam, Steven Adler, Sandhini Agarwal, Lama Ahmad, Ilge Akkaya, Florencia Leoni Aleman, Diogo Almeida, Janko Altenschmidt, Sam Altman, Shyamal Anadkat, and 1 others. 2023. **[Gpt-4 technical report. Preprint, arXiv:2303.08774](https://arxiv.org/abs/2303.08774)**.

Alan Ansell, Ivan Vulic, Hannah Sterz, Anna Korho-´ nen, and Edoardo M Ponti. 2024. **[Scaling sparse fine-tuning to large language models](https://arxiv.org/abs/2401.16405)**. arXiv preprint arXiv:2401.16405.

Jacob Austin, Augustus Odena, Maxwell Nye, Maarten Bosma, Henryk Michalewski, David Dohan, Ellen Jiang, Carrie Cai, Michael Terry, Quoc Le, and Charles Sutton. 2021. **[Program synthesis with large language models. Preprint, arXiv:2108.07732](https://arxiv.org/abs/2108.07732)**.

Elad Ben-Zaken, Shauli Ravfogel, and Yoav Goldberg. 2022. **Bitfit: Simple parameter-efficient fine-tuning for transformer-based masked language-models**. In 60th Annual Meeting ofthe Associationfor Computational Linguistics, ACL 2022, pages 1–9. Association for Computational Linguistics (ACL).

Yonatan Bisk, Rowan Zellers, Ronan Le Bras, Jianfeng Gao, and Yejin Choi. 2020. **Piqa: Reasoning about physical commonsense in natural language**. In Thirty Fourth AAAI Conference on Artificial Intelligence.

Sahil Chaudhary. 2023. **Code alpaca: An instructionfollowing llama model for code generation. https: //github.com/sahil280114/codealpaca**.

Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde De Oliveira Pinto, Jared Kaplan, Harri Edwards, Yuri Burda, Nicholas Joseph, Greg Brockman, and 1 others. 2021. **Evaluating large language models trained on code**.

Christopher Clark, Kenton Lee, Ming-Wei Chang, Tom Kwiatkowski, Michael Collins, and Kristina Toutanova. 2019. **BoolQ: Exploring the surprising difficulty of natural yes/no questions**. In Proceedings ofthe 2019 Conference ofthe North American Chapter ofthe Associationfor Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers), pages 2924–2936, Minneapolis, Minnesota. Association for Computational Linguistics.

Peter Clark, Isaac Cowhey, Oren Etzioni, Tushar Khot, Ashish Sabharwal, Carissa Schoenick, and Oyvind Tafjord. 2018. **[Think you have solved question answering? try arc, the ai2 reasoning challenge](https://arxiv.org/abs/1803.05457v1)**. arXiv:1803.05457v1.

Karl Cobbe, Vineet Kosaraju, Mohammad Bavarian, Jacob Hilton, Reiichiro Nakano, Christopher Hesse, and John Schulman. 2021. **[Training veri fiers to solve math word problems](https://arxiv.org/abs/2110.14168)**. arXiv preprint arXiv:2110.14168.

Ning Ding, Xingtai Lv, Qiaosen Wang, Yulin Chen, Bowen Zhou, Zhiyuan Liu, and Maosong Sun. 2023. **Sparse low-rank adaptation of pre-trained language**.

Haonan Dong, Wenhao Zhu, Guojie Song, and Liang Wang. 2025. **Aurora: Breaking low-rank bottleneck of lora with nonlinear mapping**. In Advances in Neural Information Processing Systems.

Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Alex Vaughan, and 1 others. 2024. **[The llama 3 herd of models. Preprint, arXiv:2407.21783](https://arxiv.org/abs/2407.21783)**.

Nathan Halko, Per-Gunnar Martinsson, and Joel A Tropp. 2011. **Finding structure with randomness: Probabilistic algorithms for constructing approximate matrix decompositions. SIAM review, 53(2):217– 288**.

Marawan Gamal Abdel Hameed, Aristides Milios, Siva Reddy, and Guillaume Rabusseau. 2024. **[Rosa: Random subspace adaptation for efficient fine-tuning. Preprint, arXiv:2407.07802](https://arxiv.org/abs/2407.07802)**.

Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. 2015. **Delving deep into rectifiers: Surpassing human-level performance on imagenet classification**. In Proceedings ofthe IEEE International Conference on Computer Vision (ICCV), pages 1026–1034.

Zhiwei He, Zhaopeng Tu, Xing Wang, Xingyu Chen, Zhijie Wang, Jiahao Xu, Tian Liang, Wenxiang Jiao, Zhuosheng Zhang, and Rui Wang. 2025. **RaSA: Rank-sharing low-rank adaptation**. In Proceedings of the 13th International Conference on Learning Representations (ICLR).

Mohammad Javad Hosseini, Hannaneh Hajishirzi, Oren Etzioni, and Nate Kushman. 2014. **Learning to solve arithmetic word problems with verb categorization**. In EMNLP, pages 523–533.

Neil Houlsby, Andrei Giurgiu, Stanislaw Jastrzebski, Bruna Morrone, Quentin De Laroussilhe, Andrea Gesmundo, Mona Attariyan, and Sylvain Gelly. 2019. **Parameter-efficient transfer learning for nlp**. In Proceedings ofthe 36th International Conference on Machine Learning (ICML), pages 2790–2799. PMLR.

Edward J Hu, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. 2021. **Lora: Low-rank adaptation of large language models**. In Proceedings of the International Conference on Learning Representations (ICLR).

Zhiqiang Hu, Lei Wang, Yihuai Lan, Wanyu Xu, Ee-Peng Lim, Lidong Bing, Xing Xu, Soujanya Poria, and Roy Lee. 2023. **Llm-adapters: An adapter family for parameter-efficient fine-tuning of large language models**. In Proceedings ofthe 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 5254–5276.

Qiushi Huang, Tom Ko, Zhan Zhuang, Lilian Tang, and Yu Zhang. 2025a. **Hira: Parameter-efficient hadamard high-rank adaptation for large language models**. In The Thirteenth International Conference on Learning Representations.

Weizhong Huang, Yuxin Zhang, Xiawu Zheng, Liuyang, Jing Lin, Yiwu Yao, and Rongrong Ji. 2025b. **Dy namic low-rank sparse adaptation for large language models**. In The Thirteenth International Conference on Learning Representations.

Yeonjoon Jung, Daehyun Ahn, Hyungjun Kim, Taesu Kim, and Eunhyeok Park. 2025. **Gralora: Granular low-rank adaptation for parameter-efficient finetuning**. In The Thirty-ninth Annual Conference on Neural Information Processing Systems.

Rik Koncel-Kedziorski, Hannaneh Hajishirzi, Ashish Sabharwal, Oren Etzioni, and Siena Dumas Ang. 2015. **Parsing algebraic word problems into equations. Transactions ofthe Associationfor Computational Linguistics, 3:585–597**.

Rik Koncel-Kedziorski, Subhro Roy, Aida Amini, Nate Kushman, and Hannaneh Hajishirzi. 2016. **MAWPS: A math word problem repository**. In Proceedings of NAACL, pages 1152–1157.

Wen Lai, Alexander Fraser, and Ivan Titov. 2025. **Joint localization and activation editing for low-resource fine-tuning**. In Forty-second International Conference on Machine Learning.

Brian Lester, Rami Al-Rfou, and Noah Constant. 2021. **The power of scale for parameter-efficient prompt tuning**. In Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 3045–3059.

Shiwei Li, Xiandi Luo, Haozhao Wang, Xing Tang, Ziqiang Cui, Dugang Liu, Yuhua Li, Xiuqiang He, and Ruixuan Li. 2025a. **Beyond higher rank: Tokenwise input-output projections for efficient low-rank adaptation**. In Advances in Neural Information Processing Systems.

Shiwei Li, Xiandi Luo, Haozhao Wang, Xing Tang, Ziqiang Cui, Dugang Liu, Yuhua Li, Xiuqiang He, and Ruixuan Li. 2025b. **[Bora: Towards more expressive low-rank adaptation with block diversity. Preprint, arXiv:2508.06953](https://arxiv.org/abs/2508.06953)**.

Xiang Lisa Li, and Percy Liang. 2021. **Prefix-tuning: Optimizing continuous prompts for generation**. In Proceedings ofthe 59th Annual Meeting ofthe Associationfor Computational Linguistics (ACL), pages 4582–4597.

Wang Ling, Dani Yogatama, Chris Dyer, and Phil Blunsom. 2017. **Program induction by rationale generation: Learning to solve and explain algebraic word problems**. In Proceedings ofthe 55th Annual Meeting ofthe Associationfor Computational Linguistics (Volume 1: Long Papers), pages 158–167.

Vijay Chandra Lingam, Atula Neerkaje, Aditya Vavre, Aneesh Shetty, Gautham Krishna Gudur, Joydeep Ghosh, Eunsol Choi, Alex Dimakis, Aleksandar Bojchevski, and Sujay Sanghavi. 2024. **Svft: Parameterefficient fine-tuning with singular vectors. volume 37, pages 41425–41446**.

Shih-Yang Liu, Chien-Yi Wang, Hongxu Yin, Pavlo Molchanov, Yu-Chiang Frank Wang, Kwang-Ting Cheng, and Min-Hung Chen. 2024a. **Dora: Weightdecomposed low-rank adaptation**. In Proceedings of the 41st International Conference on Machine Learning (ICML).

Zequan Liu, Yi Zhao, Ming Tan, Wei Zhu, and Aaron Xuxiang Tian. 2024b. **Para: Parameterefficient fine-tuning with prompt-aware representation adjustment**. In Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: Industry Track, pages 728–737.

Zihang Liu, Tianyu Pang, Oleg Balabanov, Chaoqun Yang, Tianjin Huang, Lu Yin, Yaoqing Yang, and Shiwei Liu. 2025. **LIFT the veil for the truth: Principal weights emerge after rank reduction for reasoningfocused supervised fine-tuning**. In Forty-second International Conference on Machine Learning.

Fanxu Meng, Zhaohui Wang, and Muhan Zhang. 2024. **Pissa: Principal singular values and singular vectors adaptation of large language models**. In Advances in Neural Information Processing Systems (NeurIPS), volume 37, pages 121038–121072.

Daiye Miao, Yufang Liu, Jie Wang, Changzhi Sun, Yunke Zhang, Demei Yan, Shaokang Dong, Qi Zhang, and Yuanbin Wu. 2025. **TASO: Taskaligned sparse optimization for parameter-efficient model adaptation**. In Proceedings ofthe 2025 Conference on Empirical Methods in Natural Language Processing, pages 22735–22747, Suzhou, China. Association for Computational Linguistics.

Todor Mihaylov, Peter Clark, Tushar Khot, and Ashish Sabharwal. 2018. **Can a suit of armor conduct electricity? a new dataset for open book question answering**. In Proceedings ofthe 2018 conference on empirical methods in natural language processing, pages 2381–2391.

P Molchanov, S Tyree, T Karras, T Aila, and J Kautz. 2019. **Pruning convolutional neural networks for resource efficient inference**. In 5th International Conference on Learning Representations, ICLR 2017- Conference Track Proceedings.

Lin Mu, Xiaoyu Wang, Li Ni, Yang Li, Zhize Wu, Peiquan Jin, and Yiwen Zhang. 2025. **Denselora: Dense low-rank adaptation of large language models**. In Proceedings ofthe 63rd Annual Meeting ofthe Associationfor Computational Linguistics, pages 10198– 10211.

Rui Pan, Xiang Liu, Shizhe Diao, Renjie Pi, Jipeng Zhang, Chi Han, and Tong Zhang. 2024. **Lisa: Layerwise importance sampling for memory-efficient large**.

**language model fine-tuning**. Advances in Neural Information Processing Systems, 37:57018–57049.

Arkil Patel, Satwik Bhattamishra, and Navin Goyal. 2021. **Are NLP models really able to solve simple math word problems? In Proceedings of NAACL, pages 2080–2094**.

Olivier Roy, and Martin Vetterli. 2007. **The effective rank: A measure of effective dimensionality**. In 2007 15th European signal processing conference, pages 606–610. IEEE.

Subhro Roy, and Dan Roth. 2016. **[Solving general arithmetic word problems](https://arxiv.org/abs/1608.01413)**. arXiv preprint arXiv:1608.01413.

Keisuke Sakaguchi, Ronan Le Bras, Chandra Bhagavatula, and Yejin Choi. 2021. **Winogrande: An adversarial winograd schema challenge at scale. Communications ofthe ACM, 64(9):99–106**.

Maarten Sap, Hannah Rashkin, Derek Chen, Ronan LeBras, and Yejin Choi. 2019. **[Socialiqa: Commonsense reasoning about social interactions](https://arxiv.org/abs/1904.09728)**. arXiv preprint arXiv:1904.09728.

Hanqing Wang, Yixia Li, Shuo Wang, Guanhua Chen, and Yun Chen. 2025. **Milora: Harnessing minor singular components for parameter-efficient llm finetuning**. In Proceedings ofthe 2025 Conference ofthe Nations ofthe Americas Chapter ofthe Association for Computational Linguistics: Human Language Technologies, pages 4823–4836.

Lingling Xu, Haoran Xie, Si-Zhao Joe Qin, Xiaohui Tao, and Fu Lee Wang. 2023. **[Parameter-efficient fine-tuning methods for pretrained language models: A critical review and assessment. Preprint, arXiv:2312.12148](https://arxiv.org/abs/2312.12148)**.

An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, Chujie Zheng, Dayi heng Liu, Fan Zhou, Fei Huang, Feng Hu, Hao Ge, Haoran Wei, Huan Lin, Jialong Tang, and 41 others. 2025. **[Qwen3 technical report](https://arxiv.org/abs/2505.09388)**. arXiv preprint arXiv:2505.09388.

Rowan Zellers, Ari Holtzman, Yonatan Bisk, Ali Farhadi, and Yejin Choi. 2019. **Hellaswag: Can a machine really finish your sentence? In Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics**.

Jinyang Zhang, Yue Fang, Hongxin Ding, Weibin Liao, Muyang Ye, Xu Chu, Junfeng Zhao, and Yasha Wang. 2025. **[Adept: Continual pretraining via adaptive expansion and dynamic decoupled tuning. Preprint, arXiv:2510.10071](https://arxiv.org/abs/2510.10071)**.

Qingru Zhang, Minshuo Chen, Alexander Bukharin, Pengcheng He, Yu Cheng, Weizhu Chen, and Tuo Zhao. 2023. **Adaptive budget allocation for parameter-efficient fine-tuning**. In Proceedings of the 11th International Conference on Learning Representations (ICLR).

Heming Zou, Yunliang Zang, Wutong Xu, Yao Zhu, and Xiangyang Ji. 2025. **FlyloRA: Boosting task decoupling and parameter efficiency via implicit rank-wise mixture-of-experts**. In The Thirty-ninth Annual Conference on Neural Information Processing Systems.

**## A Proof of Proposition 1**.

**Proposition 1. Assume that the global update matrix $\mathbf { G } \in \mathbb { R } ^ { m \times n }$ satisfies ran $\operatorname { s } ( \mathbf { G } ) = r .$ . Similarly, let the local update matrix $\bar { \textbf { L } } \in \mathbb { R } ^ { \frac { m } { 4 } \times \frac { n } { 4 } }$ satisfy rank(L) = 4r, which requires $\frac { m } { 4 } \geq 4 r$ and ${ \begin{array} { r l r } { { \frac { n } { 4 } } } & { \ge } & { 4 r , \ i . e . , \ m , n \ \ge \ 1 6 r . } \end{array} }$ . To make the two matrices compatible for addition, L is zeropadded to match the dimensions of G, yielding $\mathbf { L } _ { n e w } = \left\[ \begin{array} { l l } { \mathbf { L } } & { \mathbf { 0 } } \\ { \mathbf { 0 } } & { \mathbf { 0 } } \end{array} \right\]$ . Since zero-padding does not alter matrix rank, we have $\mathrm { r a n k } ( { \bf L } _ { n e w } ) = 4 r$ . The resulting update matrix is given by $\Delta \mathbf { W } = \mathbf { G } + \mathbf { L } _ { n e w } ,$ whose rank satisfies $3 r \le \mathrm { r a n k } ( \Delta \mathbf { W } ) \le 5 r$**.

**Proof. We first observe that zero-padding does not change the rank of $\mathbf { L } ,$ and therefore rank $\left( { \bf L } _ { \mathrm { n e w } } \right) =$ $\mathrm { r a n k } ( \mathbf { L } ) = 4 r$**.

**Upper bound. For any two matrices A and B of the same size, the subadditivity of rank implies that rank $( \mathbf { A } + \mathbf { B } ) \leq \mathrm { r a n k } ( \mathbf { A } ) + \mathrm { r a n k } ( \mathbf { B } )$**.

**Applying this to A = G and B = L<sub>new</sub> yields $\mathrm { r a n k } ( \Delta \mathbf { W } ) = \mathrm { r a n k } ( \mathbf { G } + \mathbf { L } _ { \mathrm { n e w } } ) \leq r + 4 r = 5 r .$ which proves the desired upper bound**.

**Lower bound. A standard inequality for matrix ranks also gives $\begin{array} { r l } { \left| \mathrm { r a n k } ( \mathbf { A } ) - \mathrm { r a n k } ( \mathbf { B } ) \right| } & { { } \leq } \end{array}$ rank $( \mathbf { A } + \mathbf { B } )$ . Substituting $\mathbf { A } = \mathbf { G }$ and ${ \textbf { B } } =$ L yields rank $: ( \Delta \mathbf { W } ) = \mathrm { r a n k } ( \mathbf { G } + \mathbf { L } _ { \mathrm { n e w } } ) \geq$ $| r - 4 r | = 3 r$ , establishing the lower bound**.

**Tightness of the bounds. We demonstrate that both the upper and lower bounds are achievable**.

**(i) Achievability of the upper bound 5r. If the nonzero components of G lie in a block disjoint from the support of $\mathbf { L } _ { \mathrm { n e w } } ,$ , and if the row and column spaces of the two matrices are chosen to be independent, then their ranks add:**.

**$$ \operatorname{rank} (\mathbf {G} + \mathbf {L} _ {\text {new}}) = \operatorname{rank} (\mathbf {G}) + \operatorname{rank} (\mathbf {L} _ {\text {new}}) = 5 r. $$**.

**(ii) Achievability ofthe lower bound 3r. Within the upper-left ${ \frac { m } { 4 } } \times { \frac { n } { 4 } }$ sub-matrix (the support of L), one may choose a basis in which L has $4 r$ independent directions. Construct G such that its row and column spaces are contained within rdimensional subspace of those of L, and choose G to cancel r linearly independent directions within this shared subspace**.

**$$ \mathrm{rank} (\mathbf {G} + \mathbf {L} _ {\mathrm{new}}) = 4 r - r = 3 r $$**.

**Conclusion. Combining the above results yields the tight rank bounds $3 r \le \mathrm { \ r a n k } ( \Delta \mathbf { W } ) \le 5 r$ completing the proof. □**.

**## B Algorithm of G-LoRA Training**.

**To facilitate reproducibility, we provide the training procedure of G-LoRA in Algorithm 1, including the optimization of the global adapter (G-Adapter) and local adapter (L-Adapter) and the iterative reinitialization of the L-Adapter to focus on locally critical sub-regions**.

**<div class="mineru-algorithm" style="white-space: pre-wrap; font-family:monospace;"> Algorithm 1 G-LoRA Training**.

**Input: pretrained weight matrix  $W_{0} \in R^{m \times n}$ , global rank  $r_{g}$ , local rank  $r_{l}$ , epochs T, re-initialization frequency  $f_{re}$**.

**Output: residual weight matrix  $W_{res}$ , G-Adapter low-rank update  $G_{A}$ ,  $G_{B}$ , L-Adapter low-rank update  $L_{A}^{T}$ ,  $L_{B}^{T}$**.

**1: Compute SVD of  $W_{0} = U\Sigma V^{\top}$**.

**2: Initialize global factors:**.

**$G_{A} \leftarrow U_{\[:, -r_{g}:\]} \Sigma^{1/2}_{\[-r_{g}:, -r_{g}:\]}$ $G_{B} \leftarrow \Sigma^{1/2}_{\[-r_{g}:, -r_{g}:\]} V^{T}_{\[:, -r_{g}:\]}$**.

**3: Update Residual weight matrix:**.

**$W_{res} = W_{0} - G_{A} G_{B}$**.

**4: Set initial permutations:**.

**$\pi_{r}^{0} \leftarrow (0, \ldots, m - 1)$ ,  $\pi_{c}^{0} \leftarrow (0, \ldots, n - 1)$**.

**5: for epoch i = 0 to T do**.

**6: if i mod  $f_{re} = 0$  then**.

**8: Merge local updates into  $W_{res}$**.

**9: Compute importance scores (Eq. 9)**.

**10: Derive row/col reordering ( $\pi_{r}^{i}, \pi_{c}^{i}$ )**.

**11: Reorder  $W_{res} \leftarrow W_{res}\[ \pi_{r}^{i}, :\]\[:, \pi_{c}^{i}\]$**.

**12:  $m \leftarrow \lfloor m/2 \rfloor$ ,  $n \leftarrow \lfloor n/2 \rfloor$**.

**14: Compute SVD of  $W_{res}^{\[:m,:n\]} = U\Sigma V^{\top}$**.

**15: Initialize local factors:**.

**$L_{A}^{0} \leftarrow U_{\[:, r_{l}\]} \Sigma^{1/2}_{\[r_{l}, r_{l}\]}$ $L_{B}^{0} \leftarrow \Sigma^{1/2}_{\[r_{l}, r_{l}\]} V^{\top}_{\[:, -r_{g}:\]}$**.

**17: for each batch (x,  $\hat{y}$ ) do**.

**18: Reorder input features:  $x' = x\[:, \pi_{r}^{i}\]$**.

**19: Compute output according to Eq. 2**.

**20:Restore output order:  $y = y'\[:, (\pi_{c}^{i})^{-1}\]$**.

**21:Compute loss  $\mathcal{L}(\hat{y}, y)$**.

**22:Update  $G_{A}, G_{B}, L_{A}^{i}, L_{B}^{i}$**.

**25: return  $W_{res}, G_{A}, G_{B}, L_{A}^{T}, L_{B}^{T}$ </div>**.

**<table><tr><td>Base Model</td><td colspan="2">LLaMA2-7B/13B</td><td colspan="2">LLaMA3-8B</td></tr><tr><td>Initialization</td><td>SVD</td><td>RandomSVD (4×)</td><td>SVD</td><td>RandomSVD (4×)</td></tr><tr><td> $r_g : r_l$ </td><td></td><td>3 : 1</td><td></td><td></td></tr><tr><td>LR</td><td></td><td>1e-4</td><td></td><td></td></tr><tr><td>LR Scheduler</td><td></td><td>Linear</td><td></td><td></td></tr><tr><td>Epochs</td><td></td><td>10</td><td></td><td></td></tr><tr><td>Rank</td><td></td><td>8</td><td></td><td></td></tr><tr><td>Optimizer</td><td></td><td>AdamW</td><td></td><td></td></tr><tr><td>Batch size</td><td></td><td>4</td><td></td><td></td></tr><tr><td>Warmup steps</td><td></td><td>500</td><td></td><td></td></tr><tr><td>Dropout rate</td><td></td><td>0.05</td><td></td><td></td></tr><tr><td>Re-initialization freq</td><td></td><td>2</td><td></td><td></td></tr></table>**.

**Table 9: Hyperparameter configurations of G-LoRA on LLaMA2-7B, LLaMA2-13B and LLaMA3-8B on commonsense reasoning tasks**.

**<table><tr><td>Base Model</td><td colspan="2">LLaMA2-7B/13B</td><td colspan="2">LLaMA3-8B</td></tr><tr><td>Initialization</td><td>SVD</td><td>RandomSVD (4×)</td><td>SVD</td><td>RandomSVD (4×)</td></tr><tr><td> $r_g : r_l$ </td><td>1:3</td><td>1:3</td><td>3:1</td><td>3:1</td></tr><tr><td>LR</td><td></td><td></td><td>3e-4</td><td></td></tr><tr><td>LR Scheduler</td><td></td><td></td><td>Linear</td><td></td></tr><tr><td>Epochs</td><td></td><td></td><td>10</td><td></td></tr><tr><td>Rank</td><td></td><td></td><td>8</td><td></td></tr><tr><td>Optimizer</td><td></td><td></td><td>AdamW</td><td></td></tr><tr><td>Batch size</td><td></td><td></td><td>4</td><td></td></tr><tr><td>Warmup steps</td><td></td><td></td><td>500</td><td></td></tr><tr><td>Dropout rate</td><td></td><td></td><td>0.05</td><td></td></tr><tr><td>Re-initialization freq</td><td></td><td></td><td>2</td><td></td></tr></table>**.

**Table 10: Hyperparameter configurations of G-LoRA on LLaMA2-7B, LLaMA2-13B and LLaMA3-8B on mathematical reasoning tasks**.

**<table><tr><td>Base Model</td><td colspan="2">LLaMA3-8B-Instruct</td><td colspan="2">Qwen2.5-7B</td></tr><tr><td>Initialization</td><td>SVD</td><td>RandomSVD (8×)</td><td>SVD</td><td>RandomSVD (8×)</td></tr><tr><td> $r_g : r_l$ </td><td>1:3</td><td>1:3</td><td>3:1</td><td>3:1</td></tr><tr><td>LR</td><td>2e-5</td><td>1e-5</td><td>1e-5</td><td>1e-5</td></tr><tr><td>LR Scheduler</td><td></td><td></td><td>Linear</td><td></td></tr><tr><td>Epochs</td><td></td><td></td><td>10</td><td></td></tr><tr><td>Rank</td><td></td><td></td><td>8</td><td></td></tr><tr><td>Optimizer</td><td></td><td></td><td>AdamW</td><td></td></tr><tr><td>Batch size</td><td></td><td></td><td>4</td><td></td></tr><tr><td>Warmup steps</td><td></td><td></td><td>500</td><td></td></tr><tr><td>Dropout rate</td><td></td><td></td><td>0.05</td><td></td></tr><tr><td>Re-initialization freq</td><td></td><td></td><td>2</td><td></td></tr></table>**.

**Table 11: Hyperparameter configurations of G-LoRA on LLaMA3-8B-Instruct and Qwen2.5-7B on code generation tasks**.

**## C Experiments Setting**.

**All experiments were conducted on a single NVIDIA A6000 GPU (48GB). For each configuration, we report results from a single run with a fixed random seed of 42, following common practice in Natural Language Processing. We summarize the hyperparameter configurations of G-LoRA across different tasks and base models in Tables 9, 10, and 11. These tables report the training and structural choices adopted for G-LoRA in our experiments. The hyperparameter configurations for the compared methods are summarized in Table 12, which follow prior studies or correspond to the best results obtained through hyperparameter tuning**.

**<table><tr><td>Task</td><td colspan="2">Commonsense</td><td>Mathematical</td><td colspan="3">Code</td></tr><tr><td>Base Model</td><td colspan="2">LLaMA2-7B / 13B / LLaMA3-8B</td><td>LLaMA2-7B / 13B / LLaMA3-8B</td><td colspan="3">LLaMA3-8B-Instruct / Qwen2.5-7B</td></tr><tr><td>Method</td><td>PiSSA, RoSA, GraLoRA</td><td>Other</td><td>All</td><td>MiLoRA</td><td>DenseLoRA</td><td>Other</td></tr><tr><td>LR</td><td>2e-4</td><td>1e-4</td><td>3e-4</td><td>3e-5</td><td>1e-5</td><td>5e-5</td></tr><tr><td>LR Scheduler</td><td></td><td></td><td>Linear</td><td></td><td></td><td></td></tr><tr><td>Epochs</td><td></td><td></td><td>10</td><td></td><td></td><td></td></tr><tr><td>Rank</td><td></td><td></td><td>8</td><td></td><td></td><td></td></tr><tr><td>Optimizer</td><td></td><td></td><td>AdamW</td><td></td><td></td><td></td></tr><tr><td>Batch size</td><td></td><td></td><td>4</td><td></td><td></td><td></td></tr><tr><td>Warmup steps</td><td></td><td></td><td>500</td><td></td><td></td><td></td></tr><tr><td>Dropout rate</td><td></td><td></td><td>0.05</td><td></td><td></td><td></td></tr></table>**.

**Table 12: Hyperparameter configurations for all methods across different tasks and base models**.

**For model selection, we construct a validation set by randomly sampling 1200 instances from the official training split of each benchmark task. The validation set is used solely for hyperparameter verification and checkpoint selection, and is not included in the training set. This protocol follows a similar practice adopted in prior work (Hu et al., 2023), which typically uses smaller validation subsets (e.g., 120 instances)**.

**Across all experiments, the total low-rank adaptation budget is fixed to r = 8. AdamW is used as the optimizer with linear learning rate decay and 500 warmup steps, and training is performed for 10 epochs. The batch size is set to 4 (as experiments are conducted on a single GPU without gradient accumulation, this is also the effective batch size for parameter updates). To improve training stability, dropout rate is set to 0.05**. In addition, the local adapter is periodically re-initialized every 2 epochs to refresh local low-rank subspaces during optimization.

**Regarding the internal structure of G-LoRA, the relative rank allocation between the global adapter and the local adapter $( r _ { g } : r _ { l } )$ is adjusted in a taskdependent manner. For commonsense reasoning tasks, a global-dominant configuration is adopted to encourage more global low-rank adaptation over the parameter space**. In contrast, for mathematical reasoning and code generation tasks, either a local-dominant or a model-dependent allocation is employed, reflecting the stronger reliance of these tasks on localized representations.

**Finally, we consider two strategies for initializing low-rank bases. Besides SVD-based initialization, a randomized SVD variant is used, which accelerates basis construction via an oversampling factor (denoted as k ) and is well suited to the periodic re-initialization mechanism in G-LoRA**.

**## D Dataset Statistics**.

**We describe the datasets used for fine-tuning and evaluation across three tasks. All datasets and related scientific artifacts used in this paper comply with the licenses stated in the original papers or websites and are used solely for research purposes**.

**## D.1 Commonsense Reasoning**.

**Commonsense15K (Hu et al., 2023) is a reducedscale subset of Commonsense170K provided by the original benchmark, comprising 15K training instances. Commonsense170K is constructed by formatting the training sets of multiple benchmarks—including BoolQ, PIQA, SIQA, HellaSwag, WinoGrande, ARC-e, ARC-c, and Open-BookQA—into unified instruction-style templates**.

**<table><tr><td>Dataset</td><td>#Examples</td><td>Answer Type</td></tr><tr><td>BoolQ (Clark et al., 2019)</td><td>3270</td><td>Yes/No</td></tr><tr><td>PIQA (Bisk et al., 2020)</td><td>1830</td><td>Option</td></tr><tr><td>Social IQA (Sap et al., 2019)</td><td>1954</td><td>Option</td></tr><tr><td>ARC-C (Clark et al., 2018)</td><td>1172</td><td>Option</td></tr><tr><td>ARC-E (Clark et al., 2018)</td><td>2376</td><td>Option</td></tr><tr><td>OpenbookQA (Mihaylov et al., 2018)</td><td>500</td><td>Option</td></tr><tr><td>HellaSwag (Zellers et al., 2019)</td><td>10042</td><td>Option</td></tr><tr><td>Winogrande (Sakaguchi et al., 2021)</td><td>1267</td><td>Option</td></tr></table>**.

**Table 13: Statistics of evaluation datasets for commonsense reasoning tasks**.

**## D.2 Mathematical Reasoning**.

**For mathematical reasoning, we use Math10K (Hu et al., 2023), which includes 10K mathematical training instances collected from GSM8K, MAWPS, and MAWPS-single, as well as 1,000 examples from AQuA. As the original datasets primarily provide equations with final answers, Math10K augments these sources with step-by-step reasoning annotations generated via zero-shot chain-ofthought prompting with ChatGPT**.

**<table><tr><td>Dataset</td><td>#Examples</td><td>Answer Type</td></tr><tr><td>MultiArith (Roy and Roth, 2016)</td><td>600</td><td>Number</td></tr><tr><td>GSM8K (Cobbe et al., 2021)</td><td>1319</td><td>Number</td></tr><tr><td>AddSub (Hosseini et al., 2014)</td><td>395</td><td>Number</td></tr><tr><td>AQuA (Ling et al., 2017)</td><td>254</td><td>Option</td></tr><tr><td>SingleEq (Koncel-Kedziorski et al., 2015)</td><td>508</td><td>Number</td></tr><tr><td>SVAMP (Patel et al., 2021)</td><td>1000</td><td>Number</td></tr><tr><td>MAWPS (Koncel-Kedziorski et al., 2016)</td><td>238</td><td>Number</td></tr></table>**.

**Table 14: Evaluation benchmarks and data statistics for mathematical reasoning tasks**.

**## D.3 Code Generation**.

**We further incorporate CodeAlpaca-20K (Chaudhary, 2023) for code generation tasks. This dataset consists of approximately 20K synthetically generated instruction–response pairs, covering a wide range of programming scenarios and providing supervision for instruction tuning in the code domain**.

**<table><tr><td>Dataset</td><td>#Examples</td><td>Answer Type</td></tr><tr><td>MBPP (Austin et al., 2021)</td><td>257</td><td>Code</td></tr><tr><td>HumanEval (Chen et al., 2021)</td><td>164</td><td>Code</td></tr></table>**.

**Table 15: Dataset statistics for code generation tasks**.

**## E Computational Cost Analysis**.

**Based on Table 16, we provide a stage-wise analysis of the computational cost of different low-rank adaptation methods, focusing on initialization, reinitialization, and standard training**.

**G-LoRA, PiSSA, and RoSA all rely on singular value decomposition of the pretrained weights to construct their initial low-rank subspaces, which leads to comparable initialization costs across these methods. Since this operation is performed only once at the beginning of training, its contribution to the overall training time remains limited. The main differences arise during re-initialization. LoRA and PiSSA do not perform re-initialization and therefore incur no additional cost at this stage**. In contrast, RoSA repeatedly applies singular value decomposition to full or near-full matrices across multiple training phases, causing the re-initialization cost to accumulate with training iterations. G-LoRA differs in that re-initialization is conducted only on progressively shrinking local subspaces. As training proceeds, the size of the matrices involved in the decomposition is gradually reduced, which substantially lowers the computational cost of each re-initialization step compared to RoSA. When the randomized SVD variant is adopted, the re-initialization overhead can be further reduced to an almost negligible level. In addition, G-LoRA introduces a modest additional cost during training due to the reordering operations applied to the inputs and outputs. This results in an overhead of approximately one extra minute over the entire training process. From an overall cost perspective, this additional overhead remains minor and does not introduce a noticeable computational burden compared to the dominant training cost.

**Overall, the global–local decoupling in G-LoRA improves model performance while keeping the computational cost largely unchanged. By separating global and local adaptations, the method enables more effective use of model capacity without introducing substantial additional overhead**.

**## F Entropy-Based Effective Rank**.

**To quantify how the update energy is distributed across different singular directions, we adopt the Entropy-Based Effective Rank (EBER) (Roy and Vetterli, 2007) to evaluate the update matrix**.

**Given the singular values $\{ \sigma _ { i } \}$ of the update matrix $\Delta \mathbf { W }$ , we define a normalized energy distribution based on squared singular values $p _ { i } ~ =$ $\frac { \sigma _ { i } ^ { 2 } } { \sum _ { j } \sigma _ { j } ^ { 2 } }$ . The entropy of this distribution is $H =$ $- \sum _ { i } p _ { i }$ log $p _ { i }$ , and the effective rank is defined as:**.

**$$ \operatorname{EBER} (\Delta \mathbf {W}) = \exp (H). $$**.

**Intuitively, this metric measures how widely the update energy is distributed across singular directions. A higher effective rank indicates that the update utilizes more meaningful directions rather than concentrating the energy in only a few dominant components**.

**## G Robustness under Unified Hyperparameter Configuration**.

**To examine whether the observed improvements depend on task-specific tuning of internal parameters, we conduct an additional experiment in which the configuration of G-LoRA is fixed across all tasks. Specifically, we adopt a unified setting with a global-to-local ratio of $g : l = 3 : 1$ for all benchmarks and models, without any per-task adjustments. This experiment evaluates whether the proposed architecture remains effective under a fully shared configuration. As shown in Table 17, even under this unified configuration, G-LoRA consistently outperforms LoRA and PiSSA across commonsense reasoning, mathematical reasoning, and code generation tasks. These results suggest that the performance improvements primarily stem from the architectural design of G-LoRA rather than from task-specific hyperparameter tuning**.

**<table><tr><td>Method</td><td>Initialization</td><td>Re-initialization</td><td>Training</td><td>Total Time</td></tr><tr><td>LoRA</td><td>7s</td><td>0s</td><td>27 min * 10</td><td>274 min</td></tr><tr><td>PiSSA</td><td>6 min</td><td>0s</td><td>28 min * 10</td><td>283 min</td></tr><tr><td>RoSA</td><td>6 min</td><td>6 min * 4</td><td>28 min * 10</td><td>312 min</td></tr><tr><td> $\mathbf{G-\text{LoRA}_{svd}}$ </td><td>6 min</td><td>2 min * 4</td><td>29 min * 10</td><td>306 min</td></tr><tr><td> $\mathbf{G-\text{LoRA}_{randomsvd}}$ </td><td>6 min</td><td>1.2s * 4</td><td>29 min * 10</td><td>297 min</td></tr></table>**.

**Table 16: Ablation results for different initialization strategies of G-Adapter and L-Adapter**.

**<table><tr><td>Base Model</td><td>Method</td><td>Commonsense</td><td>Math</td><td>Code</td></tr><tr><td rowspan="3">LLaMA2 (7B)</td><td>LoRA</td><td>77.8</td><td>70.0</td><td>-</td></tr><tr><td>PiSSA</td><td>78.7</td><td>70.2</td><td>-</td></tr><tr><td>G-LoRA</td><td>78.3</td><td>71.5</td><td>-</td></tr><tr><td rowspan="3">LLaMA2 (13B)</td><td>LoRA</td><td>81.0</td><td>73.1</td><td>-</td></tr><tr><td>PiSSA</td><td>81.5</td><td>73.9</td><td>-</td></tr><tr><td>G-LoRA</td><td>82.7</td><td>74.8</td><td>-</td></tr><tr><td rowspan="3">LLaMA3 (8B)</td><td>LoRA</td><td>83.1</td><td>77.8</td><td>-</td></tr><tr><td>PiSSA</td><td>82.7</td><td>78.6</td><td>-</td></tr><tr><td>G-LoRA</td><td>84.6</td><td>79.8</td><td>-</td></tr><tr><td rowspan="2">LLaMA3 (8B)</td><td>LoRA</td><td>-</td><td>-</td><td>59.5</td></tr><tr><td>PiSSA</td><td>-</td><td>-</td><td>60.8</td></tr><tr><td>Instruct</td><td>G-LoRA</td><td>-</td><td>-</td><td>62.2</td></tr><tr><td rowspan="3">Qwen2.5 (7B)</td><td>LoRA</td><td>-</td><td>-</td><td>71.7</td></tr><tr><td>PiSSA</td><td>-</td><td>-</td><td>73.7</td></tr><tr><td>G-LoRA</td><td>-</td><td>-</td><td>74.6</td></tr></table>**.

**Table 17: Performance under a unified hyperparameter configuration $( g : l \ : = \ : 3 : 1 )$ without task-specific hyperparameter tuning**.

**## H Comparison with Sparse Fine-Tuning**.

**Since the proposed method updates selected subregions after reordering, it may appear structurally similar to sparse fine-tuning methods that restrict updates to a subset of weights. To provide a clearer comparison, we compare G-LoRA with a representative sparse fine-tuning method, SpIEL (Ansell et al., 2024), under a comparable trainable parameter budget. We conduct the experiment on a mathematical reasoning task using LLaMA2-7B, and report the results in Table 18**.

**Although restricting updates to reordered subblocks may resemble structured sparsity, the underlying parameterization differs fundamentally. Sparse fine-tuning limits updates to a subset of parameters, whereas G-LoRA constrains updates to a low-rank subspace through factorized matrices**. In G-LoRA, both global and local components are represented in a low-rank parameterization, enabling dense yet subspace-structured updates within selected regions. Under comparable parameter budgets, this design yields a +2.2% accuracy improvement over SpIEL on the evaluated task.

**<table><tr><td>Method</td><td>Setting</td><td>Avg. Acc.</td></tr><tr><td>SpIEL-AG</td><td>density = 0.3%</td><td>69.6</td></tr><tr><td>G-LoRA (ours)</td><td>r = 8</td><td>71.8</td></tr></table>**.

**Table 18: Comparison with sparse fine-tuning under comparable parameter budgets**.

**## I Effect of Batch Size**.

**To further examine whether batch size affects the relative performance across methods, we increase the effective global batch size to 16 via gradient accumulation while keeping all other training configurations unchanged. As shown in Table 19, increasing the batch size leads to only minor performance changes, while the relative ranking among methods remains unchanged**. In particular, G-LoRA continues to outperform both LoRA and PiSSA under the larger effective batch size. These results suggest that the performance gains of G-LoRA remain stable across different batch size settings.

**<table><tr><td>Batch Size = 16</td><td>LoRA</td><td>PiSSA</td><td>G-LoRA (ours)</td></tr><tr><td>Avg. Acc.</td><td>69.6</td><td>69.1</td><td>70.9</td></tr></table>**.

**Table 19: Performance comparison under a larger effective batch size**.

**## J Scalability and Distributed Training Considerations**.

**We discuss the distributed training aspects of G-LoRA, focusing on the periodic SVD operations and weight reordering steps**.

**## J.1 Computation Overhead**.

**All experiments reported in this work were conducted on a single NVIDIA A6000 GPU. The additional runtime overhead (approximately one minute) is incurred in this single-device setting, and detailed wall-clock statistics are provided in Appendix E. Importantly, the periodic SVD and reordering operations are applied only to the L-Adapter, rather than the frozen backbone weights or the G-Adapter. Although the formulation in the main text presents reordering over the full weight matrix for conceptual clarity, this is mathematically equivalent to permuting only the low-rank factors of the L-Adapter**.

**## J.2 Distributed Training Feasibility**.

**In a distributed setting with sharded backbone weights, the method can be implemented without modifying large-scale model parameters. A practical implementation strategy is as follows:**.

**• The backbone weights remain frozen and fully sharded across devices**.

**• The G-Adapter follows the same structure as standard LoRA and introduces no additional communication overhead beyond standard LoRA**.

**• The SVD and permutation steps are applied only to the L-Adapter parameters, which account for approximately 0.4% of the model parameters**.

**Under this design, both computation and communication costs scale with the adapter size rather than the backbone size. Consequently, the method does not require global SVD or permutation over large-scale model weights, making it compatible with large distributed training setups**.

**## J.3 Optimization Stability**.

**Another concern is that the dynamically updated local region may introduce a non-stationary optimization objective**. In practice, the optimized region is monotonically shrinking. At each reordering step, the active local region forms a nested subset of the previous one, i.e.,.

**$$ \mathcal {R} _ {t + 1} \subseteq \mathcal {R} _ {t}. $$**.

**Parameters outside the current region remain unchanged. Therefore, the optimization process does not repeatedly switch between unrelated parameter subsets. Since the loss function itself remains unchanged and the updates occur within progressively refined subspaces, the overall optimization landscape is not fundamentally altered**.

**## J.4 Inference Compatibility**.

**Although the algorithm description includes permutation operations for clarity, these operations are applied only to the L-Adapter parameters in practice. During inference, the learned low-rank updates can be merged into the backbone weights in the same manner as standard LoRA:**.

**$$ W ^ {\prime} = W + A B. $$**.

**As a result, the final inference graph is identical to that of LoRA, maintaining compatibility with optimized inference engines such as the vLLM engine**.

**## K Sensitivity to Training Epochs**.

**The number of training epochs can influence model performance. While our main experiments follow prior work and adopt 10 epochs (with a reinitialization frequency of 2), we additionally examine a shorter training schedule of 3 epochs (with a re-initialization frequency of 1), as commonly used in standard fine-tuning**.

**As shown in Table 20, increasing the number of training epochs is associated with slight improvements in absolute performance across all methods. More importantly, the relative ranking among methods remains consistent under both settings, with G-LoRA consistently outperforming LoRA and PiSSA. Notably, the performance gap becomes more pronounced under the longer training schedule, suggesting that additional training may allow G-LoRA to better leverage its advantages**.

**<table><tr><td>Method</td><td>3 epochs</td><td>10 epochs</td></tr><tr><td>LoRA</td><td>69.9</td><td>70.0</td></tr><tr><td>PiSSA</td><td>68.9</td><td>70.2</td></tr><tr><td>G-LoRA</td><td>70.2</td><td>71.8</td></tr></table>**.

**Table 20: Performance under different training epochs**.


