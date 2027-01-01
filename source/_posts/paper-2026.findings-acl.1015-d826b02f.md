---

title: "DRIFT: Transferring Reasoning Priors for Efficient MLLM Fine-Tuning"

date: "2027-01-01"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "多模态大模型", "推理迁移", "梯度注入", "模型合并", "高效微调"]

slug: "paper-2026.findings-acl.1015-d826b02f"

description: "DRIFT在梯度空间注入推理方向先验，以4K数据实现MLLM高效推理迁移。"

authors: "Chao Huang；Zeliang Zhang；Jiang Liu；Ximeng Sun；Jialian Wu；Xiaodong Yu；Ze Wang；Chenliang Xu；Emad Barsoum；Zicheng Liu"

location_type: "Affiliation"

affil_city: ["Rochester"]

affiliation_name: "University of Rochester"

---

本文指出参数空间模型合并脆弱，在Qwen系列上会显著掉点，并提出DRIFT：把文本推理专家与多模态模型的参数差作为推理方向先验，在SFT反向传播中偏置梯度。方法不增加参数、只改反向传播，用4K多模态CoT数据、约2小时训练，在MathVista、MathVision、MathVerse、WeMath、LogicVista上平均47.7（+3.0），全面超越参数合并与同数据SFT基线。

> [论文](https://aclanthology.org/2026.findings-acl.1015/)

## 研究背景与问题

多模态大语言模型在感知与对齐上进展迅速，但在数学推理、逻辑推断与多跳问答等任务上仍明显弱于纯文本LLM，常出现“看得对却推不出”的现象。主流改进路线是多模态思维链监督微调或强化学习，但前者需要昂贵的大规模多模态CoT数据，后者带来不稳定与高算力开销。与此同时，纯文本推理模型因文本CoT资源丰富而更易获得，于是自然产生一个问题：能否把文本专家的推理能力高效迁移进MLLM？参数空间模型合并看似免费午餐，但实验显示其在Qwen系列上会显著掉点，因此需要一种更稳定、低成本的迁移机制。

## 方法：梯度空间注入推理方向先验

DRIFT把“文本推理专家与多模态模型之间的参数差”预计算为推理方向Δ，仅在MLP、注意力投影与归一化层上构造。训练时保持标准多模态SFT流程不变，在反向传播中通过梯度钩子把Δ按比例注入在线梯度，得到引导梯度后再更新权重。Δ一次性计算并缓存在CPU，需要时再搬到GPU，不引入额外参数，只修改反向传播，从而在少量多模态CoT数据下稳定迁移推理能力。

### 参数合并脆弱性诊断

作者在Mistral-7B、LLaMA3-8B、Qwen2-7B、Qwen2.5-7B等基座上，将文本推理专家与多模态变体做BR2V式合并，并在MathVista、MathVision、MathVerse上评测。结果显示LLaVA-Next与Idefics最多提升约2%，而Qwen系列普遍掉点，如Qwen2.5-VL在MathVerse上相对下降8.2。进一步用逐层L2范数与余弦相似度分析发现，Qwen变体在参数空间更分散、幅度差异更大，解释了合并失败的原因。

### 推理方向先验构造

DRIFT定义推理方向Δ=φ_reason−φ_VL，即文本推理专家与多模态变体在对应模块上的参数差，并限制在MLP投影、注意力投影与归一化层等与推理相关的模块。该Δ一次性预计算并缓存在CPU，训练时按需搬到GPU，不引入任何额外可训练参数，也不改变前向计算，只作为反向传播的引导信号。

### 梯度引导与三种变体

对参数w及其梯度g，DRIFT计算引导梯度g̃=g+α·scale(g,Δ)。论文给出三种scale实现：Absolute直接加αΔ；Grad-Norm用α‖g‖·Δ/‖Δ‖在保持梯度幅度的同时对齐Δ方向；Grad-Norm w/ Adaptive α进一步用α'=α·(1+cos(g,Δ))/2按梯度与Δ的对齐程度自适应调整强度。α控制先验强度，主实验统一设为1。

### 轻量插件式实现

方法实现在LLaMAFactory之上，作为轻量插件接入标准SFT流程：训练仍使用多模态数据，仅通过注册梯度钩子在反向传播时把Δ注入在线梯度。由于只修改反向传播且Δ常驻CPU，显存开销可忽略，便于扩展到更大规模MLLM，并与现有微调工作流兼容。

![](/images/de67f0e56cfc4169d422bc53a0232c9d.png)

DRIFT整体流程：(a)标准SFT直接更新权重，(b)DRIFT用g̃=g+α·scale(g,Δ)修改梯度，(c)Δ由文本推理模型与多模态变体的参数差构造。读者应关注方法只改反向传播、不增加参数这一关键设计。

## 实验：4K数据2小时训练，全面超越合并与SFT

### 数据集与 Benchmark

- ThinkLite-VL-Hard-11K：11K高质量图文问答对，经ThinkLite-VL-7B蒸馏CoT并按格式与答案正确性过滤后保留4K样本

- MathVista testmini：多模态数学推理基准

- MathVision：视觉数学推理基准

- MathVerse vision-only子集：视觉数学推理基准

- WeMath：数学推理基准，报告strict/loose两种口径

- LogicVista：多模态逻辑推理基准

### 实验方法

主实验以DeepSeek-R1-Qwen-Distill-7B为文本推理专家、Qwen2.5-VL-7B-Instruct为多模态骨干，在4K过滤后的多模态CoT数据上做标准SFT，DRIFT作为插件通过梯度钩子注入Δ。训练3个epoch，学习率1e-6，α对所有变体设为1。对比基线包括Task Arithmetic、Layer Swap、TIES、DARE-TIES、DARE-Linear等参数合并方法（超参沿用BR2V的设置），以及R1-OneVision、OpenVLThinker、R1-VL、X-Reasoner等训练型方法，并设置同数据同配置的SFT基线。评测统一使用VLMEvalKit，遵循各基准官方协议以降低随机性。

### 实验指标与参数设置

**评测指标**：MathVista/MathVision/MathVerse/WeMath/LogicVista准确率：各基准官方口径的答题正确率；WeMath strict/loose：严格与宽松两种答案匹配口径；Avg.：六个指标的平均值，用于汇总比较

**参数设置**：训练3个epoch，学习率1e-6，α=1（所有变体），推理方向Δ预计算并缓存在CPU；其余训练配置沿用LLaMAFactory标准SFT流程。

### 实验结果与分析

在Qwen2.5-VL-7B-Instruct上，所有参数合并基线均未带来提升：Task Arithmetic平均40.8（−3.9）、Layer Swap 40.3（−4.4）、TIES 42.2（−2.5）、DARE-TIES 42.8（−1.9）、DARE-Linear 41.4（−3.3），均低于基线44.7。DRIFT平均47.7（+3.0），在MathVista达69.9（+2.0）、MathVision 26.6（+1.6）、MathVerse 43.9（+2.5）、WeMath strict 38.5（+4.2）、WeMath loose 60.2（+7.4）、LogicVista 47.2（+0.5），相对Task Arithmetic在MathVista上高出4.5分。与同数据SFT基线相比，DRIFT在MathVista、MathVision、MathVerse、WeMath、LogicVista上分别提升1.2、1.6、1.9、5.2、1.6分。作者认为，DRIFT不直接插值权重，而是在多模态SFT中把梯度轻推向推理方向，既强化推理信号又不破坏视觉-语言对齐，因此在参数空间差异大的模型族上更稳健。

先验类型消融显示，直接先验φ_DeepSeekR1−φ_Qwen-VL平均47.7，优于层级先验φ_DeepSeekR1−φ_Qwen-Math的45.6，说明与目标模型粒度更匹配的先验迁移效果更好。模块选择与梯度策略消融（图5、图6）表明，Adaptive Grad-Norm训练稳定且优于标准SFT，仅注入ATTN可避免训练尖峰，而其他候选组合在收敛前出现不稳定。

![](/images/de68d064bede9ec337cd7d03e5f9b3f1.png)

逐层与逐模块分析四组合并对的参数差异：左上为逐层L2范数差，左下为逐层余弦相似度，右上为FFN与归一化层的平均L2差，右下为注意力投影Q/K/V/O的平均L2差。读者应看到Qwen变体在参数空间更分散、幅度差异更大，从而理解合并失败的原因。

![](/images/e9a43f421fb67f21aaeae0a439b51367.png)

不同梯度合并策略与SFT基线的训练损失曲线。读者应关注Adaptive Grad-Norm在保持稳定优化的同时优于标准SFT。

![](/images/481589c42437fe9911ccdcc2a571302f.png)

左图对比DRIFT与推理导向训练方法所需的多模态SFT数据量（4K vs >59K），右图展示参数合并在MathVista上的失败与DRIFT约2小时训练达到的竞争力。读者应关注数据量与训练时间的巨大差距下性能仍可比。

![](/images/0cc03447c825d486d24649a26859cc8a.png)

![](/images/2f47964a5e2a1023271cbe71ec041d2b.png)

![](/images/249725bdce464bd9c2e34cac69f019bd.png)

## 论文总结：梯度注入替代参数合并

当参数合并因模型族差异失效时，可将专家参数差作为梯度方向先验，以极小数据与算力稳定提升推理。

## References

Shuai Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wen bin Ge, Sibo Song, Kai Dang, Peng Wang, Shijie Wang, Jun Tang, and 1 others. 2025. **[Qwen2. 5-vl technical report](https://arxiv.org/abs/2502.13923)**. arXiv preprint arXiv:2502.13923.

**Lucas Bandarkar, Benjamin Muller, Pritish Yuvraj, Rui Hou, Nayan Singhal, Hongjiang Lv, and Bing Liu. Layer swapping for zero-shot cross-lingual transfer in large language models**. In The Thirteenth International Conference on Learning Representations.

Mu Cai, Jianwei Yang, Jianfeng Gao, and Yong Jae Lee. 2024. **[Matryoshka multimodal models](https://arxiv.org/abs/2405.17430)**. arXiv preprint arXiv:2405.17430.

Lin Chen, Jinsong Li, Xiaoyi Dong, Pan Zhang, Yuhang Zang, Zehui Chen, Haodong Duan, Jiaqi Wang, Yu Qiao, Dahua Lin, and 1 others. 2024a. **[Are we on the right way for evaluating large vision-language models? arXiv preprint arXiv:2403.20330](https://arxiv.org/abs/2403.20330)**.

**Shiqi Chen, Jinghan Zhang, Tongyao Zhu, Wei Liu, Siyang Gao, Miao Xiong, Manling Li, and Junxian He. Bring reason to vision: Understanding per ception and reasoning through model merging**. In Forty-second International Conference on Machine Learning.

Shiqi Chen, Jinghan Zhang, Tongyao Zhu, Wei Liu, Siyang Gao, Miao Xiong, Manling Li, and Junxian He. 2025a. **Bring reason to vision: Understanding perception and reasoning through model merging**. In Forty-second International Conference on Machine Learning.

Yang Chen, Yufan Shen, Wenxuan Huang, Sheng Zhou, Qunshu Lin, Xinyu Cai, Zhi Yu, Jiajun Bu, Botian Shi, and Yu Qiao. 2025b. **[Learning only with images: Visual reinforcement learning with reasoning, rendering, and visual feedback](https://arxiv.org/abs/2507.20766)**. arXiv preprint arXiv:2507.20766.

Zhe Chen, Weiyun Wang, Yue Cao, Yangzhou Liu, Zhangwei Gao, Erfei Cui, Jinguo Zhu, Shenglong Ye, Hao Tian, Zhaoyang Liu, and 1 others. 2024b. **[Expanding performance boundaries of open-source multimodal models with model, data, and test-time scaling](https://arxiv.org/abs/2412.05271)**. arXiv preprint arXiv:2412.05271.

Zhe Chen, Weiyun Wang, Hao Tian, Shenglong Ye, Zhangwei Gao, Erfei Cui, Wenwen Tong, Kongzhi Hu, Jiapeng Luo, Zheng Ma, and 1 others. 2024c. **[How far are we to gpt-4v? closing the gap to commercial multimodal models with open-source suites](https://arxiv.org/abs/2404.16821)**. arXiv preprint arXiv:2404.16821.

DeepSeek-AI. 2025. **[Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning. Preprint, arXiv:2501.12948](https://arxiv.org/abs/2501.12948)**.

Yihe Deng, Hritik Bansal, Fan Yin, Nanyun Peng, Wei Wang, and Kai-Wei Chang. 2025. **[Openvlthinker: An early exploration to complex vision-language reasoning via iterative self-improvement](https://arxiv.org/abs/2503.17352)**. arXiv preprint arXiv:2503.17352.

Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, and Luke Zettlemoyer. 2023. **Qlora: Efficient finetuning of quantized llms**. Advances in neural information processing systems, 36:10088–10115.

Yuhao Dong, Zuyan Liu, Hai-Long Sun, Jingkang Yang, Winston Hu, Yongming Rao, and Ziwei Liu. 2025. **Insight-v: Exploring long-chain visual reasoning with multimodal large language models**. In Proceedings ofthe Computer Vision and Pattern Recognition Conference, pages 9062–9072.

Haodong Duan, Junming Yang, Yuxuan Qiao, Xinyu Fang, Lin Chen, Yuan Liu, Xiaoyi Dong, Yuhang Zang, Pan Zhang, Jiaqi Wang, and 1 others. 2024. **Vlmevalkit: An open-source toolkit for evaluating large multi-modality models**. In Proceedings ofthe 32nd ACM International Conference on Multimedia, pages 11198–11201.

Peng Gao, Jiaming Han, Renrui Zhang, Ziyi Lin, Shijie Geng, Aojun Zhou, Wei Zhang, Pan Lu, Conghui He, Xiangyu Yue, and 1 others. 2023. **[Llama-adapter v2: Parameter-efficient visual instruction model](https://arxiv.org/abs/2304.15010)**. arXiv preprint arXiv:2304.15010.

Antonio Andrea Gargiulo, Donato Crisostomi, Maria Sofia Bucarelli, Simone Scardapane, Fabrizio Silvestri, and Emanuele Rodola. 2025. **Task singular vectors: Reducing task interference in model merging**. In Proceedings of the Computer Vision and Pattern Recognition Conference, pages 18695–18705.

Tianrui Guan, Fuxiao Liu, Xiyang Wu, Ruiqi Xian, Zongxia Li, Xiaoyu Liu, Xijun Wang, Lichang Chen, Furong Huang, Yaser Yacoob, and 1 others. 2024. **Hallusionbench: an advanced diagnostic suite for entangled language hallucination and visual illusion in large vision-language models**. In Proceedings of the IEEE/CVF conference on computer vision and pattern recognition, pages 14375–14385.

Soufiane Hayou, Nikhil Ghosh, and Bin Yu. 2024. **[Lora+: Efficient low rank adaptation of large models](https://arxiv.org/abs/2402.12354)**. arXiv preprint arXiv:2402.12354.

Muyang He, Yexin Liu, Boya Wu, Jianhao Yuan, Yueze Wang, Tiejun Huang, and Bo Zhao. 2024. **[Efficient multimodal learning from data-centric perspective](https://arxiv.org/abs/2402.11530)**. arXiv preprint arXiv:2402.11530.

Edward J Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen, and 1 others. 2022. **Lora: Low-rank adaptation of large language models. ICLR, 1(2):3**.

Chenyu Huang, Peng Ye, Tao Chen, Tong He, Xiangyu Yue, and Wanli Ouyang. 2024a. **Emr-merging: Tuning-free high-performance model merging**. Advances in Neural Information Processing Systems, 37:122741–122769.

Zixian Huang, Wenhao Zhu, Gong Cheng, Lei Li, and Fei Yuan. 2024b. **Mindmerger: Efficiently boosting llm reasoning in non-english languages**. Advances in.

**Neural Information Processing Systems, 37:34161– 34187**.

**Gabriel Ilharco, Marco Tulio Ribeiro, Mitchell Wortsman, Ludwig Schmidt, Hannaneh Hajishirzi, and Ali Farhadi. Editing models with task arithmetic**. In The Eleventh International Conference on Learning Representations.

Dongsheng Jiang, Yuchen Liu, Songlin Liu, Jin’e Zhao, Hao Zhang, Zhen Gao, Xiaopeng Zhang, Jin Li, and Hongkai Xiong. 2023. **[From clip to dino: Visual encoders shout in multi-modal large language models](https://arxiv.org/abs/2310.08825)**. arXiv preprint arXiv:2310.08825.

Ke Wang, Junting Pan, Weikang Shi, Zimu Lu, Mingjie Zhan, and Hongsheng Li. 2024. **[Measuring multimodal mathematical reasoning with MATH-Vision dataset](https://arxiv.org/abs/2402.14804)**. arXiv preprint arXiv:2402.14804.

Séamus Lankford, Haithem Afli, and Andy Way. 2023. **adaptmllm: Fine-tuning multilingual language models on low-resource languages with integrated llm playgrounds**. Information, 14(12):638.

Hugo Laurençon, Léo Tronchon, Matthieu Cord, and Victor Sanh. 2024. **[What matters when building vision-language models? Preprint, arXiv:2405.02246](https://arxiv.org/abs/2405.02246)**.

Bo Li, Kaichen Zhang, Hao Zhang, Dong Guo, Renrui Zhang, Feng Li, Yuanhan Zhang, Ziwei Liu, and Chunyuan Li. 2024a. **Llava-next: Stronger llms supercharge multimodal capabilities in the wild**.

Bo Li, Yuanhan Zhang, Dong Guo, Renrui Zhang, Feng Li, Hao Zhang, Kaichen Zhang, Yanwei Li, Ziwei Liu, and Chunyuan Li. 2024b. **[Llavaonevision: Easy visual task transfer](https://arxiv.org/abs/2408.03326)**. arXiv preprint arXiv:2408.03326.

Bo Li, Yuanhan Zhang, Dong Guo, Renrui Zhang, Feng Li, Hao Zhang, Kaichen Zhang, Yanwei Li, Ziwei Liu, and Chunyuan Li. 2024c. **[Llavaonevision: Easy visual task transfer](https://arxiv.org/abs/2408.03326)**. arXiv preprint arXiv:2408.03326.

Zhihao Li, Yao Du, Yang Liu, Yan Zhang, Yufang Liu, Mengdi Zhang, and Xunliang Cai. 2024d. **[Ea gle: Elevating geometric reasoning through llm empowered visual instruction tuning](https://arxiv.org/abs/2408.11397)**. arXiv preprint arXiv:2408.11397.

Xinyu Lin, Wenjie Wang, Yongqi Li, Shuo Yang, Fuli Feng, Yinwei Wei, and Tat-Seng Chua. 2024. **Dataefficient fine-tuning for llm-based recommendation**. In Proceedings ofthe 47th international ACM SIGIR conference on research and development in informa tion retrieval, pages 365–374.

Qianchu Liu, Sheng Zhang, Guanghui Qin, Timothy Ossowski, Yu Gu, Ying Jin, Sid Kiblawi, Sam Preston, Mu Wei, Paul Vozila, and 1 others. 2025a. **[X-reasoner: Towards generalizable reasoning across modalities and domains](https://arxiv.org/abs/2505.03981)**. arXiv preprint arXiv:2505.03981.

Ruyang Liu, Chen Li, Yixiao Ge, Thomas H Li, Ying Shan, and Ge Li. 2024. **Bt-adapter: Video conversation is feasible without video instruction tuning**. In Proceedings ofthe IEEE/CVF Conference on Computer Vision and Pattern Recognition, pages 13658– 13667.

Zhiyuan Liu, Yuting Zhang, Feng Liu, Changwang Zhang, Ying Sun, and Jun Wang. 2025b. **[Othink-mr1: Stimulating multimodal generalized reasoning capabilities via dynamic reinforcement learning](https://arxiv.org/abs/2503.16081)**. arXiv preprint arXiv:2503.16081.

Pan Lu, Hritik Bansal, Tony Xia, Jiacheng Liu, Chunyuan Li, Hannaneh Hajishirzi, Hao Cheng, Kai-Wei Chang, Michel Galley, and Jianfeng Gao. 2023. **[Mathvista: Evaluating mathematical reasoning of foundation models in visual contexts](https://arxiv.org/abs/2310.02255)**. arXiv preprint arXiv:2310.02255.

Rui Pan, Xiang Liu, Shizhe Diao, Renjie Pi, Jipeng Zhang, Chi Han, and Tong Zhang. 2024. **Lisa: Layerwise importance sampling for memory-efficient large language model fine-tuning**. Advances in Neural Information Processing Systems, 37:57018–57049.

Pan Lu, Hritik Bansal, Tony Xia, Jiacheng Liu, Chunyuan Li, Hannaneh Hajishirzi, Hao Cheng, Kai-Wei Chang, Michel Galley, and Jianfeng Gao. 2024. **Mathvista: Evaluating mathematical reasoning of foundation models in visual contexts**. In Proceedings of the International Conference on Learning Representations (ICLR).

Runqi Qiao, Qiuna Tan, Guanting Dong, Minhui Wu, Chong Sun, Xiaoshuai Song, Zhuoma GongQue, Shanglin Lei, Zhe Wei, Miaoxuan Zhang, and 1 others. 2024. **[We-math: Does your large multimodal model achieve human-like mathematical reasoning? arXiv preprint arXiv:2407.01284](https://arxiv.org/abs/2407.01284)**.

Leonardo Ranaldi, and Andre Freitas. 2024. **[Self-refine instruction-tuning for aligning reasoning in language models](https://arxiv.org/abs/2405.00402)**. arXiv preprint arXiv:2405.00402.

Neale Ratzlaff, Man Luo, Xin Su, Vasudev Lal, and Phillip Howard. 2025. **Training-free mitigation of language reasoning degradation after multimodal instruction tuning**. In Proceedings ofthe AAAI Symposium Series, volume 5, pages 384–388.

Renrui Zhang, Dongzhi Jiang, Yichi Zhang, Haokun Lin, Ziyu Guo, Pengshuo Qiu, Aojun Zhou, Pan Lu, Kai-Wei Chang, Peng Gao, and Hongsheng Li. 2024. **[Mathverse: Does your multi-modal llm truly see the diagrams in visual math problems? arXiv preprint arXiv:2403.14624](https://arxiv.org/abs/2403.14624)**.

Runqi Qiao, Qiuna Tan, Guanting Dong, Minhui Wu, Chong Sun, Xiaoshuai Song, Zhuoma GongQue, Shanglin Lei, Zhe Wei, Miaoxuan Zhang, and 1 others. 2024. **[We-math: Does your large multimodal model achieve human-like mathematical reasoning? arXiv preprint arXiv:2407.01284](https://arxiv.org/abs/2407.01284)**.

Yuzhang Shang, Mu Cai, Bingxin Xu, Yong Jae Lee, and Yan Yan. 2024. **[Llava-prumerge: Adaptive token reduction for efficient large multimodal models](https://arxiv.org/abs/2403.15388)**. arXiv preprint arXiv:2403.15388.

Vighnesh Subramaniam, Yilun Du, Joshua B Tenenbaum, Antonio Torralba, Shuang Li, and Igor Mordatch. 2025. **[Multiagent finetuning: Self improvement with diverse reasoning chains](https://arxiv.org/abs/2501.05707)**. arXiv preprint arXiv:2501.05707.

Gemini Team, Rohan Anil, Sebastian Borgeaud, Jean-Baptiste Alayrac, Jiahui Yu, Radu Soricut, Johan Schalkwyk, Andrew M Dai, Anja Hauth, Katie Mil lican, and 1 others. 2023. **[Gemini: a family of highly capable multimodal models](https://arxiv.org/abs/2312.11805)**. arXiv preprint arXiv:2312.11805.

Kimi Team, Angang Du, Bohong Yin, Bowei Xing, Bowen Qu, Bowen Wang, Cheng Chen, Chenlin Zhang, Chenzhuang Du, Chu Wei, and 1 others. 2025. **[Kimi-vl technical report](https://arxiv.org/abs/2504.07491)**. arXiv preprint arXiv:2504.07491.

Qwen Team. 2024. **Qvq: To see the world with wisdom**.

Yuxuan Tong, Xiwen Zhang, Rui Wang, Ruidong Wu, and Junxian He. 2024. **Dart-math: Difficulty-aware rejection tuning for mathematical problem-solving**.

Zhongwei Wan, Zhihao Dou, Che Liu, Yu Zhang, Dongfei Cui, Qinjian Zhao, Hui Shen, Jing Xiong, Yi Xin, Yifan Jiang, and 1 others. 2025. **[Srpo: Enhancing multimodal llm reasoning via reflection aware reinforcement learning](https://arxiv.org/abs/2506.01713)**. arXiv preprint arXiv:2506.01713.

Ke Wang, Junting Pan, Weikang Shi, Zimu Lu, Houxing Ren, Aojun Zhou, Mingjie Zhan, and Hongsheng Li. 2024a. **Measuring multimodal mathematical reasoning with math-vision dataset**. Advances in Neural Information Processing Systems, 37:95095–95169.

Peng Wang, Shuai Bai, Sinan Tan, Shijie Wang, Zhihao Fan, Jinze Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, and 1 others. 2024b. **[Qwen2- vl: Enhancing vision-language model’s perception of the world at any resolution](https://arxiv.org/abs/2409.12191)**. arXiv preprint arXiv:2409.12191.

Xiyao Wang, Zhengyuan Yang, Chao Feng, Hongjin Lu, Linjie Li, Chung-Ching Lin, Kevin Lin, Furong Huang, and Lijuan Wang. 2025. **[Sota with less: Mcts-guided sample selection for data-efficient vi sual reasoning self-improvement](https://arxiv.org/abs/2504.07934)**. arXiv preprint arXiv:2504.07934.

Yana Wei, Liang Zhao, Jianjian Sun, Kangheng Lin, Jisheng Yin, Jingcheng Hu, Yinmin Zhang, En Yu, Haoran Lv, Zejia Weng, and 1 others. 2025. **[Open vision reasoner: Transferring linguistic cognitive behavior for visual reasoning](https://arxiv.org/abs/2507.05255)**. arXiv preprint arXiv:2507.05255.

X.AI. 2024. **Grok-2 beta release. https://x.ai/ blog/grok-2. Accessed on: 2024-07-02**.

Xiang Yue, Tianyu Zheng, Yuansheng Ni, Yubo Wang, Kai Zhang, Shengbang Tong, Yuxuan Sun, Botao Yu, Ge Zhang, Huan Sun, Yu Su, Wenhu Chen, and Graham Neubig. 2025. **[MMMU-Pro: A more robust multi-discipline multimodal understanding benchmark](https://arxiv.org/abs/2409.02813)**. arXiv preprint arXiv:2409.02813.

Yijia Xiao, Edward Sun, Tianyu Liu, and Wei Wang. 2024. **[Logicvista: Multimodal llm logical reasoning benchmark in visual contexts](https://arxiv.org/abs/2407.04973)**. arXiv preprint arXiv:2407.04973.

Prateek Yadav, Derek Tam, Leshem Choshen, Colin A Raffel, and Mohit Bansal. 2023. **Ties-merging: Resolving interference when merging models**. Advances in Neural Information Processing Systems, 36:7093–7115.

An Yang, Baosong Yang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Zhou, Chengpeng Li, Chengyuan Li, Dayiheng Liu, Fei Huang, and 1 others. 2024a. **[Qwen2 technical report](https://arxiv.org/abs/2407.10671)**. arXiv preprint arXiv:2407.10671.

An Yang, Beichen Zhang, Binyuan Hui, Bofei Gao, Bowen Yu, Chengpeng Li, Dayiheng Liu, Jianhong Tu, Jingren Zhou, Junyang Lin, Keming Lu, Mingfeng Xue, Runji Lin, Tianyu Liu, Xingzhang Ren, and Zhenru Zhang. 2024b. **[Qwen2.5-math technical report: Toward mathematical expert model via self-improvement](https://arxiv.org/abs/2409.12122)**. arXiv preprint arXiv:2409.12122.

Yi Yang, Xiaoxuan He, Hongkun Pan, Xiyan Jiang, Yan Deng, Xingtao Yang, Haoyu Lu, Dacheng Yin, Fengyun Rao, Minfeng Zhu, and 1 others. 2025. **[R1- onevision: Advancing generalized multimodal reasoning through cross-modal formalization](https://arxiv.org/abs/2503.10615)**. arXiv preprint arXiv:2503.10615.

Le Yu, Bowen Yu, Haiyang Yu, Fei Huang, and Yongbin Li. 2024. **Language models are super mario: Absorbing abilities from homologous models as a free lunch**. In Forty-first International Conference on Machine Learning.

Longhui Yu, Weisen Jiang, Han Shi, Jincheng Yu, Zhengying Liu, Yu Zhang, James T Kwok, Zhenguo Li, Adrian Weller, and Weiyang Liu. 2023. **[Metamath: Bootstrap your own mathematical questions for large language models](https://arxiv.org/abs/2309.12284)**. arXiv preprint arXiv:2309.12284.

Jingyi Zhang, Jiaxing Huang, Huanjin Yao, Shunyu Liu, Xikun Zhang, Shijian Lu, and Dacheng Tao. 2025. **[R1-vl: Learning to reason with multimodal large language models via step-wise group relative policy optimization](https://arxiv.org/abs/2503.12937)**. arXiv preprint arXiv:2503.12937.

Pan Zhang, Xiaoyi Dong, Yuhang Zang, Yuhang Cao, Rui Qian, Lin Chen, Qipeng Guo, Haodong Duan, Bin Wang, Linke Ouyang, and 1 others. 2024a. **[Internlm-xcomposer-2.5: A versatile large vision language model supporting long-contextual input and output](https://arxiv.org/abs/2407.03320)**. arXiv preprint arXiv:2407.03320.

Renrui Zhang, Jiaming Han, Chris Liu, Aojun Zhou, Pan Lu, Yu Qiao, Hongsheng Li, and Peng Gao. 2024b. **Llama-adapter: Efficient fine-tuning of large language models with zero-initialized attention**. In The Twelfth International Conference on Learning Representations.

Yaowei Zheng, Richong Zhang, Junhao Zhang, Yanhan Ye, Zheyan Luo, Zhangchi Feng, and Yongqiang Ma. 2024. **Llamafactory: Unified efficient fine-tuning of 100+ language models**. In Proceedings of the 62nd Annual Meeting ofthe Associationfor Computational Linguistics (Volume 3: System Demonstrations), Bangkok, Thailand. Association for Computational Linguistics.

Jinguo Zhu, Weiyun Wang, Zhe Chen, Zhaoyang Liu, Shenglong Ye, Lixin Gu, Hao Tian, Yuchen Duan, Weijie Su, Jie Shao, and 1 others. 2025. **[Internvl3: Exploring advanced training and test-time recipes for open-source multimodal models](https://arxiv.org/abs/2504.10479)**. arXiv preprint arXiv:2504.10479.

**## A Complete Related Works**.

**## A.1 Multimodal Reasoning in Large Language Models**.

**Following the success of chain-of-thought prompting in enabling large language models (LLMs) to solve complex problems step by step, researchers have increasingly explored whether similar reasoning capabilities exist in multimodal large language models (MLLMs). Among the many domains for evaluation, mathematical reasoning has emerged as one of the most prominent. Lu et al. (2023) introduced MathVista, a visual mathematics benchmark designed to assess the problem-solving abilities of MLLMs on math tasks that require visual understanding. Similarly, Xiao et al. (2024) proposed LogicVista, which evaluates integrated logical reasoning skills over visual concepts. Additional benchmarks, including MathVision (Wang et al., 2024a), MathVerse (Renrui Zhang et al., 2024), and WeMath (Qiao et al., 2024), extend this line of research by covering diverse mathematical problem types and difficulty levels, with a strong emphasis on the vision modality**.

**Many methods have been proposed to enhance the reasoning ability of MLLMs. Ratzlaff et al. (2025); Li et al. (2024d); Ranaldi and Freitas (2024) explore instruction tuning to teach MLLMs to reason over visual concepts. Similarly, Subramaniam et al. (2025); Huang et al. (2024b); Dong et al. (2025) adopt supervised fine-tuning (SFT) to further improve MLLM performance. More recent works (Wan et al., 2025; Liu et al., 2025b;**.

**Chen et al., 2025b) demonstrate that reinforcement learning (RL) approaches can effectively enhance the reasoning capabilities of MLLMs while maintaining strong generalization across diverse tasks. Among these methods, both SFT and RL have shown remarkable potential. SFT is generally lightweight and efficient, but its effectiveness depends heavily on the availability of high-quality, diverse multimodal datasets. RL methods, on the other hand, are less constrained by dataset diversity and can yield robust improvements, though they are more computationally expensive and require substantial resources for training**.

**## A.2 Efficient Fine-Tuning of LLMs**.

**Given the high memory and computational cost of full-parameter fine-tuning, numerous studies have proposed methods to reduce these costs and improve training efficiency. These approaches can generally be divided into parameter-efficient and data-efficient fine-tuning methods**.

**Parameter-Efficient Fine-Tuning. Hu et al. (2022) introduced LoRA, which reduces trainable parameters by injecting and training a low-rank decomposition within the model’s weight matrices. Subsequent works have refined LoRA with various enhancements, including QLoRA (Dettmers et al., 2023), LoRA+ (Hayou et al., 2024), and LiSA (Pan et al., 2024). Another line of work focuses on adapter-based methods, where small trainable modules are inserted into the model while keeping the base parameters frozen. Examples include AdaptMLLM (Lankford et al., 2023), LLaMA-Adapter (Zhang et al., 2024b; Gao et al., 2023), and Bt-Adapter (Liu et al., 2024)**.

**Data-Efficient Fine-Tuning. Another research direction seeks to improve fine-tuning efficiency by carefully curating or compressing the training data. For instance, Lin et al. (2024) propose pruning and selecting representative samples to maximize data utility. He et al. (2024) leverage external MLLMs to select high-quality multimodal data for training. Additionally, methods such as those proposed by Shang et al. (2024) and Cai et al. (2024) reduce the number of visual tokens used for training, thereby accelerating both fine-tuning and inference**.

**Model Merging. An even more efficient alternative, model merging repurposes fine-tuned models by directly combining parameters through simple arithmetic (Ilharco et al.; Yadav et al., 2023; Yu et al., 2024), requiring no additional training or inference cost. Although well studied in vision models (Huang et al., 2024a; Gargiulo et al., 2025), its use in MLLMs remains limited. Recent work, such as BR2V (Chen et al., 2025a), demonstrates the potential of merging for transferring reasoning into multimodal models. Nonetheless, large parameter discrepancies and cross-modal transfer of reasoning remain open challenges. Our work addresses these by injecting reasoning priors from LLMs into MLLMs via gradient space merging**.

**<table><tr><td>Method</td><td>SFT</td><td>RL</td><td>Est. time</td></tr><tr><td>OpenVLThinker-7B (Deng et al., 2025)</td><td>✓</td><td>✗</td><td>&gt;1 day</td></tr><tr><td>R1-OneVision-7B (Yang et al., 2025)</td><td>✓</td><td>✗</td><td>&gt;1 day</td></tr><tr><td>X-REASONER (Liu et al., 2025a)</td><td>✓</td><td>✓</td><td>&gt;2 days</td></tr><tr><td>Ours (DRIFT)</td><td>✓</td><td>✗</td><td>≈2 hrs</td></tr></table>**.

**Table 8: Training schemes and estimated wall-clock cost. Existing methods require at least one day of training, while DRIFT completes in about two hours under comparable hardware**.

**## B Parameter-Space Merging Method Setup**.

**We experiment with several parameter-space merging strategies, where models are combined without additional training by directly manipulating their parameters. The hyper-parameters in Tab. 9 correspond to: (i) λ coefficients that control the interpolation ratio between two models (Ilharco et al.); (ii) α scaling factors used in data-aware reweighting (e.g., in DARE (Yu et al., 2024)); and (iii) for layer swapping (Bandarkar et al.), the number of layers replaced. All hyperparameter choices are sourced from BR2V (Chen et al.)**.

**<table><tr><td>Method</td><td>Hyper-parameters</td></tr><tr><td>Baseline</td><td>-</td></tr><tr><td>Task Arithmetic</td><td> $(\lambda = 0.9, 0.1)$ </td></tr><tr><td>TIES</td><td> $(\lambda = 1.6, \alpha = 0.2)$ </td></tr><tr><td>Dare-TIES</td><td> $(\lambda = 1.6, \alpha = 0.2)$ </td></tr><tr><td>Dare-Linear</td><td> $(\lambda = 1.6, \alpha = 0.2)$ </td></tr><tr><td>Layer Swap</td><td> $(\lambda = 0.9, 0.1, k = 5)$ </td></tr></table>**.

**Table 9: Hyper-parameter setup for different parameterspace merging methods. $( \lambda , \alpha , k )$ denote interpolation ratios, scaling factors, and number of swapped layers, respectively**.

**## C Training Time Comparison**.

**Training efficiency is a critical factor when scaling reasoning-capable MLLMs. Most existing approaches rely on either large-scale supervised finetuning (SFT) with multimodal CoT data or reinforcement learning (RL) on specialized reasoning benchmarks. Both settings typically require multiple days of training on high-end GPU clusters, limiting their practicality for rapid iteration or deployment**.

**!\[\](images/75f5148fd09d1daa1b34863d66a382ffe172583772bbc91ef01bde61d0b4bf0e.jpg) Figure 4: Example prompt used to distill reasoning traces from the ThinkLite model**.

**As summarized in Tab. 8, representative methods such as OpenVLThinker, R1-OneVision, and X-REASONER all involve either full SFT or RL and require more than one day of training**. In contrast, our method, DRIFT, requires only SFT-style training with gradient guidance and completes within roughly two hours under comparable hardware. This dramatic reduction in cost is achieved because DRIFT (i) avoids a huge amount of multimodal CoT data collection, (ii) adds only lightweight gradient-time operations with a precomputed prior, and (iii) leaves the forward pass unchanged.

**In practice, this efficiency means DRIFT can be integrated into existing SFT pipelines with negligible additional overhead, making it far more scalable for both research and production settings**.

**## C.1 Dataset Collection Details**.

**We leverage the ThinkLite (Wang et al., 2025) model to distill multimodal reasoning data on the ThinkLite-VL-Hard-11K dataset. The prompt used to elicit reasoning traces is illustrated in Figure 4**.

**After generating candidate responses, we apply a multi-step filtering process to ensure data quality. First, we verify whether the final answer is enclosed in \boxed{} and matches the ground-truth solution. Second, we check the correctness of the reasoning format enclosed by <think> and </think>. Finally, we retain the highest-quality subset, resulting in 4K verified samples from the original 11K examples**.

**## C.2 Training Loss of Gradient Merging Strategies**.

**We compare training loss curves of different gradient merging strategies against the SFT baseline on the same dataset. As shown in Fig. 5, the Absolute strategy introduces instability, leading to large spikes in the early stages. Grad-Norm reduces this effect but still shows noticeable fluctuations**. In contrast, Grad-Norm with Adaptive α closely follows the stable SFT baseline while yielding improved convergence.

**• Absolute: $\tilde { g } ~ = ~ g + \alpha \Delta$ , directly pulling weights toward the reasoning prior**.

**• Grad-Norm: $\begin{array} { r } { \tilde { g } = g + \alpha \| g \| \frac { \Delta } { \| \Delta \| } } \end{array}$ , aligning updates with the direction of $\Delta$ while preserving the gradient magnitude of $g .$**.

**• Grad-Norm w/ Adaptive α: $\tilde { g } ~ = ~ g +$ $\alpha ^ { \prime } \Vert \boldsymbol { g } \Vert \frac { \Delta } { \Vert \Delta \Vert }$ , where $\begin{array} { r } { \alpha ^ { \prime } = \alpha \cdot \frac { 1 + \cos ( g , \Delta ) } { 2 } } \end{array}$ adapts the strength based on gradient–delta alignment**.

**## D Training Loss of Gradient Merging Candidates**.

**We compare the training loss curves of different gradient merging candidates against the SFT baseline on the same dataset. As shown in Fig. 6, merging on {ATTN} yields the most stable curve without spikes, while all other variants exhibit noticeable fluctuations in the early training stage. For clarity, we also plot the loss in log scale and zoom in around the spike region to highlight differences across methods:**.

**!\[\](images/bf7e98d764cd7f8700c4efad8e6bd2c78fcf88cb4f07559b9f8d24b1054d94d8.jpg) Figure 5: Training loss curves for different gradient merging strategies compared with the SFT baseline. Adaptive Grad-Norm achieves stable optimization while improving performance over standard SFT**.

**!\[\](images/e67dbfdb367f0bb393c01b0d33ed0cbcb857d51fabfc4309cd00454fa3f6e374.jpg) Figure 6: Training loss curves for gradient merging candidates compared with the SFT baseline. The {ATTN} strategy avoids training spikes, while other candidates show instability before convergence**.

**• {ATTN + MLP + Norm}**.

**$\mathrm { \{ A T T N + M L P + N o r m + L M H e a d \} }$**.

**## D.1 Ablation on the Types of Priors**.

**In the main paper, we define the directional prior as the parameter difference between a text-only reasoning model and its multimodal variant:**.

**$$ \Delta = \phi_ {\text { reason }} - \phi_ {\mathrm{VL}}.\tag{4} $$**.

**This $\Delta$ captures the reasoning direction and serves as the guidance signal for gradient modulation during fine-tuning**.

**To further understand the impact of prior choice, we examine alternative constructions of $\Delta$ . Specifically, for DeepSeekR1-Qwen-Distill-7B, we test two variants: (i) a direct prior computed as the difference between the reasoning model and its multimodal variant, and (ii) a hierarchical prior derived between the reasoning expert (DeepSeekR1-Qwen-Distill-7B) and the base model used during its fine-tuning (Qwen-Math-7B). The results in Tab. 10 show that the direct prior generally achieves higher and more consistent improvements across benchmarks, suggesting that the reasoning direction from a distilled expert (DeepSeekR1-Qwen-Distill-7B) more effectively aligns with multimodal training gradients**. In contrast, the hierarchical prior (DeepSeekR1 vs. Qwen-Math) provides smaller gains, possibly because it encodes earlier-stage reasoning behaviors less compatible with multimodal features. These findings highlight that the choice of reasoning prior directly affects transfer quality, and the most effective priors could be those closely matched to the target model’s reasoning granularity.

**Table 10: Ablation on types of reasoning priors. We compare different constructions of the reasoning prior ∆ under the DRIFT framework on multimodal reasoning benchmarks. Results are reported on MathVista, MathVision, MathVerse, WeMath (strict/loose), and LogicVista. Best results are in bold, and improvements relative to the SFT baseline are shown as subscripts in green (+) or red (–)**.

**<table><tr><td rowspan="2">Reasoning Prior  $\Delta$ </td><td rowspan="2">MathVista</td><td rowspan="2">MathVision</td><td rowspan="2">MathVerse</td><td colspan="2">WeMath</td><td rowspan="2">LogicVista</td><td rowspan="2">Avg.</td></tr><tr><td>strict</td><td>loose</td></tr><tr><td> $\phi_{\text{DeepSeekR1}} - \phi_{\text{Qwen-VL}}$ </td><td>69.9+2.3</td><td>26.6+1.5</td><td>43.9+0.8</td><td>38.5+2.5</td><td>60.2+1.8</td><td>47.2+3.4</td><td>47.7+2.1</td></tr><tr><td> $\phi_{\text{DeepSeekR1}} - \phi_{\text{Qwen-Math}}$ </td><td>67.6</td><td>25.1</td><td>43.1</td><td>36.0</td><td>58.4</td><td>43.8</td><td>45.6</td></tr></table>**.

**## E Dataset Construction Details**.

**We provide a complete description of the dataset construction pipeline for reproducibility. The pipeline proceeds as follows:**.

**1. Source data. We start from ThinkLite-VL-Hard-11K (Wang et al., 2025), which contains 11K high-quality image–question pairs without reasoning chains**.

**2. CoT distillation. We use the ThinkLite-VL-7B model to generate chain-of-thought (CoT) reasoning traces for each sample**.

**3. Format filtering. We remove samples that do not follow the <think>...</think> \boxed{answer} format**.

**4. Correctness filtering. We remove samples where the boxed answer does not match the ground-truth solution**.

**After filtering, we retain 4K verified samples from the original 11K. All filtering uses publicly released ThinkLite code. We will release the filtering scripts, final 4K dataset, and configuration files to ensure full reproducibility**.

**Building on our findings, several directions remain open for exploration. First, extending DRIFT beyond mathematical and logical reasoning to domains such as scientific understanding, embodied perception, and real-world decision-making would test its generality. Second, developing adaptive strategies that dynamically select or combine reasoning priors, rather than relying on a fixed direction, could improve robustness when transferring across diverse tasks. Third, integrating DRIFT with reinforcement learning or preference optimization may further enhance reasoning without sacrificing multimodal grounding. Finally, improving interpretability of injected reasoning signals, through visualization or attribution, would provide stronger insights into how reasoning knowledge is transferred, fostering trust and transparency in multimodal systems**.

**This work highlights a lightweight path for transferring reasoning abilities from text-only experts to multimodal models, offering efficiency benefits and reduced reliance on costly multimodal supervision. By lowering the resource barrier, DRIFT may help democratize access to multimodal reasoning systems in academic and industrial settings. However, transferring reasoning across domains also raises important considerations. First, biases embedded in text-only experts may propagate into multimodal models, amplifying inaccuracies or cultural biases in downstream tasks. Second, more capable multimodal reasoning systems may be misused in sensitive domains such as surveillance, misinformation generation, or automated decision-making, where reliability and transparency are critical. Third, although DRIFT reduces compute costs, it still benefits institutions with access to pretrained reasoning experts, potentially reinforcing existing inequities in model development**.


