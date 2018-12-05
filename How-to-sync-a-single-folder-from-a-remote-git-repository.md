Sometimes you wish to download from or synchronize with a remote repo a single folder containing a dataset, images, or just a couple of files, without pulling the full repository content on your local machine. this is a critical requirement if you are dealing with very large repositories (>10 Go).

### How to sync a single folder on git

1. first create the local repo and populate the remote full `.git` folder content (for instance from Github or Gitlab):
``` 
cd <repoPath>
git init
git remote add origin <repoUrl>
```

2. activate the sparse checkout option:
```
git config core.sparseCheckout true
```

3. write in file `sparse-checkout` the list of folders you wish to synchronize
```
echo "<folder_name_1>" >> .git/info/sparse-checkout
echo "<folder_name_2>" >> .git/info/sparse-checkout
```

4. Pull the repo (downloads the full repo history info, but not all the files contents, only the ones in the selected folder)
```
git pull origin master
```
