## Red-Sequence Finder
`run_redsequence.sh` is our red-sequence finder that needs some by-hand tweaking most of the time. There are several different input options which you can use to fine-tune the cut parameters/mags used/regions of image/etc. to get the best fit. Use `run_redsequence.sh` after `prep_lensing.sh` and before `numdens_profile.sh`!

Settings are saved in this file: `${LENSDIR}/redseq_all.params`

Best starting point to determine which colors `run_redsequence.sh` should use to fit the red sequence is by comparing with other clusters of a similar redshift (default is B-V vs. R and B-R vs. R). Note that B-V turns out to be a pretty reliable color. e.g. for cluster of z=.35:, `grep "\.3[4-6]" clusters.redshifts` shows three comparables:
```
MACS1115+01 0.354792
MACS1532+30 0.362625
MACS1931-26 0.352297
```
So you can see what params were used and how the fit looked by opening:
```
cat /nfs/slac/g/ki/ki05/anja/SUBARU/MACS1115+01/LENSING_W-J-V_W-J-V_aper/good/redseq_all.params
xv /nfs/slac/g/ki/ki05/anja/SUBARU/MACS1115+01/LENSING_W-J-V_W-J-V_aper/good/cmd_[1-2].png &
```

### How good is good enough?
Here is an `run_redsequence.sh` example (of MACS1115+01 at z=0.355), which was half-good on the first try.
Left-side: Slope is off by a bit, fix this. Right-side: this looks pretty good!
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/42443220194/in/dateposted-public/" title="macs1115_rs"><img src="https://farm1.staticflickr.com/846/42443220194_f9e7ed8f86_z.jpg" width="640" height="361" alt="macs1115_rs">

Here is another example of a fit-range that's pretty good. Anja's response to comparing between these two different cuts (23.0 cut on the left and 23.5 cut on the right), was to say "they both look good - I'd go with the 23.5 cut."
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/43111801302/in/dateposted-public/" title="cmd2_right23.5cut-left23cut"><img src="https://farm2.staticflickr.com/1768/43111801302_19ec254bb6_z.jpg" width="640" height="340" alt="cmd2_right23.5cut-left23cut"></a>


### red sequence fit params
Need refit (`-R`) option in order to implement new cut.

You can see `faintcut` chooses the range over which the RS fit takes place (it's the blue bar in the redsequence selection region). Note that this is different from the detection limit (the green bar), which is set by the value of `detectmag`. You don't change `detectmag`, it comes from an outside file written by `prep_lensing.sh`.
