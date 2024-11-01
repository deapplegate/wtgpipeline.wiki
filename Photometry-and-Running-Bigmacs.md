See [Shuang's updated bigmacs repo](https://github.com/shuang92/big-macs-calibrate) for an updated version of the ZP code.

## Photometry Scripts

The main photometry script, which measures the magnitudes of each detection in each filter and then calibrates those mags with bigmacs, is `adam_do_photometry_final_starcat.sh`. <p> <code>adam_do_photometry_final_starcat.sh</code> has been modified from the previous script <code>do_photometry.sh</code> with these upgrades:</p>
<ol>
	<li>now uses the purer sample of stars for BIGMACS ZP, by jumping ahead to `ldacpipeline/` to get a `PureStarCalib` catalog before getting the ZPs. </li>
	<li>now has a `SHAPES` mode as well</li>
	<li>runs the newest Bigmacs version of the SLR</li>
	<li>uses the &quot;*_APER1-*&quot; scalar column (the second component of the &quot;*_APER-*&quot; vector in the ldac catalogs)</li>
	<li>writes the ZP and ZP_ERR into image headers (all <code>coadd.fits</code> files) in addition to applying them to the catalogs</li>
</ol>
<p>This script has 7 modes which must be run in order:</p>
<ol>
	<li>PHOTO: measures photometry</li>
	<li>MERGE: combine catalogs from different filters into one </li>
	<li>STARS: identifies stars</li>
	<li>SDSS: matches catalog to SDSS</li>
	<li>SHAPES: measures shapes/ellipticities for later `ldaclensing/` scripts</li>
	<li>BIGMACSCALIB: runs Bigmacs to get&nbsp;zp&#39;s for each band&nbsp;</li>
	<li>BIGMACSAPPLY: apply the zp&#39;s to the catalogs (mag -&gt; mag + zp)</li>
</ol>

## Running the photometry scripts
After making sure that all of the filters for this cluster are included in `cluster_cat_filters.dat`, you can run it like this:
```
export cluster=MACS1226+21 ;export INSTRUMENT=SUBARU ;export SUBARUDIR=/nfs/slac/g/ki/ki18/anja/SUBARU/
export detect_filter=W-C-RC;export lensing_filter=W-C-RC
./adam_do_photometry_final_starcat.sh ${cluster} ${detect_filter} ${lensing_filter} aper PHOTO 2>&1 | tee -a OUT-photometry-PHOTO.log
```
Then, after it's verified that the output in `~/data/photlogs/` shows that everything has run fine, then you can run the middle steps all in one:
```
./adam_do_photometry_final_starcat.sh ${cluster} ${detect_filter} ${lensing_filter} aper MERGE STARS SDSS SHAPES
#or you might not need the SDSS mode
```
Then you'll have to jump on over to the `ldaclensing` directory to do the [first few steps](https://github.com/arwright3/gravitas/wiki/ldaclensing-part-%231:-Crossfold-Polynomial-Order-Selection) there.
```
cd ~/gravitas/ldaclensing/
... do crossfold poly order selection ...
... get PureStarCalib catalog ...
```
And then finally return to do the BIGMACS ZP calculation:
```
cd ~/wtgpipeline/
./adam_do_photometry_final_starcat.sh ${cluster} ${detect_filter} ${lensing_filter} aper BIGMACSCALIB BIGMACSAPPLY
```

<h2>Bigmacs: running the program and understanding the output</h2>
<p>The last two modes run Bigmacs, and can be run like this:</p>
<p><code>./adam_do_photometry_final_starcat.sh ${cluster} ${detect_filter} ${lensing_filter} aper BIGMACSCALIB BIGMACSAPPLY 2&gt;&amp;1 | tee -a OUT-adam_do_photometry-BIGMACS.log</code></p>
<p>For real Bigmacs output data, see example directory here:<br />
	<code>/nfs/slac/g/ki/ki18/anja/SUBARU/MACS1226+21/PHOTOMETRY_W-C-RC_aper</code></p>
<p>After completing the first three steps in the photometry script I have these catalogs, which I need to use to get the zp&#39;s calibrated and applied:</p>
<ul>
	<li><code>MACS1226+21.unstacked.cat</code>: original cat. all detections, not filtered for stars</li>
	<li><code>MACS1226+21.stars.cat</code>: this is <code>MACS1226+21.unstacked.cat</code>, but filtered for stars</li>
</ul>
<p>Then in BIGMACSCALIB mode these three scripts are run:</p>
<ul>
	<li><code>adam_bigmacs-make_input_columns.py</code>: makes the columns files. It is run like <code>python adam_bigmacs-make_input_columns.py $cluster detect=${detect_filter} aptype=${mode}</code> and it outputs the <code>cluster.qc.columns</code> and <code>cluster.sdss.columns</code> files needed to run Bigmacs.</li>
	<li><code>adam_bigmacs-cat_array_splitter.py</code>: splits the &quot;APER-...&quot; cat objects (which are vectors) in two and saves the &quot;APER1-...&quot; scalar object, which is the only useful one. It is run like <code>python adam_bigmacs-cat_array_splitter.py -i ${photdir}/${cluster}.unstacked.cat -o ${photdir}/${cluster}.unstacked.split_apers.cat</code> and yields this output:
		<ul>
			<li><code>MACS1226+21.unstacked.split_apers.cat</code>: <code>MACS1226+21.unstacked.cat</code> with useful scalar MAG_APER1-... object</li>
			<li><code>MACS1226+21.stars.split_apers.cat</code>: <code>MACS1226+21.stars.cat</code> with useful scalar MAG_APER1-... object</li>
		</ul>
	</li>
	<li><code>fit_locus.py</code>: runs Bigmacs to fit zp&#39;s from star catalog. It is run like <code>python fit_locus.py --file ${photdir}/${cluster}.stars.split_apers.cat --columns ${photdir}/${cluster}.qc.columns --extension 1 --bootstrap 5 --l -s --output ${photdir}/BIGMACS_output/ 2&gt;&amp;1 | tee -a OUT-bigmacs-fit_locus.log</code> and will fit zps with SDSS using <code> -s </code> or 2MASS using <code> -j </code>.<br />
		The final output ends up here: <code>${photdir}/${cluster}.bigmacs_cleaned_offsets.list</code></li>
</ul>
<p>Then the BIGMACSAPPLY mode calibrates the magnitudes in the catalog using the zps calculated by Bigmacs. The zps are saved to the cat headers, and the images (coadd.fits) headers, as well as applying ZPs from <code>${photdir}/${cluster}.bigmacs_cleaned_offsets.list</code> to the catalogs (mag -&gt; mag + zp)</p>
<p>It is run like this:</p>
<ul>
	<li><code>.adam_bigmacs_apply_zps_and_add_NFILT.py  -i ${photdir}/${cluster}.stars.split_apers.cat -o ${photdir}/${cluster}.stars.calibrated.cat -z ${photdir}/${cluster}.bigmacs_cleaned_offsets.list</code></li>
	<li><code>./adam_bigmacs_apply_zps_and_add_NFILT.py  -i ${photdir}/${cluster}.unstacked.split_apers.cat -o ${photdir}/${cluster}.calibrated.cat -z ${photdir}/${cluster}.bigmacs_cleaned_offsets.list</code></li>
</ul>
<p>And produces these outputs:</p>
<ul>
	<li><code>MACS1226+21.stars.calibrated.cat</code>: this is <code>MACS1226+21.stars.split_apers.cat</code> with zps applied (this isn&#39;t used for photo-z&#39;s and probably is not needed at all)</li>
	<li><code>MACS1226+21.calibrated.cat</code>: this is <code>MACS1226+21.unstacked.split_apers.cat</code> with the zps applied</li>
</ul>
