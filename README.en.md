# Tides and Inner Names

**English** · [中文](README.md)

## Could AI Remember a Cat Head in Its Own Way?

**A thought experiment · v0.1 · 2026-12-21**

> This is a thought experiment, not a paper, and it reports no experimental results.  
> Rebuttals, counterexamples, and references are welcome. If someone has already done this, please send me a link.

**Design sequel (v1.1, Chinese):** [内名——从形状到转译](DESIGN.md)

**In one sentence:** Perhaps AI does not remember a cat head by storing a picture or an answer. It learns to re-form, inside itself, a fleeting “shape,” and to distil a name of its own for that shape. Understanding is not two results lining up; it is the native process running.

“Awareness” and “understanding” are used here in a functional sense: no subjective feeling is implied, and no claim is made that current models already work this way.

## A few words first

| Term | What it means in this essay |
|---|---|
| **Information tide** | The whole cross-layer process of activation and information transfer triggered by one input. Not a static vector at one layer, but how things change and get passed along. |
| **Configuration / shape** | A distinguishable set of relations that the tide briefly forms. Not the outline of a cat picture; closer to a whirlpool in water: the water is different every time, yet the whirlpool can return. |
| **Inner name** | A short mark or short state that an AI distils inside itself to refer to, or to re-evoke, a configuration. The example below is `ghjbde`. It need not be a word in a human language. |
| **Same form, different flow** | Different information flows briefly forming a configuration of the same kind. The two activation trajectories need not be identical. |
| **Tide core** | The small core subflow of an information tide that is sufficient for a given function. If the full information is A–Z, the tide core might be E–H. |
| **Information awareness** | A functional term here: a configuration of internal information flow can be distinguished, named, and called up. Not feeling, not consciousness. |

The names are arbitrary. What matters is what they point to.

Why “information awareness”? Only to say that the information is not a scatter of numbers here: it has formed a shape that can be recognised and called by a name. Nothing about “feeling” is implied.

## 1. A human's memory of a cat head is not a picture

Close your eyes and picture a cat head. What appears is not a printable image but a blurry impression: pointed ears, a round face, whiskers, a certain “that's a cat” feeling. The next time I see a new cat, with different fur and from a different angle, I still say “it's like that.”

Recognition is not pixel matching. A closer description: many experiences gradually shape a fuzzy prototype; a new input arrives, lines up with it, and feels “alike.”

This essay needs only that everyday fact: **memory is not playback; it is regeneration.**

## 2. Suppose AI also has a tide inside

