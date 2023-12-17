## Creating an Issue
All software development in the repository is worked on as part of an "issue". Issues are a way of organizing the work that needs to be done in digestible chunks. The qualities of a good issue are as follows:
- A narrow scope
- A clear goal
- Independence from other issues
- A clear and concise description

## Working on an Issue
All work done on an issue will be done on a "branch" of the repository. If an issue does not already have a branch, one can be created from the issue page by clicking `create a branch` \
<img width="352" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/7e5bea46-37ac-4a96-8653-1fe0860bdfa9">

Before creating a branch, it is important to consider if work is ready to be done on the issue. If a branch is created and left alone, it will need to be rebased with `main` periodically. This is an unnecessary strain on development and should be avoided. 

Once a branch has been created, you are ready to begin work on the issue.

### Using Git to Navigate Branches
When many people are working on the same project, it would be difficult to have everybody work on the same file at the same time. Branches are a way of allowing one developer to change their own version of the repository without changing anything for anyone else. To begin working on a branch, first open a `GitBash` terminal in your repository folder. When you do this, you should see the name of your machine, the path of your directory, and a labelling of the branch you are currently working in. At first, this should say `main`.

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/3536baef-43ab-4bdc-b6c4-c8977b258b3d">

Note that you are not necessarily looking at the current version of `main`, but rather your local version of it. When using `git`, we always only see and operate on our own local copy of the server's version of the repository. In order to update your version of a particular branch, you run the command `git pull`

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/f9a314de-94b6-4232-8126-bde373aa9609">
 
Doing this will display all of the changes that have occurred since your last `pull`. In the example, you can see that a new branch had been created. We can access this branch by "checking it out". This is done by running a `git checkout` command followed by the name of the branch (when writing the name of the branch, remember that Tab complete is your friend).

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/4350ad43-50ad-47cd-a546-80711bf04d69">
 
Once you are in your branch, you are free to begin working in the repository. At any time, if you want to check on the status of your work, you can do this by running the command `git status` in your `GitBash` terminal.

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/71d7e050-a8b1-4f4e-b1d4-c666f6cb57e7">

Once you are ready for your work to be added to the repository, you commit your changes, along with a message describing (succinctly) what you have done. 

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/d02d4eda-407c-4f5a-8974-5776f9a3368e">

Here, the `-m` means that what follows is a commit message. Now that the changes have been committed, we are ready to propagate those changes to the `remote` version (currently your changes still only exist on your `local` version). To do this, run a `git pull`

<img width="1000" alt="image" src="https://github.com/Ryanthescion/JfaRmPG/assets/50933862/c41f38f5-0499-49d4-9d2b-bd9877374c6e">

## Creating a Pull Request
When you have completed work on an issue, it is time to make a `pull request`.

TO BE CONTINUED
