---

title: "S2ST-Omni: Hierarchical Language-Aware SpeechLLM Adaptation for Multilingual Speech-to-Speech Translation"

date: "2026-11-28"

year: "2026"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "语音到语音翻译", "语音大语言模型", "语言感知", "CTC", "适配器"]

slug: "paper-2026.findings-acl.1004-4c94161f"

description: "S2ST-Omni用分层语言感知把Whisper与Qwen3桥接，组合式语音翻译在CVSS-C三方向全面领先。"

authors: "Yu Pan；Xiongfei Wu；Yuguang Yang；Jixun Yao；Maxime Cordy；Lei Ma；Jianjun Zhao"

location_type: "Affiliation"

affil_city: ["Fukuoka"]

corresponding_city: "Fukuoka"

affiliation_name: "Kyushu University"

---

论文提出组合式S2ST框架S2ST-Omni：混合语音适配器按“先局部后全局”桥接Whisper与Qwen3，LA-Dual-CTC在声学层用FiLM注入源语言条件，LAP在语言层构造语言感知提示，配合两阶段渐进微调。在CVSS-C的Fr/Es/De→En上平均BLEU达35.67、ASR-BLEU达33.45，均显著超过StreamSpeech等强基线。

> [论文](https://aclanthology.org/2026.findings-acl.1004/)

## 研究背景与问题

语音到语音翻译（S2ST）要把多语种源语音直接转成目标语言语音，在跨语言沟通、医疗与教育场景中价值明确。现有路线分两类：一类是Translatotron、SeamlessM4T等端到端模型，在单一网络里同时完成语音理解、跨语言翻译与语音生成，子任务之间容易产生优化折衷，缺少可解释的中间文本，且大规模语音-语音平行数据稀缺，难以扩展；另一类是组合式架构，把任务拆成S2TT前端加TTS后端，DASpeech用两遍式设计、ComSpeech用CTC词表适配器连接预训练S2TT与TTS，可控性和可解释性更好，但仍依赖昂贵的语音对，且适配器停留在词表或音素级嵌入，接口浅、上下文弱，在语义复杂或歧义话语上鲁棒性不足。更关键的是，已有系统在声学层和语言层都几乎没有显式建模源语言信息，而德语动词后置、法语形容词后置等句法与音系差异恰恰是多语种翻译准确性的关键。与此同时，Whisper等强语音编码器与Qwen3等强多语LLM已经成熟，如何把二者高质量桥接、并把源语言先验注入进去，成为组合式S2ST值得现在攻克的问题。

## 方法：混合适配器桥接Whisper与Qwen3并双层注入语言信息

S2ST-Omni把S2ST拆成可独立优化的S2TT前端与即插即用TTS后端。前端输入源语种语音，经Whisper Large-v3编码器得到帧级表示，再由混合语音适配器按“先局部后全局”的顺序先做深度可分离卷积建模局部声学模式、再降采样后用Transformer建模长程语义，最后投影到Qwen3-4B的隐空间；中间降采样特征同时送入LA-Dual-CTC做语言感知的辅助监督，LLM输入端则由LAP拼接语言感知提示。LLM自回归输出英文文本，交给IndexTTS 2等任意TTS后端合成目标语音。训练采用两阶段渐进微调：先冻结编码器与LLM、只训适配器与CTC头建立语音-文本对齐，再挂LoRA并降低CTC权重提升翻译能力。

### 局部到全局混合语音适配器

适配器先把Whisper输出的1280维帧表示经LayerNorm、GELU与线性层投影到1024维，再堆叠两个深度可分离一维卷积块（卷积核k=7，后接扩展比4的FFN与残差），专门捕捉音素级局部声学模式；随后用核为5、步长为2的带步长卷积把序列长度压缩到约一半，既降低全局注意力的计算开销，又通过可学习降采样保留翻译相关信息；最后接两个4头Transformer块建模长程语义依赖，经LayerNorm与线性层映射到3584维的LLM隐空间。相比每层都做全局混合的Conformer适配器和只做逐帧线性投影的MLP适配器，该设计把局部与全局建模解耦，避免早期全局混合稀释细粒度线索，也不把短时音素建模的负担推给LLM。

### 语言感知提示LAP

LAP在LLM输入端注入语言级先验。给定源语言标识（推理时取自Whisper内置语言识别，训练时取自数据标签），用模板“The following is [LANG] speech. Translate it accurately into English.”实例化提示，其中[LANG]替换为完整语言名（如fr→French），再用LLM分词器编码得到提示嵌入，与语音表示Z和目标文本嵌入拼接成LLM输入序列。这样无需额外参数或模块，就显式声明了源语言并引导LLM进入正确的语言对翻译模式，激活预训练阶段习得的多语知识，属于自上而下的语言感知。

### 语言感知双CTC（LA-Dual-CTC）

LA-Dual-CTC在声学层注入语言信息，且刻意作用在适配器的降采样中间特征H^down而非最终输出上，以保证特征既保留CTC所需的单调对齐结构，又与后续负责高层语义的全局注意力层解耦。具体做法是把源语言嵌入送入小MLP生成FiLM参数(γ_ℓ, β_ℓ)，并引入初始化为0.5的可学习标量门g控制调制强度，得到语言条件特征Z^src=(1+gγ_ℓ)⊙H^down+gβ_ℓ，在其上接源端CTC头；由于目标语言固定为英语，目标CTC头直接作用于H^down不做语言条件。双CTC同时提供源端与目标端监督，形成自下而上的语言感知，并复用Whisper特征完成语言识别，几乎不增加延迟。

### 任务特定渐进微调PFT

由于冻结的Whisper编码器、大规模预训练LLM、新初始化适配器与辅助CTC头在初始化与优化动态上高度异构，作者采用两阶段策略。Stage I冻结编码器与Qwen3基座，只训练混合适配器与LA-Dual-CTC，损失为交叉熵加α1=0.1的源CTC与β1=0.2的目标CTC，让LLM充当固定条件语言模型、适配器专注对齐；Stage II在Qwen3自注意力的query与value投影上挂LoRA（秩r=8、缩放α=32、dropout 0.1），以更高学习率优化LoRA，同时以更小学习率继续训练适配器与CTC头，并把CTC权重降为α2=0.01、β2=0.05，把优化重心转向端到端翻译质量，从而先稳对齐再提翻译。

![](/images/0a6be3b945d559ece376c5be52bc561d.png)

图1给出S2ST-Omni的整体架构，从左到右依次是Whisper Large-v3编码器、混合语音适配器、LA-Dual-CTC与LAP两处语言感知注入、Qwen3-4B翻译主干，最后接即插即用的TTS后端。读者应重点看语言信息如何在声学层（适配器中间特征）与语言层（LLM输入提示）两个位置被注入，以及CTC头挂在降采样特征而非最终输出上的位置关系。

## 实验：三语向全面超越八个强基线，De→En提升最猛

### 数据集与 Benchmark

- CVSS-C：21种源语言到英语的语音-文本-语音三元组平行数据，本文用Fr→En 264小时、De→En 184小时、Es→En 113小时共561小时微调，并在对应官方测试集评测

- 源语音重采样至16kHz，目标语音重采样至22.05kHz

### 实验方法

主实验在CVSS-C上按近期组合式S2ST的工作协议选取Fr→En、De→En、Es→En三个方向，用各方向监督训练集微调、官方测试集评测，与八个基线对比：Translatotron、Translatotron 2、S2UT、DASpeech、UnitY、ComSpeech、StreamSpeech与Hibiki。实现基于PyTorch，跑在两块NVIDIA A6000上。Stage I只训混合适配器与LA-Dual-CTC共150k步，AdamW加余弦调度，适配器学习率1e-5、LA-Dual-CTC学习率5e-5，预热1k步；Stage II挂LoRA再训150k步，学习率分别为适配器5e-6、LA-Dual-CTC 1e-6、LoRA 5e-5，单卡batch size为4、梯度累积6。LA-Dual-CTC的源端多语分支与英语目标分支分别使用8k与4k的SentencePiece词表，均在训练集源/目标文本上训练。ASR-BLEU用预训练wav2vec 2.0转写生成语音，再用固定配置的SacreBLEU计算；另对ComSpeech、StreamSpeech与本文补报COMET做语义级对比。消融方面，表2把混合适配器替换为Conformer式与MLP式适配器，在相同三方向上比较BLEU与ASR-BLEU。

### 实验指标与参数设置

**评测指标**：BLEU：文本翻译的n-gram重叠度，衡量S2TT前端翻译质量；ASR-BLEU：先用wav2vec 2.0转写合成语音再算BLEU，端到端衡量合成语音的可懂度与正确性；COMET：基于预训练模型的语义级翻译质量评分，补充n-gram指标的不足

**参数设置**：Stage I：150k步，AdamW+余弦调度，适配器lr=1e-5、LA-Dual-CTC lr=5e-5，预热1k步；Stage II：150k步，适配器lr=5e-6、LA-Dual-CTC lr=1e-6、LoRA lr=5e-5；LoRA秩r=8、α=32、dropout=0.1，作用于Qwen3自注意力query与value投影；单卡batch size=4，梯度累积6；CTC损失权重α1=0.1/β1=0.2（Stage I）、α2=0.01/β2=0.05（Stage II）；FiLM门g初始化为0.5；适配器隐层1024维、LLM隐层3584维、卷积核k=7、降采样卷积核5步长2、4头注意力；源/目标SentencePiece词表8k/4k。

### 实验结果与分析

表1显示S2ST-Omni在三个方向全部取得最优。平均BLEU从最强组合式基线StreamSpeech的28.77提升到35.67，平均ASR-BLEU从25.54提升到33.45，相对提升约+24%与+31%。分方向看，De→En提升最大：33.34 BLEU与31.25 ASR-BLEU，对比StreamSpeech的23.36/20.93，相对提升约+43%与+49%；Es→En为37.85/35.90，对比30.35/27.25提升约+25%与+32%；Fr→En为35.83/33.20，对比32.60/28.45提升约+10%与+17%，并超过专门针对ASR-BLEU优化的Hibiki（30.50）。表3的COMET同样全面领先：81.94/83.39/80.73，较StreamSpeech分别绝对提升+5.28、+8.59、+15.22，说明增益不止于n-gram重叠，语义保真度也更强。作者把增益归因于LA-Dual-CTC增强的混合适配器与HLA架构：适配器先整合局部声学结构、再在降采样序列上建模长程依赖，提供更强的语音到LLM接口；LA-Dual-CTC与LAP分别注入声学层与语言层线索；渐进微调让Whisper与Qwen3被更充分利用。值得注意的是德语方向增益远大于法语，与德语语序差异更大、语言先验更关键的假设一致。

表2的适配器消融显示，混合适配器平均BLEU 35.67、ASR-BLEU 33.45，换成Conformer式适配器降为34.69/32.16，换成MLP式适配器进一步降到32.37/29.66。说明“先局部后全局”的层次设计优于每层都做全局混合的Conformer，也远优于缺乏时序建模的纯MLP投影，局部声学建模与降采样后的全局建模二者缺一不可。

![](/images/6baf49508a4bffcdd6c911a7854be75d.png)

## 论文总结：双层语言感知让语音大模型翻译更准

做多语种语音翻译时，先把语音-文本对齐做稳（适配器+双CTC），再用LoRA注入翻译能力，并把源语言信息同时注入声学特征与提示词，收益显著。

## References

Loïc Barrault, Yu-An Chung, Mariano Cora Meglioli, David Dale, Ning Dong, Paul-Ambroise Duquenne, Hady Elsahar, Hongyu Gong, Kevin Heffernan, John Hoffman, and 1 others. 2023. **[Seamlessm4t: massively multilingual & multimodal machine translation](https://arxiv.org/abs/2308.11596)**. arXiv preprint arXiv:2308.11596.

Sijing Chen, Yuan Feng, Laipeng He, Tianwei He, Wendi He, Yanni Hu, Bin Lin, Yiting Lin, Yu Pan, Pengfei Tan, and 1 others. 2024. **[Takin: A cohort of superior quality zero-shot speech generation models](https://arxiv.org/abs/2409.12139)**. arXiv preprint arXiv:2409.12139.

Yunfei Chu, and 1 others. 2023. **[Qwen-audio: Advancing universal audio understanding via unified large-scale audio-language models](https://arxiv.org/abs/2311.07919)**. arXiv preprint arXiv:2311.07919.

Yunfei Chu, and 1 others. 2024. **[Qwen2-audio technical report](https://arxiv.org/abs/2407.10759)**. arXiv preprint arXiv:2407.10759.

Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Amy Yang, Angela Fan, and 1 others. 2024. **[The llama 3 herd of models](https://arxiv.org/abs/2407.21783)**. arXiv preprint arXiv:2407.21783.

Qingkai Fang, Shoutao Guo, Yan Zhou, Zhengrui Ma, Shaolei Zhang, and Yang Feng. 2025. **Llama-omni: Seamless speech interaction with large language models**. In International Conference on Learning Representations, volume 2025, pages 57607–57624.

Qingkai Fang, Shaolei Zhang, Zhengrui Ma, Min Zhang, and Yang Feng. 2024. **Can we achieve high-quality direct speech-to-speech translation without parallel speech data? In Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 7264–7277, Bangkok, Thailand. Association for Computational Linguistics**.

Qingkai Fang, Yan Zhou, and Yang Feng. 2023. **Daspeech: Directed acyclic transformer for fast and high-quality speech-to-speech translation**. Advances in Neural Information Processing Systems, 36:72604–72623.

Alex Graves, Santiago Fernández, Faustino Gomez, and Jürgen Schmidhuber. 2006. **Connectionist temporal classification: Labelling unsegmented sequence data with recurrent neural networks**. In ICML.

Yingxu He, Zhuohan Liu, Geyu Lin, Shuo Sun, Bin Wang, Wenyu Zhang, Xunlong Zou, Nancy Chen, and Aiti Aw. 2025. **Meralion-audiollm: Advancing speech and language understanding for singapore**. In Proceedings of the 63rd Annual Meeting of the Associationfor Computational Linguistics (Volume 3: System Demonstrations), pages 22–30.

Edward J Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, Weizhu Chen, and 1 others. 2022. **Lora: Low-rank adaptation of large language models. ICLR, 1(2):3**.

Hirofumi Inaguma, Sravya Popuri, Ilia Kulikov, Peng Jen Chen, Changhan Wang, Yu-An Chung, Yun Tang, Ann Lee, Shinji Watanabe, and Juan Pino. 2023. **UnitY: Two-pass direct speech-to-speech translation with discrete units**. In Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 15655–15680, Toronto, Canada. Association for Computational Linguistics.

Ye Jia, Michelle Tadmor Ramanovich, Tal Remez, and Roi Pomerantz. 2022a. **Translatotron 2: High-quality direct speech-to-speech translation with voice preservation**. In International Conference on Machine Learning, pages 10120–10134. PMLR.

Ye Jia, Michelle Tadmor Ramanovich, Quan Wang, and Heiga Zen. 2022b. **CVSS corpus and massively multilingual speech-to-speech translation**. In Proceedings ofthe Thirteenth Language Resources and Evaluation Conference, pages 6691–6703, Marseille, France. European Language Resources Association.

Ye Jia, Ron J Weiss, Fadi Biadsy, Wolfgang Macherey, Melvin Johnson, Zhifeng Chen, and Yonghui Wu. 2019. **[Direct speech-to-speech translation with a sequence-to-sequence model](https://arxiv.org/abs/1904.06037)**. arXiv preprint arXiv:1904.06037.

Gen-ichiro Kikui, Eiichiro Sumita, Toshiyuki Takezawa, and Seiichi Yamamoto. 2003. **Creating corpora for speech-to-speech translation**. In INTERSPEECH, pages 381–384.

Suyoun Kim, Takaaki Hori, and Shinji Watanabe. 2017. **Joint ctc-attention based end-to-end speech recognition using multi-task learning**. In ICASSP.

Tom Labiausse, Laurent Mazaré, Edouard Grave, Alexandre Défossez, and Neil Zeghidour. 2025. **High-fidelity simultaneous speech-to-speech translation**. In Proceedings of the 42nd International.

**Conference on Machine Learning, volume 267 of Proceedings ofMachine Learning Research, pages 32116–32129. PMLR**.

Ann Lee, Peng-Jen Chen, Changhan Wang, Jiatao Gu, Sravya Popuri, Xutai Ma, Adam Polyak, Yossi Adi, Qing He, Yun Tang, Juan Pino, and Wei-Ning Hsu. 2022a. **Direct speech-to-speech translation with discrete units**. In Proceedings ofthe 60th Annual Meeting ofthe Associationfor Computational Linguistics (Volume 1: Long Papers), pages 3327–3339, Dublin, Ireland. Association for Computational Linguistics.

Ann Lee, Hongyu Gong, Paul-Ambroise Duquenne, Holger Schwenk, Peng-Jen Chen, Changhan Wang, Sravya Popuri, Yossi Adi, Juan Pino, Jiatao Gu, and Wei-Ning Hsu. 2022b. **Textless speech-to-speech translation on real data**. In Proceedings of the 2022 Conference ofthe North American Chapter of the Associationfor Computational Linguistics: Human Language Technologies, pages 860–872, Seattle, United States. Association for Computational Linguistics.

Zhiliang Peng, Jianwei Yu, Wenhui Wang, Yaoyao Chang, Yutao Sun, Li Dong, Yi Zhu, Weijiang Xu, Hangbo Bao, Zehua Wang, and 1 others. 2025. **[Vibevoice technical report](https://arxiv.org/abs/2508.19205)**. arXiv preprint arXiv:2508.19205.

Ethan Perez, Florian Strub, Harm De Vries, Vincent Dumoulin, and Aaron Courville. 2018. **Film: Visual reasoning with a general conditioning layer**. In AAAI.

Alec Radford, Jong Wook Kim, Tao Xu, Greg Brockman, Christine McLeavey, and Ilya Sutskever. 2023. **Robust speech recognition via large-scale weak supervision**. In International conference on machine learning, pages 28492–28518. PMLR.

Yi Ren, Chenxu Hu, Xu Tan, Tao Qin, Sheng Zhao, Zhou Zhao, and Tie-Yan Liu. 2020. **[Fastspeech 2: Fast and high-quality end-to-end text to speech](https://arxiv.org/abs/2006.04558)**. arXiv preprint arXiv:2006.04558.

Paul K Rubenstein, Chulayuth Asawaroengchai, Duc Dung Nguyen, Ankur Bapna, Zalán Borsos, Félix de Chaumont Quitry, Peter Chen, Dalia El Badawy, Wei Han, Eugene Kharitonov, and 1 others. 2023. **[Audiopalm: A large language model that can speak and listen](https://arxiv.org/abs/2306.12925)**. arXiv preprint arXiv:2306.12925.

Changli Tang, Wenyi Yu, Guangzhi Sun, Xianzhao Chen, Tian Tan, Wei Li, Lu Lu, Zejun MA, and Chao Zhang. 2024. **SALMONN: Towards generic hearing abilities for large language models**. In The Twelfth International Conference on Learning Representations.

Shinji Watanabe, Takaaki Hori, Suyoun Kim, John R Hershey, and Tomoki Hayashi. 2017. **Hybrid ctc/attention architecture for end-to-end speech recognition**. IEEE Journal ofSelected Topics in Signal Processing.

Kai-Tuo Xu, Feng-Long Xie, Xu Tang, and Yao Hu. 2025. **[Fireredasr: Open-source industrialgrade mandarin speech recognition models from encoder-decoder to llm integration](https://arxiv.org/abs/2501.14350)**. arXiv preprint arXiv:2501.14350.

An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, and 1 others. 2025. **[Qwen3 technical report](https://arxiv.org/abs/2505.09388)**. arXiv preprint arXiv:2505.09388.

Yuguang Yang, Yu Pan, Jingjing Yin, Jiangyu Han, Lei Ma, and Heng Lu. 2023. **Hybridformer: Improving squeezeformer with hybrid attention and nsr mechanism**. In ICASSP 2023-2023 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), pages 1–5. IEEE.

Dong Zhang, and 1 others. 2023. **[Speechgpt: Empowering large language models with intrinsic crossmodal conversational abilities](https://arxiv.org/abs/2305.11000)**. arXiv preprint arXiv:2305.11000.

Shaolei Zhang, Qingkai Fang, Shoutao Guo, Zhengrui Ma, Min Zhang, and Yang Feng. 2024. **Stream-Speech: Simultaneous speech-to-speech translation with multi-task learning**. In Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages 8964–8986, Bangkok, Thailand. Association for Computational Linguistics.

Siyi Zhou, Yiquan Zhou, Yi He, Xun Zhou, Jinchao Wang, Wei Deng, and Jingchen Shu. 2025a. **[Indextts2: A breakthrough in emotionally expressive and duration-controlled auto-regressive zero-shot text-to-speech](https://arxiv.org/abs/2506.21619)**. arXiv preprint arXiv:2506.21619.

Yixuan Zhou, Guoyang Zeng, Xin Liu, Xiang Li, Renjie Yu, Ziyang Wang, Runchuan Ye, Weiyue Sun, Jiancheng Gui, Kehan Li, and 1 others. 2025b. **[Voxcpm: Tokenizer-free tts for context-aware speech generation and true-to-life voice cloning](https://arxiv.org/abs/2509.24650)**. arXiv preprint arXiv:2509.24650.