When a model reads an input, it does not open a drawer labelled “cat.” It lets a great many numbers change, layer by layer. Researchers can already use a “lens” to read the hidden state at each layer as the prediction the model is currently leaning toward: the prediction does not appear suddenly at the last layer; it is rewritten along the way ([Tuned Lens](https://arxiv.org/abs/2303.08112)). Other work treats the Transformer residual stream as a dynamical system across layers, observing curved trajectories and attractor-like dynamics in the lower layers ([Transformer Dynamics](https://arxiv.org/abs/2502.12131)); attractor points formed by training have also been observed in autoencoder latent spaces ([Navigating the Latent Space Dynamics of Neural Models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2a5a41a536d3ada8fbf61a9d6fbf18d2-Abstract-Conference.html), ICLR 2026).

None of these studies proves that a model has concepts. They only make an idea seem less absurd: **there really is a process inside, and that process can have a shape.**

This essay calls the sum of cross-layer changes caused by one input, from beginning to output, an **information tide**. The output is merely what the tide leaves on the shore; the tide itself is the process.

As the tide passes, the interior may briefly settle into a distinguishable relational pattern. This essay calls it a **configuration**. A cat-head configuration is not a visual outline. It is a shape of the internal information flow: which features are pulled together, which relations settle, which downstream computations can be set in motion.

The water is different every time; the whirlpool can return. Two different inputs, two non-identical information flows, need only briefly form a configuration of the same kind. This is **same form, different flow**. What is required is not an exact replay of one activation trajectory.

## 3. The inner name: `ghjbde`

After training on many cat heads, suppose a model slowly distils what those inputs share into a stable internal handle. This essay writes it as `ghjbde`.

It need not be a printable token. It could be a short hidden state, a reserved symbol, a learned address, or some other compact mark. It is perfectly fine if humans cannot read it.

It need not be permanently written into the weights or GPU memory, either. “Remembering” here is closer to “learning to form it again”; it does not necessarily mean “storing a file.”

The examples below mainly concern multimodal models. Whether a pure language model could distil a similar handle from words alone is another question.

This is not “a human sees a cat and sticks a label on it from outside.” It is closer to training wiring two things together:

- when a cat head comes in, some information flow lights up;
- `ghjbde`, as a short mark, can reach the neighbourhood of that flow and bring it back into a similar fleeting configuration.

So a cat head can activate part or all of this inner name; and the inner name can, from another entrance, bring the interior toward the same kind of shape. It is a key, a handle, a seed that starts the whirlpool again, not an archive of a cat picture.

If `ghjbde` is just accidental gibberish with no stable causal relation to an internal configuration, it is nothing. A name has to answer when called.

## 4. The tide core: perhaps you only need E–H out of A–Z

A full information tide may be huge. But to recognise “this is a cat head,” to feel “alike,” and to go on using it, not all of that information may be needed.

An analogy: the full information is A–Z; for the job at hand, the model may find that the few streams E–H are enough. This essay calls the sufficient core subflow the **tide core**.

E–H is only an analogy: not literally four letters, and not a claim that everything else is forever useless. “Enough” is always relative to a purpose:

- to recognise “cat-like,” a small core may suffice;
- to imagine how it looks turned around, draw every hair, or tell breeds apart, far more may be needed.

The point is not “we humans decide which dimensions to keep.” It is whether **the AI can select the sufficient core by itself, in training and in use.** A name is then a compressed handle for that tide core. Storing an inner name is not storing the whole sea.

## 5. The core claim: understanding is a process

One common picture is that understanding means having a correct internal representation that matches the input; or an output that matches a gold answer.

This thought experiment shifts the emphasis slightly:

> **Understanding is not results lining up; it is the AI's own functional process being able to run.**

For a cat head: understanding is not “there is a cat picture inside” or “able to output the word ‘cat’.” It is being able to re-form that configuration when needed and to use it to recognise, compare, complete, imagine, and connect. Understanding lives in the capacity for that process to run.

This is not calling any output “understanding.” If a system only spits out a fixed answer to a fixed stimulus and fails when the angle changes, that is a lookup table or a memorised answer. To count as what this essay calls **functional understanding**, the process must run stably on **unseen inputs, changed situations, and different follow-up tasks**.

A perhaps overly poetic way to put it:

> AI does not draw a cat inside its head. It grows a shape that a cat head can wake.

## 6. What this is not

- It is not a claim that AI stores a cat picture or an exact replayable copy.
- It is not a claim that AI has human feelings, consciousness, or introspection. “Awareness” here only means that an internal flow can be distinguished, named, and called up.
- It is not a claim that current models have been shown to work this way. This is a thought experiment.
- It is not a claim that these parts are new. Many neighbouring studies are listed below; whether the combination is new, and whether anyone has already assembled it, remains to be checked by readers and by me.
- It is not a complete theory. It is more like a map with arrows, waiting to be torn up, revised, and filled in.

## 7. Groundwork, neighbours, and the missing step

This idea did not come from nowhere. Several groups of research are already standing around it:

- **There really are analysable processes inside.** [Tuned Lens](https://arxiv.org/abs/2303.08112) reads predictions layer by layer; [Transformer Dynamics](https://arxiv.org/abs/2502.12131) views the residual stream as a dynamical system; other work studies the local geometry of hidden-state trajectories ([Predictive Geometry of Hidden Trajectories in Transformers](https://arxiv.org/abs/2609.37717)).
- **Short marks can carry and compress information, and can be reused.** [Gist Tokens](https://arxiv.org/abs/2304.08467) compress long prompts into short cached and reusable tokens, reducing compute; [Abstract Chain-of-Thought](https://arxiv.org/abs/2604.22709) lets a model replace long rationales with abstract tokens and reports up to about 11.6× fewer reasoning tokens; [ConceptMoE](https://arxiv.org/abs/2601.21420) merges similar tokens into concept representations before computation; [VCM](https://arxiv.org/abs/2504.19627) uses visual concept modelling to reduce visual compute.
- **A short token can also carry image information.** The CVPR 2025 paper [What's in the Image?](https://www.openaccess.thecvf.com/content/CVPR2025/html/Kaduri_Whats_in_the_Image_A_Deep-Dive_into_the_Vision_of_CVPR_2025_paper.html) finds that the internal representation of a VLM's query tokens can store global image information: the model can generate quite detailed image descriptions without directly accessing the image tokens.
- **“Understanding is not result matching” already has several neighbouring routes.** [The Cognitive Revolution in Interpretability](https://arxiv.org/abs/2408.05859) distinguishes “what representations has the model learned?” from “what algorithms does it execute over them?”; [Beyond World Models](https://arxiv.org/abs/2511.12239) (AAAI 2026) questions whether a world-model account is enough to characterise human understanding; [Toward Enactive Artificial Intelligence](https://arxiv.org/abs/2605.24238) stresses perception as an active process of acting in the world. The last one is more about embodiment and action; the present idea stays closer to an internal functional process and is not the same thing.
- **Arbitrary symbols are not necessarily “gibberish.”** [Symbol tuning](https://arxiv.org/abs/2305.08298) shows that models can learn meaningless labels as task mappings. A curious preprint also observes that some LLMs read strings that look like gibberish to humans as meaningful phrases ([À la recherche du sens perdu](https://arxiv.org/abs/2503.00224)). That last observation may owe much to accidental BPE tokenisation effects; it is not evidence that AI invented a private language by itself, only a side note.

**Counter-evidence matters too.** [Beyond Visual Memory](https://aclanthology.org/2026.emnlp-main.284/) (EMNLP 2026) dissects latent visual tokens and finds that their gains need not come from “really remembering the image.” [Do You Remember?](https://arxiv.org/abs/2607.11919) reports that, in the setting it tests, very little visual detail can be recovered from a multimodal model's hidden states after seeing an image; remembering requires extra memory architecture. [Memorization ≠ Understanding](https://aclanthology.org/2025.emnlp-main.1047/) also reminds us that a correct answer is not necessarily scenario-level understanding.

These findings come from different models and different tasks; they cannot simply be pasted together into a complete story of one machine. They only show that **every link in this chain already has researchers working on it.**

I have not found a single paper that ties the following together:

1. a model that distils a short internal mark of its own and treats it as the “inner name” of a visual concept;
2. an inner name that can functionally bring back a fleeting configuration of the same kind, not an exact replay;
3. stability across viewpoint, occlusion, or style within some range;
4. using this inner name or tide core to be cheaper or more robust than reprocessing the original input.

If someone has already done this, please tell me. If no one has, this document is only a question, not a priority claim.

## 8. If it is true, where should it be testable?

A thought experiment need not have experiments, but it should leave handles for “what if I am wrong?” If this picture is right, the following phenomena could in principle be observed:

- **Same form:** for the same cat head under rotation, occlusion, or style change, the internal configuration overlap is higher than for random inputs; exact activation equality is not required.
- **Callable:** given only the inner name or a partial cue, the model can fill in the whole and make apt cat-related judgements, rather than merely emit gibberish.
- **Intervenable:** perturbing the internal structure identified as the tide core should degrade cat-related abilities as predicted; perturbing irrelevant parts should not.
- **Actually cheaper:** counting the cost of producing the inner name, once it can be reused, the name route should use fewer tokens, FLOPs, or time than reprocessing the image each time, or be less sensitive to changes of viewpoint.
- **Can fail:** if, outside the training distribution, on a new task, or with the name alone, it can bring nothing back, then it was surface association, not understanding in this sense.

All of these predictions could fail. If they do, the picture should change.

## 9. Questions I have not settled

- By what criterion do we count something as “a configuration of the same kind”? Which relations must stay fixed, and which may vary? Without such a criterion, “shape” is just a nice phrase.
- Must an inner name be learned during training? Could it be stipulated only temporarily in context? How different is a stipulated name from a native inner name?
- Is there one tide core per concept, or one per task family? When the task changes, does E–H become another slice?
- Is functional understanding enough? Or, as enactive AI would say, must a system be able to act and engage with an environment before it deserves the word?
- When a name answers, is the concept itself activated, or has the model merely learned association and completion? How can we tell these apart?

## 10. Closing

Perhaps a cat head was never a thing that got stored. It is the water inside AI, learning to take on a certain shape again.

Perhaps understanding was never “I have a result, you have a result, and at last they match.” It is: **information that passes through me can re-form inside me, keep flowing, and be used to do things.**

If you want to object by now, good. Open an Issue, or translate these words into the language of your own lab.

---

## References and further reading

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
