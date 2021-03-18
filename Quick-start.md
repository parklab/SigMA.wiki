After following the [Installation](https://github.com/parklab/SigMA/wiki/Installation) you can get started.



##  Input/Output file format

### Input 

**MAF file example:** 

An example script that runs on an example maf file input is provided:
`Rscript examples/test_maf.R`

As can be seen in test_maf.R, set `file_type = 'maf'` in `make_matrix()` function to create 96-dimensional matrix from your mutation calls in maf format and then SigMA is run.

You can start with this code skeleton and:  
 * Replace the input to set to your mutation calls:

Replace:
```
data_file<- system.file("extdata/examples/test_mutations_50sample.maf", package="SigMA")
```
with
```
data_file <- <local_path_to_your_input>
```

 * Update the `data` and `tumor_type` options, see how to find the best [parameter settings](https://github.com/parklab/SigMA/wiki/Parameter-choices). 

**VCF file example:** 

An example script that runs on example vcf files is provided:
`Rscript examples/test.R`

As can be seen in test.R, set `file_type = 'vcf'` in `make_matrix()` function to create 96-dimensional matrix from your mutation calls in maf format and then SigMA is run.

You can start with this code skeleton and:  
 * Replace the input to direct to your mutation calls, a directory that only contains the vcf files to be processed by SigMA. In test.R:

replace:
```
data_dir <- system.file("extdata/vcf_examples/", package="SigMA")
```
with
```
data_dir <- <local_path_to_your_input_file>
```
 * Update the `data` and `tumor_type` options, see how to find the best [parameter settings](https://github.com/parklab/SigMA/wiki/Parameter-choices). 


***Specify reference genome through one of the below:***
 * using the `ref_genome_name` parameter which takes `'hg19'` or `'hg38'` values 
 * if you want to use a different reference genome you can install it and provide it by `ref_genome` parameter

### Output

There are two different outputs formats a large format or a lite format where the information in the large format is summarized using `lite_df()` function. The conversion can be done after the output is produced using the output file of the `run()` function, let's say is called output_file_name:

```
df <- read.csv(output_file_name)
lite <- lite_df(df)
```
or by setting `lite_format = T` in the settings of `run()`.

In the lite file:
* `total_snvs` indicates the number of SNVs in that sample
* columns ending with `_ml` indicate the total likelihood of clusters which are high in that signature, e.g. `Signature_3_ml` is the total likelihood of clusters with Signature 3
* `Signature_3_c` is the cosine similarity to Signature 3
* `exp_sig3` is the exposure of Signature 3 calculated with NNLS
* `Signature_3_l_rat` is the likelihood ratio of the NNLS decomposition with Signature 3 considering the possibility of an alternative decompositions without Signature 3. A value of 0.5 indicate that an NNLS decomposition without Signature 3 is as likely.
* `Signature_3_mva` is the SigMA score indicating the presence of Signature 3 estimated by the gradient boosting classifier implemented in SigMA
* `pass_mva` and `pass_mva_strict` are booleans indicating the presence of Signature 3 with the looser and strict selection thresholds that corresponds to 10% FPR and 1-5% FPR respectively. Produced only if `do_mva` is `True`.
* `sigs_all` and `exps_all` are the names of signatures included in NNLS calculation and the exposures.
* `categ` is the general category the sample falls into according to the dominant signatures. The `Signature_3_hc` indicates that the sample passes the strict threshold and hc stands for high confidence, and `Signature_3_lc` indicates that the sample passes the looser threshold but not the strict threshold.