`run_redsequence.sh` is our red-sequence (RS) finder that works by fitting for a sequence from two different color vs. magnitude diagrams. It usually needs some by-hand tweaking to get the selection parameters just right. There are several different input options which you can use to fine-tune the cut parameters/mags used/regions of image/etc. to get the best fit. Use `run_redsequence.sh` after `prep_lensing.sh` and before `numdens_profile.sh`!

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

## red sequence fit params
Need refit (`-R`) option in order to implement new cut.

You can see `faintcut` chooses the range over which the RS fit takes place (it's the blue bar in the redsequence selection region). Note that this is different from the detection limit (the green bar), which is set by the value of `detectmag`. You don't change `detectmag`, it comes from an outside file written by `prep_lensing.sh`.

input | name         | description                                                                                                                                                                        
----- | ------------ | -----------------------------------------------------------------------------------------
    c | cluster      | cluster name
    f | filter       | lensing filter
    e | lensingext   | lensing coadd type
    x | xmagshort    | mag to place on x-axis (usually lensing-band, default: xmagshort=${filter})
    b | blue         | blue-color filter (usually bluemag: W-J-B or W-J-V)
    g | green        | green-color filter (usually greenmag: W-J-V or W-C-RC)
    r | red          | red-color filter (usually redmag: W-C-RC or W-C-IC/W-S-I+)
    m | magcut1      | limiting magnitude applied to xmag in color#1 vs. xmag plot ("cutplot1" for short)
    n | magcut2      | limiting magnitude applied to xmag in color#2 vs. xmag plot ("cutplot2" for short)
    d | radcut       | maximum galaxy radius from cluster center in arcsec (default: 240")
    u | deltared1    | size of RS region in color space (default: 0.15)
    l | deltablue1   | size of RS region in color space (default: 0.15)
    v | deltared2    | size of RS region in color space (default: 0.20)
    k | deltablue2   | size of RS region in color space (default: 0.20)
    i | brightcut    | brightness limit (i.e. assert that ${detectmag} > ${brightcut}) (default: brightcut=22.0)
    t | extrs1       | after fit writes to ${LENSDIR}/redseqfit_1, overwrite it with cp ${extrs1} ${LENSDIR}/redseqfit_1
    s | extrs2       | after fit writes to ${LENSDIR}/redseqfit_2, overwrite it with cp ${extrs2} ${LENSDIR}/redseqfit_2
    p | prefilt1     | for cutplot1, instead of fitting RS on ${IMAGE}_galaxies.cat, filter that catalog using cuts in ${prefilt1}
    q | prefilt2     | for cutplot2, instead of fitting RS on ${IMAGE}_galaxies.cat, filter that catalog using cuts in ${prefilt2}
    a | dwarfcut     | ...doesn't matter...
    R | refit        | Re-run the fit 
    w | draw         | display the plots ( selection histograms, cutplot1, and cutplot2)

## How good is good enough?
### Example of MACS1115+01
Here is an `run_redsequence.sh` example (of MACS1115+01 at z=0.355), which was half-good on the first try.
Left-side: Slope is off by a bit, fix this. Right-side: this looks pretty good!
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/42443220194/in/dateposted-public/" title="macs1115_rs"><img src="https://farm1.staticflickr.com/846/42443220194_f9e7ed8f86_z.jpg" width="640" height="361" alt="macs1115_rs">

Improving upon this took widening the radial range (more on this in next paragraph), changing the fit-range for the xmag (`magcut1`, or `-m` for short), as well as manually changing from the default `xmag=MAG_APER1-SUBARU-10_3-1-${xmagshort}` to `xmag=MAG_APER1-SUBARU-10_2-1-W-C-RC`, since it's the 10_2 data we're using for lensing. This last change cannot be done on the command line, it's got to be done in the code, search `run_redsequence.sh` for `#adam-Warning#` in order to make this change.
```
./run_redsequence.sh -c MACS1115+01 -f W-C-RC -e gabodsid1554 -R -w -d 350 -m 22.75
```
The final result has a slope that's much closer to what you would draw-in by-eye.
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/41368994220/in/dateposted-public/" title="Screenshot from 2018-07-02 18-13-49"><img src="https://farm2.staticflickr.com/1763/41368994220_93a76949b1_z.jpg" width="640" height="335" alt="Screenshot from 2018-07-02 18-13-49">

Sometimes it's necessary, as it was with MACS1115+01, to change the `radcut` from the default 240" (green ring), to something larger like 350" (blue ring), especially if there are masks in the way. You might also want something smaller like 180" (cyan ring), especially if it's a very high-z cluster with a limited radial range.
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/29291450658/in/dateposted-public/" title="Screenshot from 2018-07-02 17-11-55"><img src="https://farm1.staticflickr.com/916/29291450658_9b17d4dd3d_z.jpg" width="640" height="532" alt="Screenshot from 2018-07-02 17-11-55"></a>

Here is a comparison of the OLD and NEW RS settings (i.e. of `/nfs/slac/g/ki/ki05/anja/SUBARU/MACS1115+01/LENSING_W-C-RC_W-C-RC_aper/good/redseq_all.params` and `~/data/MACS1115+01/LENSING_W-C-RC_W-C-RC_aper/gabodsid1554/redseq_all.params`)

OLD MACS1115+01 params | NEW MACS1115+01 params
---------------------- | ----------------------
lenslimit:   24.8      | lenslimit:   24.6
magcut1:     23        | magcut1:     22.75
magcut2:     23        | magcut2:     22.0
radcut:      240       | radcut:      350
xmag:        W-C-RC    | xmag:        W-C-RC
bluemag:     W-J-V     | bluemag:     W-J-B
greenmag:    W-C-RC    | greenmag:    W-J-V
redmag:      W-C-IC    | redmag:      W-C-RC
xlimit:      25.9      | xlimit:      26.3
bluelimit:   26.1      | bluelimit:   26.5
greenlimit:  25.9      | greenlimit:  26.3
redlimit:    25.3      | redlimit:    26.3
deltared1:   0.1       | deltared1:   0.15
deltared2:   0.12      | deltared2:   0.15
deltablue1:  0.22      | deltablue1:  0.2
deltablue2:  0.12      | deltablue2:  0.2
brightcut:   22.0      | brightcut:   22.0
prefilt1:	       | prefilt1:
prefilt2:	       | prefilt2:
dwarfcut:    0         | dwarfcut:    0
W-S-I+  not present    | W-S-I+  present

### Example of MACS1226
Here is another example (MACS1226) of a fit-range that's pretty good. There were attempts at using two different coadd-types for lensing, giving these best runs:
```
./run_redsequence.sh -c ${cluster} -f ${filter} -e good -b W-J-V -g W-C-RC -r W-C-IC -l 0.20 -k 0.1 -m 23.5 -n 23.5 -R -w 2>&1 | tee -a OUT-run_redsequence.good.log

./run_redsequence.sh -c ${cluster} -f ${filter} -e gab4060-rot1 -b W-J-V -g W-C-RC -r W-C-IC -l 0.20 -k 0.1 -m 23.5 -n 23.5 -R -w -t /nfs/slac/g/ki/ki18/anja/SUBARU/${cluster}/LENSING_${filter}_${filter}_aper/good/redseqfit_1 -s /nfs/slac/g/ki/ki18/anja/SUBARU/${cluster}/LENSING_${filter}_${filter}_aper/good/redseqfit_2 2>&1 | tee -a OUT-run_redsequence.gab4060-rot1.log
```
Taking a closer look at the `magcut[1-2]` values: Anja's response to comparing between these two different cuts (23.0 cut on the left and 23.5 cut on the right), was to say "they both look good - I'd go with the 23.5 cut."
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/128135059@N06/43111801302/in/dateposted-public/" title="cmd2_right23.5cut-left23cut"><img src="https://farm2.staticflickr.com/1768/43111801302_19ec254bb6_z.jpg" width="640" height="340" alt="cmd2_right23.5cut-left23cut"></a>