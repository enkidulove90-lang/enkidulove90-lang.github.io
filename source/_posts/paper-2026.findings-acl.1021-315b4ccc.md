---

title: "Fine-Grained Data Ordering Improves Fine-Tuning for Large Language Models"

date: "2027-01-02"

year: "2027"

venue_type: "arXiv预印本"

venue_name: ""

categories: ["未分类"]

tags: ["论文速读", "课程学习", "数据顺序", "监督微调", "继续预训练", "数据难度"]

slug: "paper-2026.findings-acl.1021-315b4ccc"

description: "FOT用损失与预训练覆盖度定义难度，按易到难调度微调数据顺序，平均提升2.4%。"

authors: "Xiaomeng Hu；Yixuan Tang；Haoze Li；Hao Chen；Qi Zhang；Zhanming Shen；Yiming Zhang；Haobo Wang；Junbo Zhao"

location_type: "Affiliation"

affil_city: ["Hangzhou"]

corresponding_city: "Hangzhou"

affiliation_name: "Zhejiang University"

---

本文提出FOT，首次在微调阶段对训练数据顺序做细粒度、epoch级调度：用交叉熵损失与预训练token覆盖概率加权定义样本难度，早期epoch按易到难分块打乱训练，后期epoch恢复随机打乱以防过拟合。在继续预训练与监督微调两类场景、四个模型、数学与代码任务上，FOT平均提升2.4%，消融与OOD实验进一步验证了两阶段设计的必要性。

