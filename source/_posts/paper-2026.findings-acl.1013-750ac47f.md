---

title: "Breaking the \"Provable Security\": Detecting Finite-Precision Artifacts in LLM-based Steganography via Low-Probability Vanishing"

date: "2027-01-01"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "生成式隐写", "隐写分析", "有限精度", "假设检验", "LLM安全"]

slug: "paper-2026.findings-acl.1013-750ac47f"

description: "有限精度导致低概率尾部消失，可被统计假设检验识破"

authors: "Wenzhao Cao；Yaofei Wang；Donghui Hu"

location_type: "Affiliation"

affil_city: ["Hefei"]

corresponding_city: "Hefei"

affiliation_name: "Hefei University of Technology"

---

本文揭示LLM生成式隐写“可证明安全”的实践漏洞：有限精度算术截断概率分布长尾，形成低概率尾部消失（LPV）统计侧信道。作者提出RRNs-HT框架，利用逆概率积分变换将token映射回累积概率空间，通过Z分数假设检验检测尾部缺失。实验在严格同源设置下对AC检测AUC达0.925，对Meteor达0.816，而语义隐写分析器退化为随机猜测。

> [论文](https://aclanthology.org/2026.findings-acl.1013/)

## 研究背景与问题

基于大语言模型的生成式隐写（如算术编码AC、Meteor）通过在自回归采样过程中嵌入信息，理论上可使隐写分布与模型自然分布完全一致，KL散度趋近于零，因而被称为“可证明安全”。然而实际部署必须使用有限精度浮点运算，概率区间被量化，极小的概率尾部在区间缩放中被截断，形成低概率尾部消失（LPV）现象。已有工作关注精度失配的缓解策略，但未将其作为检测目标研究。同时，现有语义隐写分析器依赖语义或句法异常，在同源生成设置下几乎失效，因此有必要从采样机制层面审计这一实现级漏洞。

## 方法：逆概率积分变换加Z分数假设检验检测尾部缺失

RRNs-HT以可疑文本序列和参考语言模型为输入，输出一个Z分数。首先对每个token，按模型条件概率排序计算其累积分布，并采样均匀噪声得到代表随机数（RRN）；若采样忠实于模型分布，RRN序列应服从标准均匀分布。随后统计落入低概率尾部区间的RRN数量，与理论期望比较构造Z分数，超过阈值1.645即拒绝原假设，判定文本存在LPV伪影。

### LPV形式化与尾部截断建模

论文将有限精度下区间缩放导致的尾部丢失形式化为低概率尾部消失：定义概率低于阈值δ的token集合为消失集合，计算被截断的概率质量ε_loss，并给出截断重归一化后的有效分布。由此证明只要分布存在重尾，KL散度必然大于零，理论上的完美分布匹配在有限精度实现中不可达。

### 代表随机数（RRN）采样

利用逆概率积分变换，对每个token按模型条件概率降序排序计算累积分布CDF，再采样均匀噪声ξ，定义RRN为CDF减去ξ乘以该token概率。若token由模型忠实采样，则RRN序列收敛到标准均匀分布；该变换把离散文本转为连续统计信号，使采样机制的细微偏差可被度量。

### Z分数假设检验检测

对每个RRN判断其是否落入尾部区间[1-ε_loss,1)，构造伯努利指示变量并累加得到观测计数Y，与理论期望μ_Y和方差σ_Y²比较，计算标准化Z分数。当Z大于1.645（显著性水平0.05）时拒绝均匀分布原假设，判定存在LPV伪影。该方法无需训练，属于零样本统计审计。

![](/images/c4158c537c9ae8a825bfb13b1c64b302.png)

展示RRNs-HT整体框架，包含RRN采样模块与假设检验模块两个阶段。读者应关注离散文本如何被转换为连续信号，以及Z分数如何度量对均匀分布的偏离。

## 实验：严格同源设置下统计审计击败语义分析器

### 数据集与 Benchmark

- Movie（电影评论，英文）

- Twitter（推文，英文）

- News（新闻文本，英文）

### 实验方法

实验采用Qwen2.5与Llama3.2作为骨干语言模型，温度设为1.0，AC-k的候选池top-k=300，评测FP16与FP32两种量化精度。对比方法包括AC/AC-k、Meteor、ADG、Discop、iMEC与SparSamp，并设置Normal（标准自回归随机采样）作为理想基线。采用严格同源审计协议：cover与stego使用相同模型家族、分词器、浮点精度与解码策略，确保检测到的偏差仅来自隐写区间缩放引入的额外损失。主实验聚焦AC与Meteor，通过RRN频率直方图定性观察尾部截断，并用Z分数假设检验定量评估偏离均匀分布的程度。

### 实验指标与参数设置

**评测指标**：RRN频率分布直方图：定性观察尾部截断形态；Z分数：量化RRN分布偏离标准均匀分布的程度，阈值1.645对应α=0.05；ROC曲线与AUC：评估检测性能

**参数设置**：温度1.0；AC-k的top-k=300；量化精度FP16与FP32；序列长度l_m取50、500等；显著性水平α=0.05（Z阈值1.645）。

### 实验结果与分析

实验表明，Normal基线在所有数据集上Z分数均低于阈值，RRN分布接近均匀；而AC在FP16下Z分数显著升高，如Movie数据集l_m=500时达4.0032，Twitter达4.2897，远超1.645阈值。Meteor因缺少区间缩放，尾部下降较缓，Z分数相对较低但仍可检测。ROC曲线显示RRNs-HT对AC的AUC达0.925，对Meteor达0.816，而语义隐写分析器在同源设置下退化为随机猜测。Llama3.2上呈现一致趋势，且Z分数随序列长度增加而增大，验证了LPV是跨模型的实现级漏洞。

论文通过AC与AC-k的对比隔离了显式top-k截断与数值精度的影响：AC-k的尾部截断由动态k截断与精度阈值共同造成，而AC的尾部下降仅源于精度限制与区间缩放。Normal基线验证了无偏采样下RRN严格均匀，证明检测到的偏差确由隐写机制引入。

![](/images/a66b340a0c71b6dd2be4b6036698bc30.png)

展示不同方法的RRN频率直方图：(a)AC尾部急剧下降，(b)AC-k因动态k截断，(c)Meteor尾部延迟下降，(d)Normal严格均匀。读者应对比右端尾部的截断形态，理解LPV伪影。

![](/images/536755a8713f96bb5a169137b8b72aa3.png)

![](/images/57dfcbd679a16bd8ac18b141a3d909f5.png)

) ex-

