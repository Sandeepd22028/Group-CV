In this repo, you can find all the data files and code used in this work. For Kapranova et al.'s original code, see https://github.com/ai-chem/MagnetExchangeBias (paper: https://doi.org/10.1021/acs.jpcc.4c07028).

To reproduce the results claimed in this work, run "kapranova_original.ipynb". It reproduces Kapranova et al.'s original results and shows them breaking down under Group K-fold.

Run "kim_mag_nanoparticle.ipynb" to reproduce the results claimed for Kim et al.'s datasets in this work.

Run "repeated_cv_checks.ipynb" to reproduce the additional checks in the revised manuscript: the dataset counts (Methods, Tables I and III), the exchange-bias results with the measured target (no smoothing, imputation and scaling fitted on training folds only) over 10 random and 10 grouped fold assignments, and the Kim et al. results over 20 random and 50 grouped fold assignments. Results are saved in "revision_checks/". Numbers were obtained with scikit-learn 1.9.1, xgboost 3.4.1 and lightgbm 4.7.0; other versions can change the third decimal.
