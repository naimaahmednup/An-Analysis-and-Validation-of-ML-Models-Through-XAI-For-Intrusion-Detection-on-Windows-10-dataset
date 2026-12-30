# Explainable Machine Learning for Intrusion Detection on Windows 10

Code from our B.Sc. thesis at BRAC University (January 2023), later published as a book chapter (Taylor & Francis, 2025). We compared four machine learning models for detecting attacks on a Windows 10 computer, and used LIME to see which readings each model relied on.

**Team:** Masroor Rahman, Reshad Karim Navid, Md. Muballigh Hossain Bhuyain, Farnaz Fawad Hasan, Naima Ahmed Nup

**Supervisor:** Dr. Muhammad Iqbal Hossain

**My part (Naima):** the evaluation. I wrote and ran the code for the scores, confusion matrices, ROC curves and learning curves, and wrote the thesis results chapter, except the LIME part.

## Data

We used the Windows 10 data from the [ToN-IoT datasets](https://research.unsw.edu.au/projects/toniot-datasets) (UNSW Canberra). It has 35,975 rows of memory, disk, processor, process and network readings, and each row is marked normal or attack. After cleaning and feature selection, the models used 14,456 rows and 14 features.

## Results in the notebook

Tested on one shuffled fold of 963 rows (549 attacks):

| Model | Accuracy | F1-score |
|---|---|---|
| Random Forest | 96.16% | 96.68% |
| K-Nearest Neighbors | 95.33% | 95.96% |
| Decision Tree | 94.91% | 95.54% |
| Logistic Regression | 85.15% | 87.11% |

These are the numbers saved in `Final.ipynb`. The thesis and the book chapter also report other runs, so some numbers there are different, mostly for KNN.

## Accuracy does not show missed attacks

A missed attack is more dangerous than a false alarm, so we counted the two separately. In the thesis (Fig. 5.01), Decision Tree missed 21 of the 549 attacks and Random Forest missed 10, although their accuracy was close (95.4% and 96.2%). The saved notebook shows the same pattern, with 28 and 6. The counts change a little from run to run because the models have no fixed random seed.

## What this test does not show

The rows were shuffled before the split, so the test rows come from the same days as the training rows. These scores do not show how the models would do on later days or on new types of attack.

## Files

- `Final.ipynb`: cleaning, feature selection, the four models, their scores and LIME
- `windows10_dataset.csv`: the Windows 10 data

The notebook was written for Google Colab. To run it, change the file path in the second cell. It needs pandas, scikit-learn, matplotlib, seaborn and interpret (for LIME).

## Publication

Rahman, M., Navid, R. K., Bhuyain, M. M. H., Hasan, F. F., & Nup, N. A. (2025). Exploring the intersection of machine learning and explainable artificial intelligence: An analysis and validation of ML models through XAI for intrusion detection. In *Intelligent Networks and Systems: Advanced Technologies and Applications* (pp. 222-242). Chapman & Hall/CRC. https://doi.org/10.1201/9781032659770-17

Full thesis: http://hdl.handle.net/10361/19351