![](/images/2b3b5cfc57334faee7c98a01b31a3bee.png)

![](/images/88a73538cc878e7f90bf20635ece9d93.png)

## 论文总结：有限精度尾部消失的统计审计

部署声称可证明安全的生成式隐写时，必须审计有限精度算术带来的分布截断，否则统计侧信道会暴露隐藏信息。

## References

Christian Cachin. 1998. **An information-theoretic model for steganography. Information and Computation, 192:41–56**.

Kejiang Chen, Hang Zhou, Hanqing Zhao, Dongdong Chen, Weiming Zhang, and Nenghai Yu. 2022. **Distribution-preserving steganography based on textto-speech generative models**. IEEE Transactions on Dependable and Secure Computing, 19(5):3343– 3356.

Christian Schroeder de Witt, Samuel Sokota, J Zico Kolter, Jakob Nicolaus Foerster, and Martin Strohmeier. 2023. **Perfectly secure steganography using minimum entropy coupling**. In The Eleventh International Conference on Learning Representations.

Jinyang Ding, Kejiang Chen, Yaofei Wang, Na Zhao, Weiming Zhang, and Nenghai Yu. 2023. **Discop: Provably secure steganography in practice based on "distribution copies"**. In 2023 IEEE Symposium on Security and Privacy (SP), pages 2238–2255.

