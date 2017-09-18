## coaddition of flags and weights

We can only read the flag values when detecting objects.  Since detection is done on the “all” image, it's `coadd.flag.fits` and `coadd.weight.fits` in the `coadd_${cluster}_all/` directory that are the important ones. So, for example, the rings are not flagged for the “good” coadd image, which is fine (in fact, in the 'good' mode the flags come from a simple ic command: `ic -p 8 '16 1 %1 1e-6 < ?' coadd.weight.fits > coadd.flag.fits`).

Note that the rings don't show up in the weights.