> [论文](https://aclanthology.org/2026.findings-acl.1021/)

## 研究背景与问题

大语言模型通过继续预训练与监督微调对齐下游任务已成为主流范式，而微调数据质量被证明比数据规模更关键，LIMA等工作显示少量精选数据即可媲美大规模训练。然而现有研究几乎全部集中在训练前的数据过滤与清洗，只关注数据本身的属性，对训练过程中数据的顺序与组成缺乏细粒度、系统性的考察。微调的本质是把模型从预训练分布迁移到目标任务分布，若能让训练数据由易到难逐步推进，理论上可平滑梯度并更好收敛到目标分布；但当前微调普遍采用随机打乱顺序，无法实现这种渐进迁移。课程学习在强化学习阶段已有应用，而在微调阶段的epoch级细粒度调度仍基本空白，因此值得系统研究。

## 方法：损失与预训练覆盖加权的难度排序调度

FOT以微调数据集和预训练模型为输入，先对每个样本前向计算token级概率，得到交叉熵损失与基于预训练语料token频率的覆盖概率，二者加权得到难度分数Diff(x)；随后按难度升序排序，在早期epoch按分块打乱后的易到难顺序训练，后期epoch恢复全局随机打乱，最终输出微调后的模型。

### 难度度量：损失与预训练覆盖

FOT把样本难度定义为两项的加权和：一是模型在该样本上的交叉熵损失D_ce，损失越高说明样本越难；二是样本token在预训练语料中的频率分布D_pd，频率越低说明模型越少见、越难。由于原始预训练语料不可得，作者用RedPajama大规模语料近似token频率，并对DC-PDD原定义取反，使数值越大对应难度越高，最终Diff(x)=αD_ce+(1-α)D_pd。

### 两阶段epoch级顺序调度

训练被划分为两个阶段：早期epoch为课程学习阶段，数据按难度升序排列后送入模型，并采用分块打乱策略，即把排序后的数据切成若干块、块内随机打乱，既保留随机性又保证整体由易到难；后期epoch为正常训练阶段，对整个数据集全局随机打乱后再训练，以避免模型在固定顺序上过拟合。所有对比基线只在第一阶段不同，第二阶段保持一致。

### 分布渐进迁移的理论动机

作者用分布距离刻画理想训练顺序：相邻batch的分布应逐步远离预训练分布D_p、逼近目标微调分布D_f。由于文本分布难以精确估计，FOT借助课程学习思想，用难度作为代理指标——简单样本更接近预训练分布，困难样本更接近目标分布，因此由易到难的排序可近似实现式(1)所要求的渐进迁移，后续可视化也验证了这一点。

![](/images/bb4b46571e7490dc82786794353d5ade.png)

FOT框架总览：数据侧计算token概率P(x)与语料级token频率P(x_i;S_p)，经加权公式得到样本难度分数；训练侧分为早期课程学习阶段（升序）与后期随机打乱阶段。读者应关注难度分数的两个来源以及两阶段切换。

## 实验：CPT与SFT双场景、四模型、多任务全面验证

### 数据集与 Benchmark

- CPT：CodeParrot代码子集与RedPajama通用子集按4:1混合，约20亿token

- SFT数学：MathInstruct，覆盖GSM8K与MATH评测

- SFT代码：Magicoder，覆盖HumanEval/HumanEval+/MBPP/MBPP+评测

- 通用能力评测：MMLU、CMMLU（用于CPT灾难性遗忘评估）

### 实验方法

实验分继续预训练与监督微调两部分。CPT在Llama-3.2-1B上进行，用约20亿token的代码与通用混合数据训练，评测MMLU、CMMLU及四个代码基准；SFT在Llama-3.2-1B、Llama-3.1-8B、Gemma-3-4B、Qwen-3-4B四个模型上进行，数学与代码任务分别训练并评测。所有设置均训练两个epoch：第一epoch对应课程学习阶段，第二epoch对应随机打乱阶段。基线包括Random、Anti-Curri（由难到易）、MIX（每1%子集混合易难样本）、IT2ACL（以指令预测增益为难度）和Kim and Lee (2024)（以长度与注意力分数为难度），各基线仅在第一阶段不同。每个数据集测试两次取平均。

### 实验指标与参数设置

**评测指标**：MMLU/CMMLU：通用知识与中文通用能力准确率，用于衡量CPT后的灾难性遗忘；HumanEval/HumanEval+：代码生成通过率及其增强版；MBPP/MBPP+：基础编程题通过率及其增强版；GSM8K：小学数学应用题准确率；MATH：竞赛级数学题准确率；Avg.：各基准平均分及相对Random的变化

**参数设置**：训练轮数为2个epoch；难度权重α与阶段切换阈值ε为超参数（论文正文未给出具体取值）；CPT数据代码与通用比例为4:1。

### 实验结果与分析

CPT中FOT平均分22.39，较Random的20.96提升1.43，且在MMLU、CMMLU、HumanEval、HumanEval+、MBPP+上均为最优，说明由易到难的顺序既提升代码能力又缓解通用能力遗忘。SFT中FOT在四个模型上平均分全部最优：Llama-3.2-1B为19.23（较Random提升1.74），Llama-3.1-8B为50.70（提升1.69），Gemma-3-4B为55.74（提升4.34），Qwen-3-4B为64.29（提升1.60）。相比之下Anti-Curri、MIX等基线在多个模型上出现负增益，IT2ACL虽在部分模型接近但整体不及FOT。作者认为收益来自训练分布由预训练分布向目标分布的渐进迁移，使梯度更平滑、收敛更稳定。

仅使用课程学习阶段（Only CL）时，模型在部分指标上升但在其他指标明显下降，Llama-3.1-8B平均分下降8.02、Qwen-3-4B下降6.52，说明后期恢复随机打乱对防止过拟合至关重要；OOD实验中FOT在Llama-3.2-1B与Gemma-3-4B上最优、整体平均最高，表明其更能缓解灾难性遗忘。

![](/images/b9c18752f9868896549730187499aa9e.png)

The two features exhibit a strong positive correlation, which demonstrates the validity of both metrics.

![](/images/a1e72b1269b4739b4beb5747c3978ac0.png)

展示Magicoder与MathInstruct上训练过程中数据分布的变化，左图为随机顺序、右图为FOT。读者应关注随机顺序下分布演化杂乱，而FOT呈现渐进迁移趋势。

![](/images/8100352626217ac3f3de30a629a546d8.png)

![](/images/12e94cc2b9ec7d74aff9d5cffa231e74.png)

![](/images/c1a2f8d194aa01e448dc6ffb3970196b.png)

![](/images/b51e122f67402aa96837088e7c52cb9d.png)

## 论文总结：微调数据顺序的细粒度课程调度

微调时不必只做数据过滤，按难度排序并在后期恢复随机打乱，是一种几乎零额外训练成本的稳定增益手段。

## References

Samira Abnar, Rianne van den Berg, Golnaz Ghiasi, Mostafa Dehghani, Nal Kalchbrenner, and Hanie Sedghi. 2021. **[Gradual domain adaptation in the wild: When intermediate distributions are absent](https://arxiv.org/abs/2106.06080)**. arXiv preprint arXiv:2106.06080.

Josh Achiam, Steven Adler, Sandhini Agarwal, Lama Ahmad, Ilge Akkaya, Florencia Leoni Aleman, Diogo Almeida, Janko Altenschmidt, Sam Altman, Shyamal Anadkat, and 1 others. 2023. **[Gpt-4 technical report](https://arxiv.org/abs/2303.08774)**. arXiv preprint arXiv:2303.08774.

Jacob Austin, Augustus Odena, Maxwell Nye, Maarten Bosma, Henryk Michalewski, David Dohan, Ellen Jiang, Carrie Cai, Michael Terry, Quoc Le, and Charles Sutton. 2021. **[Program synthesis with large language models. Preprint, arXiv:2108.07732](https://arxiv.org/abs/2108.07732)**.

Yoshua Bengio, Jérôme Louradour, Ronan Collobert, and Jason Weston. 2009. **Curriculum learning**. In Proceedings ofthe 26th annual international conference on machine learning, pages 41–48.

Lichang Chen, Shiyang Li, Jun Yan, Hai Wang, Kalpa Gunaratna, Vikas Yadav, Zheng Tang, Vijay Srinivasan, Tianyi Zhou, Heng Huang, and 1 others. 2023. **[Alpagasus: Training a better alpaca with fewer data](https://arxiv.org/abs/2307.08701)**. arXiv preprint arXiv:2307.08701.

Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde de Oliveira Pinto, Jared Kaplan, Harri Edwards, Yuri Burda, Nicholas Joseph, Greg Brockman, Alex Ray, Raul Puri, Gretchen Krueger, Michael Petrov, Heidy Khlaaf, Girish Sastry, Pamela Mishkin, Brooke Chan, Scott Gray, and 39 others. 2021. **[Evaluating large language models trained on code. Preprint, arXiv:2107.03374](https://arxiv.org/abs/2107.03374)**.

Damai Dai, Yutao Sun, Li Dong, Yaru Hao, Shuming Ma, Zhifang Sui, and Furu Wei. 2023. **[Why can gpt learn in-context? language models implicitly perform gradient descent as meta-optimizers. Preprint, arXiv:2212.10559](https://arxiv.org/abs/2212.10559)**.

Aaron Grattafiori, Abhimanyu Dubey, Abhinav Jauhri, Abhinav Pandey, Abhishek Kadian, Ahmad Al-Dahle, Aiesha Letman, Akhil Mathur, Alan Schelten, Alex Vaughan, and 1 others. 2024. **[The llama 3 herd of models](https://arxiv.org/abs/2407.21783)**. arXiv preprint arXiv:2407.21783.

Daya Guo, Dejian Yang, Haowei Zhang, Junxiao Song, Ruoyu Zhang, Runxin Xu, Qihao Zhu, Shirong Ma, Peiyi Wang, Xiao Bi, and 1 others. 2025. **[Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning](https://arxiv.org/abs/2501.12948)**. arXiv preprint arXiv:2501.12948.

Dan Hendrycks, Collin Burns, Steven Basart, Andy Zou, Mantas Mazeika, Dawn Song, and Jacob Steinhardt. 2021a. **[Measuring massive multitask language understanding. Preprint, arXiv:2009.03300](https://arxiv.org/abs/2009.03300)**.

Dan Hendrycks, Collin Burns, Saurav Kadavath, Akul Arora, Steven Basart, Eric Tang, Dawn Song, and Jacob Steinhardt. 2021b. **[Measuring mathematical problem solving with the math dataset. Preprint, arXiv:2103.03874](https://arxiv.org/abs/2103.03874)**.

Yufei Huang, and Deyi Xiong. 2024. **It2acl learning easy-to-hard instructions via 2-phase automated curriculum learning for large language models**. In Proceedings ofthe 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 9405– 9421.

Guochao Jiang, Wenfeng Feng, Guofeng Quan, Chuzhan Hao, Yuewei Zhang, Guohua Liu, and Hao Wang. 2025. **[Vcrl: Variance-based curriculum reinforcement learning for large language models](https://arxiv.org/abs/2509.19803)**. arXiv preprint arXiv:2509.19803.

Jisu Kim, and Juhwan Lee. 2024. **[Strategic data ordering: Enhancing large language model performance through curriculum learning](https://arxiv.org/abs/2405.07490)**. arXiv preprint arXiv:2405.07490.

M Kumar, Benjamin Packer, and Daphne Koller. 2010. **Self-paced learning for latent variable models**. Advances in neural information processing systems, 23.

Haonan Li, Yixuan Zhang, Fajri Koto, Yifei Yang, Hai Zhao, Yeyun Gong, Nan Duan, and Timothy Baldwin. 2024. **[Cmmlu: Measuring massive multitask language understanding in chinese. Preprint, arXiv:2306.09212](https://arxiv.org/abs/2306.09212)**.

Mengyang Li, and Zhong Zhang. 2025. **[2d-curridpo: Two-dimensional curriculum learning for direct preference optimization](https://arxiv.org/abs/2504.07856)**. arXiv preprint arXiv:2504.07856.

Zhenghao Lin, Zhibin Gou, Yeyun Gong, Xiao Liu, Yelong Shen, Ruochen Xu, Chen Lin, Yujiu Yang, Jian Jiao, Nan Duan, and 1 others. 2024. **[Rho-1: Not all tokens are what you need](https://arxiv.org/abs/2404.07965)**. arXiv preprint arXiv:2404.07965.

Jiawei Liu, Chunqiu Steven Xia, Yuyao Wang, and Lingming Zhang. 2023. **[Is your code generated by chatgpt really correct? rigorous evaluation of large language models for code generation. Preprint, arXiv:2305.01210](https://arxiv.org/abs/2305.01210)**.

Ilya Loshchilov, and Frank Hutter. 2019. **[Decoupled weight decay regularization. Preprint, arXiv:1711.05101](https://arxiv.org/abs/1711.05101)**.

Jinlong Pang, Na Di, Zhaowei Zhu, and et al. 2025a. **[Token cleaning: Fine-grained data selection for llm supervised fine-tuning](https://arxiv.org/abs/2502.01968)**. arXiv preprint arXiv:2502.01968.

Jinlong Pang, Na Di, Zhaowei Zhu, Jiaheng Wei, Hao Cheng, Chen Qian, and Yang Liu. 2025b. **[Token cleaning: Fine-grained data selection for llm supervised fine-tuning](https://arxiv.org/abs/2502.01968)**. arXiv preprint arXiv:2502.01968.

Shubham Parashar, Shurui Gui, Xiner Li, Hongyi Ling, Sushil Vemuri, Blake Olson, Eric Li, Yu Zhang, James Caverlee, Dileep Kalathil, and 1 others. 2025. **[Curriculum reinforcement learning from easy to hard tasks improves llm reasoning](https://arxiv.org/abs/2506.06632)**. arXiv preprint arXiv:2506.06632.

Emmanouil Antonios Platanios, Otilia Stretcu, Graham Neubig, Barnabas Poczos, and Tom Mitchell. 2019. **Competence-based curriculum learning for neural machine translation**. In Proceedings of the 2019 Conference of the North American Chapter of the Associationfor Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers), pages 1162–1172, Minneapolis, Minnesota. Association for Computational Linguistics.

Leonardo Ranaldi, Giulia Pucci, and André Freitas. 2024. **Does the order matter? curriculum learning over languages**. In Proceedings of the 2024 Joint International Conference on Computational Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 5212–5220.

Victor Sanh, Albert Webson, Colin Raffel, and et al. 2022. **[Multitask prompted training enables zero-shot task generalization](https://arxiv.org/abs/2110.08207)**. arXiv preprint arXiv:2110.08207.

Zhang Shengyu, Dong Linfeng, Li Xiaoya, Zhang Sen, Sun Xiaofei, Wang Shuhe, Li Jiwei, Runyi Hu, Zhang Tianwei, Fei Wu, and 1 others. 2023. **[Instruction tuning for large language models: A survey](https://arxiv.org/abs/2308.10792)**. arXiv preprint arXiv:2308.10792.

Yi Tay, Shuohang Wang, Anh Tuan Luu, Jie Fu, Minh C. Phan, Xingdi Yuan, Jinfeng Rao, Siu Cheung Hui, and Aston Zhang. 2019. **Simple and effective curriculum pointer-generator networks for reading comprehension over long narratives**. In Proceedings of the 57th Annual Meeting ofthe Associationfor Computational Linguistics, pages 4922–4931, Florence, Italy. Association for Computational Linguistics.

**Gemma Team, Aishwarya Kamath, Johan Ferret, Shreya Pathak, Nino Vieillard, Ramona Merhej, Sarah Perrin,**.

Tatiana Matejovicova, Alexandre Ramé, Morgane Rivière, and 1 others. 2025. **[Gemma 3 technical report](https://arxiv.org/abs/2503.19786)**. arXiv preprint arXiv:2503.19786.

Johannes von Oswald, Eyvind Niklasson, Ettore Randazzo, João Sacramento, Alexander Mordvintsev, Andrey Zhmoginov, and Max Vladymyrov. 2023. **[Transformers learn in-context by gradient descent. Preprint, arXiv:2212.07677](https://arxiv.org/abs/2212.07677)**.

Maurice Weber, Daniel Fu, Quentin Anthony, Yonatan Oren, Shane Adams, Anton Alexandrov, Xiaozhong Lyu, Huu Nguyen, Xiaozhe Yao, Virginia Adams, Ben Athiwaratkun, Rahul Chalamala, Kezhen Chen, Max Ryabinin, Tri Dao, Percy Liang, Christopher Ré, Irina Rish, and Ce Zhang. 2024. **[Redpajama: an open dataset for training large language models. Preprint, arXiv:2411.12372](https://arxiv.org/abs/2411.12372)**.

Jason Wei, Maarten Bosma, Vincent Y. Zhao, and et al. 2022. **[Finetuned language models are zero-shot learners](https://arxiv.org/abs/2109.01652)**. arXiv preprint arXiv:2109.01652.

Daphna Weinshall, Gad Cohen, and Dan Amir. 2018. **[Curriculum learning by transfer learning: Theory and experiments with deep networks. Preprint, arXiv:1802.03796](https://arxiv.org/abs/1802.03796)**.

Yong Xie, Karan Aggarwal, and Aitzaz Ahmad. 2024. **Efficient continual pre-training for building domain specific large language models**. In Findings of the Associationfor Computational Linguistics ACL 2024, pages 10184–10201.

Haoran Xu, Seth Ebner, Mahsa Yarmohammadi, Aaron Steven White, Benjamin Van Durme, and Kenton Murray. 2021. **[Gradual fine-tuning for low-resource domain adaptation](https://arxiv.org/abs/2103.02205)**. arXiv preprint arXiv:2103.02205.

An Yang, Anfeng Li, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chang Gao, Chengen Huang, Chenxu Lv, and 1 others. 2025. **[Qwen3 technical report](https://arxiv.org/abs/2505.09388)**. arXiv preprint arXiv:2505.09388.

An Yang, Baosong Yang, Beichen Zhang, Binyuan Hui, Bo Zheng, Bowen Yu, Chengyuan Li, Dayiheng Liu, Fei Huang, Haoran Wei, and 1 others. 2024. **[Qwen2. 5 technical report](https://arxiv.org/abs/2412.15115)**. arXiv preprint arXiv:2412.15115.

Enci Zhang, Xingang Yan, Wei Lin, Tianxiang Zhang, and Lu Qianchun. 2025a. **Learning like humans: Advancing llm reasoning capabilities via adaptive difficulty curriculum learning and expert-guided selfreformulation**. In Proceedings of the 2025 Conference on Empirical Methods in Natural Language Processing, pages 6630–6644.

Qi Zhang, Zhiqing Xiao, Ruixuan Xiao, Lirong Gao, and Junbo Zhao. 2025b. **[D.va: Validate your demonstration first before you use it. Preprint, arXiv:2502.13646](https://arxiv.org/abs/2502.13646)**.

Weichao Zhang, Ruqing Zhang, Jiafeng Guo, Maarten de Rijke, Yixing Fan, and Xueqi Cheng. 2024. **[Pretraining data detection for large language models: A divergence-based calibration method](https://arxiv.org/abs/2409.14781)**. arXiv preprint arXiv:2409.14781.

Yang Zhang, Amr Mohamed, Hadi Abdine, Guokan Shang, and Michalis Vazirgiannis. 2025c. **[Beyond random sampling: Efficient language model pretraining via curriculum learning](https://arxiv.org/abs/2506.11300)**. arXiv preprint arXiv:2506.11300.

Chunting Zhou, Pengfei Liu, Puxin Xu, and et al. 2023. **[LIMA: Less is more for alignment](https://arxiv.org/abs/2305.11206)**. arXiv preprint arXiv:2305.11206.

**## A Experimental Details**.

**Due to space limitations, we have only provided a brief introduction to our experiment in the main text**. In this section, we will introduce the specific experimental details.

**Main CPT Settings For the CPT experiments, our fine-tuning dataset consists of 80% code data from CodeParrot and 20% general-domain data from RedPajama, as shown in the table 6. For the calculation of $D _ { p d } .$ , since we do not have access to the pre-trained dataset, we approximate $N _ { p }$ using the dataset RedPajama. final CPT dataset contains 2 billion tokens. We optimize our models using the AdamW (Loshchilov and Hutter, 2019) opti mizer with constant learning rate decay. We set the learning rate to 3e-5 and used a batch size of 64. Training was conducted for 2 epochs with bf16 precision on 8 Ascend 910Bs**.

**<table><tr><td>Dataset</td><td>Type</td><td>Ratio</td><td># Tokens</td></tr><tr><td>CodeParrot</td><td>Code</td><td>80.2%</td><td>1.63B</td></tr><tr><td>RedPajama</td><td>General</td><td>19.8%</td><td>0.40B</td></tr><tr><td>Total</td><td>-</td><td>100%</td><td>2.03B</td></tr></table>**.

**Table 6: Consist of CPT dataset**.

**Main SFT Settings For the SFT experiments, we only modified the learning rate and batch size, setting the learning rate to 4e-5 and increasing the batch size to 128. All other settings remain the same as in the CPT experiments**.

**Two Phase Ablation Settings For ablation study in Section 5.2, in the Only CL setting, both training epochs adopt the structure of Phase 1, where samples are presented in a sorted order based on their difficulty scores. The setting where only Phase 2 is applied is equivalent to the Random baseline, where training data is shuffled without any ordering**.

**Relationship Between Two Difficulty Metric Settings For the scatter plots shown in Figure 3, we use LLaMA-3.2-1B as the reference model to compute two difficulty metrics, $D _ { c e }$ and $D _ { p d }$ . We then randomly sample 500 examples from each dataset and plot their respective difficulty values to create scatter plots, alongside reporting the corresponding Pearson correlation coefficients**.

**Out of Distribution Settings For the out-ofdistribution (OOD) evaluation, we assess the model trained on the mathematics dataset with the code benchmark, and the model trained on the code dataset with the mathematics benchmark. All other training hyper-parameters remain identical to those used in the SFT-stage experiments**.

**## B Out of Distribution Experiment Results**.

**Section 5.4 briefly presented OOD results for the four models; the complete figures are shown in Figure 7. As observed, all models suffer some performance degradation on OOD data. FOT achieves the best scores on models LLama-3.2- 1B and Gemma-3-4B, whereas IT2ACL performs best on models Llama-3.1-8B and Qwen-3-4B. Nonetheless, our approach ranks second on models Llama-3.1-8B and Qwen-3-4B and delivers the highest overall performance, demonstrating that our method more effectively mitigates catastrophic forgetting**.

**## C Additional Results on In-Context Learning**.

**In Section 6, we present the results of the ICL experiments on Llama-3.2-1B; the results on Gemma-3-4B are shown in Table 9. These results likewise support the conclusions drawn in Section 6**.

**<table><tr><td rowspan="2">Model</td><td rowspan="2">Method</td><td colspan="2">Math</td><td colspan="4">Code</td><td rowspan="2" colspan="2">Avg.</td></tr><tr><td>GSM8K</td><td>MATH</td><td>HEval</td><td>HEval+</td><td>MBPP</td><td>MBPP+</td></tr><tr><td rowspan="6">Llama-3.2-1B</td><td>Random</td><td>13.50</td><td>3.04</td><td>13.41</td><td>9.76</td><td>14.55</td><td>10.32</td><td>10.76</td><td>0.00</td></tr><tr><td>Anti-Curri</td><td>11.52</td><td>2.88</td><td>16.46</td><td>14.02</td><td>14.29</td><td>9.79</td><td>11.49</td><td>↑0.73</td></tr><tr><td>MIX</td><td>12.81</td><td>3.12</td><td>16.46</td><td>13.41</td><td>15.34</td><td>10.85</td><td>12.00</td><td>↑1.24</td></tr><tr><td>IT2ACL</td><td>13.04</td><td>3.56</td><td>12.20</td><td>8.54</td><td>14.55</td><td>10.32</td><td>10.37</td><td>↓0.39</td></tr><tr><td>Kim and Lee (2024)</td><td>12.43</td><td>3.00</td><td>14.02</td><td>10.98</td><td>13.76</td><td>11.11</td><td>10.88</td><td>↑0.12</td></tr><tr><td>FOT</td><td>14.86</td><td>3.32</td><td>15.24</td><td>12.20</td><td>15.34</td><td>11.38</td><td>12.06</td><td>↑1.30</td></tr><tr><td rowspan="6">Llama-3.1-8B</td><td>Random</td><td>40.94</td><td>17.76</td><td>54.26</td><td>49.39</td><td>37.30</td><td>32.28</td><td>38.66</td><td>0.00</td></tr><tr><td>Anti-Curri</td><td>38.29</td><td>16.66</td><td>54.88</td><td>49.39</td><td>36.77</td><td>31.48</td><td>37.91</td><td>↓0.75</td></tr><tr><td>MIX</td><td>40.41</td><td>17.84</td><td>56.10</td><td>51.83</td><td>37.83</td><td>30.95</td><td>39.16</td><td>↑0.50</td></tr><tr><td>IT2ACL</td><td>42.15</td><td>18.12</td><td>56.71</td><td>51.22</td><td>37.30</td><td>32.80</td><td>39.72</td><td>↑1.06</td></tr><tr><td>Kim and Lee (2024)</td><td>40.56</td><td>17.22</td><td>53.04</td><td>50.00</td><td>35.45</td><td>30.42</td><td>37.57</td><td>↓1.09</td></tr><tr><td>FOT</td><td>41.70</td><td>17.14</td><td>55.49</td><td>50.00</td><td>39.15</td><td>32.54</td><td>39.33</td><td>↑0.67</td></tr><tr><td rowspan="6">Gemma-3-4B</td><td>Rand

**Table 7: Out-of-Distribution Result of our methods**.

**<table><tr><td rowspan="2">Method</td><td colspan="4">Model</td></tr><tr><td>LLama3-1B</td><td>LLama3-8B</td><td>Gemma3-4B</td><td>Qwen3-8B</td></tr><tr><td>Random</td><td>10.76</td><td>38.66</td><td>39.60</td><td>55.12</td></tr><tr><td>Anti-Curri</td><td>11.49</td><td>37.91</td><td>37.22</td><td>54.98</td></tr><tr><td>MIX</td><td>12.00</td><td>39.16</td><td>38.90</td><td>49.68</td></tr><tr><td>IT2ACL</td><td>10.37</td><td>39.72</td><td>39.31</td><td>56.68</td></tr><tr><td>Kim and Lee</td><td>10.88</td><td>37.57</td><td>39.66</td><td>55.38</td></tr><tr><td>FOT</td><td>12.06</td><td>39.33</td><td>41.18</td><td>55.93</td></tr></table>**.

**Table 8: Average out-of-distribution results**.

**<table><tr><td rowspan="2">Dataset</td><td rowspan="2">Difficulty</td><td colspan="3">Demonstration Type</td></tr><tr><td>None</td><td>Easy</td><td>Hard</td></tr><tr><td rowspan="2">Magicoder</td><td>Easy</td><td>0.844</td><td> $0.792 \downarrow 6.2\%$ </td><td> $0.831 \downarrow 1.5\%$ </td></tr><tr><td>Hard</td><td>1.680</td><td> $1.601 \downarrow 4.6\%$ </td><td> $1.649 \downarrow 1.8\%$ </td></tr></table>**.

**Table 9: ICL results on Gemma3-4B**.


