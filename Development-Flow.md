The TAPAAL project uses github.com for code-hosting and bug management.

All developers are encouraged to get familiar with git and github.

TAPAAL uses a decentralized developer workflow with an automatic gatekeeper.
This means that it is not possible to directly push/commit to trunk and series branches. Instead, developers will create local branches and submit changes to the main branch via pull requests. When working with larger changes the TAPAAL development teams might use the [team TAPAAL Developers](https://github.com/TAPAAL-Developers) to share branches. 

The TAPAAL projects consist of a number of subprojects eg. TAPAAL GUI, verifypn etc. Each subproject is hosted in its own git repository. The following covers the basic workflow shared for all subprojects of TAPAAL.

# Working with Github
 
## Setup GIT

Before starting make sure that you are properly identified in git:
``` bash
git config user.name
git config user.email
```

This will show you your name and email as configured for git.
If this is not the case, please correct it by running the command:
``` bash
git config user.name "<YOUR NAME>"
git config user.email "<YOUR EMAIL>"
``` 
Make sure that the e-mail used is linked with your github profile.

Also make sure that you have setup a SSH key for accessing github. [Github Docs - Setup SSH Key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Make a fork & checkout the code

To get started on development we recommend that you start by creating a personal fork of the project you are working on. 
Goto the main github page for the subproject you are working on and select the fork button and select "Create Fork": 

![image](https://github.com/TAPAAL/TAPAAL/assets/1086483/e3d5ee2f-ddd3-47be-b045-9331aed74718)

In github locate and press the "Code" button: 

![image](https://github.com/TAPAAL/TAPAAL/assets/1086483/9b94faa7-6e34-4f64-97a4-a360d3e55f95)

Select SSH and copy the repo URL. 

On your local computer create a local checkout of the code by running: 

```
git clone <REPO-URL>
```

## Create a branch and start developing

Now you can create a branch by running: 
``` bash 
git checkout -c <BRANCHNAME>
```
You should always make sure that new branches from the main branch. To list local branch run `git branch` to change between branches use `git switch <branchname>`.

We suggest naming branches for bug fixes according to the bug/story number (eg fix-832652).

Now hack way.

## Before Committing 

Before committing remember to go through the following steps.
  - Check that the code still builds and tests passes (run gradlew build)
  - Check that TAPAAL still runs after changes (run gardlew run)
  - Check that the commit implements/fixes the feature/but it is meant to. A commit should be a complete and comprehensive patch to the system. Do not split up a change in many small commits.
  - Check that no new files are forgotten by running git status
  - Check that debug-code or other test changes are not included in the commit by running "bzr diff" and LOOK at the diff.
  - Now you are ready to commit.

Please avoid mixing features and refactorings in the same branches. Instead, split your refactoring out in a separate branch. Having a mixture of features and refactorings in the same branch makes it harder to resolve merge conflicts.

## Commiting 
When you create a commit for TAPAAL branch include the issue number of the bug or feature you are working on.
Make sure you changes are staged for commit by using `git add`

``` bash
git commit
```

Always remember to specify a meaningful commit message and to include the story/issue/feature number on all requests.

### Commit message 

The first line of the commit message is used summary and appears many places
as a summary of the commit. So a descriptive yet concise first line is
important. All commits should also include the issue number of the feature / bug you are working on. 

For trivial fixes only specify the first line.
For larger patches give a short and concise description in summary line.
Use a blank line before giving a longer description of the patch.

If you are fixing a bug, always remember to specify the bug number in the
commit message summary. Eg. "Fix for bug #1234".

Example commit message for bug (fictive):
```
Implemented check for verifyta version, fixes bug #1234

Added a function that check the verifyta executable version number before
verifyta is started. Added a wrapper function for call to verifyta, remember
to use this new wrapper function.
```

Example commit message for feature (fictive):
```
Added right-click menu to verify if location is reachable (#1234)

Allows you to click an location and select "Is reachable" and it 
will automatically create a run query to test if the location is 
reachable. 
```

In order to make the commit message look good, remember to break lines before
80 chars. (Std. width of a unix shell)

## Publish your changes

In order for others to see your branch you need to upload it to github. This is done using

``` bash
git push -u origin HEAD
```

The result of the push command will include a link that directly creates a pull request. You can also manually create the pull request from the [github UI](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

In the UI you should also link any issues related to the branch you are working on. If a issue id is used in a commit message it will automatically be linked. 

For larger changes, we recommend that you start by publishing your branch and create a Work-in-progress pull request. This way everyone can see you are working on an issue. When the work is done and ready click the "Ready for review" button. 

## Syncing changes
When creating a fork on github you create a copy of the full github repository. You will need to manually keep the main branch in sync with the main repo changes.

We normally talk about repos hosted at github.com/tapaal as *upstream* and your local fork as *origin*. To sync the main branch between origin and upstream we need to setup a new remote: 

```
git remote add upstream <REPO-URL>
```

After the remote is added you can pull changes from upstream to you fork: 

```
git switch main
git fetch upstream
git pull
```

You should never commit directly to the main branch of your fork. You can always restore the main branch by running 

``` bash 
git switch main
git reset --hard upsteam main
```  
*NOTICE:* this will delete all local changes to the branch.

## Getting your changes into TAPAAL

In order to get you to code into main you need to create a pull request. Make sure the pull request is marked as ready for review and allows the TAPAAL core team to update the branch option is checked. 

Also make sure the the title and description of the pull request makes it clear what changes are made and why.

After submitting a pull request an automatic workflow will run that makes sure that the code compiles and tests can still run. 
After this a developer of the TAPAAL dev team will review your changes. This might include comments and request for code changes, or they might themself add required code changes to your branch. 

After the review is approved (and including code changes), the pull request will be set to approved and will be pulled into main by the TAPAAL core team.

In order to get merged you commit need the following status:

  - The merge requested has the status approved
  - At least two people has set the status approved
  - No one has set the status reject
  - The request has a commit message
  - The Java code builds without errors after the merge

## Team work
All TAPAAL developers and regular contributor has access to the github [TAPAAL-Developers team](https://github.com/TAPAAL-Developers). 

When we working on a features that require contributions from several developers, we recommend you create your branch in the TAPAAL Developers team. This way other people in the TAPAAL developer team can do changes directly to the branch.

If you are not a member and want to be send us an email at tapaal@cs.aau.dk. 

To push to the TAPAAL Developer Team first setup a new remote: 

```
git remote add dev <REPO-URL> # Copy repo URL from the tapaal-developers page.
```

To push a branch to tapaal-developer team: 

```
git push -u dev HEAD 
```