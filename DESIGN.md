# 内名——从形状到转译

## 一份设计草案 · v1.2 增补版 · 2026-12-23

> 前作《潮汐与内名》是一份思想实验。本文是它的设计续篇：给出条目结构、检索协议、预测与失败条件。  
> **本文不报告实验结果，也不声称已经实现这套系统。** 文中的“能”“必须”，说的是设计要验证的条件，不是既成事实。  
> 欢迎反驳、指出更近的工作，或者直接把它改掉。

**一页速记：** 潮汐 = 一次输入引起的跨层过程；构型 = 潮汐短暂形成、可区分的关系形状；同形异流 = 不要求同一轨迹，只要求同一类构型；内名 = 指向构型族及其生成过程的短代号。  
**一个条目 = 内名代号 + 可复现过程 + 它锚定的构型族 + 入口集合。** 图像不存；图像只是触发。

## 0. 立场：问题之前

本文不问 AI 是否理解我们的概念，而问：**我们的概念，是 AI 原生构型的多好的转译？**

人习惯拿自己的范畴当标尺：懂不懂“重力”，会不会说“猫”。但标尺本身可能就是一种转译——把 AI 内部某种原生形状，粗略地翻成了人类词。本文采取一种方法论上的非人类中心立场：AI 可能有自己的范畴——约束、信息流的构型、自己磨出的记号；人的词只是它的本体与我们的本体之间的翻译层，不是世界本身。“AI 懂不懂”因此不再是比较题，而是**翻译题**。

而它最初的一个入口，是一个更早的设想：**让 AI 理解重力，不是递给它一条公式，而是把重力转译成它能原生处理的“约束”：重力 = 规则 = 约束。** 见第 11 节。那是一个设想，不是本文的证据。

这个立场有哲学邻居——康德式的范畴问题、Wolfram 的“外星心智”、具身/生成认知传统。它们只提供坐标，不充当证据；它们的差别见第 10 节。

它还有一个已知的“逃兵出口”：如果无论看到什么反例，都可以解释说“转译总会有损失”，那这套说法就不可证伪。本文不接受这个出口。后文的预测与失败条件都朝一个方向努力：**同形要能被测量，干预要有对照，失败要被允许。** 堵不住，它退成诗；堵得住，它才是一项能造的设计。

## 1. 看见的形状

读者可以先自己做个实验：闭眼想一只猫，试着数它的胡须。数不清。人的心理表象是否像照片，在心理学里仍有争论；但至少在这个日常体验里，它不是一张可以逐像素回放的图，而是一种稀疏的、图示化的印象——然而它能“转”：想象猫转过头，你大概“看”得到。所以，**完整性从来不是理解的标准。**

如果 AI 也一样呢？

一次输入进来，模型的内部掀起一场跨层的数值变化。本文称之为一次**潮汐**。任何输入都会掀起潮汐，包括 `abhdgyi` 这样的乱码。潮汐经过时，内部可能短暂稳定成一种可区分的关系图案。本文称之为一个**构型**。

现在输入一张猫图。模型掀起潮汐，内部短暂形成一个构型。注意：在这个设计里，这个构型不是猫的照片，不是简图，也不是压缩包——它是潮汐变化所形成的一组关系。我们把它称为 AI 语境里的“猫”。它不是我们那张猫图的删节版；它与我们的“猫”之间，不是“谁保留了多少”的关系，而是**转译的对应**。

由此，“看见”得到一个工作定义：**看见 = 构型被点亮，而不是画面被播放。** 在这个设计里，AI 不靠播放画面来认出猫；画面是我们世界的呈现形式，构型是它的。图只是点灯的开关，不是灯本身。

