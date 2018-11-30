When using Creo you might need to use commercial components libraries or customize the functionalities by editing different [configuration files](http://support.ptc.com/help/creo/creo_pma/usascii/#page/fundamentals%2Ffundamentals%2Ffund_five_sub%2FAbout_Configuration_Files.html).

The iCub line has a shared repository where are stored all the configuration files and the commercial components libraries used for the iCub project. If you want to use the libraries and the configuration files provided by the iCub project, please follow this simple procedure:
* create a local copy of the [iCub SVN repository](https://svn.robotology.eu/repos/iCubHardware-pub/trunk/mechanics/) (follow [this guide](https://github.com/loc2/loc2-commons/wiki/How-to-setup-SVN-folder) if you don't know how to use SVN);
* set the `start in` folder of your Creo shortcut to point to the *local* copy, i.e. where the file **`config.pro`** is located;

**Note**:
* If you experience any issue with the commercial libraries, try first to [update](https://github.com/loc2/loc2-commons/wiki/How-to-setup-SVN-folder#svn-workflow) your local copy.
* Before [committing](https://github.com/loc2/loc2-commons/wiki/How-to-setup-SVN-folder#svn-workflow) your modification to the *remote* server, or before [reverting](https://github.com/loc2/loc2-commons/wiki/How-to-setup-SVN-folder#svn-workflow) your *local* changes **remember** to [delete Creo versioning files](https://github.com/loc2/loc2-commons/wiki/How-to-delete-PTC-Creo-backup-files).
