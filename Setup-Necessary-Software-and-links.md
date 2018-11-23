# Setup stuff

You'll need links, python packages, and compiled cython files to make everything work!

## Links to other directories

This repo is not entirely stand-alone, you'll need three github repos working together:

1. https://github.com/deapplegate/wtgpipeline : has all of the pre-processing and image-calibration and measurement stuff that's needed prior to calculating masses and getting the final lensing catalogs
2. https://github.com/arwright3/gravitas      : has stuff for calulating CC masses, p(z) masses, and Cosmos Mass Bias
3. https://github.com/arwright3/quick         : has some general tools you'll likely need (e.g. imagetools.py and cattools.py)

You'll need tools from each of these directories, and the easiest way to do this is with links. Since github doesn't like repos that link outside the repo, I've included a script called `setup_symlinks.sh` to help you get the right links in place. This should also make the `sys.path.append('/u/ki/awright/InstallingSoftware/pythons')` or `sys.path.append('/u/ki/awright/quick/pythons')` in many of the python paths unnecessray, which would be nice since searching through that path takes like 5 seconds now! This will link needed files for you, you just have to run it once! Among others, all of the scripts listed in the `quick/pythons/pythons_to_link.list` file will all be included.


Ricardo, in order to get everything to work, you'll have to run setup_symlinks.sh in both the `wtgpipeline` and `gravitas` repos. You're going to have to make sure you clone my `quick` repo as well. First set the paths like this:
```
wtgpipeline_repo_path=...
gravitas_repo_path=...
quick_repo_path=...
```
Use setup_symlinks.sh to get the necessary links like this:

```
## make links in wtgpipeline/
cd ${wtgpipeline_repo_path}
./setup_symlinks.sh $quick_repo_path $gravitas_repo_path 

## make links in gravitas/
cd $gravitas_repo_path4
./setup_symlinks.sh $quick_repo_path ${wtgpipeline_repo_path}

```

## Python Packages Needed:

* cython
* pymc: conda install https://repo.continuum.io/pkgs/free/linux-64/pymc-2.3.6-np111py27_2.tar.bz2
* astroconda: I recommend getting all necessary astronomy python stuff from astroconda

## Setup and compile the *.pyx files

You can compile all of the .pyx files by running `make_pyx_setup.sh` with the one input being your anaconda path.
```
./make_pyx_setup.sh ${anaconda_path}
```

