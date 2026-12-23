# Vietnamese image captioning with Transformers

Compares four Transformer captioning models on UIT-ViIC, a Vietnamese dataset of sports images. Image features come from bottom-up region detectors. Course project for DS310.

## Results

From Table 1 of [the report](Report.pdf), on the UIT-ViIC test set:

| Model | BLEU-1 | BLEU-4 | METEOR | ROUGE | CIDEr |
| --- | ---: | ---: | ---: | ---: | ---: |
| Baseline | 0.710 | 0.394 | – | 0.626 | 1.005 |
| RSTNet | 0.743 | 0.477 | 0.357 | 0.635 | 1.387 |
| Object Relation Transformer | 0.759 | 0.475 | 0.378 | 0.639 | 1.480 |
| Object-AoA | **0.765** | **0.495** | **0.381** | **0.657** | 1.488 |
| Meshed-Memory (M²) | 0.752 | 0.476 | 0.375 | 0.650 | **1.512** |

Object-AoA leads on every metric except CIDEr, where M² is best. In the examples we read, M² also gave the more descriptive captions.

## Files

- `extract feature/`: region-feature extraction notebooks
- `models/`: training scripts for each model
- `test_offline.py`, `test_online.py`: evaluation
- `README_.md`: original instructions from RSTNet

## Data

Request UIT-ViIC from the [UIT NLP group](http://nlp.uit.edu.vn/).

## Credit

The training code builds on [RSTNet](https://openaccess.thecvf.com/content/CVPR2021/papers/Zhang_RSTNet_Captioning_With_Adaptive_Attention_on_Visual_and_Non-Visual_Words_CVPR_2021_paper.pdf) (Zhang et al., CVPR 2021) under its BSD 3-Clause [license](LICENSE).

**Report authors:** Khang Pham Minh, Khanh Truong Phuoc Bao, Kiet Nguyen Van. University of Information Technology, VNU-HCM.
