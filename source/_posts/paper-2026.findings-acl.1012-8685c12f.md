---

title: "JX4MEI: Multimodal Semantically-Enhanced LLM for Joint Multimodal Emotion-Intent Explanation and Classification"

date: "2027-01-01"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "多模态情感分析", "意图识别", "可解释性", "多模态大模型", "Q-Former"]

slug: "paper-2026.findings-acl.1012-8685c12f"

description: "提出JX4MEI联合情绪-意图解释与分类任务，构建15,461条三模态基准XMEI-dataset，并以字幕作语义查询的LQ-Former实现SOTA。"

authors: "Yijie Huang；Xiaocui Yang；Shi Feng；Daling Wang；Yifei Zhang；Ning Yuan；Zhuoyue Jia；Wen Zhang"

location_type: "Affiliation"

affil_city: ["Shenyang"]

corresponding_city: "Shenyang"

affiliation_name: "Northeastern University"

---

本文提出联合多模态情绪-意图解释与分类任务JX4MEI，要求模型在预测情绪与意图的同时生成二者为何共现的解释。为此构建15,461条文本、音频、视觉三模态样本的XMEI-dataset，经三阶段思维链生成与严格人工精修；并提出XMEI-Qwen，以模态专属字幕作为语义查询的LQ-Former替代随机可学习查询，在六项解释指标与JRBM联合分类指标上均刷新SOTA。

