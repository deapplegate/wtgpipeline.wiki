After completing the photometric measurements and calibrations, it's on to photometric redshifts with BPZ. This wiki explains how to run BPZ within the wtgpipeline, and even shows some output examples (i.e. files you can go look at to get a better understanding of the output). To understand the details of BPZ, see the documentation here: <a href="http://www.stsci.edu/~dcoe/BPZ/quickstart.html">BPZ manual</a>. For a more detailed documentation that was previously available on the BPZ website, but is no-longer available, email Adam at wrightad@msoe.edu.

<h2>BPZ: running the program</h2>
It can be run by first introducing some of the needed variables with <code>bpz.ini</code> and then running BPZ using <code>adam_bpz_wrapper.py</code>:

```
. bpz.ini
./adam_bpz_wrapper.py
```

<h2>BPZ: understanding the input and output</h2>
<p>These are the BPZ input files:</p>
<ul>
	<li><code>MACS1226+21.calibrated.alter.cat</code>: this is slightly modified version of <code>MACS1226+21.calibrated.cat</code>, where <code>add_dummy_ifilter</code> has been run within <code>adam_bpz_wrapper.py</code> which has put SeqNr in the first column, dropped the &quot;APER-&quot; columns while keeping the &quot;APER1-&quot; columns, and added &quot;new Subaru W-S-I+ filter&quot; in if it was not there already</li>
	<li><code>MACS1226+21.bpz.columns</code>: This tells BPZ which columns are in what order within the input catalog (and other information like zeropoints too). It&#39;s the same as <code>MACS1226+21.APER1.1.CWWSB_capak.list.all.columns</code></li>
	<li><code>MACS1226+21.bpz_input.txt</code>: This takes only the columns needed by BPZ from&nbsp;<span style="font-family: monospace;">MACS1226+21.calibrated.alter.cat&nbsp;</span>and puts them into ascii format. It&#39;s the same as <code>MACS1226+21.APER1.1.CWWSB_capak.list.all.cat</code></li>
</ul>
<p>These are the BPZ output files, for a description of each see the <a href="http://www.stsci.edu/~dcoe/BPZ/quickstart.html">BPZ manual</a>:</p>
<ul>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.flux_comparison</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.bpz</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.probs</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.bpz.tab</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.input_and_bpz.tab</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all.EVERY.cat</code></li>
	<li><code>MACS1226+21.APER1.1.CWWSB_capak.list.all_bpz.cat </code></li>
</ul>
<p>I could then use <code>adam_plot_bpz_output.py</code> to make plots evaluating how well the photo-z&#39;s performed if I wanted to.</p>

## BPZ non-detections and non-observations
**Note on magnitudes: for sextractor, both nonobs and nondet are -99 (for bpz unobs=-99 and undet=+99)**

Here is my warning about BPZ non-dets and non-obs. This is important since there is a mistake in the BPZ documentation. The format is different depending on whether you give BPZ magnitudes or fluxes. To tell BPZ you're using mags, set the `MAG` option set to `yes`, to use fluxes set it to `no`.

#### Magnitudes: `MAG` option set to `yes`
If you're using mags, then you -99 is a non-obs and 99 is a non-det. You're supposed to set the mag error for a non-detection to the 1-sigma detection limit for your image in magnitudes. For non-observations you don't have to worry about the mag errors, BPZ never uses them.

#### Fluxes: `MAG` option set to `no`
If you're using fluxes, then BOTH non-obs and non-det should be given a flux of 0 (negative fluxes raise errors in bpz.py) and it's the flux error that determines if it's a non-det or a non-obs. Non-detections should be given the 1-sigma detection limit for your image in flux units. Non-observations should be given a flux error of zero.

The documentation is unhelpful communicating this, it never tells you the format for fluxes and it has a mistake where it tells you the format for magnitudes. If you look here https://www.stsci.edu/~dcoe/BPZ/quickstart.html it says:

	* format properly:
		* m =  27.3, dm = 0.02 -- example of a detection
		* m =  99.0, dm = 28.4 -- example of a non-detection: dm = 1-sigma detection limit
		* m = -99.0, dm = 0    -- non-detection

Actually that third line is the format for a non-obs, not a non-det, just wanted you to know so that it won't confuse you later.

