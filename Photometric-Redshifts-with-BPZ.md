After completing the photometric measurements and calibrations, it's on to photometric redshifts with BPZ. This wiki explains how to run BPZ within the wtgpipeline, and even shows some output examples (i.e. files you can go look at to get a better understanding of the output). To understand the details of BPZ, see the documentation here: <a href="http://www.stsci.edu/~dcoe/BPZ/quickstart.html">BPZ manual</a>. For a more detailed documentation that was previously available on the BPZ website, but is no-longer available, email Adam at awright3@stanford.edu.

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

## BPZ and photometric zero-points

BPZ does fit photo ZPs by default even if you don't pass in spectra. It's just based on a simple ratio (best-fit model flux)/(measured flux). It prints the ZPs it fits along with the output under the name "dmag", but these are not a free-parameter in the code or anything like that, really more of a sanity-check.

If you want to pass in spectroscopic redshifts, I'm pretty sure you just have to put a "Z_S" column (or something like that) into the input catalog and the .columns file, then set `-ONLY_TYPE yes`. BPZ webpage explains this as:

> By setting `-ONLY_TYPE yes`, BPZ will use the known spec-z, fitting only for the SED type

Then you could probably play around with inputs to optimize things, but that's probably not needed. There is an example of this in the BPZ test/example scripts which should tell you what you need to know here:
http://www.stsci.edu/~dcoe/BPZ/test.html