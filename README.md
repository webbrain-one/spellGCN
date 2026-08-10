

# spellGCN
A third-party implementation of paper《SpellGCN: Incorporating Phonological and Visual Similarities into Language Models for Chinese Spelling Check》using tensorflow 1.12.0

data: 链接: https://pan.baidu.com/s/1dY7hY8JtT1OxOFBj1ydq_A  密码: mfhr

## Requirements
- tensorflow==1.12.0
- numpy
- tqdm
- six

## Additional Required Files
Before running `spellGCN.py`, ensure the following files are available in the project directory:
- `filter_dict.json`: Filter dictionary for character confusions.
- `spellgcn_adj_norm.npz`: Normalized adjacency matrices for phonological and visual similarity graphs.
- Pre-trained Chinese BERT model: Default path expects `chinese_L-12_H-768_A-12` under `../rest-api/app/models/`.
- Dataset file: Update `data_path` in `spellGCN.py` to point to your downloaded `.npy` data file.
