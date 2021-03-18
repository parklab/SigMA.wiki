Training of the new model saving it to the local system files of SigMA is currently possible. 

## Example macro

An example macro that guides the users through steps of training and testing can be found in `SigMA/examples/test_tune_example.R`.

Note: Currently only quick simulations are available, while the simulations for built-in SigMA packages were done specifically for libraries of the sequencing platforms used in the sequencing of the datasets. Please follow the instructions below and if you get unexpected results contact the authors. Quick simulations may diminish the performance of the algorithm.

## Training 

1. Create the matrix of mutational spectra using `make_matrix()` function, see Input section [here](https://github.com/parklab/SigMA/wiki/Quick-start). 
2. Remove samples with hypermutations due to mismatch repair deficiency or POLE-exo mutations. You may already have this annotation from immunohistochemistry. If not run SigMA once and remove these samples and save a new file that contains the mutation matrix. [The corresponding lines in the test macro](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L19-L42).
3. Find the best `data` parameter for the `run()` function. [See in the test macro.](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L44). This is used when running SigMA once to select a tentative Sig3+ sample set. 
4. Generate simulations. You can generate quick simulations by downsampling the WES/WGS mutation matrices saved within the model. [See the example](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L57-L61). You may want to generate your own simulations using the coverage of a specific sequencing platform. If this is the case make sure to check the distribution average SNV count per sample (`total_snvs` column) in the simulations and data agree.
5. Tune the new model. You can either use the quick simulations ([see in the example](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L67-L71)) or use your own simulations. You can use your own simulation file for the `simul_file` parameter in `tune_new_gbm()` function. This minimal amount of information file should contain the mutational spectra in first 96 columns and binary truth tags indicating the presence of a signature (can be Sig3 or other signatures as well). You need to provide the column name of this the tags using `colname_truth_tag` parameter in `tune_new_gbm()` function. The default is `is_sig3` which is filled in the built in matrices.

## Calculating the false positive rate

1. The `tune_new_gbm()` function created an output file that has the same name as the simulated data file with an addition of `predictions.csv` at the end of the file name [See the example.](https://github.com/parklab/SigMA/blob/8c84411d0f617b99bd0def60c796fae0ead63da6/examples/test_tune_example.R#L67).
2. Set the desired false positive rate (FPR) thresholds. [See here.](https://github.com/parklab/SigMA/blob/8c84411d0f617b99bd0def60c796fae0ead63da6/examples/test_tune_example.R#L80-L81). You may want to use sensitivity or false discovery rate (FDR) rather than FPR then change `'fpr'` with `'sen'` or `'fdr'`.
3. Determine the threshold on the score calculated with gradient boosting that corresponds to those FPR settings in simulated data.[See the example.](https://github.com/parklab/SigMA/blob/8c84411d0f617b99bd0def60c796fae0ead63da6/examples/test_tune_example.R#L84-86).

## Adding to system files for future use
1. Load the trained model (the `.rda` file created by `tune_new_gbm()`.
2. Add the model and the thresholds that correspond to certain FPR values using `add_gbm_model()` function. [See the example](https://github.com/parklab/SigMA/blob/8c84411d0f617b99bd0def60c796fae0ead63da6/examples/test_tune_example.R#L104-111)
3. You saved a trained gradient boosting classifier in the external datafiles of SigMA (`SigMA/inst/extdata/gbm_models`) which can be accessed by `run()` function. Set the `data = <new_data>`, and `custom= T` and provide a trinucleotide normalization weight `norm96` in `run()` function. The trinucleotide frequency weight can be calculated using `get_trinuc_norm()` function.

