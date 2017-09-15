Backmasking is when you make masks in coadds, but place regions in individual chips (i.e. `SUPA*_[0-9].reg` files) so regions are placed on individual chip exposures with `backmask.py`

First, make "backmaskables", i.e. smoothed difference images that draw out the features you'd like to mask using `adam_make_backmask_ims.py`. This script makes a BACKMASK/ directory with images used to mask reflections, cross-talk, areas of coherent offsets in astrometry, and maybe even asteroids. They have these names:     
       *SUPAXXXXXXX-all.coadd.fits         : difference images for each exposure ("coadd_cluster_SUPAXXXXXXX"-"coadd_cluster_all")
       *SUPAXXXXXXX-all.coadd.smoothed.fits: smoothed difference images

Set up options at the top of the script first:
```
#BEFORE RUNNING CODE (1): set make_smoothed if you want smoothed images for all types of coadd differences (all, gabodsid, gabrot)
#BEFORE RUNNING CODE (2): set make_gabodsid and make_gabrot to determine the types of coadd differences you want to make (makes "all" always), can make gabodsid & gabrot as well

make_smoothed=1                                                                                                                                                    
make_gabodsid=0
make_gabrot=0
```

Example:
```
for filter in W-J-B W-J-V W-C-RC W-C-IC W-S-Z+
    do adam_make_backmask_ims.py /nfs/slac/g/ki/ki18/anja/SUBARU/MACS1115+01/${filter}/SCIENCE/
done
```