> [论文](https://aclanthology.org/2026.findings-acl.1012/)　[代码](https://github.com/OrangeYeah1027/JX4MEI)

## 研究背景与问题

多模态情感计算近年从单一模态走向文本、音频、视觉联合建模，多模态大模型也推动了情感分析范式转变。但现有系统大多把情绪识别与意图检测当作两个独立任务，或只做联合分类，回答“是什么”而忽略“为什么”。Minsky早已指出情绪本身是意图的传达者，二者在真实交流中紧密耦合；在心理健康咨询等高风险场景中，系统必须区分愤怒源于抱怨意图还是求助意图，才能给出恰当回应。现有基准要么只提供联合分类标签（如MC-EIU），要么只解释情绪而忽略意图，缺少同时解释情绪、意图及其因果关联的大规模数据，这正是本文工作的切入点。

## 方法：字幕作语义查询的LQ-Former融合

输入为视频V、音频A、文本T与统一任务指令I_task，输出为包含情绪类别、意图类别与联合解释的单一序列Y。视觉经冻结CLIP ViT-L提取帧级空间特征与块级时间特征并拼接，音频经冻结HUBERT-L加池化编码；LQ-Former以各模态专属字幕编码为语义查询，通过交叉注意力蒸馏出语义对齐的增强特征；增强后的视觉、音频特征与文本特征投影到LLM空间，经三模态对比损失对齐后拼接为软提示，由LoRA微调的Qwen2.5-7B-Instruct自回归生成结构化输出。

### 三阶段CoT+人工精修数据构建

在MC-EIU分类标签基础上扩充解释：先用Qwen2.5-VL-7B、Qwen2-Audio-7B与QwQ-32B-AWQ做三阶段思维链生成，依次完成模态中心感知、任务导向推理与协同解释合成；感知阶段只允许描述可观察行为，禁止情绪形容词与意图关键词以防泄漏；每阶段后接GPT-5自动清洗以阻断错误传播；最后由五名研究生按连贯性、正确性、相关性三项标准人工改写并裁决因果分歧，采用拒绝优先策略剔除约15%候选样本，Fleiss' Kappa达0.82。

### LQ-Former语义查询融合

针对标准Q-Former随机可学习查询缺乏语义、简单投影易引入噪声的问题，LQ-Former把模态专属字幕（如“颤抖的声音”）经文本编码器转为语言感知查询Q_L，再以交叉注意力对模态特征F_m的键值投影进行定向蒸馏，得到语义落地的增强表示F_m'。字幕严格限定为客观可观察线索并排除情绪与意图标签，既提供显式先验又不造成标签泄漏，使下游因果解释生成更易聚焦关键证据。

### 统一生成式任务建模

将JX4MEI形式化为结构化生成：以模板“用户情绪为<C_emo>，意图为<C_int>，深层原因是{E}”作为真值目标，模型在指令条件下自回归生成整段序列，分类通过正确预测情绪与意图词元实现，解释通过重构解释词元实现，二者共享同一交叉熵生成损失，避免多任务头之间的目标冲突。

### LoRA微调与对比对齐

仅训练LoRA适配器（rank=64）、LQ-Former与投影层，冻结CLIP、HUBERT与LLM主干；引入三模态对比损失提升视觉、音频、文本在LLM嵌入空间的对齐，最终目标为生成损失与对比损失的加权和，兼顾模态对齐与连贯输出。

![](/images/f209db98800aa5ada95b6bcafe1d8dbf.png)

XMEI-Qwen整体架构：冻结多模态编码器、LQ-Former模态增强、LoRA微调的Qwen2.5-7B-Instruct融合与生成。读者应关注字幕如何经LQ-Former注入视觉与音频特征，再与文本特征拼接为软提示。

![](/images/a616dfbc56e9151a9ac720bc39757aec.png)

XMEI-dataset三阶段构建流水线：语义增强信息生成（三阶段CoT）、自动过滤（GPT-5清洗）、人工专家精修（改写与裁决）。读者应关注每阶段之间的清洗环节如何阻断错误传播，以及人工精修如何剔除约15%候选样本。

## 实验：六项自动指标与LLM细粒度评分双维度全面领先

### 数据集与 Benchmark

- XMEI-dataset：15,461条多模态样本，覆盖7类情绪与9类意图，含文本、音频、视觉三模态及情绪/意图/联合三层解释，按说话人划分训练80%、验证10%、测试10%

- 基线覆盖仅音频+文本（SALMONN、PandaGPT、Qwen-Audio）、仅视觉+文本（Valley、VideoChat、Video-LLaMA/2、Video-LLaVA、Video-ChatGPT、MiniGPT-4/v2）与三模态（PandaGPT、Emotion-LLaMA、AffectGPT）三类

### 实验方法

所有基线均使用官方实现并在XMEI-dataset训练集上完整微调，以保证公平比较。主实验分两条线：解释质量用BLEU-4、ROUGE-L、METEOR、BERTScore、BLEURT、CIDEr六项自动指标衡量与真值的词汇及语义相似度，并用Gemini 3.0 Pro作为客观裁判，在0到1连续尺度上对四个任务特定维度与四个通用质量维度打分；分类准确率采用MEIJU'25挑战赛的联合识别平衡指标JRBM，即情绪与意图Micro-F1的调和平均，标签从生成文本中解析得到。XMEI-Qwen以Qwen2.5-7B-Instruct为骨干，视觉编码器为CLIP ViT-L，声学编码器为HUBERT-L，LoRA秩为64，全局batch size为128，AdamW学习率2e-5，在4张NVIDIA A800上训练。

### 实验指标与参数设置

**评测指标**：BLEU-4：解释文本与真值的n-gram精确匹配度；ROUGE-L：最长公共子序列召回，衡量内容覆盖；METEOR：考虑同义词与词序的召回加权F值；BERTScore：基于上下文嵌入的语义相似度；BLEURT：学习式文本生成质量评估分数；CIDEr：面向多参考的共识加权n-gram相似度；Gemini 3.0 Pro评分：0-1连续尺度，含四个任务特定维度与四个通用质量维度；JRBM：情绪与意图Micro-F1的调和平均，衡量联合分类平衡性能

**参数设置**：LoRA rank=64；全局batch size=128；优化器AdamW，学习率2e-5；4张NVIDIA A800 GPU；训练/验证/测试按说话人划分为80%/10%/10%。

### 实验结果与分析

解释生成上XMEI-Qwen在六项自动指标全面领先：BLEU-4 0.2415、ROUGE-L 0.5528、METEOR 0.5386、BERTScore 0.8692、BLEURT -0.3541、CIDEr 0.6284。相对最强基线AffectGPT（0.2158/0.5193/0.5142/0.8366/-0.3852/0.6021），BLEU-4提升约0.026、CIDEr提升约0.026、BERTScore提升约0.033，且AffectGPT同样基于Qwen2.5但缺少语义引导，说明增益主要来自LQ-Former而非骨干模型。LLM细粒度评分显示XMEI-Qwen在通用质量与任务特定维度均居首，Emotion Clue与Intent Clue高分表明解释扎根于可观察的多模态证据，Reason Overlap领先说明其准确捕捉情绪到意图的因果链，证明性能并非表面模仿而是多模态理解与逻辑推理的真实提升。分类上JRBM达0.7043，刷新SOTA，说明高质量解释建立在更强的联合预测能力之上。

论文正文未给出独立消融表；但通过AffectGPT（同为Qwen2.5骨干却无语义引导）与Our(A+T)、Our(V+T)等变体的对比，间接验证了LQ-Former语义查询与三模态融合各自的贡献。

![](/images/37e66eaadb639032f77b02bd966a3436.png)

语义引导可视化：标准Q-Former注意力易被背景干扰（如红衣服、彩色刀具），LQ-Former按字幕描述精确落位到对应视觉区域。读者应对比中间与右侧注意力热图，理解字幕查询带来的定位精度提升。

![](/images/4137391a1b759a4168d509c38b78e128.png)

![](/images/4f33cccdfb87d126d20ffb7fdca952fd.png)

![](/images/ef328ec9f559b46457623acc9764463a.png)

These captions, rich in semantic

![](/images/e585f54a980cd841e245a712e01ded17.png)

![](/images/008245bdac253995a3bdce9675efe59c.png)

![](/images/dc3aa045d8bab0abff5995506db6a8bb.png)

## 论文总结：首个联合解释基准与语义查询融合

在多模态融合中，用模态专属的客观字幕作为语义查询替代随机可学习查询，可在不引入标签泄漏的前提下显著提升细粒度推理与解释质量。

## References

Shuai Bai, Keqin Chen, Xuejing Liu, Jialin Wang, Wenbin Ge, Sibo Song, Kai Dang, Peng Wang, Shijie Wang, Jun Tang, and 1 others. 2025. **[Qwen2. 5-vl technical report](https://arxiv.org/abs/2502.13923)**. arXiv preprint arXiv:2502.13923.

Carlos Busso, Murtaza Bulut, Chi-Chun Lee, Abe Kazemzadeh, Emily Mower, Samuel Kim, Jean nette N Chang, Sungbok Lee, and Shrikanth S Narayanan. 2008. **Iemocap: Interactive emotional dyadic motion capture database. Language resources and evaluation, 42(4):335–359**.

Jun Chen, Deyao Zhu, Xiaoqian Shen, Xiang Li, Zechun Liu, Pengchuan Zhang, Raghuraman Krishnamoorthi, Vikas Chandra, Yunyang Xiong, and Mohamed Elhoseiny. 2023. **[Minigpt-v2: large language model as a unified interface for vision-language multi-task learning](https://arxiv.org/abs/2310.09478)**. arXiv preprint arXiv:2310.09478.

Zebang Cheng, Zhi-Qi Cheng, Jun-Yan He, Kai Wang, Yuxiang Lin, Zheng Lian, Xiaojiang Peng, and Alexander Hauptmann. 2024a. **Emotion-llama: Mul timodal emotion recognition and reasoning with instruction tuning**. Advances in Neural Information Processing Systems, 37:110805–110853.

Zesen Cheng, Sicong Leng, Hang Zhang, Yifei Xin, Xin Li, Guanzheng Chen, Yongxin Zhu, Wenqi Zhang, Ziyang Luo, Deli Zhao, and 1 others. 2024b. **[Videollama 2: Advancing spatial-temporal modeling and audio understanding in video-llms](https://arxiv.org/abs/2406.07476)**. arXiv preprint arXiv:2406.07476.

Yunfei Chu, Jin Xu, Qian Yang, Haojie Wei, Xipin Wei, Zhifang Guo, Yichong Leng, Yuanjun Lv, Jinzheng He, Junyang Lin, and 1 others. 2024. **[Qwen2-audio technical report](https://arxiv.org/abs/2407.10759)**. arXiv preprint arXiv:2407.10759.

Yunfei Chu, Jin Xu, Xiaohuan Zhou, Qian Yang, Shil iang Zhang, Zhijie Yan, Chang Zhou, and Jingren Zhou. 2023. **[Qwen-audio: Advancing universal audio understanding via unified large-scale audiolanguage models](https://arxiv.org/abs/2311.07919)**. arXiv preprint arXiv:2311.07919.

Ringki Das, and Thoudam Doren Singh. 2023. **Mul timodal sentiment analysis: a survey of methods, trends, and challenges**. ACM Computing Surveys, 55(13s):1–38.

Anxhelo Diko, Ting Wang, Wassim Swaileh, Shiyan Sun, and Ioannis Patras. 2024. **Rewind: Understanding long videos with instructed learnable memory. 2025 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pages 13734–13743**.

Gunning D Aha DW. 2019. **Darpa’s explainable artifi cial intelligence program. AI Mag, 40(2):44**.

Joseph L Fleiss. 1971. **Measuring nominal scale agreement among many raters. Psychological bulletin, 76(5):378**.

Google DeepMind. 2025. **Introducing Gemini 3: A new era of intelligence**.

Jonathan Herzig, Guy Feigenblat, Michal Shmueli-Scheuer, David Konopnicki, Anat Rafaeli, Daniel Altman, and David Spivak. 2016. **Classifying emotions in customer support dialogues in social media**. In Proceedings of the 17th annual meeting of the special interest group on discourse and dialogue, pages 64–73.

Wei-Ning Hsu, Benjamin Bolte, Yao-Hung Hubert Tsai, Kushal Lakhotia, Ruslan Salakhutdinov, and Abdelrahman Mohamed. 2021. **Hubert: Self-supervised speech representation learning by masked prediction of hidden units**. IEEE/ACM transactions on audio, speech, and language processing, 29:3451–3460.

Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, and Weizhu Chen. 2022. **Lora: Low-rank adaptation of large language models**. In International Conference on Learning Representations (ICLR).

Hui Lee, Singh Suniljit, and Yong Siang Ong. 2025. **[Dynamic multimodal sentiment analysis: Leveraging cross-modal attention for enabled classification](https://arxiv.org/abs/2501.08085)**. arXiv preprint arXiv:2501.08085.

Bo Li, Hao Zhang, Kaichen Zhang, Dong Guo, Yuanhan Zhang, Renrui Zhang, Feng Li, Ziwei Liu, and Chunyuan Li. 2024. **Llava-next: What else influences visual instruction tuning beyond data?**.

Junnan Li, Dongxu Li, Silvio Savarese, and Steven Hoi. 2023a. **Blip-2: Bootstrapping language-image pretraining with frozen image encoders and large language models**. In International conference on machine learning, pages 19730–19742. PMLR.

KunChang Li, Yinan He, Yi Wang, Yizhuo Li, Wenhai Wang, Ping Luo, Yali Wang, Limin Wang, and Yu Qiao. 2023b. **[Videochat: Chat-centric video understanding](https://arxiv.org/abs/2305.06355)**. arXiv preprint arXiv:2305.06355.

Yanran Li, Hui Su, Xiaoyu Shen, Wenjie Li, Ziqiang Cao, and Shuzi Niu. 2017. **[Dailydialog: A manually labelled multi-turn dialogue dataset](https://arxiv.org/abs/1710.03957)**. arXiv preprint arXiv:1710.03957.

Zheng Lian, Haoyu Chen, Lan Chen, Haiyang Sun, Licai Sun, Yong Ren, Zebang Cheng, Bin Liu, Rui Liu, Xiaojiang Peng, and 1 others. 2025. **[Affectgpt: A new dataset, model, and benchmark for emotion understanding with multimodal large language models](https://arxiv.org/abs/2501.16566)**. arXiv preprint arXiv:2501.16566.

Zheng Lian, Haiyang Sun, Licai Sun, Kang Chen, Mngyu Xu, Kexin Wang, Ke Xu, Yu He, Ying Li, Jinming Zhao, and 1 others. 2023a. **Mer 2023: Multi-label learning, modality robustness, and semisupervised learning**. In Proceedings ofthe 31st ACM international conference on multimedia, pages 9610– 9614.

Zheng Lian, Haiyang Sun, Licai Sun, Hao Gu, Zhuofan Wen, Siyuan Zhang, Shun Chen, Mingyu Xu, Ke Xu, Kang Chen, and 1 others. 2023b. **[Explain able multimodal emotion recognition](https://arxiv.org/abs/2306.15401)**. arXiv preprint arXiv:2306.15401.

Zheng Lian, Haiyang Sun, Licai Sun, Zhuofan Wen, Siyuan Zhang, Shun Chen, Hao Gu, Jinming Zhao, Ziyang Ma, Xie Chen, and 1 others. 2024. **Mer 2024: Semi-supervised learning, noise robustness, and open-vocabulary multimodal emotion recogni tion**. In Proceedings ofthe 2nd International Work shop on Multimodal and Responsible Affective Computing, pages 41–48.

Bin Lin, Yang Ye, Bin Zhu, Jiaxi Cui, Munan Ning, Peng Jin, and Li Yuan. 2023. **[Video-llava: Learning united visual representation by alignment before projection](https://arxiv.org/abs/2311.10122)**. arXiv preprint arXiv:2311.10122.

Haotian Liu, Chunyuan Li, Qingyang Wu, and Yong Jae Lee. 2023. **Visual instruction tuning**. Advances in neural information processing systems, 36:34892– 34916.

Rui Liu, Haolin Zuo, Zheng Lian, Xiaofen Xing, Björn W Schuller, and Haizhou Li. 2024. **[Emotion and intent joint understanding in multimodal con versation: A benchmarking dataset](https://arxiv.org/abs/2407.02751)**. arXiv preprint arXiv:2407.02751.

Ruipu Luo, Ziwang Zhao, Min Yang, Junwei Dong, Da Li, Pengcheng Lu, Tao Wang, Linmei Hu, Minghui Qiu, and Zhongyu Wei. 2023. **[Valley: Video assistant with large language model enhanced ability](https://arxiv.org/abs/2306.07207)**. arXiv preprint arXiv:2306.07207.

Muhammad Maaz, Hanoona Rasheed, Salman Khan, and Fahad Shahbaz Khan. 2023. **[Video-chatgpt: Towards detailed video understanding via large vision and language models](https://arxiv.org/abs/2306.05424)**. arXiv preprint arXiv:2306.05424.

Adyasha Maharana, Quan Hung Tran, Franck Dernoncourt, Seunghyun Yoon, Trung Bui, Walter Chang, and Mohit Bansal. 2022. **Multimodal intent discovery from livestream videos**. In Findings ofthe Associationfor Computational Linguistics: NAACL 2022, pages 476–489.

M. Minsky. 1986. **The Society of Mind. Touchstone book. Simon and Schuster**.

OpenAI. 2025. **Introducing GPT-5**.

Soujanya Poria, Devamanyu Hazarika, Navonil Majumder, Gautam Naik, Erik Cambria, and Rada Mihalcea. 2018. **[Meld: A multimodal multi-party dataset for emotion recognition in conversations](https://arxiv.org/abs/1810.02508)**. arXiv preprint arXiv:1810.02508.

Qwen Team. 2025. **Qwq-32b: Embracing the power of reinforcement learning**.

Alec Radford, Jong Wook Kim, Chris Hallacy, Aditya Ramesh, Gabriel Goh, Sandhini Agarwal, Girish Sastry, Amanda Askell, Pamela Mishkin, Jack Clark, and 1 others. 2021. **Learning transferable visual models from natural language supervision**. In International conference on machine learning, pages 8748–8763. PmLR.

Eva Sharma, and Munmun De Choudhury. 2018. **Mental health support and its relationship to linguistic accommodation in online communities**. In Proceedings ofthe 2018 CHI conference on humanfactors in computing systems, pages 1–13.

Gopendra Vikram Singh, Mauajama Firdaus, Asif Ekbal, and Pushpak Bhattacharyya. 2022. **Emoint-trans: A multimodal transformer for identifying emotions and intents in social conversations**. IEEE/ACM Transactions on Audio, Speech, and Language Processing, 31:290–300.

Yixuan Su, Tian Lan, Huayang Li, Jialu Xu, Yan Wang, and Deng Cai. 2023. **[Pandagpt: One model to instruction-follow them all](https://arxiv.org/abs/2305.16355)**. arXiv preprint arXiv:2305.16355.

Changli Tang, Wenyi Yu, Guangzhi Sun, Xianzhao Chen, Tian Tan, Wei Li, Lu Lu, Zejun Ma, and Chao Zhang. 2023. **[Salmonn: Towards generic hearing abilities for large language models](https://arxiv.org/abs/2310.13289)**. arXiv preprint arXiv:2310.13289.

Lin Wang, Xiaocui Yang, Shi Feng, Daling Wang, Yifei Zhang, and Zhitao Zhang. 2025a. **Generative emotion cause explanation in multimodal conversations**. In Proceedings ofthe 2025 International Conference on Multimedia Retrieval, pages 1394–1403.

Weiyun Wang, Zhangwei Gao, Lixin Gu, Hengjun Pu, Long Cui, Xingguang Wei, Zhaoyang Liu, Linglin Jing, Shenglong Ye, Jie Shao, and 1 others. 2025b. **[Internvl3. 5: Advancing open-source multimodal models in versatility, reasoning, and efficiency](https://arxiv.org/abs/2508.18265)**. arXiv preprint arXiv:2508.18265.

Jason Wei, Xuezhi Wang, Dale Schuurmans, Maarten Bosma, Fei Xia, Ed Chi, Quoc V Le, Denny Zhou, and 1 others. 2022. **Chain-of-thought prompting elicits reasoning in large language models**. Advances in neural information processing systems, 35:24824– 24837.

Anuradha Welivita, Yubo Xie, and Pearl Pu. 2020. **[Finegrained emotion and intent learning in movie dialogues](https://arxiv.org/abs/2012.13624)**. arXiv preprint arXiv:2012.13624.

Xingle Xu, Shi Feng, Daling Wang, Yifei Zhang, and Xiaocui Yang. 2025a. **Enhancing zero-shot emotion perception in conversation through the internal-toexternal chain-of-thought**. In International Conference on Database Systems for Advanced Applications, pages 209–224. Springer.

**Xingle Xu, Yongkang Liu, Dexian Cai, Shi Feng, Xiaocui Yang, Daling Wang, and Yifei Zhang. 2025b**.

**[Molan: A unified modality-aware noise dynamic editing framework for multimodal sentiment analysis](https://arxiv.org/abs/2508.09145)**. arXiv preprint arXiv:2508.09145.

Qwen An Yang, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chengyuan Li, Dayiheng Liu, Fei Huang, Guanting Dong, Haoran Wei, Huan Lin, Jian Yang, Jianhong Tu, Jianwei Zhang, Jianxin Yang, Jiaxin Yang, Jingren Zhou, Junyang Lin, and 25 others. 2024. **Qwen2.5 technical report. ArXiv, abs/2412.15115**.

Duzhen Zhang, Yahan Yu, Jiahua Dong, Chenxing Li, Dan Su, Chenhui Chu, and Dong Yu. 2024. **[Mmllms: Recent advances in multimodal large language models](https://arxiv.org/abs/2401.13601)**. arXiv preprint arXiv:2401.13601.

Hang Zhang, Xin Li, and Lidong Bing. 2023. **[Videollama: An instruction-tuned audio-visual language model for video understanding](https://arxiv.org/abs/2306.02858)**. arXiv preprint arXiv:2306.02858.

Hanlei Zhang, Hua Xu, Xin Wang, Qianrui Zhou, Shaojie Zhao, and Jiayan Teng. 2022. **Mintrec: A new dataset for multimodal intent recognition**. In Proceedings ofthe 30th ACM international conference on multimedia, pages 1688–1697.

Jinming Zhao, Tenggan Zhang, Jingwen Hu, Yuchen Liu, Qin Jin, Xinchao Wang, and Haizhou Li. 2022. **[M3ed: Multi-modal multi-scene multilabel emotional dialogue database](https://arxiv.org/abs/2205.10237)**. arXiv preprint arXiv:2205.10237.

Deyao Zhu, Jun Chen, Xiaoqian Shen, Xiang Li, and Mohamed Elhoseiny. 2023. **[Minigpt-4: Enhancing vision-language understanding with advanced large language models](https://arxiv.org/abs/2304.10592)**. arXiv preprint arXiv:2304.10592.

Haolin Zuo, Rui Liu, Jinming Zhao, Guanglai Gao, and Haizhou Li. 2023. **Exploiting modality-invariant feature for robust multimodal emotion recognition with missing modalities**. In ICASSP 2023 – IEEE International Conference on Acoustics, Speech and Signal Processing, pages 1–5. IEEE.

**## A Detailed Comparison with Existing Datasets**.

**Table 7 provides a detailed comparison of our XMEI-dataset with several mainstream benchmarks in the field of sentiment analysis. The comparison highlights a critical gap in the field: prior datasets either focus on joint emotion-intent classification without explanations (Singh et al., 2022; Liu et al., 2024) or provide explanations for emotion only, neglecting intent (Cheng et al., 2024a; Lian et al., 2025). Our XMEI-dataset is the first to address this gap by providing joint explanations for both emotion and intent within a multimodal (Text, Audio, Video) framework. This makes it a unique and essential resource for advancing research on explainable sentiment analysis**.

**## B Prompts for Semantic-Enhanced Information Generation**.

**The following are the prompts used in our threestage Chain-of-Thought (CoT) strategy. Text enclosed in <angle brackets> or {curly braces} are placeholders that are programmatically replaced with the relevant model outputs or groundtruth labels during the generation process**.

**## B.1 Stage 1: Modality-Centric Perception Prompts**.

**In the first stage, our primary objective is to extract objective, high-fidelity descriptions of the multimodal inputs to serve as the foundation for subsequent reasoning. Crucially, to prevent data leakage and circular reasoning, we enforce strict constraints in the prompts. The specialized models (Qwen2.5-VL for video, Qwen2-Audio for audio, and the QWQ for text analysis) are explicitly instructed to describe only observable physical, acoustic, and linguistic features, and are strictly prohibited from using high-level emotional adjectives (e.g., “happy”, “angry”) or intent-related keywords**.

**The detailed prompts for each modality, including the specific negative constraints, are presented in Table 6. These objective captions are subsequently used both as the context for the reasoning stages (Stage 2 & 3) and as the semantic queries for the LQ-Former in our XMEI-LLaMA model**.

**## B.2 Stage 2: Task-Oriented Reasoning Prompts**.

**In the second stage, we leverage the reasoning capabilities of the QwQ model to generate the intermediate rationales. We provide the model with the objective descriptions generated in Stage 1 along with the ground-truth classification labels (emotion or intent). The model is prompted to perform abductive reasoning: given the observations (multimodal descriptions) and the conclusion (label), it must articulate the logical chain that connects them. We conduct emotion reasoning and intent reasoning separately in this stage to ensure that the model captures the distinct causal factors for each psychological state before synthesizing them**.


