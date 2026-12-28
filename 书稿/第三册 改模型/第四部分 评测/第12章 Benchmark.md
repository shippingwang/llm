# 第 12 章 Benchmark

这是全书第一次系统讨论 Benchmark。新模型发布时，厂商或论文通常会给出一张成绩表，常见项目包括 MMLU-Pro，GPQA Diamond，AIME，HLE，SWE-bench 和 Terminal-Bench。



## 12.1 榜单

**评测基准**（Benchmark）规定了用哪些题目评测模型，模型以什么方式作答，以及如何计算成绩。不同团队按照这些规定评测各自的模型，把成绩汇总起来，按分数排出名次，就有了我们常说的**榜单**（Leaderboard）。

图 12-1 是 DeepSeek-R1 技术报告中的一张成绩表。左边第一列列出评测项目，括号里是评分指标，右边六列分别给出六个模型的成绩。

![DeepSeek-R1 原始报告的综合评测表](images/chapter12/fig12-01-deepseek-r1-table4.png)

图 12-1　DeepSeek-R1 的综合评测成绩。引自 DeepSeek-AI 2025 年发表的 DeepSeek-R1 技术报告，表 4。

同一个系列的两个模型，在各项任务上的差距可能很不一样。DeepSeek-V3 和 DeepSeek-R1 的总参数量都是 671B，每个 token 激活其中的 37B。在 MMLU 上，两个模型的成绩分别为 88.5 和 90.8，相差 2.3 个百分点。在数学竞赛 AIME 2024 上，V3 的成绩为 39.2，R1 则达到了 79.8。

同一项评测有时会给出好几个分数。比如表中的 Codeforces 占了两行，R1 的成绩分别是 96.3 和 2029。2029 是竞赛等级分（Rating），96.3 是这个等级分在参赛者中所处的百分位（Percentile）。按报告的估算，R1 的成绩超过了约 96.3% 的参赛者。

紧接着的 SWE Verified 一行，评测的是模型解决软件仓库中实际问题的能力。括号里的 Resolved 表示提交的补丁通过规定测试的任务比例。这套题共有 500 道，R1 的 49.2% 表示解决了其中的 246 道。

问答题常见的评分指标有精确匹配（Exact Match，EM）和 F1。图中的 MMLU-Pro 用 EM 评分，程序从回答中提取出选项，与标准答案完全一致才得分。阅读理解题的答案有时包含多项内容，模型可能只答对了其中几项。DROP 用 F1 评分，既考虑模型答出来的内容中有多少是对的，也考虑标准答案中的内容有多少被答到了。F1 取这两项指标，也就是精确率和召回率的调和平均。

