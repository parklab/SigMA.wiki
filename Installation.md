Download git-lfs:
https://git-lfs.github.com/

## To calculate signature likelihoods and Sig3 detection

```
install.packages("devtools")
devtools::install_github("parklab/SigMA")

library(SigMA)
```

## Local installation

To download the bed files for MSI regions, do a local installation instead.

Clone SigMA to your computer, run the installation script:
```
git lfs install --local --skip-smudge
git clone https://github.com/parklab/SigMA
git lfs pull

cd SigMA
Rscript install.R
```

To make sure it was installed correctly try:
`Rscript examples/test.R`
This should produce the datafile with 96-dimensional spectra and run SigMA for two files.
