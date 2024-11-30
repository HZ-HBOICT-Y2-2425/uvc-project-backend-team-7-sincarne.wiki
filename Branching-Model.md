# Branches

## Main Branch (main) 

- The central branch for all ongoing development. 

- Features are merged into main as they are completed. 

- Prepares the foundation for pre-release or release branches. 

- This branch is not directly deployed to production. 

## Feature Branches (feature/\<feature-name>) 

- For developing individual features. 

- Created from main for isolating feature work. 

- Merged back into main after the feature is complete and reviewed. 

##  Pre-Release Branch (pre-release) 

- A branch for final testing and staging of release candidates. 

- Created from main when a set of features is ready for a release. 

-  Merged into main after successful testing. 

- Serves as the branch to prepare release branches. 

##  Release Branch (release) 

-  The deployable branch for production. 

- Commits represent the version 

- Created from the pre-release branch when a release is approved. 

- Only code destined for production is merged into this branch. 

- Allows easy rollback by switching to a previous commit. 

##  Hotfix Branches (hotfix/\<bug-name>) 

- For fixing critical production issues. 

- Created from the active release branch. 

- Changes are merged back into the current release. 

## Visualization 

![Sincarne-branching-model](https://github.com/user-attachments/assets/c21cfa74-0e01-49d6-9a2f-391c54c6bdc5)

# Rules

## Start Working on a Feature 

Each developer creates a branch from main for their task: 

Use descriptive names for branches 

 
## Collaborate and Test 

Work at your branch locally. 

Push changes to the remote repository for visibility and collaboration: 

 
## Create a Pull Request 

When the feature is complete, open a PR to merge into main. 

Team members review the PR, test the changes, and provide feedback. 


## Merge the Branch 

Once approved, merge the feature branch into main. 

Delete the feature branch after merging to keep the repository clean: 


## Create a Pre-Release Branch 

When a set of features is ready for staging, create a pre-release branch from main: 

Test the pre-release branch thoroughly in a staging environment. 

Fix any issues directly in the pre-release branch: 

## Create a Release Branch 

Once the pre-release branch is approved, create a release branch for production: 

Deploy the release branch to the production environment. 

Older release branches can serve as rollback points. 

## Handle Bugs  

For staging bugs, fix directly in pre-release 

After fixing, merge back into pre-release. 

For production bugs, create a hotfix/\<bug-name> branch from the current release branch: 

Fix, test, and merge the hotfix into both release and main: 

Delete the hotfix branch: 

 

## When Writing Commit Messages 

Add an apropreate prefix before the comment message:

 - `feat` – a new feature is introduced with the changes
- `fix` – a bug fix has occurred
- `chore` – changes that do not relate to a fix or feature and don't modify src or test files (for example updating dependencies)
- `refactor` – refactored code that neither fixes a bug nor adds a feature
- `docs` – updates to documentation such as a the README or other markdown files
- `style` – changes that do not affect the meaning of the code, likely related to code formatting such as white-space, missing semi-colons, and so on.
- `test` – including new or correcting previous tests
- `perf` – performance improvements
- `ci` – continuous integration related
- `build` – changes that affect the build system or external dependencies
- `revert` – reverts a previous commit