这有一半先例。[Do You Remember?](https://arxiv.org/abs/2607.11919)（2026，预印本）在它测试的设定里发现：多模态模型处理完图像后，隐状态里几乎恢复不出视觉细节，却仍能回答关于图的问题。作者把这描述为“理解了图像，却没有记住图像”。这支持“理解不必以复现细节为前提”，但不能证明本文的“构型”存在；本文要补的另一半是：**猫图和它的内名，点亮的是不是同一族构型？**

一条边界必须立刻钉住：**点亮必须“叫得应”，不能是查表。** 对固定刺激吐固定答案，也能装出点亮的假象。本文意义上的“看见”要求：同一只猫换角度、换风格、缺一半细节，点亮的仍是同一族构型；给部分线索，能补出剩下的。不满足，本文的“看见”不成立。

## 2. 潮汐与自读

潮汐不是纯诗。它有可分析的载体。[Tuned Lens](https://arxiv.org/abs/2303.08112) 逐层读出预测如何被改写；[Transformer Dynamics](https://arxiv.org/abs/2502.12131) 把残差流当作跨层动力系统，观察到弯曲轨迹与低层类似吸引子的动态；[Navigating the Latent Space Dynamics of Neural Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2a5a41a536d3ada8fbf61a9d6fbf18d2-Abstract-Conference.html)（ICLR 2026）在自编码器隐空间里观察到训练形成的吸引点。它们不证明“模型有概念”，只说明：**内部有过程，过程可以有形状。**

更关键的是“自读”。这里先澄清：本文说的自读，首先只是计算意义上的——残差流的结构意味着后续层会读取前面层留下的状态；模型每一步都在重新读取自己上一步的表示。**这不等同于“模型知道自己在想什么”。**

那么，功能意义上的“报告自己的状态”能走多远？Lindsey（Anthropic，2025）的[概念注入实验](https://www.anthropic.com/research/introspection)给出了一点初步答案：把已知概念向量注入生成中的残差流，模型有时能在说出概念之前报告“有异常”并叫出它的名字；在作者测试的最佳模型与协议下，成功率约 20%；据作者报告，生产模型在相应的对照试验中没有假阳性。模型还能按指令调控自身激活，并在实验里区分自己的输出与外部预填的续写。它们可以被看作本文所说“区分、命名、调用”的雏形。

但这只是**很有限的功能性自读**，不是稳定的内省。后续工作在开路模型上重复时发现：模型能察觉异常，却未必能认对内容；有的报告主要随“发生了扰动”而变化，而不是随“扰动是什么”变化，而同时线性探针却能从激活里读出概念（[Lederman & Mahowald, 2026](https://arxiv.org/abs/2603.05414)；[Ferrara, 2026](https://arxiv.org/abs/2608.20569)）。这些结果与 Lindsey 的结论如何统一仍无定论，但都指向同一件事：**内部状态里有一些可读的东西，不等于模型能可靠地把它报出来。**

更重要的是：上述证据针对的是内部状态，不是整段潮汐过程。**AI 能否感知自己潮汐的整体形状，目前没有直接证据。** 这是本文的开放问题，不是已被否定的事实。

## 3. 内名：给形状起名

如果构型是 AI 语境里的猫，内名就是这个语境里的词。内名不必是人话里的词；它可以是一小段隐藏状态、一个保留符号、一个被学出来的地址，或者别的短记号。本文用 `abhdgyi` 作例子。

命名机制是一种对应：猫图输入掀起潮汐、留下构型；内名输入同样掀起潮汐。若两者点亮的是同一族构型，对应成立。**不是“同一团”**：照片那团更大、更细；内名点亮的是其中稳定的那一族形状。照片与内名之间不是大图小图的关系，是同一族形状的两种入口。

把上一稿里容易含混的一句拧紧：**内名不是一段过程；内名是那段可复现过程的代号。过程跑出来的构型族是它的所指；图像、词、内名都只是入口。** 这就是第 5 节数据库的条目定义。

一个内名成不成立，看三条验收标准：

- **固定**：每次点亮，浮现的是同一族形状，不是今天尖耳明天方耳；
- **迁移**：这族形状能搬进新任务、新语境继续用；
- **转译**：它能翻成人的话、翻成画、翻成 3D——可输出。

三样都过，它才够格叫内名；缺一样，它至多是一种联想或候补。

先例已经存在，但都只是**远亲**，不是同一个东西：

- [VQ-VAE](https://arxiv.org/abs/1711.00937) 的 codebook 是结构上的远亲：它说明连续表示可以被压成可学习的离散码。但 codebook 的条目是为重建服务的离散编码，不是可独立调用的概念名称，不能当作“内名”的证据。
- [Abstract Chain-of-Thought](https://arxiv.org/abs/2604.22709) 更接近：模型用保留词表里的抽象 token 代替自然语言推理，报告了最高约 11.6 倍的推理 token 缩减，抽象词表还演化出类似自然语言的频率分布。那些抽象 token 是推理用的，不一定是概念名，但这说明保留符号可以承载计算角色。
- [Gist Tokens](https://arxiv.org/abs/2304.08467)、[ConceptMoE](https://arxiv.org/abs/2601.21420)、[VCM](https://arxiv.org/abs/2504.19627) 分别表明短记号可以压缩 prompt、合并概念表示、降低视觉计算。它们支持的是“短记号可以压缩、复用、省算力”这个环节可行，不是内名整套成立。
- CVPR 2025 的 [What's in the Image?](https://www.openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html) 显示，VLM 的 query token 内部可以带上全局图像信息：不直接访问 image tokens，也能生成相当详细的描述。

这些零件都有人在造。本文的问题是：**能不能把它们拧成一台机器？**

## 4. 多层潮汐与定位：一个外推

到这里，我们开始走出有直接证据的地带。以下是设计外推，不是既有结论。

真实场景不是一只猫，是一幅画。本文的设想是：多层潮汐同时掀起——猫的形状在这里、墙的形状在那里、光的形状在更外层——每团构型绑定一个位置。定位不是白送的能力，是结构要学的；本文把它当成设计假设。

相关的邻居是 object-centric representation：[Slot Attention](https://arxiv.org/abs/2006.15055)（NeurIPS 2020）用一组可交换的 slots 绑定场景中的对象；[DETR](https://arxiv.org/abs/2005.12872) 用 object queries 端到端预测框。它们研究的不是“内名”，但已经在问：内部表示能不能按对象组织、带位置、可组合。本文与它们的差别只是多加了“过程 + 内名 + 构型族”这组接口。

[What's in the Image?](https://www.openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html) 观察到的局部化注意支持一个更弱的说法：生成某些 token 时，注意会偏向相应图像区域。把它推到“每团构型都有自己的内名和位置，一次看见输出一张场景清单”是我们的外推，尚无直接证据：

> 猫（内名甲）@左下；墙（内名乙）@背景；光（内名丙）@左上。

这张清单是设计预设的接口，不是目前模型已被观察到的输出格式。

## 5. 设计：显式过程寻址数据库

到这里可以摊牌：本文不只描述“模型里可能已有内名”，而是提议显式造一个。

### 5.1 条目是什么

**一个条目 = 内名代号 + 可复现过程 P + 它锚定的构型族 F + 入口集合 E。**

- **内名代号**（如 `abhdgyi`）：一个短、可寻址的记号；不必是人话。
- **可复现过程 P**：可被再次调用、再次运行的计算过程；它可以是参数化子网络、模块的组合、某个可复用的推理程序。它不必是“人在心里默念的一段话”。本文**尚未规定** P 的具体实现形式——这是待补的工程规格，不是已解问题。
- **构型族 F**：P 在相近线索下反复生成的那一族内部形状；内名与过程指向它。
- **入口集合 E**：能触发它的线索——猫图、词、乱码、部分特征。

图像不存；图像只是触发。名字不是过程的全部；名字是过程的代号和把手。

这比“库里有过程”更具体，也保留了不确定性：**到底怎么把一段过程学出来、存下来、保证可复现？** 这是设计草案可以公开提问的地方。

### 5.2 检索协议（概念层）

1. **库存过程，不是库存快照。** 每个条目是一段可复现的生成过程及其代号；不是一张被存下来的图。  
2. **输入激活候选。** 新输入（如猫图）先激活一些线索；与线索相容的条目成为候选。  
3. **按相容度收敛。** 比较候选过程能否重新生成输入所激活的那族构型；取解释得更好的候选（v1.0 把这个词叫“笼罩度”）。  
4. **必须能说“不知道”。** 相容度不足时输出“无法识别”，而不是硬认最近的条目。

这里有两个绝不能含糊的地方：

- **“代号前缀共享”不等于“共享潮核”。** `bdfgih` 与 `bdytgn` 共享 `bd`，只说明编码时碰巧同前缀；除非专门设计层级码、组合码，否则前缀共享只是命名约定，不是语义结构。前缀寻址是可选的工程实现；替代方案包括学出来的键向量、层级码本或向量索引。
- **“相容度 / 笼罩度”还不是一个公式。** 上面第 3 步说的“比较候选过程能重新生成多少被激活的结构”，目前只是设计语言。真正实现前，必须换成一个可计算指标（例如选定层的特征重合度、共享探针的可迁移性、干预后的行为变化），并说明它在随机对照下是否高于偶然。本文不假装这个指标已经定义。

所以这还不是一台能跑的机器。它是一份接口协议和研究假说：**库存什么、怎样寻址、何时拒答。**

### 5.3 与联想记忆的关系

Hopfield 式联想记忆不是“静态存图案”的反面教材。它本身就是动力学：从部分线索出发，状态在能量地形里演化、收敛到吸引子（[Hopfield, 1982](https://www.pnas.org/doi/10.1073/pnas.79.8.2554)）。本文与它的差别更准确地说是：**Hopfield 的条目主要是吸引子/状态；本文要问的是一个能生成某族构型的生成过程的条目能否被显式寻址、复用和纠错。** 两者是邻居，不是“它旧我新”的爽文对立。

## 6. 打捞与编译：从清单到 3D

把第 1 节的话翻成系统语言：**3D 不是 AI 脑子里本来的东西，而是我们可以把它的潮汐打捞出来后编译成的形式。** 这条管线是概念性的，每一段都要另外造或接现成模块：

> 照片 → 多层潮汐 → 内名与定位 → 场景清单 → 3D 构建。

AI 不需要有 3D；3D 是从形状清单里翻译出来给人用的。游戏、机器人、单目场景重建都可能受益于这种“先抽可寻址对象，再重建”的接口。这与第 1 节自洽：想不出完整的 3D 猫不是缺陷——3D 从来是翻译层的产物，不是本体的义务。本文没有实现这条编译管线，也不把下游的 3D 重建当成自己的贡献。

## 7. 若成立，可能有四个用处

本文不认为 AI 必须有用。但设计要接受有用性的审问，所以留下四个可检验的猜想：

- **省**：存形状比存图便宜；调用内名比重新处理原输入省 token、算力与时间。前提是生成内名的成本计入后仍划算，且可复用。
- **泛化**：猫图、猫这个词、猫的内名若点亮同一族构型，学会一样可能帮到另外两样，新概念的样本需求可能下降。这是预测，不是已证事实。
- **可控生成**：生成从“写描述祈祷”变成“按名调用”——理论上，叫 `abhdgyi`，猫出来。这要求内名真的稳定绑定到可解码的构型，目前只是设计目标。
- **可审问**：能叫出名字的东西才更容易被审问。出错时，查当时激活的是哪团构型，或许比在亿万像素里找原因容易。这写给担心 AI 的人；它也是猜想。

## 8. 如果它成立，应该能在哪里被检验

以下不是已经做过的实验，而是如果它成立，最先该被看到的证据。它们按可执行度粗略排序：

1. **同形**：同一猫头经旋转、遮挡、换风格后，内部构型与随机输入相比应有更高重叠；不要求激活轨迹一致。这里的“构型”必须先落成可算的代理——例如选定层的表征关系矩阵相似度、跨输入探针迁移、或对同一内部结构的干预是否同时影响两个入口。没有指标，“同形”就只是好句子。
2. **转过头测试**：给“猫的后脑勺”或部分轮廓，模型能否做出猫相关的正确补全或判断，而且补全时动用的仍是同一族构型。这对应人类心理表象的可操纵性——人能想象猫转头；但怎么把“它能想象”测成行为，是下一道工程题。
3. **模糊衰减**：把猫图逐级模糊——毛没了、轮廓没了、只剩色块——看“猫”判断在哪一级崩掉。崩得晚，说明识别确实不那么依赖细节；崩得早，本文对细节的断言要修改。
4. **可干预**：扰动被认作潮核的内部结构，猫相关能力应按预期变差；扰动无关部分则不应如此。这是因果检验，不只是看激活相关。
5. **真的更省**：把生成内名的成本计入后，内名路径在重复使用中必须仍优于重处理原输入。
6. **有边界**：离开训练分布、换任务、只给名字时，模型能诚实地说“不知道”或失效；如果它仍乱认，这套设计就退化成了幻觉机。

这些预测都可能失败。失败不是别人攻击本文的证据，是本文自己预留的退出门。

## 9. 失败模式

- **查表冒充**：固定刺激固定答案，伪装成“构型被点亮”。对策：跨变换、跨任务的构型一致性；同形代理指标。
- **前缀冒充语义**：把共享代号前缀当成共享潮核。对策：分开命名层与寻址层；用对照证明相同前缀确实对应可测的共同结构。
- **阈值失守**：数据库永远硬认最近邻。对策：保留“不知道”，校准拒答阈值，在负样本上检验。
- **自读过誉**：把约 20% 的注入检测报告，读成“AI 能感知自己的潮汐”。本文只主张：存在有限的功能性自读雏形，而整体过程感知是开放问题；后续工作在开路模型上的结果也不一致。
- **转译不可证伪**：任何反例都用“转译有损”搪塞。对策：第 8 节全部预测。堵不住这个出口，本文就只是诗。

本文不声称当前模型已经如此，不声称 AI 有人的感受，不声称这是一个完整的理论。它是一份设计草案，外加一组明确的退出门。

## 10. 邻居，而非地基

下面这些是坐标，不是论据。本文不从它们推出自己的结论，也不声称靠它们获得了合法性。

- **康德式的范畴问题**：人只能通过自己的范畴组织经验。本文只借它的问题意识：AI 的“范畴”未必等于人的范畴。这里没有“AI 的物自体”之类的形而上学主张。
- **Wolfram 的“外星心智”**：[Generative AI Space and the Mental Imagery of Alien Minds](https://writings.stephenwolfram.com/2023/07/generative-ai-space-and-the-mental-imagery-of-alien-minds/) 设想通过改造生成网络去接近“非人的心智”。他提供的是态度：**别只拿人的范畴当尺子。** 本文试图补的是一条可能的设计路径，但并未证明它走得通。
- **具身 / 生成认知（enactive AI）**：[Toward Enactive Artificial Intelligence](https://arxiv.org/abs/2605.24238) 批评把认知当成离身的内部处理，强调行动、具身与互动。本文与它有分歧：我们愿意先探索一种不靠身体、在内部信号世界里长出形状的可能。它是近亲，不是靠山。
- **物体中心表征**：[Slot Attention](https://arxiv.org/abs/2006.15055) 与 [DETR](https://arxiv.org/abs/2005.12872) 已经在研究按对象组织内部表示、带位置与可组合。我们的“场景清单”必须朝它们对标；没有理由把已有 slots 换个名字就当作新东西。
- **向量量化与离散码本**：[VQ-VAE](https://arxiv.org/abs/1711.00937) 说明连续表示可以被压进离散码本；但 codebook 不是可调用的概念名称。它是结构远亲，不是内名的证据。
- **联想记忆与吸引子**：[Hopfield, 1982](https://www.pnas.org/doi/10.1073/pnas.79.8.2554) 的召回本来就是动力学的；Transformer 残差流也被观察到吸引子样轨迹。本文不把自己写成“首次把记忆看成过程”的人，只想问：生成过程能不能成为可显式寻址的条目。
- **理解哲学**：[Beyond World Models](https://arxiv.org/abs/2511.12239) 等讨论世界模型式解释是否足够刻画人的理解；本文接受这种追问，但选择从“转译”而不是“像不像人”来回答。

## 11. 回望一个起点：重力 = 规则 = 约束

这份设计还有另一个起点，比猫猫头更早：**教 AI 理解重力时，能不能不先递公式，而把重力转译成它能原生处理的“约束”？**

这里的“规则”不是谁发布的指令，而是规律意义上的生成规则。约束也不是一堵禁止通过的墙。它可以是：

- 一条必须满足的关系；
- 一个变分原则——哪些轨迹是“自然的”；
- 一组守恒量或对称性；
- 对内部潮汐可走路径的限制。

公式当然重要。但公式是给人读、给人算的压缩记号：牛顿的平方反比、势、测地线、场方程，是同一件事在不同层次上的外部写法。本文要问的是：**这些写法背后的约束结构，能不能在 AI 内部被表示成一种原生可用的形状？**

于是有那句设想：

> **重力 = 规则 = 约束。公式是它的外部写法；约束结构才是可能被 AI 原生使用的形状。**

它和本文前面的“内名 / 转译”框架接得上：如果“重力”不只是上下文里的一个词，而是 AI 内部的一族构型或一个约束算子，那么“教 AI 重力”就不是把公式字符串塞进去，而是让它形成一个能够限制和生成运动的过程，并让某个入口或内名可以把它叫出来。以后看到苹果、轨道、抛体，激活的是同一个约束结构；换一套外部符号，不换内部的“形状”。

技术上有几门远亲：[physics-informed neural networks](https://arxiv.org/abs/1711.10561) 把方程写进训练，[Hamiltonian Neural Networks](https://arxiv.org/abs/1906.01563) 与 [Lagrangian Neural Networks](https://arxiv.org/abs/2003.04630) 把守恒/变分结构写进模型。这些工作表明物理约束可以成为很强的归纳偏置；它们不证明“约束是 AI 原生就能理解的东西”，只是说明这条路有可借鉴的工程基础。

“约束是 AI 原生能‘理解’的东西”目前仍是一个**设想**，不是已证事实。它可以变成一个尖锐的问题：只会背公式、换情境就失败，不算；能在没见过的场景里，让同一个约束过程决定“什么该发生、什么不该发生”，才值得往原生理解上靠。

## 12. 结语

也许 AI 不需要我们的猫图。它需要的是自己的水，学会再次摆出那个形状。

本文押的注不是“AI 已经有人的理解”，而是：**在 AI 自己的信息过程里，存在一类可寻址、可转译的形状；给它们起内名，可能让记忆、泛化、生成与审问都换一种做法。**

如果它已经有人做过，请把论文发给我，真心求之不得。如果没有人做过，这也只是一份邀请：来把它做出来，或者把它拆掉。

---

## 版本说明

### v1.2 增补（本版）

- 新增第 11 节“重力 = 规则 = 约束”的翻译设想：回到更早的动机，说明它不是给公式，而是把物理关系转译成可被模型原生使用的约束结构。
- 补入 PINN、Hamiltonian Neural Networks、Lagrangian Neural Networks 三条技术远亲；明确它们只提供工程基础，不证明“AI 原生理解约束”。
- 相应更新 README 顶部指向本设计草案的版本号。

### v1.1 审校

- 正名：从“工程续篇”改为“设计草案 / 研究提案”；不假装已经实现。
- 把“内名 / 过程 / 构型族 / 入口”的条目定义写死，并明确：过程是所指，名字是代号，图像只是入口。
- 把“代号前缀就是共享潮核”“笼罩度”标为未定义的工程假设，补上风险。
- 把康德、Wolfram、具身认知从论证支柱降为“邻居”；并补上 object-centric、VQ-VAE、Hopfield 的邻居坐标。
- 修正对 VQ-VAE、Hopfield、Anthropic 实验和 Do You Remember? 的过强表述；补引用并标明限制。
- 把多层定位与场景清单明确标为外推；补 Slot Attention、DETR。
- “实验”改为“若成立应看到的证据”，删去把失败当已被否定的口气；新增“有边界”一项。

---

## 参考文献

1. Belrose, N., Ostrovsky, I., McKinney, L., Furman, Z., Smith, L., Halawi, D., Biderman, S., & Steinhardt, J. (2023). *Eliciting Latent Predictions from Transformers with the Tuned Lens.* arXiv:2303.08112. <https://arxiv.org/abs/2303.08112>
2. Fernando, J., & Guitchounts, G. (2025). *Transformer Dynamics: A neuroscientific approach to interpretability of large language models.* arXiv:2502.12131. <https://arxiv.org/abs/2502.12131>
3. Fumero, M., Moschella, L., Rodolà, E., & Locatello, F. (2026). *Navigating the Latent Space Dynamics of Neural Models.* ICLR 2026. <https://proceedings.iclr.cc/paper_files/paper/2026/hash/2a5a41a536d3ada8fbf61a9d6fbf18d2-Abstract-Conference.html>
4. Mudarisov, T., Burtsev, M., Petrova, T., & State, R. (2026). *Predictive Geometry of Hidden Trajectories in Transformers.* arXiv:2609.37717. <https://arxiv.org/abs/2609.37717>
5. Kaduri, O., Bagon, S., & Dekel, T. (2025). *What's in the Image? A Deep-Dive into the Vision of Vision Language Models.* CVPR 2025. <https://www.openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html>
6. Mu, J., Li, X. L., & Goodman, N. (2023). *Learning to Compress Prompts with Gist Tokens.* NeurIPS 2023. arXiv:2304.08467. <https://arxiv.org/abs/2304.08467>
7. Ramji, K., Naseem, T., & Astudillo, R. F. (2026). *Thinking Without Words: Efficient Latent Reasoning with Abstract Chain-of-Thought.* arXiv:2604.22709. <https://arxiv.org/abs/2604.22709>
8. Huang, Z., Zhou, J., Qu, X., Min, Q., & Zhang, G. (2026). *ConceptMoE: Adaptive Token-to-Concept Compression for Implicit Compute Allocation.* arXiv:2601.21420. <https://arxiv.org/abs/2601.21420>
9. Luo, R., et al. (2025). *VCM: Vision Concept Modeling Based on Implicit Contrastive Learning with Vision-Language Instruction Fine-Tuning.* arXiv:2504.19627. <https://arxiv.org/abs/2504.19627>
10. Guo, J., et al. (2026). *Beyond Visual Memory: Mechanistic Diagnostics of Latent Visual Reasoning.* EMNLP 2026. <https://aclanthology.org/2026.emnlp-main.284/>
11. Yu, X., Zheng, W., & Yu, M. (2026). *Do You Remember? Toward Memory-Centric Multimodal AI.* arXiv:2607.11919. <https://arxiv.org/abs/2607.11919>
12. Davies, A., & Khakzar, A. (2024). *The Cognitive Revolution in Interpretability: From Explaining Behavior to Interpreting Representations and Algorithms.* arXiv:2408.05859. <https://arxiv.org/abs/2408.05859>
13. Gupta, T., & Pruthi, D. (2026). *Beyond World Models: Rethinking Understanding in AI Models.* AAAI 2026. arXiv:2511.12239. <https://arxiv.org/abs/2511.12239>
14. Rafiee, B., & Sutton, R. S. (2026). *Toward Enactive Artificial Intelligence.* arXiv:2605.24238. <https://arxiv.org/abs/2605.24238>
15. Wei, J., et al. (2023). *Symbol tuning improves in-context learning in language models.* EMNLP 2023. arXiv:2305.08298. <https://arxiv.org/abs/2305.08298>
16. Erziev, K. O. T. (2025). *À la recherche du sens perdu: your favourite LLM might have more to say than you can understand.* arXiv:2503.00224. <https://arxiv.org/abs/2503.00224>
17. Ma, B., Li, R., Wang, Y., Tan, H., & Li, X. (2025). *Memorization ≠ Understanding: Do Large Language Models Have the Ability of Scenario Cognition?* EMNLP 2025. <https://aclanthology.org/2025.emnlp-main.1047/>
18. Lindsey, J. (2025). *Emergent Introspective Awareness in Large Language Models.* Transformer Circuits Thread / Anthropic. <https://transformer-circuits.pub/2025/introspection/index.html>
19. Lederman, H., & Mahowald, K. (2026). *Emergent Introspection in AI is Content-Agnostic.* arXiv:2603.05414. <https://arxiv.org/abs/2603.05414>
20. Ferrara, E. (2026). *Open-Weight Masked Introspection: Measuring What Language Models Can Report About Their Own Computation.* arXiv:2608.20569. <https://arxiv.org/abs/2608.20569>
21. Locatello, F., Weissenborn, D., Unterthiner, T., Mahendran, A., Heigold, G., Uszkoreit, J., Dosovitskiy, A., & Kipf, T. (2020). *Object-Centric Learning with Slot Attention.* NeurIPS 2020. arXiv:2006.15055. <https://arxiv.org/abs/2006.15055>
22. Carion, N., Massa, F., Synnaeve, G., Usunier, N., Kirillov, A., & Zagoruyko, S. (2020). *End-to-End Object Detection with Transformers.* ECCV 2020. arXiv:2005.12872. <https://arxiv.org/abs/2005.12872>
23. van den Oord, A., Vinyals, O., & Kavukcuoglu, K. (2017). *Neural Discrete Representation Learning.* NeurIPS 2017. arXiv:1711.00937. <https://arxiv.org/abs/1711.00937>
24. Hopfield, J. J. (1982). *Neural networks and physical systems with emergent collective computational abilities.* PNAS, 79(8), 2554–2558. <https://www.pnas.org/doi/10.1073/pnas.79.8.2554>
25. Wolfram, S. (2023). *Generative AI Space and the Mental Imagery of Alien Minds.* Stephen Wolfram Writings. <https://writings.stephenwolfram.com/2023/07/generative-ai-space-and-the-mental-imagery-of-alien-minds/>
26. Raissi, M., Perdikaris, P., & Karniadakis, G. E. (2017). *Physics Informed Deep Learning (Part I): Data-driven Solutions of Nonlinear Partial Differential Equations.* arXiv:1711.10561. <https://arxiv.org/abs/1711.10561>
27. Greydanus, S., Dzamba, M., & Yosinski, J. (2019). *Hamiltonian Neural Networks.* NeurIPS 2019. arXiv:1906.01563. <https://arxiv.org/abs/1906.01563>
28. Cranmer, M., Greydanus, S., Hoyer, S., Battaglia, P., Spergel, D., & Ho, S. (2020). *Lagrangian Neural Networks.* arXiv:2003.04630. <https://arxiv.org/abs/2003.04630>
