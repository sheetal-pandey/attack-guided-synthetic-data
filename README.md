# Attack-guided conditional sampling for synthetic tabular data

RP541 dissertation project. This study evaluates whether attack-guided sampling
can preserve predictive utility for rare groups while reducing membership-inference
risk in synthetic UCI Adult data generated with CTGAN.

## Getting started

Open notebooks/Adult_AGCS_Starter_Part1.ipynb in Jupyter or VS Code.
It covers data cleaning, data splits and the real-data classifier baseline.

Dataset: https://archive.ics.uci.edu/dataset/2/adult

## Main comparison

C1 uses quota-only sampling. C4 uses quotas with attack-guided candidate selection.
In the five-run Adult experiment, C4 lowered overall F1, produced mixed rare-group
results and showed no clear privacy improvement in the tested audits.
