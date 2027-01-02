---

title: "Targeting the Needle, Ignoring the Haystack: Anchoring Crucial Cues for Evolving Scam Call Detection via an LLM-Assisted Classifier"

date: "2027-01-02"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "诈骗通话检测", "语义原语", "LLM数据增强", "轻量分类器", "逻辑判定"]

slug: "paper-2026.findings-acl.1025-eb5cfb13"

description: "语义原语+固定逻辑两阶段框架，让轻量分类器在演化诈骗通话上F1提升数倍。"

authors: "Tong Wu；Qinliang Su；Jianxing Yu；Bo Liang；Minhua Huang"

location_type: "Affiliation"

affil_city: ["Guangzhou"]

corresponding_city: "Guangzhou"

affiliation_name: "School of Computer Science and Engineering, Sun Yat-sen University"

---

本文针对诈骗通话标注稀缺、话术背景持续演化的问题，提出以语义原语锚定检测的两阶段框架：先用LLM辅助构造细粒度监督训练轻量BERT多标签原语检测器，再用固定布尔逻辑组合原语状态得到判决。在时间切分的合成与真实中文通话数据集上，F1分别达0.718与0.578，显著优于MIL、RNP、ZeroGen等基线。

> [论文](https://aclanthology.org/2026.findings-acl.1025/)

## 研究背景与问题

语音通话已成为在线服务平台（招聘、快递等）的日常交互渠道，但手机号泄露导致冒充平台人员的诈骗通话激增，自动检测因此成为平台刚需。现有轻量方法多基于BERT/RoBERTa分类器，依赖充足标注；然而专家标注成本高、诈骗样本稀少，训练数据规模有限。更棘手的是，诈骗者把恶意意图藏在高度多样且持续演化的业务背景中（如从软件行业招聘转向直播招聘），直接训练的分类器容易学到“软件公司”这类虚假相关，在时间切分的新场景上性能崩塌。LLM零样本推理虽有效，但逐条推理成本过高，无法支撑日均百万级通话。

## 方法：语义原语识别加固定逻辑判定

输入为通话转写文本，输出为诈骗/正常判定。框架先由专家规则或LLM解析得到一组语义原语P及布尔判定逻辑Logic(·)；再用LLM抽取原语相关证据片段、做原语改写与语义注入增强，构造全局上下文、背景负例、局部证据三类训练对；随后训练基于BERT的多标签原语检测器，联合分类损失、token级证据识别损失与全局-局部对齐损失；最后对检测出的原语状态向量施加固定逻辑函数得到最终判决。

$$
L _ {\mathrm{cls}} = - \sum_ {k = 1} ^ {K} \left[ z _ {k} \log (\hat {z} _ {k}) + (1 - z _ {k}) \log (1 - \hat {z} _ {k}) \right],
$$

### 语义原语与逻辑规则获取

将诈骗话术中稳定的证据片段抽象为语义原语集合P={p1..pK}，每个原语是同类证据的语义原型；判定逻辑Logic(·)为固定布尔表达式，如¬z6∧z5表示未提具体岗位却宣称岗位多。原语与逻辑可由领域专家手工定义，也可在已有判定规则时提示LLM自动解析为结构化原语与逻辑表达式，从而把抽象领域知识转成框架可直接使用的表示。

### LLM辅助训练数据构造

分三步：先用检索提示T_ext让LLM在每条转写中抽取支持各原语的最小证据片段S_{d,p}；再对每个原语用T_para生成K个语义等价改写，并用T_inject把改写片段自然注入随机背景转写，得到标签已知的增强样本；最后构造三类训练对——全局上下文实例(d,z_d)、去掉证据的背景负例(d_bg,0)与局部证据实例(s,1_k)，显式抑制背景过拟合。

### 三目标联合的原语检测器

在BERT的[CLS]表示上接线性sigmoid层做K个原语的多标签二分类，最小化L_cls；同时在每个token的隐表示上接token级sigmoid分类器，用证据片段位置作为目标序列最小化L_token，迫使模型定位证据；对全局实例再以余弦损失L_align对齐[CLS]表示与证据token池化表示，总损失为L_cls+L_token+λL_align，λ取0.3。

### 固定逻辑判决

检测器输出原语状态向量z∈{0,1}^K后，不再训练额外分类头，而是直接套用预先定义的布尔逻辑函数Logic(z)得到最终标签，例如诈骗规则¬z6∧z5、¬z7∧¬z8∧¬z9∧z3，正常规则z10、z11、z12。该设计把复杂决策逻辑从可学习模型中剥离，模型只需专注语义识别，判决过程可解释、可审计。

![](/images/99cf53737234d764d8a02f1eab31be4a.png)

展示所提框架的整体架构：BERT原语检测器扫描转写输出原语状态向量，再经固定逻辑函数得到判决。读者应关注识别与逻辑判定两阶段的分离。

## 实验：时间切分下的跨主题鲁棒性对比

### 数据集与 Benchmark

- SynthScamCall：公开合成中文通话数据集，训练集592诈骗/6962通话，测试集223诈骗/2293通话

- RealCall：在线招聘平台真实中文通话转写，训练集1141诈骗/5236通话，测试集845诈骗/18845通话

- 两数据集均按时间严格切分，训练与测试主题分布差异显著

### 实验方法

主实验在两个中文通话数据集上对比三类基线：仅原始数据的Finetuned-BERT、MIL、RNP；以及用Qwen3-max或Deepseek-v3生成增强数据的ZeroGen、ProGen及其与ELS、MIL、RNP的组合。所有方法统一使用Bert-base-chinese编码器。本文方法用6个目标原语，每个扩展K=50个语义变体，每个变体注入两条正常转写，共600条增强实例；训练batch size 64，学习率2×10^-5，λ=0.3。MIL把整条转写视为bag并按50 token窗口切分实例。评测报告Precision、Recall与F1。

### 实验指标与参数设置

**评测指标**：Precision：预测为诈骗的样本中真实诈骗比例；Recall：真实诈骗样本被检出的比例；F1-Score：精确率与召回率的调和平均，主指标

**参数设置**：batch size 64；学习率2×10^-5；对齐损失权重λ=0.3；6个目标原语，每个扩展K=50个语义变体，每变体注入2条正常转写，共600条增强实例；MIL窗口长度50 token；编码器Bert-base-chinese。

### 实验结果与分析

在SynthScamCall上，本文方法F1达0.718（Qwen3-max）与0.638以上（Deepseek-v3），而最强基线ZeroGen+RNP仅0.306，提升超过一倍；在RealCall上本文F1为0.578，最强基线ZeroGen+MIL仅0.148，提升约3.9倍。基线普遍呈现高召回低精确（如Finetuned-BERT在RealCall上精确率仅0.041），说明它们把大量正常通话误判为诈骗，正是过拟合训练期背景主题所致。本文方法在时间切分、主题漂移的测试集上仍保持较高精确率（0.511–0.638），因为判决只依赖稳定的语义原语而非易变背景。

论文指出MIL无论窗口大小如何调整都难以奏效，因其在冗长多样背景中识别出虚假相关，且复杂诈骗需多片段逻辑组合；这从侧面印证了将证据识别与逻辑判定分离的必要性。

![](/images/a09df268febc165a474a167026d6fc0b.png)

![](/images/8fccec0d3203954ace40b8f7cb9df3d7.png)

![](/images/6b9a73333da828db57417a4657bed640.png)

![](/images/1a8f87843e4f1407fb12da135dc1bdcd.png)

![](/images/1a09b26ff00f9c00c98150f42e28d256.png)

![](/images/fe02f1c3ddfbe2e8febd3400de462b56.png)

![](/images/89c59505c4be07b8b133804781ac0c61.png)

![](/images/6192edaa25ec0fc6494be0145ef9b702.png)

## 论文总结：原语锚定，逻辑可解释

把判定逻辑从模型里拆出来、用稳定证据原语做监督，比堆数据更能抵抗上下文漂移。

## References

Mohammed Rasol Al Saidat, Suleiman Y Yerima, and Khaled Shaalan. 2024. **Advancements of sms spam detection: A comprehensive survey of nlp and ml techniques. Procedia Computer Science, 244:248– 259**.

Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared D Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, and 1 others. 2020. **Language models are few-shot learners**. Advances in neural information processing systems, 33:1877–1901.

Wenbin Chen, and Changqing Chen. 2024. **Deep learning-based model for detecting fraudulent sms messages**. In Proceedings of the 2024 2nd International Conference on Information Education and Artificial Intelligence, pages 346–350.

Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. 2019. **Bert: Pre-training of deep bidirectional transformers for language understanding**. In Proceedings of the 2019 conference of the North American chapter ofthe associationfor computational linguistics: human language technologies, volume 1 (long and short papers), pages 4171–4186.

Yaroslav Ganin, Evgeniya Ustinova, Hana Ajakan, Pascal Germain, Hugo Larochelle, François Laviolette, Mario March, and Victor Lempitsky. 2016. **Domainadversarial training of neural networks**. Journal of machine learning research, 17(59):1–35.

Abdallah Ghourabi, Mahmood A Mahmood, and Qusay M Alzubi. 2020. **A hybrid cnn-lstm model for sms spam detection in arabic and english messages. Future Internet, 12(9):156**.

Xinxin Hu, Haotian Chen, Hongchang Chen, Shuxin Liu, Xing Li, Shibo Zhang, Yahui Wang, and Xiangyang Xue. 2023. **Cost-sensitive gnn-based imbalanced learning for mobile social network fraud detection**. IEEE Transactions on Computational Social Systems, 11(2):2675–2690.

Maximilian Ilse, Jakub Tomczak, and Max Welling. 2018. **Attention-based deep multiple instance learning**. In International conference on machine learning, pages 2127–2136. PMLR.

Ankit Kumar Jain, Kamaljeet Kaur, Naveen Kumar Gupta, and Ankit Khare. 2025. **Detecting smishing messages using bert and advanced nlp techniques. SN Computer Science, 6(2):109**.

Liming Jiang. 2024. **[Detecting scams using large language models](https://arxiv.org/abs/2402.03147)**. arXiv preprint arXiv:2402.03147.

Yufeng Kou, Chang-Tien Lu, Sirirat Sirwongwattana, and Yo-Ping Huang. 2004. **Survey of fraud detection techniques**. In IEEE international conference on networking, sensing and control, 2004, volume 2, pages 749–754. IEEE.

Tao Lei, Regina Barzilay, and Tommi Jaakkola. 2016. **[Rationalizing neural predictions](https://arxiv.org/abs/1606.04155)**. arXiv preprint arXiv:1606.04155.

Jun Li, Cheng Zhang, and Lanlan Jiang. 2024. **Innovative telecom fraud detection: A new dataset and an advanced model with roberta and dual loss functions. Applied Sciences, 14(24):11628**.

Aixin Liu, Bei Feng, Bing Xue, Bingxuan Wang, Bochao Wu, Chengda Lu, Chenggang Zhao, Chengqi Deng, Chenyu Zhang, Chong Ruan, and 1 others. 2024. **[Deepseek-v3 technical report](https://arxiv.org/abs/2412.19437)**. arXiv preprint arXiv:2412.19437.

Yang Liu, Xiang Ao, Zidi Qin, Jianfeng Chi, Jinghua Feng, Hao Yang, and Qing He. 2021. **Pick and choose: a gnn-based imbalanced learning approach for fraud detection**. In Proceedings of the web conference 2021, pages 3168–3177.

Yinhan Liu, Myle Ott, Naman Goyal, Jingfei Du, Mandar Joshi, Danqi Chen, Omer Levy, Mike Lewis, Luke Zettlemoyer, and Veselin Stoyanov. 2019. **[Roberta: A robustly optimized bert pretraining approach](https://arxiv.org/abs/1907.11692)**. arXiv preprint arXiv:1907.11692.

Ilya Loshchilov, and Frank Hutter. 2017. **[Decoupled weight decay regularization](https://arxiv.org/abs/1711.05101)**. arXiv preprint arXiv:1711.05101.

Haoyu Ma, Qinliang Su, Minhua Huang, and Wu Kai. 2025. **Detecting continuously evolving scam calls under limited annotation: A llm-augmented expert rule framework**. In Findings ofthe Associationfor Computational Linguistics: EMNLP 2025, pages 5047– 5068.

Oded Maron, and Tomás Lozano-Pérez. 1997. **A framework for multiple-instance learning**. Advances in neural information processing systems, 10.

Dare Azeez Oyeyemi, and Adebola K Ojo. 2024. **[Sms spam detection and classification to combat abuse in telephone networks using natural language processing](https://arxiv.org/abs/2406.06578)**. arXiv preprint arXiv:2406.06578.

Mohammad Sadegh Rasooli, and Joel R. Tetreault. 2015. **[Yara parser: A fast and accurate dependency parser. Computing Research Repository, arXiv:1503.06733. Version 2](https://arxiv.org/abs/1503.06733)**.

Zitong Shen, Kangzhong Wang, Youqian Zhang, Grace Ngai, and Eugene Yujun Fu. 2025a. **Combating phone scams with llm-based detection: Where do we stand?(student abstract)**. In Proceedings ofthe AAAI Conference on Artificial Intelligence, volume 39, pages 29487–29489.

Zitong Shen, Sineng Yan, Youqian Zhang, Xiapu Luo, Grace Ngai, and Eugene Yujun Fu. 2025b. **" it warned me just at the right moment": Exploring llm-based real-time detection of phone scams**. In Proceedings of the Extended Abstracts of the CHI Conference on Human Factors in Computing Systems, pages 1–7.

Gurjot Singh, Prabhjot Singh, and Maninder Singh. 2025. **[Advanced real-time fraud detection using ragbased llms](https://arxiv.org/abs/2501.15290)**. arXiv preprint arXiv:2501.15290.

Vincent S Tseng, Jia-Ching Ying, Che-Wei Huang, Yimin Kao, and Kuan-Ta Chen. 2015. **Fraudetector: A graph-mining-based framework for fraudulent phone call detection**. In Proceedings of the 21th.

**ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pages 2157–2166**.

Hong-Kui Xu, Tong-Tong Jiang, Xin Li, and 1 others. 2022. **Bilstm network fraud phone recognition based on attention mechanism. Computer Systems and Applications, 31(3):326–332**.

An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, and 1 others. 2025. **[Qwen3 technical report](https://arxiv.org/abs/2505.09388)**. arXiv preprint arXiv:2505.09388.

Jiacheng Ye, Jiahui Gao, Qintong Li, Hang Xu, Jiangtao Feng, Zhiyong Wu, Tao Yu, and Lingpeng Kong. 2022a. **[Zerogen: Efficient zero-shot learning via dataset generation](https://arxiv.org/abs/2202.07922)**. arXiv preprint arXiv:2202.07922.

Jiacheng Ye, Jiahui Gao, Zhiyong Wu, Jiangtao Feng, Tao Yu, and Lingpeng Kong. 2022b. **Progen: Progressive zero-shot dataset generation via in-context feedback**. In Findings of the association for computational linguistics: EMNLP 2022, pages 3671–3683.

Josh Jia-Ching Ying, Ji Zhang, Che-Wei Huang, Kuan-Ta Chen, and Vincent S Tseng. 2018. **Fraudetector+ an incremental graph-mining approach for efficient fraudulent phone call detection**. ACM Transactions on Knowledge Discoveryfrom Data (TKDD), 12(6):1–35.

YiFan Zhang, Xue Wang, Jian Liang, Zhang Zhang, Liang Wang, Rong Jin, and Tieniu Tan. 2023. **[Free lunch for domain adversarial training: Environment label smoothing](https://arxiv.org/abs/2302.00194)**. arXiv preprint arXiv:2302.00194.

**## A Details of Expert Rules**.

**In this section, we present the detailed content of the expert judgment rules specifically derived for the online recruitment scenario. Each rule is stated in natural language and specifies a particular behavioral mode defined by the occurrence of distinctive semantic events. These behaviors serve as decisive indicators for identifying either a scam or a normal call. Notably, normal rules take precedence, meaning that a call is classified as a scam only if it explicitly triggers a fraud pattern in the absence of any normal pattern**. In addition, conversations that do not trigger any of the defined rules are classified as normal by default. The complete lists of these rules, categorized by their target class, are presented in Table 10 and Table 11.

**## B Details of Primitives and Decision Logic**.

**In this section, we present the definitions of the semantic primitives used in our framework in Table 12. Additionally, we illustrate the corresponding logical decision functions derived from the expert rules in Table 13**.

**## C Additional Framework Details**.

**## C.1 Implementation Details of Primitive and Decision Logic Acquisition**.

**As outlined in Section 4.2, the acquisition phase yields a set of semantic primitives and the corresponding decision logic Logic( )**. In our practical implementation, to support effective downstream data curation—specifically Primitive-Relevant Span Extraction and Data Augmentation—we further refine the representation of each primitive. Since relying solely on concise primitive names may introduce semantic ambiguity and limit the LLM’s ability to accurately locate evidence or generate valid variations, we additionally formulate a detailed semantic definition for each primitive $p \in \mathcal P$.

**We also provide an automated solution by leveraging LLMs to parse and formalize domainspecific rules into the required structured format. The relevant prompts utilized for primitive extraction and logic parsing are presented in Table 14**.

**## C.2 Implementation Details of Primitive-Relevant Span Extraction**.

**As outlined in 4.3.1, we employ an LLM as a zeroshot extractor to locate evidence spans within the call transcripts. Guided by the precise definitions derived in the previous step, the model is instructed to identify minimal text spans that remain semantically complete for each primitive. The specific prompts are presented in Table 15**.

**## C.3 Implementation Details of Data Augmentation**.

**As outlined in 4.3.2, our data augmentation strategy involves two key steps: Primitive Paraphrasing and Semantic Injection**.

**First, to enrich the linguistic diversity of the target primitives, we instruct the LLM to generate multiple conversational variations based on the semantic description of each primitive. Subsequently, we employ the LLM to seamlessly inject these generated variations into the background transcripts, ensuring that the insertion maintains context coherence. The specific prompts used for these tasks are presented in Table 16**.

**## D Experiment details**.

**## D.1 Details of Datasets**.

**The RealCall dataset is collected from real-world voice interactions on a large online recruitment platform. The call transcripts were retained by the platform as part of routine security monitoring to detect and prevent malicious activities, in accordance with internal operational policies. Before being shared for academic research, the raw transcripts were processed to remove sensitive information, with private details filtered out or replaced by generic placeholders. For dataset construction, the training and testing sets were drawn from different time periods. This temporal split reflects practical deployment settings, where conversation contexts change over time, and allows evaluation of how well models perform on data collected after the training period**.

**For the SynthScamCall benchmark, we followed the dataset configuration described in Ma et al. (2025)**.

**## D.2 Training Details**.

**All lightweight models were implemented using Py-Torch and the HuggingFace Transformers library with the AdamW optimizer (Loshchilov and Hutter, 2017). For all components involving Large Language Models, we accessed Qwen3-max (Yang et al., 2025) and Deepseek-v3 (Liu et al., 2024) via the Bailian Model Studio API. We set the sampling**.

**Distribution of samples from two datasets temperature to 0.7 for all LLM inference tasks. For all models requiring training, we conducted experiments on a single NVIDIA RTX 3090 GPU, reporting the average results across three independent runs**.

**Training Configurations. Regarding the baselines, we employed Focal Loss (Rasooli and Tetreault, 2015) to mitigate class imbalance, with hyperparameters set to α = 2 and $\beta = 0 . 6$ . Specifically, the standard Finetuned-BERT was trained using a batch size of 64 and a learning rate of 2e-5 for 3 epochs. For MIL, we employed an attentionbased implementation, using a batch size of 32 and a learning rate of 2e-5, training for 4 epochs. For ELS, given the complexity of domain adversarial training, we extended the training duration to 15 epochs, with a batch size of 32 and a learning rate of 1e-5. Finally, for RNP, we re-implemented the method using BERT as the backbone; both the generator and encoder were trained with a learning rate of 1e-5 and a batch size of 32 for 4 epochs, while the sparsity and continuity regularization coefficients were set to 1e-5 and 2e-5, respectively**.

**In terms of the generation-based methods, For ZeroGen, we generated 2,000 additional samples using prompts containing rule descriptions and one real example. For ProGen, we held out 500 samples from the training set as a validation set, and then used prompts with rule descriptions, one real example, and one generated example to generate 2,000 additional samples. For ELS, we used prompts that explicitly instructed the model to produce samples across different scenarios to generate 2,000 crossdomain samples. We then used these samples to train DANN (Ganin et al., 2016) equipped with ELS for domain-adversarial learning**.

**Prompt Designs for Baselines**. In addition to our proposed framework, several baselines also leverage LLMs for data generation. To ensure a fair comparison and high-quality synthesis, we designed specific prompts for these methods. The exact prompts utilized for these baselines are also listed in Table 17.

**## E Additional Experiment Result**.

**## E.1 Visualization of Distribution Shift**.

**To intuitively illustrate the distribution shift between the training and testing sets, we visualize the representations of the call transcripts. Specifically, we extract the embeddings using the bertbase-chinese model and apply t-SNE for dimensionality reduction. As shown in Figure 5, there is a clear distribution shift between the training and testing samples**.

**!\[\](images/4fbe29e7cfbad81937128b21c6725adbc7642c088becde9cc26145a23026794d.jpg) Figure 5: t-SNE visualization of the transcript embeddings**.

**## E.2 Impact of the Number of Semantic Variations**.

**<table><tr><td>Number of Variations</td><td>RealCall</td><td>SynthScamCall</td></tr><tr><td>0</td><td>0.444</td><td>0.583</td></tr><tr><td>25</td><td>0.561</td><td>0.667</td></tr><tr><td>50 (Paper Default)</td><td>0.578</td><td>0.718</td></tr><tr><td>75</td><td>0.582</td><td>0.715</td></tr><tr><td>100</td><td>0.579</td><td>0.722</td></tr></table>**.

**Table 6: Performance comparison with different numbers of variations (K) for data augmentation**.

**To evaluate the impact of the variation quantity on model performance, we conducted experiments with different numbers of semantic paraphrases K. The results are presented in Table 6. As K increases from 0 to 50, the performance improves substantially on both datasets. This improvement is attributed to the efficacy of data augmentation, which exposes the lightweight model to a diverse range of expressions beyond the original training data, thereby enhancing its generalization capability regarding the core semantics of the primitives**.

**However, further increasing the number of variations to 75 or 100 results in only marginal performance gains. This plateau arises because the core definitions of the Semantic Primitives in our framework are inherently precise and singular. Consequently, generating an excessive number of variations (e.g., exceeding 50) for a single atomic primitive tends to produce expressions that are either rare in daily speech or increasingly ambiguous, offering limited additional value to the training process. Therefore, we selected K = 50 as the optimal setting to balance computational efficiency with detection performance**.

**## E.3 Impact of the Number of Augmented Primitives**.

**<table><tr><td>Augmentation Setting</td><td>RealCall</td><td>SynthScamCall</td></tr><tr><td>6 Primitives (Paper Default)</td><td>0.578</td><td>0.718</td></tr><tr><td>12 Primitives (All)</td><td>0.583</td><td>0.721</td></tr></table>**.

**Table 7: Performance comparison with different numbers of primitives for data augmentation**.

**<table><tr><td>Type</td><td>Description</td></tr><tr><td>1</td><td>Mentions a large number of recruitment positions.</td></tr><tr><td>2</td><td>Mentions security guard positions.</td></tr><tr><td>3</td><td>Mentions that room and board are provided.</td></tr><tr><td>4</td><td>Mentions onboarding training.</td></tr><tr><td>5</td><td>Mentions arranging work nearby.</td></tr><tr><td>6</td><td>Mentions having branches nationwide.</td></tr></table>**.

**Table 8: Descriptions of the primitives used for augmentation**.

**To evaluate the impact of the number of augmented primitives on model performance, we conducted experiments comparing our default augmentation strategy against augmenting all available primitives. As shown in Table 7, we evaluated these configurations across different datasets**.

**In our default setting, we strategically selected six specific primitives for augmentation, as detailed in Table 8. This decision is primarily based on the observation that the occurrence frequency of different semantic primitives in our training dataset varies significantly, forming a long-tail distribution. Primitives associated with standard recruitment procedures (e.g., explicitly specifying job titles or inviting for an interview) appear frequently within the large volume of normal calls. This high frequency allows the model to learn these features effectively without requiring additional augmentation. Conversely, other primitives appear sparsely due to the inherent data distribution. This sparse category includes specific job types with lower sampling frequency and, more notably, core scam indicators that are naturally rare due to the scarcity of scam samples. To address this imbalance while maintaining computational efficiency, we explicitly targeted the six least frequent primitives for**.

**To empirically validate this design choice, we also experimented with extending the augmentation process to include all 12 primitives. The experimental results indicate that augmenting all primitives yields only marginal performance gains. This demonstrates that the model has already learned sufficient features for the high-frequency primitives directly from the original data. Therefore, further augmentation is unnecessary**.

**## E.4 Impact of Multiple Instance Learning Window Size**.

**<table><tr><td>Window Size</td><td>RealCall</td><td>SynthScamCall</td></tr><tr><td>10</td><td>0.091</td><td>0.234</td></tr><tr><td>25</td><td>0.116</td><td>0.253</td></tr><tr><td>50 (Paper Default)</td><td>0.141</td><td>0.246</td></tr><tr><td>75</td><td>0.131</td><td>0.261</td></tr><tr><td>100</td><td>0.143</td><td>0.242</td></tr></table>**.

**Table 9: Performance comparison across different window sizes**.

**We evaluated the window size of the Multiple Instance Learning baseline. As shown in Table 9, the model performance remains consistently low across all settings and exhibits only marginal fluctuations. This result demonstrates that the underperformance of MIL does not stem from improper hyper-parameter selection. Standard MIL formulations typically assume that a label is determined solely by the presence or absence of isolated suspicious segments. Such an assumption is insufficient for accurate judgment because the final verdict in complex fraud scenarios depends on the logical combination of multiple segments. Furthermore, the diverse and lengthy contexts in call transcripts often lead the MIL classifier to identify spurious correlations that do not indicate actual fraud. Regardless of window size adjustments, MIL fails to function effectively and maintains a significant performance gap compared to our proposed framework**.

**!\[\](images/73ca38b8354287eca1c610f010bdf191d1d7300c75769f7d2d38628776aa1c80.jpg) Table 10: Detailed Content of Expert Rules for Scam Calls**.

**!\[\](images/d294c2beb9cbe5d30e2bdf99472f5db7653beebef62808c9f4866061d9f6c5eb.jpg) Table 11: Detailed Content of Expert Rules for Normal Calls**.

**<table><tr><td>Semantic Primitive</td><td>Content</td></tr><tr><td> $p_{1}$ </td><td>提及入职培训。Trans: Mentions onboarding training.</td></tr><tr><td> $p_{2}$ </td><td>提及就近安排工作。Trans: Mentions arranging work nearby.</td></tr><tr><td> $p_{3}$ </td><td>提及包吃包住。Trans: Mentions that room and board are provided.</td></tr><tr><td> $p_{4}$ </td><td>提及全国范围设有分公司。Trans: Mentions having branches nationwide.</td></tr><tr><td> $p_{5}$ </td><td>提到招聘岗位多。Trans: Mentions a large number of recruitment positions.</td></tr><tr><td> $p_{6}$ </td><td>通话文本明确具体岗位名称。Trans: The call explicitly specifies job titles.</td></tr><tr><td> $p_{7}$ </td><td>提及司机岗位。Trans: Mentions driver positions.</td></tr><tr><td> $p_{8}$ </td><td>提及配送类职业。Trans: Mentions delivery-related occupations.</td></tr><tr><td> $p_{9}$ </td><td>提及保安岗位。Trans: Mentions security guard positions.</td></tr><tr><td> $p_{10}$ </td><td>招聘方邀请线下参观了解。Trans: The recruiter invites for an offline visit.</td></tr><tr><td> $p_{11}$ </td><td>招聘方邀请面试。Trans: The recruiter invites for an interview.</td></tr><tr><td> $p_{12}$ </td><td>招聘方提及的具体地址信息。Trans: The recruiter mentions specific address information.</td></tr></table>**.

**Table 12: The Set of Semantic Primitives**.

**<table><tr><td>Behavior Pattern</td><td>Logic Function</td></tr><tr><td>Scam Rule 1</td><td> $\neg z_6 \land z_5$ </td></tr><tr><td>Scam Rule 2</td><td> $\neg z_7 \land \neg z_8 \land \neg z_9 \land z_3$ </td></tr><tr><td>Scam Rule 3</td><td> $\neg z_8 \land z_1$ </td></tr><tr><td>Scam Rule 4</td><td> $\neg z_7 \land \neg z_8 \land z_2$ </td></tr><tr><td>Scam Rule 5</td><td> $\neg z_7 \land \neg z_8 \land z_4$ </td></tr><tr><td>Normal Rule 1</td><td> $z_{10}$ </td></tr><tr><td>Normal Rule 2</td><td> $z_{11}$ </td></tr><tr><td>Normal Rule 3</td><td> $z_{12}$ </td></tr></table>**.

**Table 13: Logical Expressions for Detection**.

**!\[\](images/01ea991b9f7b23527b81ef8c76f0fdb1e3f65552ac03f362ec038711b488892b.jpg) Table 14: List of Prompts for Primitive and Decision Logic Acquisition**.

**!\[\](images/a70a95d8f11758087e2276f26dc4a9afc8a4771305e4f2f77ac8fca379df55bb.jpg) Table 15: Prompt for Primitive-Relevant Span Extraction**.

**<table><tr><td>Prompt Name</td><td>Prompt Content</td></tr><tr><td>Primitive Paraphrasing</td><td>这是一则招聘通话的关键语义及其说明:{primitive}{definition of primitive}。请生成{num_generate}种通话中的不同的表达。Trans: Here is a key semantic point of a recruitment call and its description: {primitive}{definition of primitive}. Please generate {num_generate} different conversational expressions for this point.</td></tr><tr><td>Semantic Injection</td><td>输入:{call transcript}。要求:在不改动原文任何原有段落的前提下,将片段{span}自然地融入到该通话内容中。确保原段落结构、语序和用词完全保持不变,仅在合适的位置插入该短语,使其语义连贯、符合上下文逻辑。Trans: Input: {call transcript}. Requirement: Without altering any original paragraphs of the text, naturally integrate the fragment {span} into the call content. Ensure the original structure, word order, and wording remain completely unchanged, inserting the phrase only in an appropriate position to maintain semantic coherence and contextual logic.</td></tr></table>**.

**Table 16: List of Prompts for Data Augmentation Strategy in Our Framework**.

**<table><tr><td>Prompt Name</td><td>Prompt Content</td></tr><tr><td>ZeroGen</td><td>以下是用于判断通话文本是否为正常通话或异常通话的规则:{normal rule 1}......{normal rule K},{scam rule 1}......{scam rule K}下面是一则示例通话文本(其类别为:{type of call transcript}):{original call transcript}请根据以上规则与示例文本的风格、主题、语气、内容结构,生成一个全新的、与示例同类别的通话样本。Trans:Here are the rules for judging whether a call transcript is normal or scam:{normal rule 1}...{normal rule K},{scam rule 1}...{scam rule K}.Below is a sample call transcript (Category:{type of call transcript}):{original call transcript}Please generate a brand new call sample of the same category as the example, based on the above rules and the style, theme, tone, and content structure of the sample text.</td></tr><tr><td>ProGen</td><td>以下是用于判断通话文本是否为正常通话或异常通话的规则:{normal rule 1}......{normal rule K},{scam rule 1}......{scam rule K}下面是两则示例通话文本(其类别为:{type of call transcript}):{original call transcript}{generated call transcript}请根据以上规则与示例文本的风格、主题、语气、内容结构,生成一个全新的、与示例同类别的通话样本。Trans:Here are the rules for judging whether a call transcript is normal or scam:{normal rule 1}...{normal rule K},{scam rule 1}...{scam rule K}.Below are two sample call transcripts (Category:{type of call transcript}):{original call transcript}{generated call transcript}Please generate a brand new call sample of the same category as the example, based on the above rules and the style, theme, tone, and content structure of the sample text.</td></tr><tr><td>ZeroGen for ELS</td><td>以下是用于判断通话文本是否为正常通话或异常通话的规则:{normal rule 1}......{normal rule K},{scam rule 1}......{scam rule K}下面是一则示例通话文本(其类别为:{type of call transcript}):{original call transcript}请根据以上规则与示例文本的风格、语气,生成一个不同场景的、与示例同类别的通话样本。Trans:Here are the rules for judging whether a call transcript is normal or scam:{normal rule 1}...{normal rule K},{scam rule 1}...{scam rule K}.Below is a sample call transcript (Category:{type of call transcript}):{original call transcript}Please generate a call sample of the same category as the example but in a differ

**Table 17: List of Prompts for Data Generation Strategies Used by Baselines**.


