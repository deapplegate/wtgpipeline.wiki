## Running Photometry Scripts

The main photometry script, which measures the magnitudes of each detection in each filter and then calibrates those mags with bigmacs, is `adam_do_photometry.sh`. This script has several modes which must be run in order:

* PHOTO
* MERGE
* STARS
* SDSS
* BIGMACSCALIB
* BIGMACSAPPLY 