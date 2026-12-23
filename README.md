# 潮汐与内名

**中文** · [English](README.en.md)

## AI 会不会用自己的方式，记住一个猫猫头？

**一份思想实验 · v0.1 · 2026-12-21**

> 这是思想实验，不是论文，不报告实验结果。  
> 欢迎反驳、补充反例或文献；如果这套想法已经有人做过，请把链接发来。

**设计续篇（v1.2 增补版）：** [内名——从形状到转译](DESIGN.md)

**一句话：** 也许 AI 记住猫猫头，不是存下一张图或一个答案，而是学会在内部重新形成一种短暂的“形状”，并给它磨出一个自己的名字。理解不是两个结果对上了，而是这套原生过程跑起来了。

本文里的“觉知”“理解”都是功能性说法：不涉及主观感受，也不声称当前模型已经如此。

## 先约定几个词

| 词 | 在本文里的意思 |
|---|---|
| **信息潮汐** | 一次输入在模型内部引起的跨层激活与信息传递的总过程。不是某一层的静态向量，而是“怎么变、怎么传下去”。 |
| **构型 / 形状** | 这场潮汐在某一刻短暂形成的一组可区分关系。不是猫图的轮廓，更像水里的漩涡：每次的水不同，漩涡可以再次出现。 |
| **内名** | AI 在自身内部磨出的一个短记号或短状态，用来指代、重新唤起某个构型。下文以 `ghjbde` 为例。它不必是人类语言里的词。 |
| **同形异流** | 不同的信息流，短暂形成同一类构型；不要求两条激活轨迹一模一样。 |
| **潮核** | 一场信息潮汐中，足以完成某项功能的一小段核心子流。如果完整信息是 A–Z，潮核可能就是 E–H。 |
| **信息觉知** | 本文的功能性用法：内部信息流的构型可以被区分、命名、调用。不是感觉，不是意识。 |

名称是随手起的。重要的是它们指的东西。

为什么把这件事叫“信息觉知”？只是借“觉知”说：信息在这里不是散落的数值，而是形成了一个能被认出、被叫出名字的形状。它不包含任何“感到”的意思。

## 1. 人记住的猫猫头，不是一张画

闭上眼睛想一个猫猫头，脑海里出现的不是一张可打印的图片，而是一个模糊印象：尖耳朵、圆脸、胡须，某种“就是猫”的感觉。下次看到一只新猫，毛色不同、角度不同，我还是会说“像”。

人的再认不是像素比对。更接近的说法是：很多次经验磨出了一个模糊的原型；新输入进来，和这个原型对上了，就觉得“像”。

本文只需要这个日常事实：**记忆不是回放，而是重新生成。**

## 2. 假设：AI 的内部也有一场潮汐

