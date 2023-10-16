
PTC Creo handles different file revision by incrementing a counter at the end of the file name, after the file extension (e.g. myPart.prt.`1` or myAssembly.asm.`1`).

Usually, when saving PTC Creo creates a new file with the same name and extension, but with the version incremented of 1 unit. While this behavior is desiderable to easily retrive previous version of your files, is not suitable to store the data in a version control system (e.g. [Subversion](https://en.wikipedia.org/wiki/Apache_Subversion) or [Git LFS](https://git-lfs.github.com/)). In particular, in our repositories, we store only files that end with revision ".**1**".

We generally use the [Spekan Purge Tool](https://github.com/ami-iit/ami-commons/blob/master/tools/PurgeTool.zip) to easily **delete** all the files that have a revision smaller than the highest, and **rename** the highest to `".1"`.

**Note**:

PTC has a propietary PLM software (i.e. [Windchill](https://www.ptc.com/en/products/plm/plm-products/windchill)) to handle different file revision without having to manually rename the files, but until now, IIT has not purchased any license.
