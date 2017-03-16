# Fork the original repository on Github using your browser, then

`git clone git@github.com:MJHarrison-GFDL/GFDL-CVP.git`

# Create a remote address to the original repository from your checked-out repo

`cd GFDL-CVP; git remote add wfcooke git@github.com:wfcooke/GFDL-CVP.git;git remote -v)`

> origin	git@github.com:MJHarrison-GFDL/GFDL-CVP.git (fetch)
> origin	git@github.com:MJHarrison-GFDL/GFDL-CVP.git (push)
> wfcooke	git@github.com:wfcooke/GFDL-CVP.git (fetch)
> wfcooke	git@github.com:wfcooke/GFDL-CVP.git (push)

# Make sure your fork is up to date with the original

`(cd GFDL-CVP; git fetch wfcooke master; git pull wfcooke master)`

# Update submodules


`(cd GFDL-CVP; git submodule init; git submodule update)`