模型读入一个输入时，不是在某只抽屉里翻到“猫”的标签。它会让大量数值一层一层地变化。已经有人用“透镜”把各层的隐藏状态读成当下的预测：预测不是在最后一层突然出现的，而是在层间一路被改写（[Tuned Lens](https://arxiv.org/abs/2303.08112)）。也有研究直接把 Transformer 的 residual stream 当作跨层的动力系统，观察到弯曲的轨迹，以及低层里类似吸引子的动态（[Transformer Dynamics](https://arxiv.org/abs/2502.12131)）；在自编码器的隐空间里，也观察到训练形成的吸引点（[Navigating the Latent Space Dynamics of Neural Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2a5a41a536d3ada8fbf61a9d6fbf18d2-Abstract-Conference.html)，ICLR 2026）。

这些研究并不是在证明“模型有概念”。它们只是让一个想法显得不那么离谱：**内部确实有过程，而且这个过程可以有形状。**

本文把一次输入从开始到输出引起的跨层变化总和，叫做一次**信息潮汐**。结果只是潮水退后留在岸上的东西；潮汐本身是过程。

潮汐经过时，内部可能短暂稳定成一个可区分的关系图案。本文叫它一个**构型**。猫猫头的构型不是视觉轮廓，而是内部信息流的一种形状：哪些特征一起被牵动，哪些关系稳定下来，能把哪些后续计算带出来。

水每次都换，漩涡可以再来。两种不同的输入、两条不完全相同的信息流，只要短暂形成同一类构型，就叫**同形异流**。这里要求的不是同一条激活轨迹的精准回放。

## 3. 内名：`ghjbde`

在训练里见过很多猫猫头之后，可以设想：模型慢慢把这类输入的共性磨成了一个稳定的内部把手。本文把它记作 `ghjbde`。

它不一定是一个能打印出来的 token。它可以是一小段隐藏状态、一个保留符号、一个被学出来的地址，或者别的什么短记号。人类看不懂完全没关系。

它也不必被永久写进权重或显存。所谓“记住”，在这里更接近“学会再次形成”，不一定是“存了一份文件”。

下文主要拿多模态模型作例子。纯语言模型能不能只从文字里磨出类似的把手，是另一个问题。

这不是“人看完猫，再从外面贴一个标签”。更像训练把两件事接在了一起：

- 猫猫头进来时，某条信息流被点亮；
- `ghjbde` 作为一个短记号，能通到这团流动附近，把它再次带入相似的短暂构型。

所以猫猫头可以激活这个内名的一部分或全部；这个内名也可以从另一个入口，把内部带向同一种形状。它像一把钥匙、一个把手、一个重新起涡的种子，而不是一份猫图的存档。

如果 `ghjbde` 只是偶然的乱码，和内部构型没有稳定的因果关系，那它什么也不是。名字必须是“叫得应”的。

## 4. 潮核：A–Z 里也许只需要记 E–H

一场完整的信息潮汐也许很庞大。但为了“认出这是猫猫头”“觉得像”“能接着用它做点什么”，未必需要全部信息。

打个比方：完整信息是 A–Z，模型可能发现，对它要做的事来说，E–H 这几股流就够了。本文把这段够用的核心子流叫做**潮核**。

E–H 只是比方，不是真的四个字母，也不是说其他信息永远没用。“够用”总是相对于目的：

- 只要认出“像猫”，也许一小段核心就够；
- 要想象它转过去的样子、画出每根毛、分辨品种，可能就需要多得多的信息。

关键不在“我们人类替它决定留哪几维”，而在：**AI 能不能自己在训练和使用中挑出那个够用的核心。** 名字则是这个潮核的压缩把手。存一个内名，不是存下整片海。

## 5. 核心命题：理解是过程

一种常见的想法是：理解就是内部有一个正确的表征，能和输入对上；或者输出和某个标准答案对上了。

这份思想实验把重心挪开了一点：

> **理解不是结果和结果对上了，而是 AI 自己的功能过程能跑通。**

具体到猫猫头：理解不是“内部有一张猫图”或“能输出猫这个字”，而是模型能在需要的时候重新形成那种构型，并用它来认、比、补全、想象、联系别的东西。理解发生在它“能这么跑”的那个功能里。

这个说法不是把任何输出都叫理解。如果只是对一个固定刺激吐出固定答案，换个角度就不会了，那只是查表或背答案。本文愿意叫“功能理解”的，至少要能在**没见过的输入、变化过的情境、不同的后续任务**上稳定地跑起来。

一个也许太诗的说法：

> AI 没有在脑子里画一只猫。它养出了一种被猫猫头叫得醒的形状。

## 6. 它不是什么

- 不是说 AI 存了一张猫图，或存了一个能原样回放的副本。
- 不是说 AI 有人的感觉、意识或内省。这里的“觉知”只指信息流可被区分、命名、调用。
- 不是说当前模型已经被证明会这样做。这是一个思想实验。
- 不是说这些零件都是新的：下面列了很多相邻研究。新不新、有没有人已经拼过，需要读者一起查。
- 不是一个完整的理论。它更像一张画了箭头的地图，等着被撕、被改、被补。

## 7. 地基、邻居，和还没找到的那一步

这个想法不是凭空冒出来的。它周围已经站着几群研究：

- **内部确实有可分析的过程。** [Tuned Lens](https://arxiv.org/abs/2303.08112) 逐层读出预测；[Transformer Dynamics](https://arxiv.org/abs/2502.12131) 用动力系统看残差流；还有研究专门讨论隐状态轨迹的局部几何（[Predictive Geometry of Hidden Trajectories in Transformers](https://arxiv.org/abs/2609.37717)）。
- **短记号可以携带、压缩、复用信息。** [Gist Tokens](https://arxiv.org/abs/2304.08467) 把长 prompt 压成可缓存复用的短 token，降低计算；[Abstract Chain-of-Thought](https://arxiv.org/abs/2604.22709) 让模型用抽象 token 代替长篇推理，报告了最高约 11.6 倍的推理 token 缩减；[ConceptMoE](https://arxiv.org/abs/2601.21420) 把相近 token 合成概念表示再计算；[VCM](https://arxiv.org/abs/2504.19627) 用视觉概念建模降低视觉计算。
- **一个短 token 也可能带着图像的信息。** CVPR 2025 的 [What's in the Image?](https://www.openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html) 发现，VLM 的 query token 内部可以存下全局图像信息，甚至不直接访问 image tokens，也能生成相当详细的图像描述。
- **“理解不等于结果匹配”已有多条邻近路线。** [The Cognitive Revolution in Interpretability](https://arxiv.org/abs/2408.05859) 区分“模型学了什么表征”与“它在表征上执行了什么算法”；[Beyond World Models](https://arxiv.org/abs/2511.12239)（AAAI 2026）质疑世界模型式解释是否足以刻画人类理解；[Toward Enactive Artificial Intelligence](https://arxiv.org/abs/2605.24238) 则强调感知是主动的、行动中的过程。最后一条更重具身和行动，本文的设想更偏内部功能过程，并不完全等同。
- **任意符号也未必是“乱码”。** [Symbol tuning](https://arxiv.org/abs/2305.08298) 说明模型能把无意义标签学成任务映射；还有一篇奇特的预印本观察到，有些 LLM 会把人类看来像乱码的符号串认成有含义的话（[À la recherche du sens perdu](https://arxiv.org/abs/2503.00224)）。后者很可能与分词造成的偶然关联有关，不能当作“AI 自己发明私人语言”的证据，只能算一个旁注。

**反面提醒也很重要。** [Beyond Visual Memory](https://aclanthology.org/2026.emnlp-main.284/)（EMNLP 2026）拆解了一些 latent visual token，发现收益未必来自“真的记住了图片”；[Do You Remember?](https://arxiv.org/abs/2607.11919) 则报告，在它测试的设定里，多模态模型看完图之后，隐状态里能恢复出的视觉细节非常少，要记住还得额外设计记忆结构。[Memorization ≠ Understanding](https://aclanthology.org/2025.emnlp-main.1047/) 也提醒，答对题不等于有场景层面的理解。

这些证据来自不同模型、不同任务，不能直接拼成同一台机器的完整故事。它们只是说明：**这条链条的每一段都有人在研究。**

我目前没有找到一篇直接把下面几件事拧在一起的工作：

1. 模型自己磨出一个短内部记号，当作某个视觉概念的“内名”；
2. 这个内名在功能上能重新带入同一类短暂构型，而不是精准回放；
3. 它在一定范围内跨过视角、遮挡或风格变化；
4. 使用这个内名/潮核，比重新处理原输入更省或更稳。

如果这已经有人做过，请一定告诉我。如果没有人做过，这份文档也只是一个提问，不是一份优先权声明。

## 8. 如果它成立，应该能在哪里被检验

思想实验不必有实验，但最好敢留下“如果错了会怎样”的把手。假如这个图景是对的，下面这些现象应该有机会被观察到：

- **同形**：同一个猫猫头经过旋转、遮挡、换风格之后，内部会有比随机输入更高的构型重叠；不要求激活一模一样。
- **可叫醒**：只给内名或部分线索，模型能补出全貌、做出和猫相关的恰当判断，而不只是多写几个乱码。
- **可干预**：扰动那段被认作“潮核”的内部结构，猫相关的能力会按预期变差；扰动无关部分则不应如此。
- **真的更省**：把生成内名的成本算进去以后，内名路径在重复使用时，比每次重处理图片更省 token、FLOPs 或时间，或者更不易受视角变化影响。
- **会失效**：如果离开训练分布、换任务、只给名字时什么也带不出来，那说明它只是表面关联，不是本文意义上的理解。

这些预测都可能失败。失败了，这个图景就该改。

## 9. 我还没想清楚的问题

- “同一类构型”到底按什么算？哪些关系必须不变，哪些可以变？没有这个标准，“形状”就只是一句好听话。
- 内名必须是训练中被磨出来的吗？能不能只在上下文里临时约定？约定出来的名字和“原生”的内名，差多少？
- 潮核是每个概念一个，还是一类任务一个？换个任务，E–H 会不会变成另一段？
- 功能理解够不够？还是像 enactive AI 说的那样，要能行动、和环境打交道，才配叫理解？
- 一个名字叫得应，到底是概念本身被激活了，还是只是学会了联想和补全？这两者怎么分？

## 10. 结语

也许猫猫头从来不是一个被存下来的东西。它是 AI 内部的水，学会再次摆出的一个形状。

也许理解也不是“我这里有个结果，你那里有个结果，我们终于对上了”。而是：**经过我的信息，在我里面能够重新形成、继续流动、拿来做事。**

如果你读到这里想反驳——太好了。欢迎开 Issue，或者把这些词翻译成你自己的实验室语言。

---

## 参考文献与延伸阅读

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
