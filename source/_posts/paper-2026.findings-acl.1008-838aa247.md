---

title: "Where meaning lives: Layer-wise accessibility of psycholinguistic features in encoder and decoder language models"

date: "2026-12-31"

year: "2026"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "层间探针", "心理语言学特征", "嵌入提取", "编码器-解码器", "可解释性"]

slug: "paper-2026.findings-acl.1008-838aa247"

description: "跨10个编码器/解码器模型与58个心理语言学特征的逐层探针研究：意义定位受嵌入提取方式与架构共同塑造。"

authors: "Taisiia Tikhomirova；Dirk U. Wulff"

location_type: "Affiliation"

affil_city: ["Berlin"]

corresponding_city: "Berlin"

affiliation_name: "Max Planck Institute for Human Development"

---

本文系统交叉58个人类行为学验证的心理语言学特征、10个跨架构Transformer模型与3种嵌入提取方式，用岭回归线性探针与选择性指标逐层定位意义。结果显示上下文嵌入显著优于孤立嵌入（中位选择性提升0.112），末层几乎从不最优（解码器最后20%层仅占0.86%最佳层），且模型间共享“词汇早、语义晚”的深度排序，但编码器与解码器在分布形态上系统性不同。

> [论文](https://aclanthology.org/2026.findings-acl.1008/)

## 研究背景与问题

Transformer语言模型逐层产生上下文词嵌入，已有探针工作报告表层、句法与语义信息在不同深度被优先表征，并影响了“语义任务默认取末层嵌入”的工程惯例。但近期研究发现中间层往往更具信息量，情绪等意义维度在中层最可解码，且定位结果强烈依赖模型架构。然而现有证据多来自单一模型或很窄的特征集合，且嵌入提取方式（固定模板、单句自然语境、多语境平均）各不相同，因此无法判断“意义位于哪一层”是模型的普遍规律，还是提取方法与架构共同造成的假象。随着语言模型进入教育、心理健康与人机交互等意义敏感场景，系统厘清这一问题对可解释性与安全部署都变得紧迫。

## 方法：跨架构逐层探针与三种嵌入提取对比

输入为psychNorms中58个人类行为学验证的词级心理语言学特征与9,966个高覆盖词，以及10个开源编码器/解码器模型。对每个词在孤立、模板句、50句C4平均三种语境下抽取输入层与每个Transformer块输出的嵌入（多token取平均），再对每个“特征×模型×层×提取方式”组合拟合岭回归线性探针，用嵌套5折交叉验证与10次重复得到样本外R²，并以标签置换估计随机水平，最终以选择性R²与质心层位（COM）刻画意义的层间定位。

$$
R _ {s e l} ^ {2} = R _ {o b s} ^ {2} - R _ {r a n d} ^ {2}
$$

$$
C O M = \frac {\sum_ {\ell = 1} ^ {L} \lambda (\ell) \Delta R _ {s e l , \ell} ^ {2}}{\sum_ {\ell = 1} ^ {L} \Delta R _ {s e l , \ell} ^ {2}}
$$

### psychNorms特征与词表构建

以psychNorms元数据库为靶空间，涵盖频率、运动、感觉、语义多样性、词汇决策、熟悉度、效价、唤醒度、支配度、命名、语义判断、习得年龄、具体性、语义邻域、社会道德与象似性等类别，共58个特征。由于各特征覆盖词数从703到79,671不等，作者贪心构造9,966词子集以最大化高覆盖特征（N>4600）的重叠，从而避免词集与样本量差异带来的混淆；该词集中位词频排名9,201，含52%名词、22%动词、19%形容词。

### 三种嵌入提取方式对比

作者形式化定义三种提取：孤立嵌入e_iso(w)=h_l(w,∅)不含任何语境；模板嵌入使用固定句“What is the meaning of the word [word]?”；平均嵌入对从C4语料中随机抽取的50个含该词的自然句取平均。50句是稳定性与算力之间的折中，试点分析显示收益在此后递减。所有嵌入在输入层与每个Transformer块输出（post-norm）处抽取，多token词对token级嵌入取平均。

### 岭回归探针与选择性度量

对每个特征、模型、层与提取方式的组合单独拟合岭回归，以嵌入向量预测人类评分，采用嵌套5折交叉验证、正则强度α在[1,000;10,000]区间搜索，在4,000词随机子集上重复10次共得50个估计并取平均。为排除探针利用无关词汇或分布属性，作者以标签随机置换下的R²_rand（介于-0.58与-0.01）作为对照，定义选择性R²_sel=R²_obs−R²_rand作为主指标，并同时报告原始R²。

### 质心层位与模型相似性

为量化定位，作者定义质心COM=Σλ(ℓ)ΔR²_sel,ℓ/ΣΔR²_sel,ℓ，其中λ(ℓ)=ℓ/L为相对层索引，ΔR²_sel,ℓ为相对最低选择性层的增量，同时报告选择性最大的argmax层。随后以每个模型的特征级COM向量计算模型两两之间的Spearman相关，形成相似性矩阵，用于比较编码器与解码器在深度排序上的一致性与分布差异。

## 实验：10模型×58特征×3提取方式的逐层探针

### 数据集与 Benchmark

- psychNorms元数据库：58个心理语言学特征，贪心构造9,966词子集（中位词频排名9,201，52%名词/22%动词/19%形容词），英语

- C4语料：为平均嵌入抽取每个目标词的50个自然语境句

- 10个开源Transformer模型：编码器BERT Large、RoBERTa Large、DeBERTa-v3 Large、BGE-M3、Jina-v3；解码器Mistral-24B、Phi-4、GPT-OSS-20B、Gemma-3-27B、Qwen3-32B

### 实验方法

主实验对每个“特征×模型×层×提取方式”组合独立拟合岭回归线性探针：在4,000词随机子集上做嵌套5折交叉验证，正则强度α在[1,000;10,000]区间搜索，以样本外R²_obs评估；该流程重复10次得到50个估计并取平均。为估计随机水平，对目标特征值做随机置换并重复同样流程，得到R²_rand（范围-0.58至-0.01），据此计算选择性R²_sel=R²_obs−R²_rand作为主指标。嵌入在输入层与每个Transformer块输出处抽取，多token词取token平均；模板语境为固定句“What is the meaning of the word [word]?”，平均语境为C4中50个含词句。分析层面按首层、末层、最佳层、最差层与全层均值汇总，并用质心COM与argmax层刻画定位，最后以特征级COM向量的Spearman相关比较模型相似性。

### 实验指标与参数设置

**评测指标**：选择性R²_sel：真实标签R²_obs减去置换标签R²_rand，衡量特征特异的线性可解码信息；原始R²_obs：样本外岭回归决定系数，作为辅助指标；质心COM：以相对层索引加权的选择性分布均值，表示特征的最佳定位深度；argmax层：选择性最高的单层，用于统计最佳层分布；模型间Spearman相关ρ：基于特征级COM向量的相似性，衡量深度排序一致性

**参数设置**：岭回归正则强度α∈[1,000;10,000]；嵌套5折交叉验证；每组合重复10次共50个估计；探针训练子集4,000词；平均嵌入使用50个C4语境句；嵌入在输入层与每个块输出（post-norm）抽取，多token取平均。

### 实验结果与分析

主结果显示，上下文嵌入（模板或平均）在所有模型与特征上均优于孤立嵌入：中位选择性提升0.112（原始R²提升0.106），100%的特征受益，其中平均语境又稳定高于模板语境。定位方面，末层从不取得最大选择性，最佳层散布于网络各处；解码器最后20%的层仅占0.86%的最佳选择性层（原始R²为0.52%），平均选择性下降0.07，而编码器该比例为7.41%（原始R²为29.66%），下降0.054。孤立嵌入呈现更尖锐的峰值与更晚的峰位，上下文嵌入则给出更平坦的剖面，在大部分深度维持峰值80–90%的选择性。跨模型比较中，平均嵌入下所有模型对的特征质心Spearman相关均超过0.30，同架构内超过0.70，且排除频率与语义多样性后依然稳健；上下文嵌入下编码器与解码器各自成簇，形成清晰的块结构，而孤立嵌入下聚类明显减弱。作者据此认为，提取方式造成的差异与模型或架构间差异同量级，单一提取策略下的层间结论可能不稳定。

作者以三种提取方式作为方法学消融：孤立嵌入的选择性显著低于两种上下文嵌入，且其层间剖面更尖锐、峰位更靠后；模板与平均语境均能恢复稳定结构，但平均语境的增益可能不足以抵消50句检索与推理的成本。此外，排除频率与语义多样性两个语料派生特征后，模型间COM相关仍保持稳健，说明共享深度排序并非由客观可计算特征驱动。

![](/images/3ea3f44c4a24720011c4636dccc15044.png)

平均语境下基于原始R²的特征类别层位热图，与Figure 3的选择性版本互为补充。读者可检查原始R²是否给出相同的词汇—语义深度排序。

![](/images/248bfb133924e00ad41e2f86319799be.png)

排除频率与语义多样性两个语料派生特征后，基于选择性COM的模型相似性矩阵。读者可据此确认共享深度排序并非由客观可计算特征驱动。

![](/images/52198e2625cf46eb8cfb57d9816c8a26.png)

Selectivity-weighted layer positions of psycholinguistic feature categories in the isolated context. Each

![](/images/53abeb62e26121a89a2d5aa466425bc3.png)

孤立语境下基于原始R²的特征类别层位热图，黑点为R²加权COM、红点为argmax层。读者可观察到孤立嵌入的峰位更靠后、剖面更尖锐。

![](/images/0694da9cfe00971120bc5dfca3b95f02.png)

Selectivity-weighted layer positions of psycholinguistic features in the isolated context. Each panel shows

![](/images/00776c9638eef61a049b1922d696d53c.png)

![](/images/7746d9b9c11455428bde50e699c706cd.png)

![](/images/f30b7be44bee12599aac708e93365caa.png)

![](/images/cd7eb34a05cc6a13582e60d2eac3d4b4.png)

## 论文总结：意义定位是方法与架构的交互

做表征抽取或下游任务时不要默认取最后一层，应逐层探测并按任务选择中间层；同时固定并报告上下文提取策略，因为提取方式带来的差异与模型间差异同量级。

## References

Marah Abdin, Jyoti Aneja, Harkirat Behl, Sébastien Bubeck, Ronen Eldan, Suriya Gunasekar, Michael Harrison, Russell J. Hewett, Mojan Javaheripi, Piero Kauffmann, James R. Lee, Yin Tat Lee, Yuanzhi Li, Weishung Liu, Caio C. T. Mendes, Anh Nguyen, Eric Price, Gustavo de Rosa, Olli Saarikivi, and 8 others. 2024. **[Phi-4 technical report. Preprint, arXiv:2412.08905](https://arxiv.org/abs/2412.08905)**.

Yonatan Belinkov. 2022. **Probing classifiers: Promises, shortcomings, and advances. Computational Linguistics, 48(1):207–219**.

Rishi Bommasani, Kelly Davis, and Claire Cardie. 2020. **Interpreting Pretrained Contextualized Representations via Reductions to Static Embeddings**. In Proceedings of the 58th Annual Meeting of the Associationfor Computational Linguistics, pages 4758– 4781, Online. Association for Computational Linguistics.

Ting-Yun Chang, and Yun-Nung Chen. 2019. **What does this word mean? explaining contextualized embed dings with natural language definition**. In Proceedings ofthe 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 6064–6070, Hong Kong, China. Association for Computational Linguis tics.

Jianlv Chen, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, and Zheng Liu. 2024. **[Bge m3-embedding: Multi-lingual, multi-functionality, multi-granularity text embeddings through self-knowledge distillation. Preprint, arXiv:2402.03216](https://arxiv.org/abs/2402.03216)**.

Gabriella Chronis, and Katrin Erk. 2020. **When is a bishop not like a rook? when it’s like a rabbi! multiprototype BERT embeddings for estimating semantic relationships**. In Proceedings of the 24th Confer ence on Computational Natural Language Learning, pages 227–244, Online. Association for Computational Linguistics.

Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. 2019. **BERT: Pre-training of deep bidirectional transformers for language understanding**. In Proceedings ofthe 2019 Conference of the North American Chapter ofthe Associationfor Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers), pages 4171–4186, Minneapolis, Minnesota. Association for Computational Linguistics.

Yanai Elazar, Shauli Ravfogel, Alon Jacovi, and Yoav Goldberg. 2021. **Amnesic probing: Behavioral explanation with amnesic counterfactuals. Transactions of the Associationfor Computational Linguistics, 9:160– 175**.

Jeffrey L Elman. 2004. **An alternative view of the mental lexicon. Trends in cognitive sciences, 8(7):301– 306**.

Kawin Ethayarajh. 2019. **How contextual are contextualized word representations? Comparing the geometry of BERT, ELMo, and GPT-2 embeddings**. In Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 55–65, Hong Kong, China. Association for Computational Linguistics.

Wes Gurnee, and Max Tegmark. 2024. **[Language models represent space and time. Preprint, arXiv:2310.02207](https://arxiv.org/abs/2310.02207)**.

Pengcheng He, Jianfeng Gao, and Weizhu Chen. 2023. **[Debertav3: Improving deberta using electra-style pretraining with gradient-disentangled embedding sharing. Preprint, arXiv:2111.09543](https://arxiv.org/abs/2111.09543)**.

John Hewitt, and Percy Liang. 2019. **Designing and interpreting probes with control tasks**. In Proceedings ofthe 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 2733–2743, Hong Kong, China. Association for Computational Linguistics.

John Hewitt, and Christopher D. Manning. 2019. **A structural probe for finding syntax in word representations**. In Proceedings of the 2019 Conference of the North American Chapter ofthe Associationfor Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers), pages 4129–4138, Minneapolis, Minnesota. Association for Computational Linguistics.

Zak Hussain, Rui Mata, Ben R. Newell, and Dirk U. Wulff. 2024. **[Probing the contents of semantic representations from text, behavior, and brain data using the psychnorms metabase](https://arxiv.org/abs/2412.04936)**. arXiv preprint arXiv:2412.04936.

Ganesh Jawahar, Benoît Sagot, and Djamé Seddah. 2019. **What does BERT learn about the structure of language? In Proceedings ofthe 57th Annual Meeting ofthe Associationfor Computational Linguistics, pages 3651–3657, Florence, Italy. Association for Computational Linguistics**.

Bastien Liétard, Mostafa Abdou, and Anders Søgaard. 2021. **Do language models know the way to Rome? In Proceedings ofthe Fourth BlackboxNLP Workshop on Analyzing and Interpreting Neural Networksfor NLP, pages 510–517, Punta Cana, Dominican Republic. Association for Computational Linguistics**.

Yongjie Lin, Yi Chern Tan, and Robert Frank. 2019. **Open sesame: Getting inside BERT’s linguistic knowledge**. In Proceedings ofthe 2019 ACL Workshop BlackboxNLP: Analyzing and Interpreting Neural Networksfor NLP, pages 241–253, Florence, Italy. Association for Computational Linguistics.

**Yinhan Liu, Myle Ott, Naman Goyal, Jingfei Du, Mandar Joshi, Danqi Chen, Omer Levy, Mike Lewis, Luke Zettlemoyer, and Veselin Stoyanov. 2019**.

**[Roberta: A robustly optimized bert pretraining approach. Preprint, arXiv:1907.11692](https://arxiv.org/abs/1907.11692)**.

Zhu Liu, Cunliang Kong, Ying Liu, and Maosong Sun. 2024. **[Fantastic semantics and where to find them: Investigating which layers of generative llms reflect lexical semantics](https://arxiv.org/abs/2403.01509)**. arXiv preprint arXiv:2403.01509.

Mistral AI Team. 2025. **Mistral small 3. https:// mistral.ai/news/mistral-small-3. Accessed: 2025-12-05**.

OpenAI, :, Sandhini Agarwal, Lama Ahmad, Jason Ai, Sam Altman, Andy Applebaum, Edwin Arbus, Rahul K. Arora, Yu Bai, Bowen Baker, Haiming Bao, Boaz Barak, Ally Bennett, Tyler Bertao, Nivedita Brett, Eugene Brevdo, Greg Brockman, Sebastien Bubeck, and 108 others. 2025. **[gpt-oss-120b and gptoss-20b model card. Preprint, arXiv:2508.10925](https://arxiv.org/abs/2508.10925)**.

Fabio Petroni, Tim Rocktäschel, Sebastian Riedel, Patrick Lewis, Anton Bakhtin, Yuxiang Wu, and Alexander Miller. 2019. **Language models as knowledge bases? In Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 2463–2473, Hong Kong, China. Association for Computational Linguistics**.

Colin Raffel, Noam Shazeer, Adam Roberts, Katherine Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li, and Peter J. Liu. 2020. **Exploring the limits of transfer learning with a unified text-to-text transformer**. Journal ofMachine Learning Research, 21(140):1–67.

Abhilasha Ravichander, Yonatan Belinkov, and Eduard Hovy. 2021. **Probing the probing paradigm: Does probing accuracy entail task relevance? In Proceedings ofthe 16th Conference ofthe European Chapter ofthe Associationfor Computational Linguistics: Main Volume, pages 3363–3377, Online. Association for Computational Linguistics**.

Oscar Skean, Md Rifat Arefin, Dan Zhao, Niket Patel, Jalal Naghiyev, Yann LeCun, and Ravid Shwartz-Ziv. 2025. **[Layer by layer: Uncovering hidden representations in language models. Preprint, arXiv:2502.02013](https://arxiv.org/abs/2502.02013)**.

Saba Sturua, Isabelle Mohr, Mohammad Kalim Akram, Michael Günther, Bo Wang, Markus Krimmel, Feng Wang, Georgios Mastrapas, Andreas Koukounas, Nan Wang, and Han Xiao. 2024. **[jina-embeddings v3: Multilingual embeddings with task lora. Preprint, arXiv:2409.10173](https://arxiv.org/abs/2409.10173)**.

Gemma Team, Aishwarya Kamath, Johan Ferret, Shreya Pathak, Nino Vieillard, Ramona Merhej, Sarah Perrin, Tatiana Matejovicova, Alexandre Ramé, Morgane Rivière, Louis Rouillard, Thomas Mesnard, Geoffrey Cideron, Jean bastien Grill, Sabela Ramos, Edouard Yvinec, Michelle Casbon, Etienne Pot, Ivo Penchev, and 197 others. 2025. **[Gemma 3 technical report. Preprint, arXiv:2503.19786](https://arxiv.org/abs/2503.19786)**.

Ian Tenney, Dipanjan Das, and Ellie Pavlick. 2019. **BERT rediscovers the classical NLP pipeline**. In Proceedings of the 57th Annual Meeting of the Associationfor Computational Linguistics, pages 4593– 4601, Florence, Italy. Association for Computational Linguistics.

Andreas Waldis, Yotam Perlitz, Leshem Choshen, Yufang Hou, and Iryna Gurevych. 2024. **Holmes: A benchmark to assess the linguistic competence of language models. Transactions of the Association for Computational Linguistics, 12:1616–1647**.

Dirk U Wulff, Simon De Deyne, Michael N Jones, and Rui Mata. 2019. **New perspectives on the aging lexicon. Trends in cognitive sciences, 23(8):686–698**.

Ningyu Xu, Qi Zhang, Chao Du, Qiang Luo, Xipeng Qiu, Xuanjing Huang, and Menghan Zhang. 2025. **Revealing emergent human-like conceptual representations from language prediction**. Proceedings of the National Academy of Sciences, 122(44):e2512514122.

An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, Chujie Zheng, Dayiheng Liu, Fan Zhou, Fei Huang, Feng Hu, Hao Ge, Haoran Wei, Huan Lin, Jialong Tang, and 41 others. 2025. **[Qwen3 technical report. Preprint, arXiv:2505.09388](https://arxiv.org/abs/2505.09388)**.

Fred Zhang, and Neel Nanda. 2024. **[Towards best practices of activation patching in language models: Metrics and methods. Preprint, arXiv:2309.16042](https://arxiv.org/abs/2309.16042)**.

Jingxiang Zhang, and Lujia Zhong. 2025. **[Decoding emotion in the deep: A systematic study of how llms represent, retain, and express emotion. Preprint, arXiv:2510.04064](https://arxiv.org/abs/2510.04064)**.

Wentao Zhu, Zhining Zhang, and Yizhou Wang. 2024. **[Language models represent beliefs of self and others. Preprint, arXiv:2402.18496](https://arxiv.org/abs/2402.18496)**.

**This appendix provides supporting resources and full results that complement the main text. Definitions of all psycholinguistic features and their category assignments are provided in Table 3 (based on the psychNorms metabase (Hussain et al., 2024)). We further report additional visualization sets of layer-localization patterns across all models and embedding extraction contexts that are not shown in the main paper**.

**Figures 5–10 present feature-wise heatmaps of the ∆-from-best-layer score over normalized layer position for each model and context. Black dots indicate the score-weighted center of mass (COM), and red dots mark the single best-performing layer**.

**Figures 11–15 show the corresponding categorylevel heatmaps, in which values are averaged across features within each category. While the main text focuses on a single embedding extraction method evaluated using the selectivity score for clarity, the appendix includes the full set of category-level visualizations across embedding extraction methods and for both selectivity and raw $R ^ { 2 }$ scores**.

**Figure 16 reports pairwise model similarity as a correlation matrix computed from feature-specific COM layer positions (raw $R ^ { 2 } { \mathrm { - w e i g h t e d ) } }$ , summarizing the extent to which different models localize psycholinguistic information similarly across layers**.

**Finally, Figures 17–18 report the same pairwise model similarity analysis as in Figure 16, excluding the frequency and semantic diversity features (selectivity- and raw $R ^ { 2 }$ -weighted, respectively)**.

**Table 3: Psycholinguistic features used in the analysis**.

**<table><tr><td>Feature</td><td>Description</td><td>Category</td></tr><tr><td>Freq_Blog</td><td>Log10 version of the frequency norms based on sources from blogs.</td><td>Frequency</td></tr><tr><td>Freq_CobS</td><td>Log10 of word frequencies in spoken English based on COBUILD corpus.</td><td>Frequency</td></tr><tr><td>Freq_CobW</td><td>Log10 of word frequencies in written English based on COBUILD corpus.</td><td>Frequency</td></tr><tr><td>Freq_HAL</td><td>Log10 version of frequency norms based on the Hyperspace Analogue to Language (HAL) corpus.</td><td>Frequency</td></tr><tr><td>Freq_KF</td><td>Log10 version of frequency norms based on the Kucera and Francis corpus.</td><td>Frequency</td></tr><tr><td>Freq_News</td><td>Log10 version of the frequency norms based on sources from newspapers.</td><td>Frequency</td></tr><tr><td>Freq_SUBTLEXUK</td><td>Log10 version of the frequency norms based on SUB-TLEXuk corpus.</td><td>Frequency</td></tr><tr><td>Freq_SUBTLEXUSL</td><td>Log10 version of frequency norms based on the SUB-TLEXus corpus.</td><td>Frequency</td></tr><tr><td>Freq_Twitter</td><td>Log10 version of the frequency norms based on sources from Twitter.</td><td>Frequency</td></tr><tr><td>Freq_TASA</td><td>How experience with a word is distributed over time based on the TASA corpus. It was computed by first taking logarithms of the frequencies and then transforming them to z-values for low (first three grades) and high grades (last three grades) respectively.</td><td>Frequency</td></tr><tr><td>BOI</td><td>The ease with which the human body can interact with a word's referent on a scale from 1 (low interaction) to 7 (high interaction).</td><td>Motor</td></tr><tr><td>Foot_Leg_Lanc</td><td>To what extent one experiences the referent by performing an action with the foot/leg, from 0 (not experienced at all) to 5 (experienced greatly).</td><td>Motor</td></tr><tr><td>Hand_Arm_Lanc</td><td>To what extent one experiences the referent by performing an action with the hand/arm,

**<table><tr><td>Feature</td><td>Description</td><td colspan="2">Category</td></tr><tr><td>LexicalD_ACC_A_AELP</td><td>The proportion of accurate responses of auditory lexical decision for a particular word from the Auditory English Lexicon Project.</td><td>Auditory decision</td><td>lexical</td></tr><tr><td>LexicalD_ACC_A_MALD</td><td>The proportion of accurate responses of auditory lexical decision for a particular word from the Massive Auditory Lexical Decision database.</td><td>Auditory decision</td><td>lexical</td></tr><tr><td>LexicalD_RT_A_AELP</td><td>The mean auditory lexical decision latency (in msec) for a particular word from the Auditory English Lexicon Project.</td><td>Auditory decision</td><td>lexical</td></tr><tr><td>LexicalD_RT_A_MALD</td><td>The mean auditory lexical decision latency (in msec) for a particular word from the Massive Auditory Lexical Decision database.</td><td>Auditory decision</td><td>lexical</td></tr><tr><td>AoA_Kuper</td><td>The age at which people acquired the word, in which participants were asked to enter the age (in years) at which they thought they had learned the word.</td><td>Familiarity</td><td></td></tr><tr><td>Fam_Brys</td><td>Percentage of participants who know the word well enough to give answer for the concreteness rating.</td><td>Familiarity</td><td></td></tr><tr><td>Prevalence_Brys</td><td>The proportion of people who know the word, in which participants were asked to indicate whether or not they knew the stimulus in a list of words and nonwords, in an online crowdsourcing study. Percentages were translated to z values on the basis of cumulative normal distribution.</td><td>Familiarity</td><td></td></tr><tr><td>perc_known_winter</td><td>Percentage of participants that did not know the meaning or pronunciation of the word.</td><td>Familiarity</td><td></td></tr><tr><td>Valence_NRC</td><td>Word-emotion association built by manual annotation using Best-Worst Scaling method, with scores ranging from 0 (negative) to 1 (posi

**<table><tr><td>Feature</td><td>Description</td><td>Category</td></tr><tr><td>Sem_N_D</td><td>The average radius of co-occurrence, which is the average distance between the words in the semantic neighborhood and the target word.</td><td>Semantic neighborhood</td></tr><tr><td>AoA_LWV</td><td>The age at which people acquired the word, in which a three-choice test was administered to participants in grades 4 to 16 (college) (Living Word Vocabulary database).</td><td>Age of acquisition</td></tr><tr><td>Conc_Brys</td><td>The degree to which the concept can be experienced directly through the senses from a 1 (abstract) to 5 (concrete) scale.</td><td>Concreteness</td></tr><tr><td>Socialness</td><td>The extent to which a word&#x27;s meaning has social relevance on a seven-point Likert scale from 1 to 7.</td><td>Social/moral</td></tr><tr><td>iconicity_winter_2023</td><td>Iconicty ratings on a scale from 0 (not iconic at all) to 7 (very iconic).</td><td>Iconicity/transparency</td></tr></table>**.

**Selectivity-Weighted Layer Positions of Psychological Features Across Language Models (isolated context) !\[\](images/20876e209bfe97044cd44a33715bc9a7deadac427fb5ac9eb704bb14369bf3c1.jpg) Figure 5: Selectivity-weighted layer positions of psycholinguistic features in the isolated context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Selectivity score. Black dots indicate the Selectivity-weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**Selectivity-Weighted Layer Positions of Psychological Features Across Language Models (template context) !\[\](images/09d86517b419b3d69124eb2e8392f77b86de6b7acc2c49bcfb00350971a81d71.jpg) Figure 6: Selectivity-weighted layer positions of psycholinguistic features in the template context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Selectivity score. Black dots indicate the Selectivity-weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**Selectivity-Weighted Layer Positions of Psychological Features Across Language Models (averaged context) !\[\](images/0684b1012705d13dbff5fce8f60ef5bcd655c33f35b994eeb9c1532477337ddf.jpg) Figure 7: Selectivity-weighted layer positions of psycholinguistic features in the averaged context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Selectivity score. Black dots indicate the Selectivity-weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**R²-Weighted Layer Positions of Psychological Features Across Language Models (isolated context) !\[\](images/5d707f4934e657532f84558567dc1995154a070b892d6934ae5a5080ae733f5f.jpg) Figure 8: Raw $R ^ { 2 } .$ -weighted layer positions of psycholinguistic features in the isolated context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Raw $R ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 } .$ -weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**R²-Weighted Layer Positions of Psychological Features Across Language Models (template context) !\[\](images/46df90803616e2af0011e294fc8572b0a90cd2c93fe0629ecdd69544b7a90e7c.jpg) Figure 9: Raw $R ^ { 2 }$ -weighted layer positions of psycholinguistic features in the template context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Raw $R ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 } .$ -weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**R²-Weighted Layer Positions of Psychological Features Across Language Models (averaged context) !\[\](images/a068f5758a4cb6e73acd20663c1dd945735ea9656437d3ae2424100340a782b9.jpg) Figure 10: Raw $R ^ { 2 }$ -weighted layer positions of psycholinguistic features in the averaged context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the ∆-from-best-layer across layers for each feature (x-axis: normalized layer index from first to last; y-axis: psycholinguistic features) based on Raw $R ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 } .$ -weighted center of mass (COM) of each feature’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a feature**.

**Selectivity-Weighted Layer Positions of Psychological Feature Categories Across Language Models (isolated context)**.

**!\[\](images/ea0c8c4e1380e9323764bfad6dfc666e31ec3ed9141f7b8204de168e3f20586f.jpg) Figure 11: Selectivity-weighted layer positions of psycholinguistic feature categories in the isolated context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the mean ∆-frombest-layer across features comprising each category (x-axis: normalized layer index from first to last; y-axis: psycholinguistic feature categories) based on Selectivity score. Black dots indicate the Selectivity-weighted center of mass (COM) of each category’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a category**.

**Selectivity-Weighted Layer Positions of Psychological Feature Categories Across Language Models (template context) !\[\](images/305eeb631aff74df454061d6bd7298663683a0c58879c4b78bd79b1450ecd68d.jpg) Figure 12: Selectivity-weighted layer positions of psycholinguistic feature categories in the template context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the mean ∆-from-best-layer across features comprising each category (x-axis: normalized layer index from first to last; y-axis: psycholinguistic feature categories) based on Selectivity score. Black dots indicate the Selectivity-weighted center of mass (COM) of each category’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a category**.

**R²-Weighted Layer Positions of Psychological Feature Categories Across Language Models (isolated context)**.

**!\[\](images/6a2bb2a31cd56dbee7c2b4444ae5cdab592c2917bc9551927def4c954bd30cef.jpg) Figure 13: Raw $R ^ { 2 } .$ -weighted layer positions of psycholinguistic feature categories in the isolated context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the mean ∆-frombest-layer across features comprising each category (x-axis: normalized layer index from first to last; y-axis: psycholinguistic feature categories) based on Raw ${ \dot { R } } ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 } .$ -weighted center of mass (COM) of each category’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a category**.

**R²-Weighted Layer Positions of Psychological Feature Categories Across Language Models (template context)**.

**!\[\](images/b55462de205d61a390fc5692e690a34e9c9f7e05d2739f173dce0038f121a43b.jpg) Figure 14: Raw $R ^ { 2 } { \mathrm { - w e i g h t e d } }$ layer positions of psycholinguistic feature categories in the template context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the mean ∆-frombest-layer across features comprising each category (x-axis: normalized layer index from first to last; y-axis: psycholinguistic feature categories) based on Raw $R ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 }$ -weighted center of mass (COM) of each category’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a category**.

**R²-Weighted Layer Positions of Psychological Feature Categories Across Language Models (averaged context)**.

**!\[\](images/a84427f72bb59276aca633af9faef1a94a2a2ea9c7439b9dcc8c81c5a3f29d8c.jpg) Figure 15: Raw $R ^ { 2 }$ -weighted layer positions of psycholinguistic feature categories in the averaged context. Each panel shows a language model (decoders top row, encoders bottom row). The heatmap depicts the mean ∆-frombest-layer across features comprising each category (x-axis: normalized layer index from first to last; y-axis: psycholinguistic feature categories) based on Raw ${ \dot { R } } ^ { 2 }$ score. Black dots indicate the Raw $R ^ { 2 } .$ -weighted center of mass (COM) of each category’s layer profile, while red dots mark the single best-performing layer (argmax). Lower (yellow) heatmap values indicate layers closer to the optimal representation of a category**.

**Model similarity based on weighted average layer positions per feature · R² (raw) !\[\](images/96955d1ed09512c5d1afcdee51652212478021d2b7ca05c385e4352b4ffec41c.jpg) Figure 16: Each panel shows the pairwise Spearman correlation (p) between models, computed from vectors of feature-specific center-of-mass (COM) layer positions within a given context (isolated, template, averaged). For each model and feature, the COM is calculated as the score-weighted mean of normalized layer indices (using raw $R ^ { 2 }$ scores), summarizing where in the network a feature is most strongly represented. Correlations are computed across features, yielding a similarity matrix that reflects how similarly different models localize psycholinguistic information across layers**.

**!\[\](images/6ca7585d7a7849a606cbd488b66760d1a7d8baded9d0b13c82a06e0bd3f7ded3.jpg) Figure 17: Each panel shows the pairwise Spearman correlation (p) between models, computed from vectors of feature-specific center-of-mass (COM) layer positions within a given context (isolated, template, averaged) excluding frequency and semantic diversity features. For each model and feature, the COM is calculated as the score-weighted mean of normalized layer indices (using selectivity scores), summarizing where in the network a feature is most strongly represented. Correlations are computed across features, yielding a similarity matrix that reflects how similarly different models localize psycholinguistic information across layers**.

**!\[\](images/9aefbb3e4d6466c16d54e380a1ddffbbe4cf7faa460dfc2a6b5c89d81cc23a13.jpg) Figure 18: Each panel shows the pairwise Spearman correlation (p) between models, computed from vectors of feature-specific center-of-mass (COM) layer positions within a given context (isolated, template, averaged) excluding frequency and semantic diversity features. For each model and feature, the COM is calculated as the score-weighted mean of normalized layer indices (using raw $R ^ { 2 }$ scores), summarizing where in the network a feature is most strongly represented. Correlations are computed across features, yielding a similarity matrix that reflects how similarly different models localize psycholinguistic information across layers**.


