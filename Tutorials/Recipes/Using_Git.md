
# Using Git from GAMA to version and share models

To use Git in GAMA go to Views -> Other... -> Show View -> Other...



In the tree view that appears, select Git folder and click on Git Repositories

![Show View Window](resources/images/recipes/ShowViewWindow.png)


![Git Repositories](resources/images/recipes/GitRepositoriesView.png)




## Creating Local Repository

With Git you can easily create local repositories to version your work locally. First, you have to create a GAMA project (e.g *GitNewProject*) that you want to share via your local repository. 

After you have created your GAMA project, go to the Git Repository view and click on Create a new local Git repository. 

![Create New Local Git Repository](resources/images/recipes/CreateLocalGitRepository.png)

In the following window specify the directory for the new repository (select the folder of the created GAMA project in the last step - *GitNewProject* -), throught the button Browse...

![Select folder new local Repository](resources/images/recipes/SelectRepositoryFolder.png)

then hit the Create button.

![Create Button](resources/images/recipes/CreateRepositoryButton.png)

Now your local repository is created, you can add models and files into your GAMA project. As you  selected the folder of the new created GAMA Project, the repository will not be empty. So, it will be initialized with all the folders and files of the GAMA projet. Note the changed icons: the project node will have a repository icon, the child nodes will have an icon with a question mark.

![Create Button](resources/images/recipes/ChangedIcons.png)

Before you can commit the files to your repository, you need to add them. Simply right click the shared project’s node and navigate to Team -> Add to Index. 

![Add Ignore Commit from Menu](resources/images/recipes/AddIgnoreCommit.png)

After this operation, the question mark should change to a plus symbol.

![Icons Changed after add](resources/images/recipes/ChangeIconsAfterAddGit.png)

To set certain folders or files to be ignored by Git, right click them and select Team -> Ignore. The ignored items will be stored in a file called gitignore, which you should add to the repository. The last thing to do is commit the project by right clicking the project node and selecting Team -> Commit… from the context menu. In the Commit wizard, all files should be selected automatically. Enter a commit message and hit the Commit button. If the commit was successful, the plus symbols will have turned into repository icons.

![Icons Changed after add](resources/images/recipes/ChangeIconsAfterAddGit.png)



## Commit

## Adding Files


## Reverting Changes

### Revert via Compare

### Revert via Reset


## Cloning Repositories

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