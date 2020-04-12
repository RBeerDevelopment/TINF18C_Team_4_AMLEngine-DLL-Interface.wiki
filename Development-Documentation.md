# Branches
## Master Branch
This branch only contains finished releases and documents. Meaning that no work in progress or untested code, as well as no unfinished documents will be added to this branch. Changes to this branch will only be made after all changes are approved by all team members.

## Develop Branches
### Naming scheme: MOD\__module-number_\__module-name_
This project contains multiple develop branches, one for each module. Those branches will contain the most up-to-date and finished features. Testing will be done on this branch. Once the development for a module is finished, its develop branch can be merged into the master branch.

## Feature Branches
### Naming scheme: feature/_feature-name_
Feature branches are created for every new feature a developer works on. They are created from the respective develop branch of the module the feature is intended for. Each developer is responsible for their own feature branch. The developer can create a merge request, once the feature is implemented. The branch can then be merged and deleted after another developer reviewed all changes. Minor changes such as modifications to the _.gitignore_ or the _readme_ that don't have to be reviewed can be made without creating a new feature branch.

## Commits
Commit messages should be short and precise. They should summarize all changes made in the commit. Commit messages such as "test" or "stuff", are not allowed.

## Graph
________________________________________________ master<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\\_________________________________________________ MOD_010_ModuleName<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\\_______________________________/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\\_______________________ feature/HelloWorld

# Workflow
## Overview
1. A developer wants to implement a new feature. He creates a new feature-branch from the develop branch of the module he is trying to work on.
2. After the developer is finished implementing his feature he makes sure that his code is formatted according to our style guide and that it contains all necessary comments to make his code and his changes understandable. The developer should also consider changing or adding unit tests if necessary.
3. He then creates a merge request and assigns it to another developer. The other developer then reviews the code and merges the branch if he is happy with all the changes. If the reviewer is unhappy with the code or if the reviewer detects any flaws in the implementation, he leaves a comment letting the developer know, what is wrong and what needs to be changed. Minor errors such as formatting or spelling mistakes can also be fixed by the reviewer himself.

## Definition of done
A feature is considered done, if all of the following tasks have been completed
- The feature is implemented
- The implementation has been reviewed
- Tests were done and successful
- The feature has been merged into the develop branch

# Developer Setups
_`If there are specific and not obvious setup steps required to get the project to work on a local machine, please mention all of them here.`_

## <MOD.010>: C++ Wrapper

## <MOD.020>: JS Wrapper

## <MOD.030>: Console Application
_`No further setup informations are needed for the use with Visual Studio Community or Enterprise Edition.`_

# Style Guide
_tbd_