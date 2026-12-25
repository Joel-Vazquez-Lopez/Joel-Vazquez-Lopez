<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gloss-dark.svg">
  <img alt="Joel Vázquez López, AI linguist working on NLP and machine learning. Example (1): Joel studies how language is learned by Transformers, tagged with parts of speech and semantic roles." src="assets/gloss-light.svg" width="100%">
</picture>

Master's student in Language Technology at Uppsala University, working where linguistics meets NLP and machine learning.
In (1), *language* is the subject of *learned*, but the one doing the learning is *Transformers*.
How models tell the grammatical subject from who actually did what is my research.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/attention-dark.svg">
  <img alt="Real attention weights from BERT-base, layer 3, head 10, shown for each word of: Joel studies how language is learned by Transformers. The verb learned puts 0.93 of its attention on language." src="assets/attention-light.svg" width="100%">
</picture>

Real weights, not a mock-up: in BERT-base (layer 3, head 10), *learned* puts 93% of its attention on *language*, its ARG1.
Weights are renormalised over the words, leaving out `[CLS]` and `[SEP]`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/next-word-dark.svg">
  <img alt="Next-token distribution after 'Joel is currently': researching how Transformers bind roles 0.38, teaching ML on YouTube 0.27, starting a thesis on LLM post-training 0.21, sending RAG models less context, safely 0.14." src="assets/next-word-light.svg" width="100%">
</picture>

- [llm-relational-mechanisms](https://github.com/Joel-Vazquez-Lopez/llm-relational-mechanisms): role binding in Transformers
- [ML for Language Technology](https://github.com/Joel-Vazquez-Lopez/ml-for-language-technology): a free course, on [YouTube](https://www.youtube.com/@joelvazquez-AI)
- Master's thesis on LLM post-training within SE.LLMA, with Linköping University, from 2027
- [Safe Adaptive Context and TACER](https://aclanthology.org/2026.groundlm-1.33/), GroundLM @ EMNLP 2026 · [code](https://github.com/Joel-Vazquez-Lopez/TACER-Adaptive-RAG)

[Website](https://joel-vazquez-lopez.github.io) · [En español](https://joel-vazquez-lopez.github.io/es) ·
[Hugging Face](https://huggingface.co/Jovaz) · [LinkedIn](https://www.linkedin.com/in/joel-vazquez-b1782b354/) ·
joelvazquezlopez03@gmail.com
