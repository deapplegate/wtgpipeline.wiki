Once you have BPZ format photo-z files for cosmos-30 and for the subset of filters, then you can begin to make mock clusters (sometimes confusingly referred to as "simulated clusters", or simply "sims") from the COSMOS field to calculate the impact that different selection cuts have on the bias and scatter of our WL mass measurements. This is a roadmap for doing that with the wtgpipeline.

Note that whenever there is quoted text
> like this

That means it's referring to something that's either not entirely clear to me, not entirely necessary, or referencing something that's yet-to-be-completed.

## Setup stuff

### Python Packages Needed:

* cython
* pymc: conda install https://repo.continuum.io/pkgs/free/linux-64/pymc-2.3.6-np111py27_2.tar.bz2
* astroconda stuff

### Setup and compile the *.pyx files

adam_make_pyx_setup.sh

## Catalogs we're comparing (IN PROGRESS)
There are two catalogs to consider. These two:
```
oldcat = ldac.openObjectFile('/u/ki/dapple/nfs12/cosmos/cosmos.cat')
newcat = ldac.openObjectFile('/u/ki/dapple/nfs12/cosmos/ultravista_cosmos/newphotcat/cosmos.matched.cat')
```

The newer one has been id-matched to the first one. It should be the case that the new catalog is simply a clone of the old one, but with more accurate photo-z's. However they are selected differently (old one is I-band selected and the new one is K-band selected), so that's not exactly the case, though it seems to be a pretty good approximation.

> I am still a bit confused on which cosmos-BPZ output is being used. I believe (95% confident) that it's the old version of BPZ run on the old cosmos catalog. This is fine, since the magnitudes haven't changed (hence our BPZ photo-z's shouldn't have changed), the only thing that's changed in the new COSMOS catalog are the redshifts. I will re-verify that the magnitudes don't change.
>
> It's notable that the new catalog has been selected differently (based on K-band, instead of I-band), hence it's possible that there may be some changes in the overall galaxy population, but the vast majority of the detections can be found in both, so we don't expect significant changes.
>
> No matter what the case, there will be more work to do on the step that comes before the COSMOS Mass Bias stuff, because I (adam) have to run the new version of BPZ on several different filter combinations to get the Mass Bias/Scatter for all of the filter-combinations that will enter into the next fgas project. And it will have to be run on all the different clusters, not just the 27 clusters from the wtg project that have 5-filters and have been completed. But, for now, let's start with these 27 clusters and the filter combination UGRIZ.

## Mass bias with COSMOS code roadmap
Read this before running anything, see the "Running the scripts" section for a more code-like step-by-step guide to running these scripts.The master/driver script that runs all of these steps in succession is `cosmos_mass_bias_calc_driver.sh`

As it says at the very top of `cosmos_mass_bias_calc_driver.sh`, there is a preliminary "step 0" that comes before the subsequent steps, and that is to open up adam_cosmos_options.py and choose which options you're going to use for running this 
ok, the way it works is that adam_cosmos_options.py writes out the needed variables to cosmos_mass_bias.ini

1.) `simcl_scatter_sim_driver.py` runs `prep_cosmos_run.py:prepSourceFiles` 
 - Consolidates bpz files and applies photo-z quality cuts (has some directory structure assumed to find files)


Next, create "master fields" that will be lensed by fake clusters

2.) `simcl_scatter_sim_driver.py` runs `scatter_sims.createPrecutSimFiles` which makes the cosmos fields and assigns them shears with different functions in `cosmos_sim.py`
  - input is a set of redshifts and masses of clusters to simulate. Will create a fake sim file for each input cluster on each master field generated from step 2. These clusters have been "lensed" in the sense that a shear has been assigned to the galaxies in the mock catalog based on how it would look had it been lensed by a cluster of a given mass and redshift.

> Optional part 4b introduces contamination to see it's effect. It was determined that this had a small effect in the first phase of WtG, but it's something that will have to be checked again eventually.
> 
> 2b.) run_addContamination.py
>   - takes sims created in step 3 and adds a given % of cluster contamination, by pulling galaxies at cluster redshift and adding more to the catalog.

3.) `submit_mlsims.sh`
  - creates submission scripts for SLAC batch system to run nfwfit on all generated sim files. Some hard coding about filter groups to submit.
  - example of a submission script: `~/wtgpipeline/simqueue/p5.BVRIZ.0.20.12.00.0.sim`
