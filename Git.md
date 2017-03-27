### Update your fork with the forked repo
git remote add upstream git@theRemoteForkedGitRepo.git
git fetch upstream
git merge upstream/master master

### push init local repo to remote url
git remote add origin http://giturl.of.youself  

### get current remote url and remote branch
git remote show origin

### config remote url
git remote set-url origin http://newgiturl.of.youself

### create a new local branch base on a remote branch
git checkout -b abranch origin/abranch  

### current branch set up to track remote branch abranch from origin
git branch -u origin/abranch

### 删除远程的branch
git push origin :your_branch_name 

### 删除远程的branch
git push origin --delete d_new_front_partner 

### ignore committed file’s modification
git update-index --assume-unchanged filename   
 
### basic push and pull
git pull origin yqwu   

git push origin yqwu

git checkout abranch

### merge master to abranch
git checkout abranch

git merge master  
### show recent commit summary
git show  
### show log about the id
git show commit_id  
### show all files about a commit
git show --pretty="format:" --name-only commit_id  

### show all commit summary
git log   
### show log of each commit and it’s committed message
git log --pretty=oneline  (oneline,short,full,fuller) 
### show log of each commit message and committed files
git log —-stat 
### to show log as formatter
git log --pretty=format:"%h - %an, %ar : %s” 
### to show committed tree
git log --pretty=format:"%h %s" -—graph 

### git Diff
git diff master dev filename    # compare the filename in master and dev branch, master as source, filename in dev is the new one
### check out specify file from other local branch
git checkout master -- filepath
### Exclude local file
If you ever want to ignore a file from git, but don't want to add it to the .gitignore file, you can do it on your local copy by adding it to the file ".git/info/exclude"

Setup an alias to do so, just add this to your .gitconfig file under the [alias] section
```
[alias]
exclude = !sh -c 'echo "$1" >> .git/info/exclude' -
```
Then you can execute:
```
git exclude SOME_FILE
```