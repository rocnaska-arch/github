
**track folders by git**
 git init
 git config --global user.email "email"/u skip --global
 git config --list
 
 git status
  git flow ->
  write -> add -> commit

  git add file1,file2..
  git add . (all files) 

  git commit -m "message"

  git log ( )  

  git config --global core.editor "code --wait"

  put files to ignore in .gitignore
   if i want to keep folders(empty) keep the .gitkeep file
 

**Git branches**
git branch (shows which branch)
  head points to current branch
git branch branchname (create new brancj)
git switch branchname (switch )
git switch -c branchname (create branch and switch)
git checkout branchname  (switch) //widely used

**Merge**
git merge branchname (merging branchname into the current branch)

git branch -m <oldbranchname> <newbranchname>
git branch -d <branchname> (delete branch)

-----------------------------------------------

git diff (informative command)
git diff --staged
git diff <commithash1>..<commit hash id 2> (or same done for branch name as well)

git stash (used for temporry store when switching branches)
git stash save "name"
git stash list
git stash apply 
git stash pop

git tag <tagname>
git tag (all tags)

-------------------------------------------------------

**git rebase and reflog**

ensure u r on branch u want to rebase
git rebase branch

git reflog allows to history of commits and everything

git reset --hard <commit-hashid> ->id from reflogs
git reset --hard HEAD@{no of steps to go back}

**Github**

Generating SSH keys ( read documentation )

git remote -v (remote url settings - how many co nections)
git remote add origin <githublink>
               (name of remote repo)

git push origin main

git push -u origin main 
(this is setting up upstream
Push this branch AND remember where it should go next time)

First time:
git push -u origin main
After that:

You can just do:

git push

👉 Git already knows:

which remote → origin
which branch → main

**Open source**

fork then clone(git clone <url>)

contribute -> pull request

**Generating SSH keys**

ssh-keygen -b 4096 -t rsa (generating ssh keys inside .ssh folder)
then go for the .pub key copy and paste in github

ssh-keyscan github.com >> ~/.ssh/known_hosts (
  this add GitHub’s SSH host key to your system’s trusted list so your machine recognizes GitHub as a safe server)

then u can push code









