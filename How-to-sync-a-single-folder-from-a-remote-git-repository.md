Downloading a single dataset folder is tricky if you rely on the Gitlab interface, as it is for pulling/pushing changes without having the full repository content on your local machine. this is a critical requirement if you are dealing with very large repositories like this one (>10 Go).

### How to sync a single folder on git

1. first create the local repo and populate the full `.git` folder content from the gitlab repo (in our case \<repo\> = **icub-insitu-ft-analysis-big-datasets**):
``` 
git init <repo>
cd <repo>
git remote add origin <repoUrl>
```

2. activate the sparse checkout option:
```
git config core.sparseCheckout true
```

3. write in file `sparse-checkout` the list of folders you wish to synchronize
```
echo "2017_12_20_Green_iCub_leftLegFoot" >> .git/info/sparse-checkout
echo "2018_01_11_Green_iCub_FTsaturationCheck" >> .git/info/sparse-checkout
```

4. Fetch the repo
```
git fetch origin
```
