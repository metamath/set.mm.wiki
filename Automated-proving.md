Metamath is all about verifying proofs.  Improved automation to help create those proofs is always welcome.

Existing Metamath tools already include some simple automation.  For example, mmj2 will automatically fill in some proof steps if you prefix a step with "!". For more information, see [Metamath proof assistants](https://github.com/metamath/set.mm/wiki/Metamath-Proof-Assistants).

This page points to information to help people implement improved automation for Metamath proofs, particularly using artificial intelligence (AI) and especially its subfield machine learning (ML).

The most relevant items today for automated proving with Metamath are:

* Holophrasm, which can automatically generate Metamath proofs. See the paper ["Holophrasm: a neural Automated Theorem Prover for higher-order logic" by Daniel Whalen](https://arxiv.org/abs/1608.02644) and the related [Github repo for Holophrasm](https://github.com/dwhalen/holophrasm).
* ["Learning to Prove Theorems by Learning to Generate Theorems" by Mingzhe Wang, Jia Deng](https://arxiv.org/abs/2002.07019)
* [billh04's AI Generative Pretrained Transformer model for Metamath](https://github.com/billh0420/ClaimGPT250203.git). It is based on YouTube videos by Andrej Karpathy [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) and [Building makemore Part 2: MLP](https://www.youtube.com/watch?v=TCH_1BHY58I). See also [Andrej Karpathy's "Neural Networks: Zero to Hero"](https://karpathy.ai/zero-to-hero.html) and its [repo](https://github.com/karpathy/ng-video-lecture). This work from billh04 was announced on the Metamath mailing list on 2025-02-06.
* OpenAI has created a number of Metamath proofs (the first ones were revealed in March 2020). See set.mm and search for "OpenAI". Their papers and models are not yet public; we eagerly await them!
* [This Metamath mailing list discussion about using machine learning to create proofs](https://groups.google.com/g/metamath/c/mo6_vWj2oFI/m/2j-6OnlJBQAJ)

There is a very large literature about automated proofs in general. For example:

* ["Deep Learning for Symbolic Mathematics" (openreview.net)](https://openreview.net/pdf?id=S1eZYeHFDS).  This uses a simple seq2seq model to do simple symbolic mathematics. [There is a related HN discussion about this](https://news.ycombinator.com/item?id=21084748) - many note that it sounds too good to be true.

There's a large set of information about using AI/ML systems, and it's being added to constantly. Here are some links:

* [AI Canon](https://a16z.com/2023/05/25/ai-canon/) - some basic background information
* [How To Finetune GPT Like Large Language Models on a Custom Dataset](https://lightning.ai/pages/blog/how-to-finetune-gpt-like-large-language-models-on-a-custom-dataset/)
* [Open-Source vs. OpenAI. 8 Best Open-Source Alternatives to GPT](https://neoteric.eu/blog/open-source-vs-openai-8-best-open-source-alternatives-to-gpt/) - warning, it confuses "open source" with "available"
* [512MB Large language models](https://github.com/jncraton/languagemodels)
* https://github.com/bentoml/OpenLLM
* [Fine-Tuning Llama-2: A Comprehensive Case Study for Tailoring Models to Unique Applications](https://www.anyscale.com/blog/fine-tuning-llama-2-a-comprehensive-case-study-for-tailoring-models-to-unique-applications)
* [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) by (Andrej Karpathy](https://www.youtube.com/@AndrejKarpathy)

