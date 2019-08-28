# Github Terminal
### The quickest way to make changes to many repos is by using the command line

## Software
* Terminal (mac default uses bash by default)
* iTerm (mac emulator uses zsh by default)
* Windows Command Prompt (windows default)
* Windows PowerShell

## Adding Github Shortcuts
You can certainly do this everytime you need to make a new commit if you like:
```
git status
git fetch
git merge
git add .
git commit -m "Button typo correction";
git push
```
but it's easier to do all this using bash shortcuts which do everything above in 1 command:
```
gs;gp;ga;gc "Button typo correction";gpp
```
##Github Bash Shortcut breakdown:
1. `gs;` - short for 'git status' + ';' which ends each command. this ```gs``` command is often just used by itself.
1. `gp;` - short for 'git pull' which is git fetch and merge combined. always do this first before ga or you will get merge conflicts. when this happens just change the default merge message to 'pull merge' to remind you to pull first next time.
1. `ga;` - short for 'git add .' which adds all modified or new files
1. `gc "Button typo correction";` - short for "git commit -m 'msg here'" you need to add a space after ```gc``` and put message in quotes ```"msg here";```  
1. `gpp` - short for 'git push' which sends updates to repo for others to pull down. no `;` is need b/c it's the last command

## Installing Bash Shortcuts on Mac
To use these shortcuts on the command line you need to add to your ~/.bash_profile (or ~/.bashrc file if you use that)


1. Create open your existing bash profile ```nano ~/.bash_profile``` or create a file with ```touch ~/.bash_profile;```
2. Add these shortcuts into bash profile:

```
#git
alias gs='git status'
alias gp='git pull'
alias ga='git add .'
alias gc='git commit -m '
alias gpp='git push'
alias gb='git branch'
alias gl='git log --oneline'
```

3. Tell bash to reload the profile using `bash source ~/.bash_profile`
4. Done. Now typing `gs` in a git repo should be the same as typing 'git status' but quicker.