<div align="center">

<img src="tides-logo.svg" width="400" alt="TIDES">
<h3>Textual-Temporal Interest Drift Estimation for Sequential Recommendation</h3>

Wenbo Fu · Zhenye Yang · Yi Jiang · Fan Zhang · Jing Fan · Jinpeng Chen<sup>*</sup>

Beijing University of Posts and Telecommunications<br>
<sup>*</sup>Corresponding author

[![AAAI 2027](https://img.shields.io/badge/AAAI-2027-blue)](#citation)

[Framework](#framework) · [Code Release](#code-release) · [Environment](#environment) · [Citation](#citation) · [Acknowledgments](#acknowledgments) · [Contact](#contact)

</div>

## News

- TIDES has been accepted to AAAI 2027.

## Framework

A user's recent interactions can reflect a shift in intent even when the items stay within the same category. TIDES compares short- and long-term interests derived from item text to estimate how prominently they diverge within a user's interaction history. The resulting continuous score controls how much high-frequency variation the sequence encoder retains and how the model adapts and combines its recommendation views.

## Code Release

The first release will provide the SASRec implementation and configurations for Amazon Sports, Amazon Toys, Amazon Clothing, and Yelp.

## Environment

Tested environment for the SASRec implementation:

- OS: Ubuntu 22.04.1 LTS
- GPU: NVIDIA GeForce RTX 4090 (48 GB VRAM on the test instance)
- Python: 3.10.8
- PyTorch: 2.1.2 with CUDA 11.8 (`2.1.2+cu118`)


## Citation

```bibtex
@inproceedings{fu2027tides,
  title     = {TIDES: Textual-Temporal Interest Drift Estimation for Sequential Recommendation},
  author    = {Fu, Wenbo and Yang, Zhenye and Jiang, Yi and Zhang, Fan and Fan, Jing and Chen, Jinpeng},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```

## Acknowledgments

We thank Xiaolin Lin, Weike Pan, and Zhong Ming for open-sourcing [IDURL](https://github.com/xiaolLIN/IDURL), which provided the codebase for the TIDES implementation.

We also thank the [RecBole](https://github.com/RUCAIBox/RecBole) contributors for the framework used for data processing, training, and evaluation.

## Contact

Wenbo Fu · [clearmylove@bupt.edu.cn](mailto:clearmylove@bupt.edu.cn)
