# CompoundIQ | Academic Drug-Interaction Modeling

Team capstone by Oyinade, Nicole, Oluchi, and Sha’Rise. The project explored biomedical text, molecular representations, and drug interaction prediction. The repository includes component experiments in BioBERT, molecular generation, feature engineering, and pairwise and triplet prediction.

## My contribution

I worked on the [PyTorch drug-triplet classifier](notebooks/gnn/task6_threeway_gnn.ipynb). It prepares 32 engineered inputs and uses shared drug encoders and a triplet-feature encoder. The model computes a self-attention representation that is unused by the prediction layer.

The saved 15-epoch run used 4,500 training, 4,500 validation, and 21,000 test triplets from DrugBank-derived tables. It reported test **ROC-AUC 0.9999**, **F1 0.9903**, and **accuracy 0.9904**. These are academic split results. Cross-split drug overlap, unseen-drug performance, and clinical validity remain unverified.

The notebook uses Python, PyTorch, pandas, NumPy, Parquet and scikit-learn. To reproduce the full run in Colab, install the packages in the setup cell, ensure Parquet support, and use authorized copies of the three data splits at your own paths. See [data availability](data/README.md) and [citations](CITATIONS.md) for source details, including DrugBank, ChEMBL, SIDER, and STITCH.
