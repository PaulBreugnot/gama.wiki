
# Using Git from GAMA to version and share models

To use Git in GAMA go to Views -> Other... -> Show View -> Other...



In the tree view that appears click on Git Repositories

![Show View Window](resources/images/recipes/gitWithGama/ShowViewWindow.png)

## Creating Local Repository

With Git you can easily create local repositories to version your work locally. First, you have to create a GAMA project (e.g *GitNewProject*) that you want to share via your local repository. 

After you have created your GAMA project, go to the Git Repository view and click on Create a new local Git repository. 

![Create New Local Git Repository](resources/images/recipes/gitWithGama/CreateLocalGitRepository.png)

In the following window specify the directory for the new repository (select the folder of the created GAMA project in the last step - *GitNewProject* -), throught the button Browse...

![Select folder new local Repository](resources/images/recipes/gitWithGama/SelectRepositoryFolder.png)

then hit the Create button.

![Create Button](resources/images/recipes/gitWithGama/CreateRepositoryButton.png)

Now your local repository is created, you can add models and files into your GAMA project. As you  selected the folder of the new created GAMA Project, the repository will not be empty. So, it will be initialized with all the folders and files of the GAMA projet. Note the changed icons: the project node will have a repository icon, the child nodes will have an icon with a question mark.

![Changed icons](resources/images/recipes/gitWithGama/ChangedIcons.png)

Before you can commit the files to your repository, you need to add them. Simply right click the shared project’s node and navigate to Team -> Add to Index. 

![Add Ignore Commit from Menu](resources/images/recipes/gitWithGama/AddIgnoreCommit.png)

After this operation, the question mark should change to a plus symbol.

![Icons Changed after add](resources/images/recipes/gitWithGama/ChangeIconsAfterAddGit.png)

To set certain folders or files to be ignored by Git, right click them and select Team -> Ignore. The ignored items will be stored in a file called gitignore, which you should add to the repository.


## Commit

Now you can modify files in your project, save changes made in your workspace to your repository and commit them. You can do commit the projec by right clicking the project node and selecting Team -> Commit… from the context menu. In the Commit wizard, all files should be selected automatically. Enter a commit message and hit the Commit button. 

![Icons Changed after add](resources/images/recipes/gitWithGama/FirstCommitLocalRepo.png)

If the commit was successful, the plus symbols will have turned into repository icons.

![Icons Changed after commit](resources/images/recipes/gitWithGama/ChangedIconsAfterCommit.png)

After changing files in your project, a “>” sign will appear right after the icon, telling you the status of these files is dirty. Any parent folder of this file will be marked as dirty as well.

![Changes to commit](resources/images/recipes/gitWithGama/gitChangesToCommit.png)

If you want to commit the changes to your repository, right click the project (or the files you want to commit) and select Team => Commit… . Enter a commit message and click Commit to commit the selected files to your repository. 

## Adding Files

To add a new file to the repository, you need to create it in your shared GAMA project first. Then, the new file will appear with a question mark.

![New file added to project](resources/images/recipes/gitWithGama/AddNewFileGit.png)

Right click it and navigate to Team => Add to Index. The question mark will turn into a plus symbol and the file will be tracked by Git, but it is not yet committed. In the next commit, the file will be added to the repository and the plus symbol will turn into a repository icon. 

![Commit new added file](resources/images/recipes/gitWithGama/AddedFileCommitGit.png)

## Reverting Changes

If you want to revert any changes, there are two options. You can compare each file you want to revert with the HEAD revision (or the index, or the previous version) and undo some or all changes done. Second, you can hard reset your project, causing any changes to be reverted.

### Revert via Compare

Right click the file you want to revert and select Compare With -> HEAD Revision. This will open a comparison with the HEAD Revision, highlighting any changes done. You can revert several lines.  select the line you want to revert and hit the Copy Current Change from Right to Left button (in the toolbar). 

![Revert by Compare](resources/images/recipes/gitWithGama/RevertFilByCompareWith.png)

### Revert via Reset

To reset all changes made to your project, right click the project node and navigate to Team -> Reset… . Select the branch you want to reset to (if you haven’t created any other branches, there will be just one). Click the reset button. All changes will be reset to this branch’s last commit. Be careful with this option as all changes in your GamaProject will be lost.

![Revert by Reset](resources/images/recipes/gitWithGama/ResetGit.png)

## Cloning Repositories

To checkout a remote project, you will have to clone its repository first. Open the GAMA Import wizard: right click the User models node -> Import... -> Other...

![Import git project](resources/images/recipes/gitWithGama/ImportFromGit.png)

Select Git -> Projects from Git and click Next. 

![Import git project - Next](resources/images/recipes/gitWithGama/nextImportGitProject.png)

Select “Clone URI” and click next. 

![Repository URI](resources/images/recipes/gitWithGama/cloneURIGitProject.png)

Now you will have to enter the repository’s location. Entering the URI will automatically fill some fields. Complete any other required fields and hit Next (e.g, Authentification fields). If you use GitHub, you can copy the URI from the web page.

![Repository location](resources/images/recipes/gitWithGama/SourceGitRepositoryImport.png)

Select all branches you wish to clone and hit Next again.

![Branch Selection](resources/images/recipes/gitWithGama/ImportGitProjetBranchSelection.png)

Hit next, then choose a local storage location to save the repository in.

![Set local location](resources/images/recipes/gitWithGama/ImportProjectLocationNext.png)

To import the projects, select the cloned repository and hit Next. 

Select Import Existing Projects and hit Next. 

![Select a wizard to use](resources/images/recipes/gitWithGama/ImportProjectSelectWizardToUse.png)

In the following window, select all projects you want to import and click Finish.

![Select projects to import](resources/images/recipes/gitWithGama/ImportGitSelectProjects.png)

The projects should now appear in the Models Explorer. (Note the repository symbol in the icons indicating that the projects are already shared.)

![Imported projects](resources/images/recipes/gitWithGama/ImportedProjectsGit.png)


## Creating Branches

## Merge

## Resolving Conflicts

## Fetch and Pull 

## Push

## Synchronize

## History View

## Creating Patches

## Repository View

## Index



....
...
.