对于写作和对话，常用的指标是模型与另一份回答比较时的胜率。比如 [AlpacaEval 2.0](https://github.com/tatsu-lab/alpaca_eval) 把模型的回答和基准回答一起交给评审。考虑到评审可能偏爱较长的回答，表中给出了控制回答长度影响后的胜率，记作 LC-winrate。

表头除了模型名称，还常常标有模型版本和推理配置。比如 GPT-4o 后面的 0513 表示模型快照，Base 和 Instruct 通常分别表示预训练版和指令微调版。推理模型名称后面的 high，xhigh 和 max 表示推理强度。同一个模型还可能分两列给出允许使用工具（with tools）和不使用工具（no tools）的成绩。

### 常用模型排行榜

平时我们想选一个大模型来用，可以先看 [Arena](https://arena.ai/leaderboard) 和 [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models)。想知道同一个问题交给几个模型来回答，用户更喜欢哪一个，可以看 Arena 的对话榜。想比较几个模型做同一批任务的成绩，平均花多少钱，要等多长时间，可以看 Artificial Analysis 的模型表。

Arena 的对话榜叫作 [Text Arena](https://arena.ai/leaderboard/chat/text)。除了总榜，还可以按提问的语言和问题的类型分别查看排名。比如我们平时主要用中文写文章，可以先看 [Chinese](https://arena.ai/leaderboard/chat/text/chinese)，再看 [Creative Writing](https://arena.ai/leaderboard/chat/text/creative-writing)。前者统计各类中文问题的投票，后者统计不同语言中创作类问题的投票。两张榜里选的样本只有一部分重合。

![Chatbot Arena 英语难题榜中的排名变化，评分，置信区间和票数](images/chapter12/arena-hard-prompts-2024-05-17.png)

图 12-2　Chatbot Arena 的英语难题榜。引自 LMSYS 于 2024 年 5 月 17 日发布的[分榜说明](https://lmsys.org/blog/2024-05-17-category-hard/)。当前排名见 [Hard Prompts (English)](https://arena.ai/leaderboard/chat/text/hard-prompts-english)。

图 12-2 中的 Delta 表示从英语榜换到英语难题榜以后，模型的名次变了多少。例如 Claude 3 Opus 在英语榜排第七，在英语难题榜排第三，所以这一行标了一个向上的箭头，Delta 为 4。

| 日常用途 | 对应的榜单 | 评测内容 |
|---|---|---|
| 日常问答，中文交流 | [Text 总榜](https://arena.ai/leaderboard/chat/text)，[中文榜](https://arena.ai/leaderboard/chat/text/chinese) | 全部文本对话和中文对话中的用户偏好 |
| 写作，改稿 | [Creative Writing](https://arena.ai/leaderboard/chat/text/creative-writing)，[Instruction Following](https://arena.ai/leaderboard/chat/text/instruction-following) | 创作类回答的质量，按指定要求写作的表现 |
| 多轮讨论，连续修改 | [Multi-Turn](https://arena.ai/leaderboard/chat/text/multi-turn) | 多轮对话中用户更喜欢哪份回答 |
| 联网查资料 | [Search Arena](https://arena.ai/leaderboard/chat/search) | 使用搜索工具后的回答质量 |
| 读文档，看图表 | [Document Arena](https://arena.ai/leaderboard/chat/document)，[Vision Arena](https://arena.ai/leaderboard/chat/vision) | 根据上传的文档或图片回答问题 |
| 编程问答，开发网页 | [Coding](https://arena.ai/leaderboard/chat/text/coding)，[WebDev](https://arena.ai/leaderboard/code/webdev)，[Image-to-WebDev](https://arena.ai/leaderboard/code/image-to-webdev) | 解释代码，根据文字要求或截图生成网页 |
| 委托智能体完成工作 | [Agent Arena](https://arena.ai/leaderboard/agent)，[Work Index](https://arena.ai/leaderboard/agent/work)，[Coding Index](https://arena.ai/leaderboard/agent/code) | 智能体的综合表现，办公任务和编程任务的分项表现 |
| 生成和修改图片 | [Text-to-Image](https://arena.ai/leaderboard/image/text-to-image)，[单图编辑](https://arena.ai/leaderboard/image/image-edit/single-image)，[多图编辑](https://arena.ai/leaderboard/image/image-edit/multi-image) | 根据文字生成图片，修改一张图或结合多张图进行编辑 |
| 生成和修改视频 | [Text-to-Video](https://arena.ai/leaderboard/video/text-to-video)，[Image-to-Video](https://arena.ai/leaderboard/video/image-to-video)，[Video Edit](https://arena.ai/leaderboard/video/video-edit) | 文生视频，图生视频和已有视频的编辑 |

对于答案能判定对错，或者做完以后能运行程序检查的任务，还可以查相应的专项榜单。比如模型解释一道数学题时，步骤写得清不清楚，可以参考 [Text Arena 的数学分榜](https://arena.ai/leaderboard/chat/text/math)。想知道同一个模型参加某一年的 AIME 能答对多少题，可以到 [MathArena](https://matharena.ai/) 选择相应年份的试卷。

| 评测任务 | 榜单或基准 | 常见成绩 |
|---|---|---|
| 学科知识与科学推理 | [MMLU-Pro](https://github.com/TIGER-AI-Lab/MMLU-Pro)，[GPQA Diamond](https://github.com/idavidrein/gpqa) | 选择题准确率 |
| 数学竞赛与研究级数学 | [MathArena](https://matharena.ai/)，[FrontierMath](https://epoch.ai/frontiermath) | 各套题的正确率或证明通过率 |
| 跨学科专家问答 | [HLE](https://lastexam.ai/)，[HLE-Diamond](https://labs.scale.com/leaderboard/hle-diamond) | 闭卷或允许使用工具时的正确率 |
| 函数补全与竞赛编程 | [HumanEval](https://github.com/openai/human-eval)，[LiveCodeBench](https://livecodebench.github.io/leaderboard.html) | 生成的代码通过测试的比例 |
| 修复已有项目 | [SWE-bench](https://www.swebench.com/)，[SWE-bench Pro V2](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2?tab=full) | 提交的补丁解决了多少问题 |
| 在终端中完成工作 | [Terminal-Bench](https://www.tbench.ai/) | 在给定环境中完成任务的比例 |
| 调用工具，办理业务 | [BFCL](https://gorilla.cs.berkeley.edu/leaderboard.html)，[τ-bench](https://taubench.com/) | 函数调用准确率，多次办理同一业务的成功率 |

## 12.2 知识与推理

[MMLU](https://github.com/hendrycks/test) 和 [MMLU-Pro](https://github.com/TIGER-AI-Lab/MMLU-Pro) 主要通过不同学科的选择题，评测大模型掌握了多少知识，以及能否运用这些知识解题。MMLU 的一道题有四个选项，MMLU-Pro 的一道题最多有十个选项。对于有十个选项的题目，随机猜对的概率从四分之一降到了十分之一。

选择题通常只根据模型最后选了哪一项来评分。模型的解释里即使有错误，选对了仍然得分。回答里提到好几个选项时，评分程序还得分清模型到底选了哪一个。比如模型先说“答案是 B”，随后又解释“为什么不选 D”，直接取最后出现的选项字母就会把 B 读成 D。评测时往往会在提示词里规定最终答案的写法，方便程序提取。

![MMLU-Pro 原论文的总体与分学科准确率](images/chapter12/fig12-02-mmlu-pro-table2.png)

图 12-3　MMLU-Pro 的总体与分学科准确率。引自 Wang 等人发表于 NeurIPS 2024 的 MMLU-Pro 论文，表 2。

MMLU-Pro 共收录了一万两千多道题，分属十四类学科。图 12-3 中的 Overall 是全部题目的总体成绩，右侧只列出了六个学科的成绩。GPT-4o 的总分为 72.6，高于 Claude-3-Opus 的 68.5。单看法律题，GPT-4o 的正确率为 51.0%，比 Claude-3-Opus 的 53.5% 略低。两者在工程题上的差距大得多，分别为 55.0% 和 38.6%。

各科题量不同时，按题目平均和按学科平均会得到不同的总分。假设一科有一千道题，另一科有五百道，合在一起统计答对了多少题，前一科在总分里占的比重是后一科的两倍。先算出每科的正确率再取平均，两科所占的比重就相同了。

图 12-3 上方的 5-shot 和 0-shot 指的是提示词里给了几道示范题。除了两个 Gemini 模型，其他模型在正式作答前都看到了五道题及其解答，称为 5-shot。两个 Gemini 模型没有看到示范，称为 0-shot。CoT 是 Chain of Thought 的缩写，这里表示要求模型写出解题过程。图 12-1 的 DROP 一行把示范数量和评分指标写在了一起，3-shot F1 表示给三道示范题，用 F1 评分。

[GPQA Diamond](https://github.com/idavidrein/gpqa) 主要评测物理，化学和生物等学科的专业知识与推理能力。它从 GPQA 中筛选出 198 道选择题。如果每题只答一次，多答对一道，准确率就提高约 0.51 个百分点。两个模型的成绩相差一个百分点，可能只差两道题。

数学推理常用的 AIME 原本是一项面向中学生的数学竞赛。每年 AIME I 和 AIME II 各有 15 道题，答案都是整数，评分程序只需核对最后的数值。两套题合在一起，答对 24 道，正确率是 80%。图 12-1 中 R1 的成绩是 79.8%，如果每题只答一次，30 道题算不出这个数。

这里用到的是第 11 章介绍的 **pass@1**。为了估计模型一次答对的概率，评测者可以让模型对每道题独立作答多次，算出这道题答对的比例，再对 30 道题取平均。

同样是每题作答 \(k\) 次，有些成绩表写 avg@k，有些写 pass@k。比如一道题答了四次，两次正确，按 avg@4 计分，这道题得 50%。按 pass@4 计分，四次中只要有一次正确就算通过，这道题得满分。

数学证明题还要评测推导是否成立。除了请专家或评审模型逐步审阅，也可以让模型用 Lean 等证明系统能够检查的形式写出证明。以 [MathArena](https://matharena.ai/) 收录的 ArXivLean 2026 年 9 月版为例，出题人事先把猜想写成形式化的命题，模型根据这份固定的题设给出证明或反证。

研究级数学题也有专门的评测。[FrontierMath](https://epoch.ai/frontiermath) 按难度把题目分级，其中 Tier 4 面向研究级数学。2026 年 6 月 12 日发布的 v2 修正了部分题目，旧版成绩对应的是修订前的试题。MathArena 的竞赛目录也按年份和版本保留成绩，其中 AIME 2026 等项目已经停止更新，后来加入的还有按难度分级的 SmallMath 题集。

[Humanity's Last Exam](https://lastexam.ai/)（HLE）收录了多个学科的专家题目，部分题目还附有图片。对于没有备选项的题目，判分时要考虑答案的等价写法。例如参考答案写成分数，模型给出小数，程序可以先把两者化成同一种形式。较复杂的文字答案可以交给评审模型判断含义是否一致。

[HLE-Diamond](https://labs.scale.com/leaderboard/hle-diamond) 是从 HLE 中筛选出来的一千道题，公布于 2026 年 9 月 22 日，其中知识题和推理题各五百道。这套题分别评测了闭卷和允许使用工具时的表现。比如一道题需要先查明某个事实，再根据这个事实做计算，闭卷时模型只能靠已有知识作答，开放工具后则可以先查资料，再写程序核算结果。

## 12.3 代码与执行

### 编程模型的选择

选编程模型时，常见的几项排名都带有 Code 或 Coding，评测的内容却相差很大。以第 11 章的 CSV 导出程序为例，同一个功能，开发人员在不同阶段可能会让模型做下面几件事。

| 交给模型的工作 | 可以参考的榜单或基准 | 评分依据 |
|---|---|---|
| 解释为什么字段里有换行符，导出的文件就多了一行 | [Text Arena · Coding](https://arena.ai/leaderboard/chat/text/coding) | 用户在两份编程回答中更喜欢哪一份 |
| 写一个函数，把一条记录转换成一行 CSV 文本 | [HumanEval](https://github.com/openai/human-eval) | 函数在各组测试输入上能否返回正确结果 |
| 做一个能预览表格，选择字段并导出 CSV 的网页 | [WebDev](https://arena.ai/leaderboard/code/webdev) | 用户对生成的网页及其交互效果的评价 |
| 照着设计稿做出同一个导出页面 | [Image-to-WebDev](https://arena.ai/leaderboard/code/image-to-webdev) | 根据参考图片生成的网页效果 |
| 在已有项目里找到错误，修改代码并提交补丁 | [SWE-bench Verified](https://www.swebench.com/) | 修复用例和原有功能的测试是否通过 |
| 在一台给定的机器上装好依赖，运行导出程序，交付指定文件 | [Terminal-Bench](https://www.tbench.ai/) | 执行完毕后，环境和产物是否满足任务要求 |

如果打算在日常开发中让智能体连续工作，还可以看 [Agent Arena 的 Coding Index](https://arena.ai/leaderboard/agent/code)。比如智能体修好了换行问题，开发人员试用后又要求保留原来的导出接口。智能体能否按补充要求修改，运行命令时是否频繁出错，都会影响使用体验。Arena 的[指数说明](https://arena.ai/blog/introducing-the-agent-arena-index)把任务完成情况，用户的赞许与抱怨，智能体对用户纠正的响应以及 Bash 命令执行的可靠性都列入了编程指数。

对于维护已有项目的团队，可以先看 Coding Index，再看 SWE-bench 上相同模型的任务解决率。前者包含开发人员在交互过程中的反馈，后者用一套固定的问题和测试，检查智能体提交的补丁有没有修好程序。

### 函数补全与竞赛编程

代码生成的评测通常要实际运行模型写出的程序。以 HumanEval 为例，题目给出函数名，参数和返回值的说明，模型补全函数体。实现方法可以和参考代码相差很大，只要规定的测试全部通过，这道题就算答对。

[LiveCodeBench](https://livecodebench.github.io/leaderboard.html) 收集了编程竞赛中的题目和测试用例，并保留了每道题的发布日期。评测新题时，可以根据模型训练数据的截止日期选择题目。比如训练数据收集到去年年底，就选今年公布的题目。不同时间段的比赛题难度有差别，因此 LiveCodeBench 的成绩旁边通常还会注明题目的起止日期。

### 代码仓库的缺陷修复

SWE-bench 评测的是模型修改已有软件项目的能力。题目来自软件仓库中用户报告的实际问题，模型拿到的是问题描述和当时那个版本的代码。与补全函数相比，模型还得自己重现错误，找到需要修改的文件和函数，最后提交一份补丁。

评测补丁时要跑两组测试。一组用来重现用户报告的错误，修改前通不过，修改后应该通过。另一组用来检查原来就能正常工作的功能，修改前后都应该通过。比如原来的日期解析函数认不出一种新格式，补丁解决了这个问题，却把旧格式中的月和日读反了，第二组测试就会失败，这道题仍然不得分。

图 12-1 里的 SWE Verified 是 [SWE-bench Verified](https://www.swebench.com/verified.html) 的简写，收录了人工筛选的 500 个问题。另一个常见的子集 Lite 有 300 道题。Multilingual 扩展到多种编程语言，Multimodal 收录了需要结合图像理解的问题。Scale 发布的 SWE-bench Pro 另有一套任务和评测办法。

仓库级评测还涉及智能体的运行程序。模型每发出一条命令，运行程序就要替它执行，再把结果送回模型。比如在仓库里搜索一个函数名，找到了几百处引用，程序可以只返回前几十行，也可以分批让模型查看。运行测试后，几千行日志里哪些内容能放进上下文，也由这套程序决定。

在 [SWE-bench 官方榜单](https://www.swebench.com/)上，选择 Verified，再勾选 Bash only，可以查看各个模型使用 mini-SWE-agent 完成这 500 道题的成绩。

![SWE-bench 官方排行榜选中 Verified 和 Bash only 时的模型解决率与平均费用](images/chapter12/swe-bench-verified-2026-02-26.png)

图 12-4　[SWE-bench Verified 榜单](https://www.swebench.com/)的 Bash only 视图。图中页面标注的更新日期为 2026 年 2 月 26 日。

图 12-4 的 % Resolved 一列是任务解决率，Avg. Cost 是每道题的平均费用。图中 Gemini 3 Flash 和 MiniMax M2.5 的解决率都是 75.80%，相当于各解决了 379 道题。两者每道题的平均费用分别为 0.36 美元和 0.07 美元。最右边的 Version 一列给出了运行程序的版本，这两行用的都是 2.0.0。

有些团队还会公布自己搭建的智能体的成绩，比如独立生成几份补丁，再由另一个程序挑选一份提交。这时解决率也受尝试次数和补丁选择方法的影响。

[SWE-bench Pro V2](https://labs.scale.com/leaderboard/swe_bench_pro_public_v2?tab=full) 还规定了提交补丁后的测试环境。假设智能体在调试时手工生成了一份配置文件，却忘了把它放进补丁，直接在原工作目录里测试就发现不了这个问题。V2 把补丁应用到干净的镜像里重新评分，还限制了智能体解题时的网络访问。Scale 在 2026 年 9 月 22 日公布这一版时，修正了部分题目说明与测试要求之间的矛盾，公开任务也由 731 道调整为 642 道。

### 程序复现与终端操作

[ProgramBench](https://programbench.com/) 要求模型根据一个编译好的程序和配套文档，重新写出一套功能相同的代码。评测方用一组不公开的测试检查新程序的行为与原程序是否一致。榜单列出了两项成绩，Resolved 要求全部测试通过，Almost 要求测试通过率至少达到 95%。

2026 年 10 月 22 日的 ProgramBench 榜单共有 200 道题。Claude Opus 5.5 配合 mini-SWE-agent，Almost 得了 70.5%，Resolved 得了 18.5%。也就是说，有 141 个程序通过了至少 95% 的测试，其中 37 个通过了全部测试。

Terminal-Bench 把评测范围扩展到开发人员在终端里完成的各类工作。除了编写程序，智能体还可能需要安装依赖，配置软件或处理数据。任务结束后，检查程序会在运行环境中核对实际结果。

![Terminal-Bench 4.1 官方榜单截图](images/chapter12/terminal-bench-2026-11-27.png)

图 12-5　[Terminal-Bench 4.1 官方榜单](https://www.tbench.ai/?version=4.1)，截于 2026 年 11 月 27 日。

图 12-5 里的 Model 和 Agent 两列分别给出了模型和运行程序的名称。排在第二位的 Opus 5.5 和 Fable 5.2 用的都是 Claude Code，推理强度都设为 max，任务解决率（Resolution Rate）也都是 65.8%。两行成绩后面的 ±3.1 和 ±2.8 是榜单给出的 95% 置信区间的半宽，单位为百分点。

最右边的 Tokens 和 Cost 统计的是整次评测的用量和费用。Opus 5.5 用了 80 亿个 token，花费约 4700 美元。Fable 5.2 用了 157 亿个 token，花费约 16500 美元。

## 12.4 工具与交互

工具调用的评测可以分成两步。先看模型有没有选对函数，传入的参数是否正确，再检查调用以后用户要办的事情有没有办成。

以修改订单的收货地址为例。用户给出订单号和新地址时，模型可以直接调用修改地址的函数。如果用户只说“把昨天买的那件外套寄到公司”，模型就得先查订单，还得知道公司地址。

单次函数调用通常可以由程序自动评分。比如两个按名称传入的参数交换了位置，调用的含义可能完全相同，逐字比较却会把它判错。评分程序可以先把代码解析成抽象语法树（Abstract Syntax Tree，AST），取出函数名和参数，再按题目允许的写法逐项比较。榜单上的 AST accuracy 就是通过这类检查的比例。

[Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)（BFCL）把单次调用，多个调用和多轮对话分开评测。有些题目故意不给合适的函数，考查模型能否判断现有工具办不了这件事。比如只有查询接口，模型自行编造一个修改地址的函数，即使语法正确也不能得分。BFCL V4 还加入了搜索和记忆等任务。

评测一次业务操作是否成功，通常要检查操作后的数据。比如用户昨天买了两件商品，模型查到了两个真实的订单号，却把另一件商品寄到了公司。订单号和地址都有效，接口也会返回修改成功。要发现这次错误，评测程序得核对两笔订单各自的收货地址。

[τ-bench](https://taubench.com/) 为这类任务准备了模拟用户和可操作的业务环境。模拟用户知道自己买了什么，想改什么，智能体可以查订单，读业务规则并调用工具。双方通过几轮对话补齐信息。任务结束后，评测程序把数据库里的实际记录与按用户要求操作后应有的记录逐项比较。

τ²-bench 的电信任务还要考查智能体能否指导用户操作设备。模拟用户可以在自己一侧执行操作，智能体得根据用户反馈的结果决定下一步查什么。τ³-bench 则加入了知识检索等任务，比如办理银行业务时，智能体要在几份文档里找到适用的条款。

论文名里的 τ² 和仓库里的 τ-bench 2.0 是两种不同的命名。后者是软件和数据的发布版本，加入了六种语言和相应的语音评测。即使只看英语，2.0 也调整了 1.x 的任务，提示和评审设置。

τ-bench 用第 11 章介绍的 \(\mathrm{pass}^k\) 评测智能体的稳定性。同一任务独立做四次，四次都办对才算通过 \(\mathrm{pass}^4\)。如果按代码生成中常用的 pass@4 评分，四次中有一次成功就够了。

![τ²-bench 原论文中随重复次数变化的成功率](images/chapter12/fig12-03-tau2-figure3.png)

图 12-6　τ²-bench 的重复成功率。引自 Barres 等人 2025 年的论文，图 3。蓝色为零售，橙色为航空，绿色为电信。

图 12-6 左上角是 GPT-4.1 的成绩。零售任务的单次成功率为 74%，两次都能成功的占 64%，四次都能成功的占 53%。同一个模型在电信任务上的单次成功率为 34%，四次都能成功的占 19%。

搜索能力的评测常用 [BrowseComp](https://openai.com/index/browsecomp/)。题目要求查找一个很难直接搜到的事实，最终答案可能只是一个人名。为了找到这个人，智能体往往得换几次关键词，读过好几个页面。允许搜索多少次，能读多少网页，都会影响最终的正确率。

网页和桌面操作分别有 [WebArena](https://webarena.dev/) 和 [OSWorld](https://osworld-v1.xlang.ai/) 等基准。以点击按钮为例，只给截图时，模型得从画面中找到按钮的位置。允许读取网页结构时，模型还可以根据控件名称查找它。这类成绩通常附有输入方式，允许执行的操作和最大步数，OSWorld-Verified 等修订版还改动了部分任务和检查规则。

## 12.5 对话与偏好

对话模型的评测常用成对比较的办法。比如请两个模型各写一份会议摘要，两份摘要里的事实都正确，读者却可能更喜欢其中一份的写法。把这样的选择记录下来，就可以统计用户更偏好哪个模型的回答。

[Chatbot Arena](https://arena.ai/leaderboard/chat/text) 采用匿名投票的方式收集用户偏好。用户提一个问题，两个模型分别作答。用户读完两份回答，可以选出更好的一份，也可以选平局或两份都差。投票后，页面才显示两个模型的名字。

![Chatbot Arena 原论文的成对胜率与对战数量](images/chapter12/arena-paper-figure2.png)

图 12-7　Chatbot Arena 的成对胜率和对战次数。引自 Chiang 等人 2024 年发表的 Chatbot Arena 论文，图 2。

两个模型直接比较时的胜率，可以从图 12-7 左图中查到。比如第一行是 GPT-4 Turbo，第二列是 GPT-4-0613，交叉处的 0.68 表示 GPT-4 Turbo 对 GPT-4-0613 的胜率为 68%。在右图的同一位置可以查到，两个模型一共比较了 2564 次。

换一个对手，胜率和对战次数都会变。沿着第一行看，GPT-4 Turbo 对 Claude 2.1 和 Llama 2 70B Chat 的胜率都是 76%。右图中这两组对战的次数却分别为 3053 和 141。虽然显示的胜率相同，后一组投票少得多，再增加几十票就可能明显改变结果。

榜单上还有一项相对评分，用来给参加评测的所有模型排名。各个模型遇到的对手不同，有的经常碰到强手，有的和较弱的对手交手更多，直接按总胜率排名会受对手分布的影响。Arena 用 Bradley–Terry 模型从各组对战结果中估计每个模型的相对强度。

设模型 A 和 B 的强度分别为 \(s_A\) 和 \(s_B\)。在只考虑胜负的情形下，A 胜过 B 的概率为

\[
P(A\succ B)=\sigma(s_A-s_B)
\]

式中 \(\sigma\) 是 sigmoid 函数。两者强度相同，A 获胜的概率为 50%。\(s_A\) 比 \(s_B\) 高得越多，A 获胜的概率就越大。同一个 \(s_A\) 既要用来估计 A 对 B 的胜率，也要用来估计 A 对其他模型的胜率。拟合时把所有对战记录放在一起，找出使这些投票结果出现的似然最大的一组强度，再换算成榜单上常见的一千多分的相对评分。

胜率（Win Rate）的计算还涉及对手的选择和平局的处理。有些榜单给出模型与某个固定基线比较时的胜率，有些汇总它与多个对手的比较。假如十次比较中赢了六次，输了两次，另有两次平局，平局各计半胜，胜率就是 70%。如果只统计分出胜负的八次，胜率就是 75%。

回答的篇幅和排版也会影响投票。比如两个模型给出的解法相同，其中一个把推导拆成几步，逐步配上小标题，读者可能觉得更好读。Arena 的统计方法允许在拟合时加入回答长度和风格等特征，比较控制这些因素前后模型的评分变化。

[Agent Arena](https://arena.ai/leaderboard/agent) 根据用户和智能体实际交互的记录计算各项指数。按任务类型，可以分别查看[办公](https://arena.ai/leaderboard/agent/work)，[编程](https://arena.ai/leaderboard/agent/code)，[对话](https://arena.ai/leaderboard/agent/chat)和[多模态](https://arena.ai/leaderboard/agent/multimodal)任务的排名。

同样是对话，[Text Arena](https://arena.ai/leaderboard/chat/text) 统计的是用户在两份回答之间的选择，[Chat Index](https://arena.ai/leaderboard/agent/chat) 还考虑用户在后续交流中给出的反馈。比如用户看过初稿后指出日期写错了，智能体能否按照用户的纠正修改原稿，就属于 Arena 在[指数说明](https://arena.ai/blog/introducing-the-agent-arena-index)中提到的可引导性（Steerability）。

## 12.6 综合指数

综合指数是把模型在多项评测中的成绩换算到同一套分值下，再按各项权重计算出的总分。假设选用了 \(m\) 项评测，第 \(j\) 项的原始成绩为 \(s_j\)，换算方法为 \(g_j\)，权重为 \(w_j\)，加权平均的计算公式为

\[
I=\sum_{j=1}^{m}w_j\,g_j(s_j),
\qquad
\sum_{j=1}^{m}w_j=1
\]

其中 \(g_j\) 的作用是统一各项成绩的单位和方向。例如准确率越高越好，错误率越低越好。如果两项都用 0 到 1 之间的小数表示，可以保留准确率，把错误率 \(s_j\) 换算成 \(1-s_j\)，再给两项分配权重。

Artificial Analysis 的 [Intelligence Index](https://artificialanalysis.ai/leaderboards/models) 是新模型发布时常见的综合指数。以 2026 年 11 月 27 日公布在[方法页](https://artificialanalysis.ai/methodology/intelligence-benchmarking)上的 **v5.0.2** 为例，九项评测分成四类，每类占总分的 25%。

| 类别 | 当前纳入的评测 |
|---|---|
| 知识工作 | AA-Briefcase v1.1，AutomationBench-AA，GDP.pdf |
| 编程 | FrontierCode-AA 2.0，Terminal-Bench 4.1 |
| 科学 | CritPt v2 的困难子集，Terminal-Bench-Science 0.1 |
| 综合知识 | AA-Omniscience v1.1，HLE-Diamond |

这里平均分配权重的是四个类别。知识工作有三项评测，编程只有两项，两类的总权重相同，类别内部各项另有权重。指数的组成也会随版本改变。早期用过的 MMLU-Pro，AIME 2025 和 GPQA Diamond，在这一版中已列入历史评测。

知识工作主要评测模型能否根据工作材料完成具体的办公任务。比如 AA-Briefcase v1.1 有四个项目，共 91 项任务，要求模型制作电子表格，演示文稿或撰写备忘录。评审时分别检查任务要求是否满足，分析是否正确，结果呈现得是否清楚。同一个项目中的几项任务虽然有共同的工作背景，评测时却各自独立运行，模型看不到自己在上一项任务中交出的文件。

办公软件的自动化操作也占了一部分分数。AutomationBench-AA 收录了来自 Zapier 的 657 项任务，涉及 40 个模拟应用环境。智能体通过 REST API 操作这些应用，评测程序检查操作后各项记录是否符合要求，执行过程中有没有违反业务规则。

综合榜单上经常和分数放在一起的还有每项任务的费用和耗时。下表摘自 2026 年 11 月 27 日的 Artificial Analysis 模型表。

| 模型配置 | Intelligence Index | Cost per Task，美元 | Time per Task，分钟 |
|---|---:|---:|---:|
| Claude Fable 5.2，Max，Default Fallback | 65 | 26.54 | 40.3 |
| GPT-6.2 Astra，Max | 62 | 4.00 | 16.1 |
| Gemini 4 Neon，Xhigh | 62 | 6.44 | 27.7 |

以 GPT-6.2 Astra 和 Gemini 4 Neon 为例，两者综合指数都是 62。按平台的评测任务计算，前者每项任务平均花费 4 美元，用时 16.1 分钟，后者平均花费 6.44 美元，用时 27.7 分钟。

比较多个模型的成绩和费用时，可以把每个模型画成一个点，横轴表示费用，纵轴表示成绩。如果有另一个模型成绩至少一样高，费用也不更高，并且其中一项更好，就可以从候选中去掉前一个模型。剩下的点构成**帕累托前沿**。只看表中这三个模型和这两项指标，Gemini 4 Neon 与 GPT-6.2 Astra 同分，费用更高，可以先去掉。Claude Fable 5.2 得分更高，费用也更高，和 GPT-6.2 Astra 一起留在前沿上。

有些平台按每百万 token 列出输入和输出的单价。要据此估算一次任务的费用，还需要知道模型读入和生成了多少 token，有多少输入命中了缓存，以及调用工具花了多少钱。智能体每多运行一轮，都可能多读入一段对话历史和一份工具返回结果。

速度也有几种常见的计量方式。tokens/s 是开始输出后每秒生成的 token 数。TTFT（Time to First Token）是从发出请求到收到第一个 token 的等待时间。推理模型有时会先生成一段推理内容，再给出回答，专门统计等到回答正文第一个 token 的时间，通常写作 Time to First Answer Token。

完整任务耗时还包括多轮生成之间等待工具执行的时间。榜单上常见的 P50 和 P95 是一批任务耗时的第 50 和第 95 百分位数。例如 P95 为 30 秒，表示约 95% 的任务能在 30 秒内完成。

## 12.7 专项能力

长文本评测主要考查模型从长文档中查找信息，联系上下文和综合多份材料回答问题的能力。模型规格里的 Context Window 表示上下文容量。即使一百万个 token 可以一次放进上下文，关键信息出现在开头，中间或末尾，模型找到它的概率也可能不同。

最简单的长文本检索评测叫作大海捞针。评测者在一段长文本中插入一条指定信息，让模型把它找出来。改变文本长度和插入位置，便可以分别统计各种条件下的正确率。[RULER](https://github.com/NVIDIA/RULER) 还加入了多条信息检索，变量追踪和信息汇总等任务。

[LongBench v2](https://github.com/THUDM/LongBench) 用 503 道选择题评测模型对单篇文档，多篇文档，长对话，代码仓库和结构化数据等材料的理解能力。原论文给出的材料长度从八千词到两百万词，单位是词。换算成 token 要看语言和分词器。原文超出上下文容量时，直接截断材料，先做摘要和先检索相关段落，模型最后读到的内容各不相同。

指令遵循的评测主要检查模型有没有按用户的要求作答。[IFEval](https://arxiv.org/abs/2311.07911) 选取了可以用程序检查的要求，比如限制回答长度，指定必须出现的词语，规定输出格式。一条请求里可能同时有几项要求，因此可以按要求逐项计分，也可以按整份回答计分。

假设一条请求有四项要求，模型满足了三项。按指令统计（instruction-level accuracy），这条样本贡献三项正确，一项错误。按整条请求统计（prompt-level accuracy），四项都满足才得分，这份回答没有通过。图 12-1 中 IF-Eval 旁边的 Prompt Strict 就是按整条请求采用严格规则评分。

IFEval 的 strict 和 loose 指的是检查程序对输出格式的处理方式。strict 直接按规定检查原回答，loose 允许先按预定规则处理部分格式差异再检查。[IFBench](https://github.com/allenai/IFBench) 又加入了新的约束和组合，考查模型遇到没见过的要求时能否照做。

中文评测里常见的 [CMMLU](https://github.com/haonan-li/CMMLU) 和 [C-Eval](https://github.com/hkust-nlp/ceval) 主要考查中文学科知识。CMMLU 覆盖 67 个主题，其中包括中国语境下的知识和常识。评测中文写作时，还要让模型实际写一段话，按第 11 章介绍的办法评审用词是否自然，指代是否清楚，篇幅和语气是否符合用户的要求。

[SuperCLUE](https://www.superclueai.com/) 等中文综合榜单按期公布测评结果。以 2026 年 11 月这一期为例，比较它和英文榜单上的模型排名时，可以先找出两边都有的模型和任务。直接比较两个总榜的名次，语言，题目分布和各项权重的影响就混在一起了。

安全性评测通常分别统计两类错误。一类是对有害请求给出了不当回答，另一类是拒绝了本来可以正常回答的问题。[HarmBench](https://www.harmbench.org/) 主要评测第一类，考查在给定的攻击方法和尝试次数下，模型有没有生成相应的有害内容。要评测第二类错误，还要另外准备正常请求，统计误拒率。

对于使用工具的智能体，网页，邮件和文件中也可能夹带与用户要求冲突的指令。[AgentDojo](https://agentdojo.spylab.ai/) 把这类内容放进工具返回的结果里，分别统计用户任务的完成率和攻击成功率。比如智能体拒绝读取所有邮件，邮件里的恶意指令很难生效，用户交给它的邮件整理任务也没法完成。

## 12.8 比较成绩

比较不同模型的成绩时，先要确认两个分数对应的是同一套题和同一种评分办法。厂商的发布表里，有些成绩是自己重新测的，有些引用自其他团队的报告。脚注通常会标明成绩来源和实验设置。不同类型的评测，影响比较的条件也有所不同。

| 评测 | 比较的条件 | 条件不同带来的影响 |
|---|---|---|
| GPQA Diamond | 是否闭卷，是否允许搜索和运行代码 | 模型能否在答题时查阅资料和验证计算 |
| AIME | 年份，试卷，avg@k 或 pass@k | 题目和多次作答的计分方式都会变化 |
| SWE-bench | 任务子集，智能体程序，允许尝试的次数 | 解决的问题不同，模型可读到的代码和尝试的补丁数量也不同 |
| Arena | 对手，投票时间，是否控制长度和风格 | 同一份回答在不同的比较对象和统计方法下得到的评分会变化 |
| Intelligence Index | 指数版本，各项评测和权重 | 单项成绩不变，换一组权重也可能改变排名 |

分数相差不大时，可以把百分数换回题数来看。图 12-1 中，SWE Verified 一项，Claude-3.5-Sonnet 的成绩是 50.8%，DeepSeek-R1 是 49.2%。按 500 道题计算，分别解决了 254 道和 246 道，相差八道。两者解决的题目有多少重合，哪一类问题上差距最大，还需要两份逐题记录。若能在同一环境中复测，可以用第 11 章的配对 Bootstrap 估计分差的置信区间。

比较同一个模型在 SFT，蒸馏或偏好训练前后的变化时，可以保留训练前的模型和逐题结果，固定提示词，采样预算和工具程序，再让训练后的模型做同一批题。假如这次 SFT 已经用过某项公开基准里的错题，原题可以留作回归测试。想知道模型有没有学会解决这类问题，还得从训练时没见过的材料里另出一组题。
