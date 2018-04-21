We use a [Git](https://en.wikipedia.org/wiki/Git) version control system to easily share small files and setup related documentation (e.g. models and schematics).

In order to access a Git repository you need to have:

1. A Git client;

2. The URL that identifies the remote server folder;

3. If the repository requires credentials to access, be sure to have read/write rights;

### Git client
* In Windows, user-friendly and easy-to-use Git clients are [Sourcetree](https://www.sourcetreeapp.com/) or [Gitkraken](https://www.gitkraken.com/).
* In Linux environments, a user-friendly and easy-to-use Git client is [Gitkraken](https://www.gitkraken.com/).

### Git workflow

In general, when working with Git you can follow this basic workflow:
* [DISCARD](https://community.atlassian.com/t5/Sourcetree-questions/How-do-I-revert-a-file-in-SourceTree-or-Where-is-the-missing/qaq-p/111958) all unnecessary changes to your *local files and folders*;
* [PULL](https://confluence.atlassian.com/get-started-with-sourcetree/pull-changes-from-a-remote-repository-git-847359111.html) changes from the *remote server* to update your *local files and folders*;
* WORK (modify, delete, add) with your *local files and folders*;
* [COMMIT](https://confluence.atlassian.com/get-started-with-sourcetree/commit-and-push-a-change-git-847359114.html) and PUSH your *local files and folders* to the *remote server*.

Only the first time, when you create the local folder from the given URL, you have to perform a [CLONE](https://confluence.atlassian.com/sourcetreekb/clone-a-repository-into-sourcetree-780870050.html).

**Note**:  
Remember that it is a good practice to always add a **commit LOG MESSAGE** and perform frequent pull/push in order to avoid as much as possible [CONFLICTS](https://confluence.atlassian.com/bitbucket/resolve-merge-conflicts-704414003.html) between your *local copy* and the *remote server* files and folders.

### Git Cheat Sheet - Git from Command Line
![](https://github.com/loc2/loc2-commons/blob/master/src/git-cheat-sheet-large.png)

