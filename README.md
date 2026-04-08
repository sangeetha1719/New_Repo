<!-- My first repo created in 4/8/2026 -->
# My First Repo

## Terminal Steps for creating a Repository
-- you will have to do these steps for every new project you wish to push to github
1.Open a terminal and make sure it is in the correct directory
2. Initialize repo, tell Gitbash to track. create repo only on Local
    - Terminal command `git init` -> git initialize
3. create the online repo to connect with. Go to github.com --> click `New_Repo`
4. Give it a name and hit `Create Repository`
5. copy git remote add origin https://github.com/sangeetha1719/New_Repo.git -> paste it in Vs terminal and hit enter
     - this command links your local repo to the remote destination
     - check this by running the command `git remote -v` shows a remote destination if you have one

## steps to make and commit a new version of your project:
1. `git add .` - add all files in this directory to a new project version.
   - ** this does not commit, it just stages changes , these changes can stil be over written **
2. `git commit -m "commit message"  - this command makes a comit and gives it a message

##  steps to push commits to github.com
1. `git push origin -u master` - pushes all commits to github
2. All subsequent pushes `git push`

##  vocab:
- `commit` - to save a version , you can commit locally , push commit to github.
- `push`  - to push commits to online repository