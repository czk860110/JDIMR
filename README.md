JDIMR: Cross-Architecture Joint Matching and Alignment Distillation for Efficient Image-Text Retrieval
Official PyTorch implementation of:

JDIMR: Cross-Architecture Joint Matching and Alignment Distillation for Efficient Image-Text Retrieval

Overview
JDIMR is a distillation framework designed for efficient dual-stream image-text retrieval.

Unlike conventional knowledge distillation methods that transfer only similarity distributions or feature representations, JDIMR transfers complementary knowledge from a fusion-based teacher to a dual-stream retriever through two distillation objectives:

Matching-Level Distillation
Alignment-Level Distillation
The proposed framework transfers:

global matching knowledge through Image-Text Matching (ITM) supervision;
fine-grained cross-modal alignment knowledge through cross-attention-guided alignment distillation.
The dual-stream retrieval architecture is fully preserved during inference and introduces no additional cross-attention computation.

Framework
Teacher:

Image-Grounded Text Encoder
Cross-Attention Fusion Encoder
ITM Matching Head
Student:

Dual-Stream Retrieval Encoder
Image Encoder
Text Encoder
Training Objective:

L_total = L_ITC + λ_m L_match + λ_a L_align

where

λ_m = 0.4

λ_a = 1.5

Environment
Hardware
Experiments were conducted using:

NVIDIA RTX 4090 / A6000 (or equivalent)
CUDA 11.8+
Software
Python 3.10
PyTorch 2.0+
torchvision
transformers
timm
numpy
scipy
pyyaml
tqdm
Installation
Clone the repository:

git clone https://github.com/czk860110/JDIMR.git

cd JDIMR
Install dependencies:

pip install -r requirements.txt
Datasets
Experiments are conducted on:

Flickr30K
Download:

https://shannon.cs.illinois.edu/DenotationGraph/

MSCOCO
Download:

https://cocodataset.org

The Karpathy splits are used for both datasets.

Expected directory structure:

data/
├── coco/
│   ├── train2014/
│   ├── val2014/
│   └── annotations/
│
└── flickr30k/
    └── flickr30k-images/
Training
Flickr30K
python train_retrieval.py \
    --config configs/retrieval_flickr.yaml
MSCOCO
python train_retrieval.py \
    --config configs/retrieval_coco.yaml
Hyperparameters
Default parameters used in the paper:

Parameter	Value
Matching KD Weight (λ_m)	0.4
Alignment KD Weight (λ_a)	1.5
Batch Size	32
Epochs	6
Initial LR	1e-5
Image Resolution	384
Statistical Reliability Analysis
To evaluate statistical stability, each experiment was repeated using five random seeds:

42
123
3407
2024
8888
For each run:

Training was performed independently.
The checkpoint with the best validation retrieval performance was selected.
Retrieval metrics were evaluated on the test split.
Reported results correspond to Mean ± Std across seeds.
Main Results
Flickr30K
Method	Text Retrieval R@1	Image Retrieval R@1
BLIP Dual-Stream	93.09	82.14
FtdBLIP	93.96	82.51
JDIMR	95.22	83.32
MSCOCO
Method	Text Retrieval R@1	Image Retrieval R@1
BLIP Dual-Stream	73.74	57.15
FtdBLIP	74.72	57.16
JDIMR	77.24	58.66
Repository Structure
JDIMR
│
├── configs/
│   ├── retrieval_flickr.yaml
│   └── retrieval_coco.yaml
│
├── models/
│   ├── blip.py
│   ├── med.py
│   └── blip_retrieval.py
│
├── train_retrieval.py
│
├── requirements.txt
│
└── README.md
Reproducibility
The repository includes:

training code
model implementation
configuration files
evaluation scripts
hyperparameter settings
The reported coefficients:

λ_m = 0.4
λ_a = 1.5
correspond exactly to the values reported in the paper.

Acknowledgements
This implementation is built upon the BLIP framework:

https://github.com/salesforce/BLIP

We thank the BLIP authors for making their code publicly available.

Citation
@article{chen2026jdimr,
  title={JDIMR: Cross-Architecture Joint Matching and Alignment Distillation for Efficient Image-Text Retrieval},
  author={Chen, Zhikai and Weng, Siqi},
  journal={Under Review},
  year={2026}
}
Contact
Zhikai Chen

For questions regarding this repository, please open an issue in GitHub.
