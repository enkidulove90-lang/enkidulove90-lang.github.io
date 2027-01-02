---

title: "Interactive Semantic Parsing with Reinforcement Learning for Knowledge Graph Reasoning"

date: "2027-01-02"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "知识图谱问答", "语义解析", "强化学习", "过程奖励", "LLM智能体"]

slug: "paper-2026.findings-acl.1023-dd49c3b6"

description: "交互式语义解析+距离感知过程奖励，无监督KGQA达SOTA"

authors: "Yurun Song；Xiangqing Shen；Jianfei Yu；Rui Xia"

location_type: "Affiliation"

affil_city: ["Nanjing"]

corresponding_city: "Nanjing"

affiliation_name: "Nanjing University of Science and Technology"

---

本文把KGQA建模为逐步生成可执行逻辑子句的MDP，让逻辑约束与图搜索交错进行；训练仅依赖最终答案反馈，并用基于KG拓扑距离的过程奖励缓解稀疏奖励问题，配合树状rollout与观测等价剪枝。在WebQSP与CWQ上F1均达最优，3B基座模型在复杂查询上超越GPT-4级基线。

> [论文](https://aclanthology.org/2026.findings-acl.1023/)　[代码](https://github.com/NUSTM/ISP-KGR)

## 研究背景与问题

大语言模型在知识密集型任务中易产生事实幻觉，引入知识图谱作为结构化缓冲已成为主流方案。现有LLM-KG推理方法多沿图边行走组装关系链，但遍历过程是原子化的，无法在搜索中注入时序过滤、属性比较或聚合等逻辑约束，导致检索不精确、后处理负担重。语义解析虽能显式编码拓扑结构与逻辑约束，却严重依赖稀缺的高质量逻辑形式标注，难以泛化到新领域与新schema。因此，如何在缺乏监督标注的条件下兼顾逻辑表达力与推理稳定性，成为当前KGQA的关键问题。

## 方法：交互式语义解析与距离感知过程奖励

输入自然语言问题与知识图谱，LLM智能体在每一步生成由推理思考t与可执行命令c组成的复合动作，命令可选择性激活<node>关系扩展、<SPARQL>结构化查询或<answer>答案输出；环境执行后返回文本观测o并追加到交互历史。整个多轮“生成-执行-反馈”循环被形式化为MDP，通过树状rollout采样多分支、观测等价剪枝控制冗余，并用格式、距离进度与结果三部分奖励经GRPO优化策略。

### 复合动作与选择性激活

每步动作由推理思考t与可执行命令c构成，t作为中间语义计划，c封装<node>、<SPARQL>、<answer>三类操作。智能体可自主选择激活哪些操作、跳过哪些操作，从而在同一步内动态切换图结构探索与精确结构化查询，使逻辑约束与图搜索交错进行，避免传统图行走只能做拓扑导航的局限。

### 树状rollout与观测等价剪枝

在共享交互历史的状态下采样k个独立动作对形成分支集合，以提供可比较的候选动作。随后以观测结果的线性化字符串作为唯一键进行剪枝：成功命令若产生相同观测只保留一个代表分支，失败命令则保留为负样本。该机制在扩大探索多样性的同时显著降低冗余计算，使距离奖励信号更稳定。

### 距离感知过程奖励

奖励由三部分组成：格式奖励要求思考置于<think>标签且命令使用合法操作标签；进度奖励比较最近<node>节点到答案集的最短路径距离d_pre与当前<SPARQL>观测到答案集的距离d_post，缩短记+1、不变记0、无结果或报错记-1；结果奖励采用预测与金标答案的F1分数，提供比精确匹配更平滑的监督。

### 轨迹聚合与GRPO优化

对经过某动作节点的所有完整轨迹取最大结果奖励作为该节点的结果分，再与格式、进度奖励加权求和得到标量奖励。优化采用GRPO，k个采样分支自然构成比较组，组内归一化得到优势，配合裁剪代理损失与KL正则约束策略不偏离参考模型。

![](/images/8622be96ad2f75602112a813302f9360.png)

展示本文框架的树状rollout推理轨迹，每步生成复合动作、在KG上执行并接收观测。重点看第5步第k个分支：智能体生成思考后激活<SPARQL>处理最高级约束，环境返回Spielberg作为观测。

## 实验：3B小模型在复杂查询上超越GPT-4级基线

### 数据集与 Benchmark

- WebQSP：基于Freebase的WebQuestionsSP，约88M实体、20K关系、126M三元组的子图问答基准

- CWQ：Complex WebQuestions，多跳与约束更复杂的组合式问答基准

- Wikidata：用于零样本跨KG迁移评测，不重新训练或微调

### 实验方法

主实验在WebQSP与CWQ上报告Hit与F1，基线结果直接取自各自原论文，涵盖FC-KBQA、ReaRev、DECAF、StructGPT、ToG、iQUEST、BYOKG-RAG、ORT、RoG、GNN-RAG、KG-Agent、D-RAG、Rule-KBQA、SubgraphRAG、CoG、MCTS-KBQA、GCR、KBQA-o1、KnowCoder-A1等。基座模型为Qwen2.5-3B-Instruct，RL阶段采样因子k=16，奖励权重w1=0.1、w2=0.6、w3=0.3，并按问题难度将训练数据分为easy/medium/hard三子集做课程学习。消融围绕状态级与轨迹级优化、观测等价剪枝、过程奖励必要性展开，另做奖励权重网格搜索与分支因子K∈{4,8,16,32}的对比。

### 实验指标与参数设置

**评测指标**：Hit：预测答案中至少有一个出现在金标答案集合中即计为命中；F1：预测答案集合与金标答案集合的重叠度，同时衡量准确性与完整性

**参数设置**：基座Qwen2.5-3B-Instruct；采样因子k=16；奖励权重w1=0.1、w2=0.6、w3=0.3；训练数据按难度分三阶段课程学习；分支因子消融K∈{4,8,16,32}。

### 实验结果与分析

在WebQSP上取得F1 84.1、Hit 86.3，F1为所有方法最优，Hit仅次于GCR的92.2；在CWQ上F1 71.8、Hit 75.4，F1同样最优，Hit略低于GCR的75.8与MCTS-KBQA的75.2。相比同规模RL方法KnowCoder-A1（WebQSP F1 77.2、CWQ Hit 68.3），F1提升约6.9与3.5以上；相比GPT-4驱动的ToG（Hit 82.6/68.5），CWQ Hit高出6.9。作者归因于细粒度过程奖励提供了比轨迹级奖励更稠密稳定的监督，缓解长推理链中的低信噪比与优化困难；同时显式逻辑查询避免了在冗余噪声路径上做自由文本推理，因此复杂查询占比更高的CWQ收益更明显。训练过程指标显示平均奖励稳步上升、过滤后子节点数下降，且批次成功率持续提升，说明模型在扩展能力边界而非仅记忆已知轨迹。

奖励权重敏感性显示w2=0.6、w3=0.3（过程:结果≈2:1）最优，w2在[0.45,0.60]内表现稳健，完全去掉过程奖励（w2=0）导致最大跌幅3.8 F1。分支因子消融中K=16以1.00× rollout成本取得最佳F1 68.5，K=32成本增83%但有效分支仅从7.7增至9.0，K≤8时F1下降4.3–7.8分。零样本迁移Wikidata时较ToG在WebQSP与CWQ分别提升7.1与10.4 F1。

![](/images/bf6eca923cf87309a0e909beb41c9a47.png)

训练过程指标：(a)平均奖励稳步上升，(b)批次成功率持续提升，(c)过滤后平均子节点数下降。读者应关注(b)说明模型在解决原本不可解的问题，而非仅稳定已有策略。

![](/images/84194bbcae5a201f5400d18c5fbfdbbb.png)

对比三种KGQA范式：传统图行走、语义解析与本文的交互式语义解析。读者应关注图行走无法在遍历中施加时序约束与计数聚合，而交互式语义解析把逻辑操作与图搜索交错执行。

![](/images/e03879ecfb089d2413e513d93fa0e677.png)

Prompt template for ours

![](/images/58b2a309539fdf9ee9d0b5ae61252777.png)

F1-score variations on CWQ test dataset

![](/images/9a11ffd6b349489621556d1bc4c1f0ba.png)

说明距离引导的推理过程，候选动作带有不同奖励R与图距离D。读者应关注距离缩短的动作获得正奖励，从而引导智能体逐步逼近答案集。

![](/images/f9e9755c3ac9eef32aab2a25394ad9a4.png)

![](/images/2d1a196078c7e4b7f42be0dca4c9c72f.png)

## 论文总结：无标注语义解析的距离奖励RL

在长程符号推理中，用拓扑距离构造稠密过程奖励比稀疏结果奖励更能稳定RL训练并扩展能力边界。

## References

Kurt D. Bollacker, Colin Evans, Praveen K. Paritosh, Tim Sturge, and Jamie Taylor. 2008. **Freebase: a collaboratively created graph database for structuring human knowledge**. In Proceedings ofthe ACM SIG-MOD International Conference on Management of Data, SIGMOD 2008, Vancouver, BC, Canada, June 10-12, 2008, pages 1247–1250. ACM.

Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, Sandhini Agarwal, Ariel Herbert-Voss, Gretchen Krueger, Tom Henighan, Rewon Child, Aditya Ramesh, Daniel M. Ziegler, Jeffrey Wu, Clemens Winter, and 12 others. 2020. **Language models are few-shot learners**. In Advances in Neural Information Processing Systems 33: Annual Conference on Neural Information Processing Systems 2020, NeurIPS 2020, December 6-12, 2020, virtual.

Liyi Chen, Panrong Tong, Zhongming Jin, Ying Sun, Jieping Ye, and Hui Xiong. 2024. **Plan-on-graph: Self-correcting adaptive planning of large language model on knowledge graphs**. In Advances in Neural Information Processing Systems 38: Annual Conference on Neural Information Processing Systems 2024, NeurIPS 2024, Vancouver, BC, Canada, December 10 - 15, 2024.

Zhuo Chen, Fei Wang, Zixuan Li, Zhao Zhang, Weiwei Ding, Chuanguang Yang, YongJun Xu, Xiaolong Jin, and Jiafeng Guo. 2025. **Knowcoder-a1: Incentivizing agentic reasoning capability with outcome supervision for KBQA. CoRR, abs/2510.25101**.

DeepSeek-AI. 2025. **Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning. CoRR, abs/2501.12948**.

Haishuo Fang, Xiaodan Zhu, and Iryna Gurevych. 2024. **DARA: decomposition-alignment-reasoning autonomous language agent for question answering over knowledge graphs**. In Findings of the Association for Computational Linguistics, ACL 2024, Bangkok, Thailand and virtual meeting, August 11- 16, 2024, pages 3406–3432. Association for Computational Linguistics.

Guangze Gao, Zixuan Li, Chunfeng Yuan, Jiawei Li, Wu Jianzhuo, Yuehao Zhang, Xiaolong Jin, Bing Li, and Weiming Hu. 2025a. **D-RAG: Differentiable retrieval-augmented generation for knowledge graph question answering**. In Proceedings ofthe 2025 Conference on Empirical Methods in Natural Language Processing, pages 35386–35405, Suzhou, China. Association for Computational Linguistics.

Jianqi Gao, Jian Cao, Ranran Bu, Nengjun Zhu, Wei Guan, and Hang Yu. 2025b. **Promoting knowledge base question answering by directing llms to generate task-relevant logical forms**. In AAAI-25, Sponsored by the Associationfor the Advancement ofArtificial Intelligence, February 25 - March 4, 2025, Philadelphia, PA, USA, pages 23914–23922. AAAI Press.

Xiaoxin He, Yijun Tian, Yifei Sun, Nitesh V. Chawla, Thomas Laurent, Yann LeCun, Xavier Bresson, and Bryan Hooi. 2024. **G-retriever: Retrieval-augmented generation for textual graph understanding and question answering**. In Advances in Neural Information Processing Systems 38: Annual Conference on Neural Information Processing Systems 2024, NeurIPS 2024, Vancouver, BC, Canada, December 10 - 15, 2024.

Lei Huang, Weijiang Yu, Weitao Ma, Weihong Zhong, Zhangyin Feng, Haotian Wang, Qianglong Chen, Weihua Peng, Xiaocheng Feng, Bing Qin, and Ting Liu. 2025. **A survey on hallucination in large language models: Principles, taxonomy, challenges, and open questions**. ACM Trans. Inf. Syst., 43(2):42:1– 42:55.

Ziwei Ji, Nayeon Lee, Rita Frieske, Tiezheng Yu, Dan Su, Yan Xu, Etsuko Ishii, Yejin Bang, Andrea Madotto, and Pascale Fung. 2023. **Survey of hallucination in natural language generation**. ACM Comput. Surv., 55(12):248:1–248:38.

Jinhao Jiang, Kun Zhou, Zican Dong, Keming Ye, Xin Zhao, and Ji-Rong Wen. 2023a. **Structgpt: A general framework for large language model to reason over structured data**. In Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing, EMNLP 2023, Singapore, December 6-10, 2023, pages 9237–9251. Association for Computational Linguistics.

Jinhao Jiang, Kun Zhou, Xin Zhao, Yang Song, Chen Zhu, Hengshu Zhu, and Ji-Rong Wen. 2025. **Kgagent: An efficient autonomous agent framework for complex reasoning over knowledge graph**. In Proceedings of the 63rd Annual Meeting of the Associationfor Computational Linguistics (Volume 1: Long Papers), ACL 2025, Vienna, Austria, July 27 - August 1, 2025, pages 9505–9523. Association for Computational Linguistics.

Jinhao Jiang, Kun Zhou, Xin Zhao, and Ji-Rong Wen. 2023b. **Unikgqa: Unified retrieval and reasoning for solving multi-hop question answering over knowledge graph**. In The Eleventh International Conference on Learning Representations, ICLR 2023, Kigali, Rwanda, May 1-5, 2023. OpenReview.net.

Baixuan Li, Bo Zhang, Dingchu Zhang, Fei Huang, Guangyu Li, Guoxin Chen, Huifeng Yin, Jialong Wu, Jingren Zhou, Kuan Li, Liangcai Su, Litu Ou, Liwen Zhang, Pengjun Xie, Rui Ye, Wenbiao Yin, Xinmiao Yu, Xinyu Wang, Xixi Wu, and 36 others. 2025a. **Tongyi deepresearch technical report. CoRR, abs/2510.24701**.

Mufei Li, Siqi Miao, and Pan Li. 2025b. **Simple is effective: The roles of graphs and large language models in knowledge-graph-based retrieval-augmented generation**. In The Thirteenth International Conference on Learning Representations, ICLR 2025, Singapore, April 24-28, 2025. OpenReview.net.

Guangyi Liu, Yongqi Zhang, Yong Li, and Quanming Yao. 2025a. **Dual reasoning: A GNN-LLM collaborative framework for knowledge graph question answering**. In Conference on Parsimony and Learning, Stanford University, USA, 24-27 March 2025, volume 280 of Proceedings ofMachine Learning Research, pages 351–372. PMLR.

**Runxuan Liu, Bei Luo, Jiaqi Li, Baoxin Wang, Ming Liu, Dayong Wu, Shijin Wang, and Bing Qin. 2025b**.

**Ontology-guided reverse thinking makes large language models stronger on knowledge graph question answering**. In Proceedings ofthe 63rd Annual Meeting ofthe Associationfor Computational Linguistics (Volume 1: Long Papers), pages 15269–15284, Vienna, Austria. Association for Computational Linguistics.

Haoran Luo, Haihong E, Yikai Guo, Qika Lin, Xiaobao Wu, Xinyu Mu, Wenhao Liu, Meina Song, Yifan Zhu, and Anh Tuan Luu. 2025a. **Kbqa-o1: Agentic knowledge base question answering with monte carlo tree search**. In Forty-second International Conference on Machine Learning, ICML 2025, Vancouver, BC, Canada, July 13-19, 2025. OpenReview.net.

Haoran Luo, Haihong E, Zichen Tang, Shiyao Peng, Yikai Guo, Wentai Zhang, Chenghao Ma, Guanting Dong, Meina Song, Wei Lin, Yifan Zhu, and Anh Tuan Luu. 2024a. **Chatkbqa: A generate-thenretrieve framework for knowledge base question answering with fine-tuned large language models**. In Findings ofthe Associationfor Computational Linguistics, ACL 2024, Bangkok, Thailand and virtual meeting, August 11-16, 2024, pages 2039–2056. Association for Computational Linguistics.

Linhao Luo, Yuan-Fang Li, Gholamreza Haffari, and Shirui Pan. 2024b. **Reasoning on graphs: Faithful and interpretable large language model reasoning**. In The Twelfth International Conference on Learning Representations, ICLR 2024, Vienna, Austria, May 7-11, 2024. OpenReview.net.

Linhao Luo, Zicheng Zhao, Gholamreza Haffari, Yuan-Fang Li, Chen Gong, and Shirui Pan. 2025b. **Graphconstrained reasoning: Faithful reasoning on knowledge graphs with large language models**. In Fortysecond International Conference on Machine Learning, ICML 2025, Vancouver, BC, Canada, July 13-19, 2025. OpenReview.net.

Jie Ma, Zhitao Gao, Qi Chai, Wangchun Sun, Pinghui Wang, Hongbin Pei, Jing Tao, Lingyun Song, Jun Liu, Chen Zhang, and Lizhen Cui. 2025. **Debate on graph: A flexible and reliable reasoning framework for large language models**. In AAAI-25, Sponsored by the Associationfor the Advancement ofArtificial Intelligence, February 25 - March 4, 2025, Philadel phia, PA, USA, pages 24768–24776. AAAI Press.

Costas Mavromatis, Soji Adeshina, Vassilis N. Ioannidis, Zhen Han, Qi Zhu, Ian Robinson, Bryan Thompson, Huzefa Rangwala, and George Karypis. 2025. **BYOKG-RAG: multi-strategy graph retrieval for knowledge graph question answering. CoRR, abs/2507.04127**.

Costas Mavromatis, and George Karypis. 2022. **Rearev: Adaptive reasoning for question answering over knowledge graphs**. In Findings of the Association for Computational Linguistics: EMNLP 2022, Abu Dhabi, United Arab Emirates, December 7-11, 2022, pages 2447–2458. Association for Computational Linguistics.

Costas Mavromatis, and George Karypis. 2025. **GNN-RAG: graph neural retrieval for efficient large language model reasoning on knowledge graphs**. In Findings ofthe Associationfor Computational Lin guistics, ACL 2025, Vienna, Austria, July 27 - August 1, 2025, pages 16682–16699. Association for Com putational Linguistics.

Sayantan Mitra, Roshni R. Ramnani, and Shubhashis Sengupta. 2022. **Constraint-based multi-hop question answering with knowledge graph**. In Proceedings ofthe 2022 Conference ofthe North American Chapter of the Association for Computational Linguistics: Human Language Technologies: Industry Track, NAACL 2022, Hybrid: Seattle, Washington, USA + Online, July 10-15, 2022, pages 280–288. Association for Computational Linguistics.

Shirui Pan, Linhao Luo, Yufei Wang, Chen Chen, Ji apu Wang, and Xindong Wu. 2024. **Unifying large language models and knowledge graphs: A roadmap**. IEEE Trans. Knowl. Data Eng., 36(7):3580–3599.

Torsten Scholak, Nathan Schucher, and Dzmitry Bah danau. 2021. **PICARD: parsing incrementally for constrained auto-regressive decoding from language models**. In Proceedings ofthe 2021 Conference on Empirical Methods in Natural Language Processing, EMNLP 2021, Virtual Event / Punta Cana, Dominican Republic, 7-11 November, 2021, pages 9895– 9901. Association for Computational Linguistics.

Jinyeop Song, Song Wang, Julian Shun, and Yada Zhu. 2025. **Efficient and transferable agentic knowledge graph RAG via reinforcement learning. CoRR, abs/2509.26383**.

Jiashuo Sun, Chengjin Xu, Lumingyuan Tang, Saizhuo Wang, Chen Lin, Yeyun Gong, Lionel M. Ni, Heung-Yeung Shum, and Jian Guo. 2024. **Think-on-graph: Deep and responsible reasoning of large language model on knowledge graph**. In The Twelfth International Conference on Learning Representations, ICLR 2024, Vienna, Austria, May 7-11, 2024. Open-Review.net.

Yawei Sun, Lingling Zhang, Gong Cheng, and Yuzhong Qu. 2020. **SPARQA: skeleton-based semantic parsing for complex questions over knowledge bases**. In The Thirty-Fourth AAAI Conference on Artificial Intelligence, AAAI 2020, The Thirty-Second Innova tive Applications ofArtificial Intelligence Conference, IAAI 2020, The Tenth AAAI Symposium on Educational Advances in Artificial Intelligence, EAAI 2020, New York, NY, USA, February 7-12, 2020, pages 8952–8959. AAAI Press.

Alon Talmor, and Jonathan Berant. 2018. **The web as a knowledge-base for answering complex questions**. In Proceedings ofthe 2018 Conference ofthe North American Chapter ofthe Association for Computa tional Linguistics: Human Language Technologies, NAACL-HLT 2018, New Orleans, Louisiana, USA, June 1-6, 2018, Volume 1 (Long Papers), pages 641– 651. Association for Computational Linguistics.

Xingyu Tan, Xiaoyang Wang, Qing Liu, Xiwei Xu, Xin Yuan, and Wenjie Zhang. 2025. **Paths-over-graph: Knowledge graph empowered large language model reasoning**. In Proceedings ofthe ACM on Web Conference 2025, WWW 2025, Sydney, NSW, Australia, 28 April 2025- 2 May 2025, pages 3505–3522. ACM.

Gemini Team. 2023. **Gemini: A family of highly capable multimodal models. CoRR, abs/2312.11805**.

Shuai Wang, and Yinan Yu. 2025. **iquest: An iterative question-guided framework for knowledge base question answering**. In Proceedings ofthe 63rd Annual Meeting ofthe Associationfor Computational Linguistics (Volume 1: Long Papers), ACL 2025, Vienna, Austria, July 27 - August 1, 2025, pages 15616– 15628. Association for Computational Linguistics.

Siwei Wu, Zhongyuan Peng, Xinrun Du, Tuney Zheng, Minghao Liu, Jialong Wu, Jiachen Ma, Yizhi Li, Jian Yang, Wangchunshu Zhou, Qunshu Lin, Junbo Zhao, Zhaoxiang Zhang, Wenhao Huang, Ge Zhang, Chenghua Lin, and Jiaheng Liu. 2024. **A comparative study on reasoning patterns of openai’s o1 model. CoRR, abs/2410.13639**.

Guanming Xiong, Haochen Li, and Wen Zhao. 2025. **MCTS-KBQA: monte carlo tree search for knowledge base question answering. CoRR, abs/2502.13428**.

Xiaotong Xu, Yizhao Wang, Yunfei Liu, and Shengyang Li. 2025. **SKRAG: A retrieval-augmented generation framework guided by reasoning skeletons over knowledge graphs**. In Findings of the Association for Computational Linguistics: EMNLP 2025, pages 13983–13994, Suzhou, China. Association for Computational Linguistics.

Wen-tau Yih, Ming-Wei Chang, Xiaodong He, and Jianfeng Gao. 2015. **Semantic parsing via staged query graph generation: Question answering with knowledge base**. In Proceedings ofthe 53rd Annual Meeting ofthe Associationfor Computational Linguistics and the 7th International Joint Conference on Natural Language Processing ofthe Asian Federation of Natural Language Processing, ACL 2015, July 26-31, 2015, Beijing, China, Volume 1: Long Papers, pages 1321–1331. The Association for Computer Linguistics.

Wen-tau Yih, Matthew Richardson, Christopher Meek, Ming-Wei Chang, and Jina Suh. 2016. **The value of semantic parse labeling for knowledge base question answering**. In Proceedings ofthe 54th Annual Meeting ofthe Associationfor Computational Linguistics, ACL 2016, August 7-12, 2016, Berlin, Germany, Volume 2: Short Papers. The Association for Computer Linguistics.

Donghan Yu, Sheng Zhang, Patrick Ng, Henghui Zhu, Alexander Hanbo Li, Jun Wang, Yiqun Hu, William Yang Wang, Zhiguo Wang, and Bing Xiang. 2023. **Decaf: Joint decoding of answers and logical forms for question answering over knowledge bases**.

In The Eleventh International Conference on Learning Representations, ICLR 2023, Kigali, Rwanda, and May 1-5. 2023. **OpenReview.net**.

Haoyu Zhang, Jingjing Cai, Jianjun Xu, and Ji Wang. 2019. **Complex question decomposition for semantic parsing**. In Proceedings of the 57th Conference of the Associationfor Computational Linguistics, ACL 2019, Florence, Italy, July 28- August 2, 2019, Volume 1: Long Papers, pages 4477–4486. Association for Computational Linguistics.

Lingxi Zhang, Jing Zhang, Yanling Wang, Shulin Cao, Xinmei Huang, Cuiping Li, Hong Chen, and Juanzi Li. 2023. **FC-KBQA: A fine-to-coarse composition framework for knowledge base question answering**. In Proceedings of the 61st Annual Meeting of the Associationfor Computational Linguistics (Volume 1: Long Papers), ACL 2023, Toronto, Canada, July 9-14, 2023, pages 1002–1017. Association for Computational Linguistics.

Qinggang Zhang, Junnan Dong, Hao Chen, Daochen Zha, Zailiang Yu, and Xiao Huang. 2024. **Knowgpt: Knowledge graph based prompting for large language models**. In Advances in Neural Information Processing Systems 38: Annual Conference on Neural Information Processing Systems 2024, NeurIPS 2024, Vancouver, BC, Canada, December 10 - 15, 2024.

Zhiqiang Zhang, Liqiang Wen, and Wen Zhao. 2025. **Rule-kbqa: Rule-guided reasoning for complex knowledge base question answering with large language models**. In Proceedings of the 31st International Conference on Computational Linguistics, COLING 2025, Abu Dhabi, UAE, January 19-24, 2025, pages 8399–8417. Association for Computational Linguistics.

Ruilin Zhao, Feng Zhao, and Hong Zhang. 2025. **Correcting on graph: Faithful semantic parsing over knowledge graphs with large language models**. In Findings ofthe Associationfor Computational Linguistics, ACL 2025, Vienna, Austria, July 27 - August 1, 2025, pages 5364–5376. Association for Computational Linguistics.

**We utilize two standard datasets, WebQSP and CWQ. To ensure fairness, we adopt the same training and test splits as in previous studies. The detailed statistics of the datasets are presented in Table 3. Both WebQSP and CWQ are based on Freebase**. In our approach, we employ the complete Freebase as the knowledge graph for information retrieval.

**<table><tr><td>Datasets</td><td>#Train</td><td>#Test</td><td>Max #hop</td></tr><tr><td>WebQSP</td><td>2,826</td><td>1,628</td><td>2</td></tr><tr><td>CWQ</td><td>27,639</td><td>3,531</td><td>4</td></tr></table>**.

**Table 3: Statistics of datasets**.

**• FC-KBQA (Zhang et al., 2023) proposes a coarse-to-fine architecture that decomposes the generation process into three steps: extracting fine-grained components, reorganizing mid-grained pairs, and synthesizing coarse-grained expressions, utilizing KB constraints to resolve the generation of illegal expressions**.

**• SR+NSM (Yih et al., 2015) adopts an architecture that decouples subgraph retrieval from reasoning, dynamically expanding subgraphs via a dual-encoder retriever (SR) and achieving deep synergy between retrieval and global reasoning through a three-stage training strategy**.

**• REAREV (Mavromatis and Karypis, 2022) addresses instruction decoding and execution order errors by utilizing a BFS execution module to dynamically filter reasoning steps and an adaptive decoding module to feedback KG information into the initial instructions for iterative optimization**.

**• UniKGQA (Jiang et al., 2023b) unifies the model architecture and parameter space for retrieval and reasoning, introducing "abstract subgraphs" to alleviate search space pressure and utilizing contrastive learning to unify pretraining tasks**.

**• StructGPT (Jiang et al., 2023a) proposes an iterative "Interface-Read-Reason" (IRR) framework that treats structured data as a black box, linearizing evidence through specific interfaces to guide the LLM in multi-round logical planning and reasoning**.

**• DECAF (Yu et al., 2023) combines semantic parsing with direct answering by using a T5 model to simultaneously decode logical forms and answers, enhancing robustness against parsing errors through the weighted fusion of both results**.

**• Think-on-Graph (ToG) (Sun et al., 2024) treats the LLM as an agent performing iterative beam search on a KG, where the LLM evaluates and prunes search paths in real-time to achieve interpretable reasoning exploration**.

**• RoG (Luo et al., 2024b) employs a "Plan-Retrieve-Reason" workflow, where the LLM first generates a relational path plan, then extracts specific subgraphs from the KG, and finally guides the LLM to generate faithful answers based on the retrieved paths**.

**• G-Retriever (He et al., 2024) models subgraph retrieval as a PCST optimization problem for textual graph understanding, combining graph embeddings (soft prompts) generated by a GAT with linearized subgraphs (hard prompts) for LLM reasoning**.

**• Dual-Reasoning (DualR) (Liu et al., 2025a) simulates a cognitive dual-system by utilizing the LLM’s semantic representation to drive a lightweight GNN for explicit reasoning, after which the LLM makes final decisions based on the reasoning chains**.

**• GNN-RAG (Mavromatis and Karypis, 2025) combines the topological reasoning of GNNs with the understanding capabilities of LLMs, using a GNN to calculate candidate answer probabilities and converting the retrieved shortest reasoning paths into natural language for LLM processing**.

**• SubgraphRAG (Li et al., 2025b) adopts Directed Distance Encoding (DDE) to capture long-distance structural relationships and utilizes a lightweight MLP to quickly filter subgraphs with adjustable density, achieving efficient contextual reasoning**.

**• D-RAG (Gao et al., 2025a) introduces differentiable retrieval by transforming discrete subgraph selection into an optimizable form via Gumbel-Softmax and neural prompt modules, enabling end-to-end collaborative optimization of the retriever and generator**.

**• MCTS-KBQA (Xiong et al., 2025) models semantic parsing as a Monte Carlo Tree Search (MCTS) task, using a step-wise reward mechanism and the UCT algorithm to balance path exploration, thereby overcoming the linear decision-making limitations of LLMs in complex logical queries**.

**• KBQA-o1 (Luo et al., 2025a) serves as a heuristic agent framework based on MCTS that simulates human reasoning through atomic query tools and incorporates an incremental fine-tuning mechanism to achieve selfevolution in low-resource environments**.

**• KG-Agent (Jiang et al., 2025) is an autonomous agent framework designed for small models that constructs a multi-functional toolbox and employs programmatic instruction fine-tuning, enabling the LLM to act as a planner that autonomously schedules tools and updates knowledge memory**.

**• Rule-KBQA (Zhang et al., 2025) is a framework for complex KBQA consisting of an induction phase and a deduction phase**. In induction, it constructs a comprehensive rule library by extracting rules from data and generating new ones using a fine-tuned LLM. In deduction, it employs a symbolic agent to retrieve relevant rules and incrementally build logical forms, utilizing the LLM as a discriminator to ensure reasoning accuracy and faithfulness to the knowledge base.

**• GCR (Luo et al., 2025b) restricts the LLM’s output space during the decoding phase using a prefix tree (KG-Trie), ensuring that generated reasoning paths strictly conform to the KG structure and eliminating hallucinations**.

**• COG (Zhao et al., 2025) is designed to enhance the faithfulness and accuracy of LLMs in KGQA. This method first employs structured knowledge decoding to enable LLMs to utilize their internal parametric knowledge for filling in intermediate entities when generating logical queries. Subsequently, a knowledge path correction mechanism leverages real triples from the KG to correct hallucinated entities produced by the LLMs and complete missing retrieval paths**.

**• BYOKG-RAG (Mavromatis et al., 2025) adopts a two-stage collaborative architecture where the LLM generates query primitives (Artifacts), which are then iteratively optimized in conjunction with various specialized retrieval tools such as paths or OpenCypher**.

**• iQUEST (Wang and Yu, 2025) is an iterative question-guided framework that dynamically generates answerable sub-questions and maintains a clear reasoning trajectory in heterogeneous KGs through a GNN-based forwardlooking search mechanism**.

**• ORT (Liu et al., 2025b) simulates human reverse thinking by initiating a reverse search from target labels at the ontology layer to construct abstract paths, which then guides forward entity retrieval to generate answers**.

**• KG-R1 (Song et al., 2025) draws inspiration from the O1 model by employing a single agent interacting with a schema-agnostic server and utilizes the GRPO reinforcement learning algorithm for end-to-end optimization, significantly reducing reasoning costs and enhancing cross-graph generalization**.

**• KnowCoder-A1 (Chen et al., 2025) adopts a multi-stage curriculum reinforcement learning approach, transitioning from cold-start fine-tuning to outcome-supervised GRPO optimization, fostering the model’s error recovery and path discovery capabilities through an "easy-to-hard" reward curriculum**.

**All experiments were conducted on four NVIDIA A6000 GPUs, each with 48GB memory. Due to the high computational cost, each experiment was run only once, and all results reported in this paper correspond to a single run without aggregation or error bars**.

**Supervised fine-tuning During the SFT stage, we trained the model for one epoch to learn the interaction protocol with the knowledge graph (KG)**.

**system. We set the learning rate to $5 \times 1 0 ^ { - 5 }$ and used 10 warm-up steps**.

**Reinforcement Learning Phase We utilize the cold-start model as the initial model for training. The branching factor is set to K = 16. The batch size is configured at 64, while the mini-batch size is set to 128. The learning rate is fixed at $1 \times 1 0 ^ { - 6 }$ without a warm-up phase. We employ a modified GRPO (Group Relative Policy Optimization) as the optimization objective, ensuring that the rewards for samples within each group are distinct. Additionally, we do not utilize KL divergence and have set the clipping coefficient to 0.2. During inference, we used vLLM as the decoding engine. We set the sampling temperature to 1.0, with top-p = 1 and top-k = 1, to encourage output diversity. The RL training consisted of 168 update steps. The total training cost was 84 GPU-hours**.

**Knowledge graph interaction system We implemented an interaction system based on Flask to facilitate communication between the model and the KG. For relationship retrieval at each node, we use Qwen3-Embedding-0.6B to retrieve the top 10 relations most relevant to the current query. This embedding model is used out-of-the-box without further fine-tuning. The Knowledge Graph is deployed on a cluster of four NVIDIA RTX 3090 GPUs (24GB VRAM each), utilizing Virtuoso for database management and 128GB of CPU memory**.

**## D Templates and Prompts**.

**For the trained Qwen2.5 model, we adopted the prompt template shown in Figure 8**.

**## D.2 Retrieval Prompt**.

**For relation retrieval with Qwen3-Embedding, we employed the prompt shown in Figure 9 to achieve strong retrieval performance**.

**## D.3 SPARQL Templates**.

**We list the SPARQL templates used for relation enumeration. Given a topic entity <mid>, these templates retrieve candidate relations under different structural patterns**.


