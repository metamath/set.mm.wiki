Metamath is all about verifying proofs.  Improved automation to help create those proofs is always welcome.

Existing Metamath tools already include some simple automation.  For more information, see [Metamath proof assistants](https://github.com/metamath/set.mm/wiki/Metamath-Proof-Assistants).

This page points to information to help people implement improved automation for Metamath proofs, particularly using artificial intelligence (AI) and especially its subfield machine learning (ML).

The most relevant item today is Holophrasm, which can automatically generate Metamath proofs. See the paper ["Holophrasm: a neural Automated Theorem Prover for higher-order logic" by Daniel Whalen](https://arxiv.org/abs/1608.02644) and the related [Github repo for Holophrasm](https://github.com/dwhalen/holophrasm).

Other potential items include:

* ["Deep Learning for Symbolic Mathematics" (openreview.net)](https://openreview.net/pdf?id=S1eZYeHFDS).  This uses a simple seq2seq model to do simple symbolic mathematics. [There is a related HN discussion about this](https://news.ycombinator.com/item?id=21084748) - many note that it sounds too good to be true.
