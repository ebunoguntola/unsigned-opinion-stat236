# The Unsigned Opinion

A Harvard STAT 236 project on authorship attribution for unsigned U.S. Supreme Court opinions. The analyses compare the language of per curiam opinions with signed opinions by candidate justices.

## Notebooks

| Analysis | Project notebook |
| --- | --- |
| Set up the corpus in Colab | [00_setup_data.ipynb](00_setup_data.ipynb) |
| Compare the three statistical methods | [Sample_code_all_3_methods.ipynb](Sample_code_all_3_methods.ipynb) |
| Run DELVE on the full opinion sample | [DELVE_all_opinions.ipynb](DELVE_all_opinions.ipynb) |
| Run Higher Criticism on the full opinion sample | [Kipnis_HC_all_opinions.ipynb](Kipnis_HC_all_opinions.ipynb) |
| Run Higher Criticism on 20 cleaned opinions per justice | [Kipnis_HC_clean_20.ipynb](Kipnis_HC_clean_20.ipynb) |
| Generate Higher Criticism material for the website | [Kipnis_HC_for_website.ipynb](Kipnis_HC_for_website.ipynb) |

## Corpus and results

The setup notebook expects `data_slip_v1.zip` in Google Drive. The archive contains cleaned opinion texts, document and paragraph count matrices, training labels, and per curiam targets.

- [Download the v1 corpus](https://github.com/ebunoguntola/unsigned-opinion-stat236/releases/download/corpus-v1/data_slip_v1.zip)
- [Read the corpus guide and data dictionary](CORPUS.md)
- [Browse the Higher Criticism project files](https://drive.google.com/drive/folders/1LrdgdtkCwXk5lSykJ-YA3QMILWYI3WMW)
