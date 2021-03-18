# Tune and test a model

Tuning of the new model can be done by the user and this model can be added to the system files of SigMA for future use. 

An example macro that guides the users through steps of tuning can be found in `SigMA/examples/test_tune_example.R`.

## Tuning 

1. Create the matrix of mutational spectra using `make_matrix()` function, see Input section [here](https://github.com/parklab/SigMA/wiki/Quick-start). 
2. Remove samples with hypermutations due to mismatch repair deficiency or POLE-exo mutations. You may already have this annotation from immunohistochemistry. If not run SigMA once and remove these samples and save a new file that contains the mutation matrix. [The corresponding lines in the test macro](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L19-L42).
3. Find the best `data` parameter for the `run()` function. [See in the test macro.](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L44). This is used when running SigMA once to select a tentative Sig3+ sample set. 
4. Generate simulations. You can generate quick simulations by downsampling the WES/WGS mutation matrices saved within the model. [See the example](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L57-L61). You may want to generate your own simulations using the coverage of a specific sequencing platform. If this is the case make sure to check the distribution average SNV count per sample (`total_snvs` column) in the simulations and data agree.
5. Tune the new model. You can either use the quick simulations ([see in the example](https://github.com/parklab/SigMA/blob/master/examples/test_tune_example.R#L67-L71)) or use your own simulations. You can use your own simulation file for the `simul_file` parameter in `tune_new_gbm()` function. This minimal amount of information file should contain the mutational spectra in first 96 columns and binary truth tags indicating the presence of a signature (can be Sig3 or other signatures as well). You need to provide the column name of this the tags using `colname_truth_tag` parameter in `tune_new_gbm()` function. The default is `is_sig3` which is filled in the built in matrices.

Note: Currently only quick simulations are available, while the simulations for built-in SigMA packages were done specifically for libraries of the sequencing platforms used in the sequencing of the datasets. Quick simulations may diminish the performance of the algorithm, contact authors for simulations specific to your sequencing platform.