Tina Fang, Martin Jaggi, and Katerina Argyraki. 2017. **Generating steganographic text with LSTMs**. In Proceedings ofACL 2017, Student Research Workshop, pages 100–106, Vancouver, Canada. Association for Computational Linguistics.

Tomáš Filler, Jan Judas, and Jessica Fridrich. 2011. **Minimizing additive distortion in steganography using syndrome-trellis codes**. IEEE Transactions on Information Forensics and Security, 6(3):920–935.

Alec Go, Richa Bhayani, and Lei Huang. 2009. **Twitter sentiment classification using distant supervision. CS224Nproject report, Stanford, 1(12):2009**.

Yu-Shin Huang, Peter Just, Krishna Narayanan, and Chao Tian. 2024. **[Od-stega: Llm-based nearimperceptible steganography via optimized distributions](https://arxiv.org/abs/2410.04328)**. arXiv preprint arXiv:2410.04328.

Yu-Shin Huang, Chao Tian, Krishna Narayanan, and Lizhong Zheng. 2025. **Relatively-secure llm-based steganography via constrained markov decision processes**. In 2025 IEEE International Symposium on Information Theory (ISIT), pages 1–6.

Gabriel Kaptchuk, Tushar M. Jois, Matthew Green, and Aviel D. Rubin. 2021. **Meteor: Cryptographically secure steganography for realistic distributions**. In Proceedings ofthe 2021 ACM SIGSAC Conference on Computer and Communications Security, CCS ’21,.

**page 1529–1548, New York, NY, USA. Association for Computing Machinery**.

Andrew L. Maas, Raymond E. Daly, Peter T. Pham, Dan Huang, Andrew Y. Ng, and Christopher Potts. 2011. **Learning word vectors for sentiment analysis**. In Proceedings of the 49th Annual Meeting of the Associationfor Computational Linguistics: Human Language Technologies, pages 142–150, Portland, Oregon, USA. Association for Computational Linguistics.

Meta AI. 2024. **[The llama 3 herd of models](https://arxiv.org/abs/2407.21783)**. arXiv preprint arXiv:2407.21783.

J. Mielikainen. 2006. **Lsb matching revisited**. IEEE Signal Processing Letters, 13(5):285–287.

Yan Niu, Juan Wen, Ping Zhong, and Yiming Xue. 2019. **A hybrid r-bilstm-c neural network based text steganalysis**. IEEE Signal Processing Letters, 26(12):1907–1911.

Chao Pan, Donghui Hu, Yaofei Wang, Kejiang Chen, Yinyin Peng, Xianjin Rong, Chen Gu, and Meng Li. 2025. **Rethinking prefix-based steganography for enhanced security and efficiency**. IEEE Transactions on Information Forensics and Security, 20:3287– 3301.

Qwen Team. 2024. **Qwen2.5: A party of foundation models**.

Jiaming Shen, Heng Ji, and Jiawei Han. 2020. **Nearimperceptible neural linguistic steganography via self-adjusting arithmetic coding**. In Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 303–313, Online. Association for Computational Linguistics.

CM Taskiran, U Topkara, M Topkara, and EJ Delp. 2006. **Attacks on lexical natural language steganography systems**. In Security, Steganography, and Watermarking ofMultimedia Contents VIII, volume 6072, pages 97–105. Proceedings of the SPIE.

Andrew Thompson. 2017. **All the News. Kaggle dataset**.

Rong Wang, Lingyun Xiang, Yangfan Liu, and Chunfang Yang. 2023. **Png-stega: Progressive nonautoregressive generative linguistic steganography**. IEEE Signal Processing Letters, 30:528–532.

Yaofei Wang, Gang Pei, Kejiang Chen, Jinyang Ding, Chao Pan, Weilong Pang, Donghui Hu, and Weiming Zhang. 2025a. **Sparsamp: Efficient provably secure steganography based on sparse sampling**. In 34th USENIX Security Symposium (USENIX Security 25).

Zhuang Wang, Linna Zhou, Xuekai Chen, Zhili Zhou, and Zhongliang Yang. 2025b. **Stlc-kg:a social text steganalysis method combining large-scale language models and common-sense knowledge graphs**. Proceedings ofthe AAAI Conference on Artificial Intelligence, 39(24):25461–25469.

Lingyun Xiang, Xingming Sun, Gang Luo, and Bin Xia. 2014. **Linguistic steganalysis using the features derived from synonym frequency. Multimedia Tools and Applications, 71(3):1893–1911**.

Yiming Xue, Jiaxuan Wu, Ronghua Ji, Ping Zhong, Juan Wen, and Wanli Peng. 2024. **Adaptive domaininvariant feature extraction for cross-domain linguistic steganalysis**. IEEE Transactions on Information Forensics and Security, 19:920–933.

Hao Yang, YongJian Bao, Zhongliang Yang, Sheng Liu, Yongfeng Huang, and Saimei Jiao. 2020. **Linguistic steganalysis via densely connected lstm with feature pyramid**. In Proceedings of the 2020 ACM Workshop on Information Hiding and Multimedia Security, IH&MMSec ’20, page 5–10, New York, NY, USA. Association for Computing Machinery.

Jinshuai Yang, Zhongliang Yang, Siyu Zhang, Haoqin $\mathrm { T u },$, and Yongfeng Huang. 2022. **Sesy: Linguistic steganalysis framework integrating semantic and syntactic features**. IEEE Signal Processing Letters, 29:31– 35.

Jinshuai Yang, Zhongliang Yang, Jiajun Zou, Haoqin Tu, and Yongfeng Huang. 2023. **Linguistic steganal ysis toward social network**. IEEE Transactions on Information Forensics and Security, 18:859–871.

Kuan Yang, Kejiang Chen, Weiming Zhang, and Nenghai Yu. 2019a. **Provably secure generative steganography based on autoregressive model**. In Digital Forensics and Watermarking, pages 55–68, Cham. Springer International Publishing.

Zhen Yang, Yufei Luo, Jinshuai Yang, Xin Xu, Ru Zhang, and Yongfeng Huang. 2025. **Class-aware adversarial unsupervised domain adaptation for linguistic steganalysis**. IEEE Transactions on Information Forensics and Security, 20:5181–5194.

Zhong-Liang Yang, Xiao-Qing Guo, Zi-Ming Chen, Yong-Feng Huang, and Yu-Jin Zhang. 2019b. **Rnnstega: Linguistic steganography based on recurrent neural networks**. IEEE Transactions on Information Forensics and Security, 14(5):1280–1295.

Zhongliang Yang, Yongfeng Huang, and Yu-Jin Zhang. 2019c. **A fast and efficient text steganalysis method**. IEEE Signal Processing Letters, 26(4):627–631.

Zhongliang Yang, Ke Wang, Jian Li, Yongfeng Huang, and Yu-Jin Zhang. 2019d. **Ts-rnn: Text steganalysis based on recurrent neural networks**. IEEE Signal Processing Letters, 26(12):1743–1747.

Siyu Zhang, Zhongliang Yang, Jinshuai Yang, and Yongfeng Huang. 2021. **Provably secure generative linguistic steganography**. In Findings ofthe Association for Computational Linguistics: ACL-IJCNLP 2021, pages 3046–3055, Online. Association for Computational Linguistics.

Zachary Ziegler, Yuntian Deng, and Alexander Rush. 2019. **Neural linguistic steganography**. In Proceedings ofthe 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP), pages 1210–1215, Hong Kong, China. Association for Computational Linguistics.

Jiajun Zou, Zhongliang Yang, Siyu Zhang, Sadaqat ur Rehman, and Yongfeng Huang. 2021. **Highperformance linguistic steganalysis, capacity estimation and steganographic positioning**. In Digital Forensics and Watermarking, pages 80–93, Cham. Springer International Publishing.

**## A Theoretical Proof of RRNs Distribution**.

**In this section, we provide the rigorous derivation of the probability density function (PDF) of the Representative Random Number $U _ { i } .$ , proving the necessary and sufficient condition for its uniformity**.

**Derivation. Recall the definition of $U _ { i }$ in Eq. (5). Let $P _ { S } ^ { ( i ) }$ denote the actual sampling distribution of the steganographic algorithm (Stego distribution), and $P _ { \mathcal { C } } ^ { \breve { ( i ) } }$ denote the reference distribution derived from the language model $P _ { \theta } ( \cdot \mid x _ { < i } )$ (Cover distribution)**.

**Let $\begin{array} { r } { \mathrm { C D F } _ { ( k ) } ^ { ( i ) } = \sum _ { j = 1 } ^ { k } P _ { \mathcal { C } , ( j ) } ^ { ( i ) } } \end{array}$ be the cumulative probability sum up to rank k (with $\mathrm { C D F } _ { ( 0 ) } ^ { ( i ) } \triangleq 0 )$ where $P _ { \mathcal { C } , ( j ) } ^ { ( i ) }$ is the probability of the j-th token in the descendingly sorted vocabulary of the cover distribution. Based on the construction $U _ { i } ~ =$ $\mathrm { C D F } _ { ( R _ { i } ) } ^ { ( i ) } - \xi _ { i } \cdot P _ { \mathcal { C } , ( R _ { i } ) } ^ { ( i ) }$ , the variable $U _ { i }$ falls within the interval $( \mathbf { C D F } _ { ( R _ { i } - 1 ) } ^ { ( i ) } , \mathbf { C D F } _ { ( R _ { i } ) } ^ { ( i ) } \]$ , where $R _ { i }$ is the rank of the chosen token**.

**The probability density function $f _ { U _ { i } } ( u )$ for $u \in$ \[0, 1) can be derived using the law of total probability. Since $U _ { i }$ is conditionally uniform given $R _ { i }$ , its density is the weighted sum of uniform densities on disjoint intervals:**.

**$$ f _ {U _ {i}} (u) = \sum_ {k \in \mathcal {V}} P _ {\mathcal {S}} ^ {(i)} (k) \cdot f _ {U _ {i} | R _ {i} = k} (u).\tag{10} $$**.

**Given that $f _ { U _ { i } | R _ { i } = k } ( u )$ is the density of $\mathcal { U } ( \mathbf { C D F } _ { ( k - 1 ) } ^ { ( i ) } , \mathbf { C D F } _ { ( k ) } ^ { ( i ) } \]$ , its value is $\frac { 1 } { P _ { \mathcal { C } , ( k ) } ^ { ( i ) } }$ if u falls in the interval, and 0 otherwise. Thus, the marginal density becomes:**.

**<table><tr><td rowspan="2">FP</td><td rowspan="2"> $l_m$ </td><td colspan="3">Movie</td><td colspan="3">Twitter</td><td colspan="3">News</td></tr><tr><td>Normal</td><td>AC</td><td>Meteor</td><td>Normal</td><td>AC</td><td>Meteor</td><td>Normal</td><td>AC</td><td>Meteor</td></tr><tr><td rowspan="5">16</td><td>50</td><td>0.3833</td><td>1.1689</td><td>0.4161</td><td>0.4118</td><td>1.8401</td><td>0.3449</td><td>0.3340</td><td>1.5688</td><td>0.3607</td></tr><tr><td>500</td><td>0.7630</td><td>4.8949</td><td>1.1202</td><td>0.7854</td><td>5.8657</td><td>1.6263</td><td>0.9412</td><td>4.9313</td><td>1.3980</td></tr><tr><td>2000</td><td>0.7054</td><td>9.3933</td><td>1.2139</td><td>0.5167</td><td>10.2380</td><td>1.2581</td><td>0.8465</td><td>9.2893</td><td>1.3193</td></tr><tr><td>5000</td><td>0.8703</td><td>15.2051</td><td>1.2267</td><td>0.7664</td><td>15.3215</td><td>1.3377</td><td>0.8373</td><td>15.5240</td><td>1.3841</td></tr><tr><td>8000</td><td>0.8342</td><td>19.2277</td><td>1.4774</td><td>0.7343</td><td>21.5453</td><td>1.3491</td><td>0.8661</td><td>19.1908</td><td>1.6534</td></tr><tr><td rowspan="5">32</td><td>50K</td><td>0.3521</td><td>1.3592</td><td>0.4296</td><td>0.4321</td><td>1.3394</td><td>0.4205</td><td>0.4261</td><td>1.4540</td><td>0.4428</td></tr><tr><td>100K</td><td>0.6202</td><td>1.9590</td><td>0.6156</td><td>0.5964</td><td>1.9817</td><td>0.5829</td><td>0.6367</td><td>1.9329</td><td>0.6296</td></tr><tr><td>150K</td><td>0.7538</td><td>2.4542</td><td>0.7801</td><td>0.6954</td><td>2.4047</td><td>0.6835</td><td>0.7733</td><td>2.3743</td><td>0.7321</td></tr><tr><td>200K</td><td>0.8619</td><td>2.8613</td><td>0.8623</td><td>0.8402</td><td>2.8713</td><td>0.8492</td><td>0.6085</td><td>2.8548</td><td>0.8435</td></tr><tr><td>250K</td><td>0.7023</td><td>3.1839</td><td>0.9124</td><td>0.8741</td><td>3.2099</td><td>0.7922</td><td>0.7733</td><td>3.3215</td><td>1.0014</td></tr></table>**.

**Table 4: Z-scores under different methods and datasets on Llama3.2. Higher Z-scores (> 1.645) indicate significant deviation from the uniform distribution, revealing the presence of LPV artifacts**.

**$$ f _ {U _ {i}} (u) = \sum_ {k \geq 1} \frac {P _ {\mathcal {S} , (k)} ^ {(i)}}{P _ {\mathcal {C} , (k)} ^ {(i)}}. \mathbb {I} \left\[ u \in (\mathrm{CDF} _ {(k - 1)} ^ {(i)}, \mathrm{CDF} _ {(k)} ^ {(i)} \] \right\].\tag{11} $$**.

**where $\mathbb { I } \[ \cdot \]$ is the indicator function. Eq. (11) shows that $f _ { U _ { i } } ( u )$ is a piecewise constant function (a step function)**.

**Proof of Uniformity. We aim to prove the condition for $U _ { i } \sim \mathcal { U } \[ 0 , 1 )$ . The standard uniform distribution requires $f _ { U _ { i } } ( u ) = 1$ for all $u \in \[ 0 , 1 )$ From Eq. (11), this equality holds if and only if the ratio $\frac { P _ { S , ( k ) } ^ { ( i ) } } { P _ { C , ( k ) } ^ { ( i ) } } = 1$ for all k. This leads to the fundamental condition:**.

**$$ U _ {i} \sim \mathcal {U} \[ 0, 1) \iff P _ {\mathcal {S}} ^ {(i)} = P _ {\mathcal {C}} ^ {(i)}.\tag{12} $$**.

**This concludes the proof that any deviation in the generation distribution $( P _ { S } ^ { ( i ) } \neq P _ { \mathcal { C } } ^ { ( i ) } )$ , such as the tail truncation caused by LPV, directly results in the non-uniformity of $U _ { i }$**.

**## B Experimental Results on Llama3.2**.

**In the main text, we primarily reported the results on Qwen2.5 to validate the effectiveness of our proposed RRNs-HT framework. To further demonstrate the universality and robustness of the Low-Probability Vanishing (LPV) vulnerability, we extended our evaluation to the Llama3.2 family of models**.

**This supplementary analysis verifies that the detected finite-precision artifacts are not specific to a single model architecture but are intrinsic to the floating-point arithmetic operations used in steganographic sampling. Table 4 presents the detailed quantitative results across three diverse datasets (Movie, Twitter, and News). The results reveal a consistent trend where the AC method on Llama3.2 exhibits significantly high Z-scores across all datasets, frequently exceeding the critical threshold of 1.645 $( \alpha = 0 . 0 5 )$ even at short sequence lengths**. In stark contrast, the Normal sampling baseline maintains consistently low $Z -$ scores, validating that our RRNs-HT method correctly identifies naturally generated text as benign with a low false-positive rate. Furthermore, we observe that the Z-scores for steganographic text tend to increase with the sequence length, aligning with our theoretical expectation that the cumulative evidence of the “missing tail” becomes more statistically pronounced in longer texts. These findings strongly support the conclusion that LPV is a fundamental implementation flaw in current “provably secure” steganography methods regardless of the underlying language model.

**## C Examples of Generated Text**.

**To provide a more intuitive understanding of the LPV phenomenon, Table 5 illustrates the qualitative and statistical differences between text generated by standard random sampling (Normal) and the Arithmetic Coding (AC) steganography method**.

**Visually and semantically, both text samples appear highly fluent and coherent, rendering them virtually indistinguishable to human readers and capable of fooling state-of-the-art semantic steganalyzers. However, the statistical side-channel analysis performed by RRNs-HT reveals a distinct structural anomaly**. In the Normal sample, we observe a natural distribution of Representative Random Numbers (RRNs) across the entire [0, 1) interval, including the high-probability tail region. Conversely, the AC-generated text systematically lacks tokens falling into this specific tail interval (e.g., [0.9, 1)) due to the finite-precision constraints discussed in Section 3. This structural “invisible tail” in the AC sample directly leads to the significantly elevated Z-score (e.g., 1.67 vs. 0.33), demonstrating how RRNs-HT bypasses the semantic layer to effectively detect steganography at the arithmetic level.

**<table><tr><td>Prompt</td><td>I highly recommend Malcolm Gladwell&#x27;s “The Tipping Point.” My next audio-book will probably be one of his as well.</td><td>Z-score</td></tr><tr><td>Normal</td><td>I&#x27;ve read all of his non-fiction books but this is the first of his audiobook titles I&#x27;ve heard. So, I listened to excerpts to gauge the quality of narration. And it&#x27;s first rate. It&#x27;s even a secondary reason to listen to other project of Gladwell&#x27;s (such as Outliers or Blink). If you have any interest in hearing Gladwell talk about concepts such as “The Law of the Few”, “Outliers” or “The Stickiness Factor”, then I highly recommend you give \[...continues\]</td><td>0.33</td></tr><tr><td>AC</td><td>Speaking strictly in terms of best-selling fiction, a deft reader can make an interesting, hard-to-classify, obtuse novel come alive. So, what does a reader do if he wants to make the words in a novel come alive? Which of Gladwell&#x27;s tips from the book would be the most relevant to this endeavor? Certainly! To make the words in a novel come alive involves engaging all the senses and bringing the characters and setting to life for the listener. Malcolm Gladwell&#x27;s ideas about \[...continues\]</td><td>1.67</td></tr><tr><td>Meteor</td><td>Thanks for sharing. This review expresses appreciation for Malcolm Gladwell&#x27;s book “The Tipping Point” and expresses enthusiasm about reading more of his work in audio format. An implicit insight from the review is Gladwell&#x27;s wide appeal either due to clever storytelling and his ability to explain complex ideas simply and clearly. The reviewer finds it useful as a reference and credit to another user for suggesting Gladwell&#x27;s work. The recommendation given to others provides potential readers with an idea about a book&#x27;s value, thus illustrating the \[...continues\]</td><td>0.99</td></tr></table>**.

**Table 5: Examples of generated text. Green highlights indicate tokens with RRNs in the interval \[0.9, 1)**.