Anyway, you'll have to look at the version of sextractor you're using to see how yours handles these things, but for my version of sextractor, it gives negative fluxes sometimes. If the sextractor fluxes are <=0 and the flux error is positive, then it's a non-det (that flux error is probably good enough to use as an input for BPZ) and it gives you negative flux errors for non-observations. My script that takes sextractor output catalogs and then converts them into something useful for BPZ input catalogs is here: /u/ki/awright/wtgpipeline/adam_bigmacs_apply_zps_and_add_NFILT.py (it applies zeropoints and makes special BPZ magnitude/fluxes), and my script that runs BPZ is here: /u/ki/awright/gravitas/photoz_analysis/adam_bpz_wrapper_v2.py. You might find these useful, but you might not...I'm not sure if you're still using ldac catalog formats or not, but I am (unfortunately).


#### code for `MAG` option set to `yes`
```
unobs=-99. #Objects not observed
undet= 99.  #Objects not detected
no_seen=equal(f_obs,undet)
no_observed=equal(f_obs,unobs)
```

#### code for `MAG` option set to `no`   
```
no_seen=equal(f_obs,0.)*greater(ef_obs,0.)
no_observed=equal(f_obs,0.)*equal(ef_obs,0.)
```

## BPZ and photometric zero-points

BPZ does fit photo ZPs by default even if you don't pass in spectra. It's just based on a simple ratio (best-fit model flux)/(measured flux). It prints the ZPs it fits along with the output under the name "dmag", but these are not a free-parameter in the code or anything like that, really more of a sanity-check.

If you want to pass in spectroscopic redshifts, I'm pretty sure you just have to put a `Z_S` column (or something like that) into the input catalog and the .columns file, then set `-ONLY_TYPE yes`. BPZ webpage explains this as:

> By setting `-ONLY_TYPE yes`, BPZ will use the known spec-z, fitting only for the SED type

Then you could probably play around with inputs to optimize things, but that's probably not needed. There is an example of this in the BPZ test/example scripts which should tell you what you need to know here:
http://www.stsci.edu/~dcoe/BPZ/test.html

## BPZ hybrid magnitudes
In `adam_bpz_wrapper_v2.py` this func includes a HYBRID W-S-I+ column in there if there is no W-S-I+ data for this cluster:
```
def add_dummy_ifilter(catalog, outputfile):
    ''' This puts SeqNr in the first column. And it drops the "APER-" columns while keeping the "APER1-" columns
        NEW : This function in also adds "new Subaru W-S-I+ filter" in there if it's not there already '''

    cols = []
    tables = pyfits.open(catalog)['OBJECTS']

    for col in ['SeqNr']:
        array = tables.data.field(col)
        arshape = array.shape
        cols.append(pyfits.Column(name=col, format = 'J', array = array))

    already_there=False
    for column in tables.columns:
        if column.name=='SeqNr':continue
        if "APER-" in column.name:
                print outputfile+" won't contain this column: ",column.name
                continue
        if "W-S-I+" in column.name:
                already_there=True
        cols.append(column)

    #what to do if W-S-I+ isn't there. Add in flux=0 and fluxerr=0
    if already_there==False:
        #all would be non-observations (nonobs==0 for bpz and nonobs==-99 for sextractor flux/mag/fluxerr/magerr
        cols.append(pyfits.Column(name="MAG_APER1-SUBARU-10_3-1-W-S-I+",format='1E',array=numpy.zeros(arshape)-99))
        cols.append(pyfits.Column(name="MAGERR_APER1-SUBARU-10_3-1-W-S-I+",format='1E',array=numpy.zeros(arshape)))
        cols.append(pyfits.Column(name="FLUX_APER1-SUBARU-10_3-1-W-S-I+",format='1E',array=numpy.zeros(arshape)-99))
        cols.append(pyfits.Column(name="FLUXERR_APER1-SUBARU-10_3-1-W-S-I+", format='1E',array=numpy.zeros(arshape)-99))
        cols.append(pyfits.Column(name="FLUX_APER1-SUBARU-10_3-1-W-S-I+_bpz_inputs",format='1E',array=numpy.zeros(arshape)))
        cols.append(pyfits.Column(name="FLUXERR_APER1-SUBARU-10_3-1-W-S-I+_bpz_inputs",format='1E',array=numpy.zeros(arshape)))
    hdu = pyfits.PrimaryHDU()
    hduSTDTAB = pyfits.BinTableHDU.from_columns(cols)
    hdulist = pyfits.HDUList([hdu,hduSTDTAB])
    hdulist[1].header['EXTNAME']='OBJECTS'
    hdulist.writeto(outputfile,overwrite=True)
```
This will tell BPZ that you have an i+ band which is a non-observation for all of the objects in your catalog. That way BPZ will compute the i+ magnitudes for each object and you'll get the calculated "template flux" for i+ in the BPZ output.