```
bsub -W 9 -R rhel60 -oo /nfs/slac/g/ki/ki18/anja/SUBARU/cosmossims2017_CATnewcat_matched-Zpoint/BVRIZ/nocontam/maxlike/cutout_z_drawn_z=0.20_mass=12.00_0.log  ./maxlike_simdriver.py -o /nfs/slac/g/ki/ki18/anja/SUBARU/cosmossims2017_CATnewcat_matched-Zpoint/BVRIZ/nocontam/maxlike/cutout_z_drawn_z=0.20_mass=12.00_0.out -i /nfs/slac/g/ki/ki18/anja/SUBARU/cosmossims2017_CATnewcat_matched-Zpoint/BVRIZ/cutout_z_drawn_z=0.20_mass=12.00_0.cat -p /nfs/slac/g/ki/ki18/anja/SUBARU/cosmossims2017_CATnewcat_matched-Zpoint/BVRIZ/pdz.pkl -b /nfs/slac/g/ki/ki18/anja/SUBARU/cosmossims2017_CATnewcat_matched-Zpoint/BVRIZ/bpz.cat
```
  - submission scripts fed to batch queue via `photorunner.sh`
  - will have to re-run this the submit_mlsims.sh/photorunner.sh combination until all jobs run successfully, this is not very difficult since submit_mlsims.sh is setup to only repeat things that failed.

4.) `preprocess_cosmos_sims.py` 
  - runs after nfwfit on sim cats. Converts pdf scan of likelihood to samples.

> Apparently there is a 2nd way to do step 7, but I'm not sure how it's different. For now, I suggest ignoring this version of step 7 and doing 7a and 7b together instead
> 
> 5.) makebiasplot.py
>   - takes output from nfwfits and creates a pretty plot of the results.
> 
> or 

5a.) `process_cosmos_sims.py:consolidate(processPklDir(dir))`
  - reads in results from preprocess, and computes summary statistics. Returned as object

5b.) `process_cosmos_sims_plots:publicationBias`
  - takes multiple versions of output from 7a and plots.
  - note, some code commented, dealing with plotting vs contamination 

## Running the scripts
Note: all steps 1-4 are now in one place, see here: cosmos_mass_bias_calc_driver.sh
## toggle between the old catalog and the new one by changing `cat_switch` in `prep_cosmos_run.py`
## toggle from using single point zp_best to drawing a random sample from the p(z) dist'n by changing `zchoice` to `dist ` or `point` in `cosmos_sim.py`

1.) IN PYTHON
```
import prep_cosmos_run as pcr
pcr.prepSourceFiles('UGRIZ', '/u/ki/dapple/nfs22/cosmossims2017/')
pcr.createMasterFields('/u/ki/dapple/nfs22/cosmossims2017/UGRIZ/')
pcr.createBootstrapFields('/u/ki/dapple/nfs22/cosmossims2017/UGRIZ/')
pcr.createCatalogs('/u/ki/dapple/nfs22/cosmossims2017/UGRIZ/')
```
Note: As of Friday October 6th, the stuff above appears to be working

2.) ON COMMAND LINE, SENT TO BATCH
```
./submit_mlsims.sh /u/ki/dapple/nfs22/cosmossims2017 UGRIZ 5
./photorunner.sh ./simqueue/ ./simqueue/log short 256
```
will have to re-run this the `submit_mlsims.sh`/`photorunner.sh` combination until all jobs run successfully, this is not very difficult since `submit_mlsims.sh` is setup to only repeat things that failed (it's smart!).

3.) ONCE FINISHED ON BATCH QUEUE, RUN THIS ON COMMAND LINE
```
python preprocess_cosmos_sims.py /u/ki/dapple/nfs22/cosmossims2017/UGRIZ/nocontam/maxlike/
```

4.) IN PYTHON (all these steps are contained in the script titled adam_make_cosmos_sims_finalplots.py)
```
## you may have to raise the limit on the number of allowed connections like this:
## By default resource.RLIMIT_NOFILE is set to 1024 (at least on the slac machines).
## It wouldn't let me set it to 65536, so there are limits, but you can raise it to 8196
import resource
resource.setrlimit(resource.RLIMIT_NOFILE, (8196, 8196))

import process_cosmos_sims as pcs
results = pcs.consolidate(pcs.processPklDir("/u/ki/dapple/nfs22/cosmossims2017/UGRIZ/nocontam/maxlike", "out2"))
import process_cosmos_sims_plots as pcsp

import pylab
bias_plt=pcsp.publicationBias(results,None)
pylab.savefig('plt_publicationBias')
zcompact_plt=pcsp.plotZCompact(results)
pylab.savefig('plt_plotZCompact')
pylab.show()
```

## Where do these notes come from?
So, I've constructed these from stepping through Doug's notes. Mine should be more detailed and more useful, but in the event that I've messed something up, one should refer back to these notes and/or email Adam, and he will email Doug if more info is needed.
<div>Doug&#39;s early detailed BPZ notes: <a href="https://drive.google.com/open?id=0B2F_5IejjX_fOUtROU5VWjNtRkdjWlpZZnBXWFNfOW51MVRB">dougs_notes_cosmos_sim.txt</a></div>
<div>Doug&#39;s later more script-like BPZ notes: <a href="https://drive.google.com/open?id=0B2F_5IejjX_fdVFSWmN4QTYyNTBQX0QtNGp4M0dvWVM3RURR">cosmos_sims.txt</a></div>
(Note: Chances are, you don't have access to these files, but that's fine, they aren't that important, just ask if you need them)