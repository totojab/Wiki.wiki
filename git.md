Git
========== 
Git est un contrôleur de version. 

##Links
[Web tutorial 1](https://www.atlassian.com/git/tutorials)  
[Youtube tutorial](https://www.youtube.com/watch?v=1ffBJ4sVUb4)  
[Git Documentation](https://git-scm.com/documentation)  


##Basic commands

```git init``` : initialize a new repo on your computer. Only after that command you can use the following ones.

```git config``` : to configurate git
```
git config --global user.name "Votre Nom Ici"
git config --global user.email "votre_email@votre_email.com"
```

```git help``` : opens the help on your terminal. If we enter the name of the command you are looking for, you will directly access to the help for this command.

```git status``` : Shows your repo's status. You can see which files are inside and the changes not staged.

```git add mypage.html``` : stages mypage.html

```git commit -m mymessage``` : commits your changes on your local repo, with the commit message "mymessage". It creates a new node, a new version of your work. 

```git branch mybranch``` : creates a new branch called "mybranch".

```git checkout mybranch``` : migrates to mybranch.

```git checkout -b mybranch``` : Creates a new branch called "mybranch" and makes it the active branch.

```git branch -d mybranch``` : Deletes mybranch.

```git merge``` : merges your branch into master.
 
```git push``` : Pushes online your modifs.

```git pull uptsream master``` : gets online's upstream version of master and stores it in your local repo.

```git remote add origin https://github.com/nomutilisateur/MonProjet.git``` : relie mon repo local avec le repo online.

```git stash``` : stashes any changes from the working directory since last commit. 
```git stash apply``` : restore stashed changes in the working directory.

##Revert changes
If the changes are already in the index, we can restore the index to the last commit using git reset:
```git reset HEAD somefile.txt```  restores a specific file from the index.

```git reset HEAD```  restore the whole index.

If you have already committed your changes, you can make use of git’s built-in "undo" command called git revert :
```git revert 068b9b9```