Then the `convert_to_mags` func is there to take the BPZ output with the template fluxes (

```
def convert_to_mags(base,mag_cat,outputfile):

    try:
            ## see adam_plot_bpz_output.py for helpful plots of this stuff                                                                                                                               print "convert_to_mags| mag_cat=",mag_cat                                                                                                                                                    mag = pyfits.open(mag_cat)[1]                                                                                                                                                                cat = base + '.bpz'                                                                                                                                                                                                                                                                                                                                                                       purepath=sys.path                                                                                                                                                                            addpath=[os.environ['BPZPATH']]+purepath                                                                                                                                                     sys.path=addpath                                                                                                                                                                             from useful import ejecuta,get_header,put_header,get_str,put_str,get_data,get_2Darray,put_2Darray,params_file,params_commandline,view_keys,match_resol,overlap,match_objects,match_min,match_min2                                                                                                                                                                                         from coeio import loaddata, loadfile, params_cl, str2num, loaddict, findmatch1, pause  #, prange, plotconfig                                                                                 sys.path=purepath+['/u/ki/awright/InstallingSoftware/pythons/']                                                                                                                                                                                                                                                                                                                           bpzstr = loadfile(cat)                                                                                                                                                                       bpzparams = {}                                                                                                                                                                               i = 0                                                                                                                                                                                        while bpzstr[i][:2] == '##':                                                                                                                                                                     line = bpzstr[i][2:]                                                                                                                                                                         if '=' in line:                                                                                                                                                                                  [key, value] = string.split(line, '=')                                                                                                                                                       bpzparams[key] = value                                                                                                                                                                   i = i + 1                                                                                                                                                                                columns = bpzparams.get('COLUMNS', base+'.columns')                                                                                                                                          flux_comparison = bpzparams.get('FLUX_COMPARISON', base+'.flux_comparison')                                                                                                                  zs=get_2Darray(cat) #Read the whole file                                                                                                                                                                                                                                                                                                                                                  all=get_2Darray(flux_comparison) #Read the whole file                                                                                                                                        ncols=len(all[0,:])                                                                                                                                                                          ''' need to get the number of filters '''                                                                                                                                                    nf=(ncols-5)/3                                                                                                                                                                               filters=get_str(columns,0,nf)                                                                                                                                                                                                                                                                                                                                                             #print ' bpzparams["FLUX_COMPARISON"]=',bpzparams["FLUX_COMPARISON"]                                                                                                                         print 'convert_to_mags| zs=',zs                                                                                                                                                              print 'convert_to_mags| filters=',filters                                                                                                                                                    print 'convert_to_mags| len(all[:,0])=',len(all[:,0])                                                                                                                                        print 'convert_to_mags| len(all[0,:])=',len(all[0,:])                                                                                                                                        ''' need to retrieve the flux predicted, flux observed, and flux_error '''                                                                                                                   ID=scipy.array(all[:,0])  # FLUX (from spectrum for that TYPE)                                                                                                                               ft=scipy.array(all[:,5:5+nf])  # FLUX (from spectrum for that TYPE)                                                                                                                          fo=scipy.array(all[:,5+nf:5+2*nf])  # FLUX (OBSERVED)                                                                                                                                        efo=scipy.array(all[:,5+2*nf:5+3*nf])  # FLUX_ERROR (OBSERVED) 
...
cols.append(pyfits.Column(name='HYBRID_MAG_APER1-'+filters[i], format = '1E', array = -2.5*scipy.log10(ft[:,i]))) 
...
```