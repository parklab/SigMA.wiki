Download git-lfs:
https://git-lfs.github.com/

Clone SigMA to your computer, run installation script:
```
git lfs install --local --skip-smudge
git clone https://github.com/parklab/SigMA
cd SigMA
Rscript install.R
```
To make sure it was installed correctly try:
`Rscript examples/test.R`
This should produce the datafile with 96-dimensional spectra and run SigMA for two files.
