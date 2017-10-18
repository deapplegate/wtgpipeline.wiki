## Running Photometry Scripts

The main photometry script, which measures the magnitudes of each detection in each filter and then calibrates those mags with bigmacs, is `adam_do_photometry.sh`. This script has several modes which must be run in order:

* PHOTO
* MERGE
* STARS
* SDSS (not sure if this is needed only when it's in SDSS, or if it's just never needed)
* BIGMACSCALIB
* BIGMACSAPPLY 

First make sure that all of the filters for this cluster are included in `cluster_cat_filters.dat`.

You can run it like this:
```
export cluster=MACS1226+21 ;export INSTRUMENT=SUBARU ;export SUBARUDIR=/nfs/slac/g/ki/ki18/anja/SUBARU/
export detect_filter=W-C-RC;export lensing_filter=W-C-RC
./adam_do_photometry.sh ${cluster} ${detect_filter} ${lensing_filter} aper PHOTO 2>&1 | tee -a OUT-photometry-PHOTO.log
```
Then, after it's verified that the output in `~/data/photlogs/` shows that everything has run fine, then you can run the final steps all in one:
```
./adam_do_photometry.sh ${cluster} ${detect_filter} ${lensing_filter} aper MERGE STARS BIGMACSCALIB BIGMACSAPPLY
#or is it?: ./adam_do_photometry.sh ${cluster} ${detect_filter} ${lensing_filter} aper MERGE STARS SDSS BIGMACSCALIB BIGMACSAPPLY
```