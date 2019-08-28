# Terminal Setup
Mac OX comes with Terminal installed in /Applications/Utilities/Terminal and is used to send commands to the computer bypassing the use of the MacOS Graphic User Interface (GUI). Why do this? Mostly, because it's quicker and there are many, many commands you can only do this way.

**Example:** Viewing list with folder sizes  
GUI: Finder > View: as List > View: Show View Options: [x] Calculate all sizes  
Terminal: ```ls -l```  _- typing 4 letters in terminal is much quicker_

## Getting Started with Terminal
1. Open /Applications/Utilities/Terminal
2. Terminal > Preferences   
   General: [x] New window with profile: Homebrew (or personal pref)  
   Profiles > Homebrew: [x] Default (click the Default button on Homebrew)  
   Profiles > Homebrew > Window > Window Size: [x] Columns: 125 Rows: 75 (makes default window larger, adjust as needed)  
3. Add to startup Mac > Preferences > Users & Groups > Login Items + /Applications/Utilities/Terminal (add to startup)

## Terminal Shortcuts
Bash is the default shell ($ = bash shell) and here is how to customize the commands.
1. $```nano /Users/$USER/.bash_profile
2. Add these shortcuts (omit those not used)
```
#dev
alias dev='cd /Users/$USER/Development ; ls -l'
alias c='clear'
alias l='ls -ahl'
alias ..='cd ..'
alias ...='cd ../..'
alias desk='cd ~/Desktop ; ls -l'

#git
alias gs='git status'
alias ga='git add .'
alias gb='git branch'
alias gl='git log --oneline'
alias gc='git commit -m '
alias gp='git pull'
alias gpp='git push'
la-dgt-001270:~ tjessup$ cat ~/.bashrc
#dev
alias deploy='scp ~/Desktop/file.txt dev@site.com:/dev/site.com/www/files'
alias dev='cd /Users/tjessup/Development/ ; ls -ahl'
alias dropbox='cd /Users/tjessup/Dropbox'
alias desk='open ~/Desktop'
alias dr='cd /Users/tjessup/Development/dev-ref' 
alias py='python -m SimpleHTTPServer'
##bash
alias sv='sudo vim'
alias c='clear'
alias cm='chmod -R 655'
alias ll='ls -ahl'
alias dt='cd ~/Desktop ; ls'
#alias scm664='sudo chmod -r 664' # default file perms
#alias sco='sudo chown -R tj:staff' # default folder owner:group
#alias cbp='cat ~/.bash_profile'
#alias sv='sudo vim' #$ sv "file to open"
#alias svbp='sudo vim ~/.bash_profile'
#alias sbp='source ~/.bash_profile'
alias d='cd'
alias l='ls -ahl --color=auto'
alias l='ls -l'
alias ..='cd ..'
alias ...='cd ../../../'
alias ....='cd ../../../../'
alias grep='grep --color=auto'
alias egrep='egrep --color=auto'
alias diff='colordiff'
alias ping='ping -c 3'
alias ports='netstat -tulanp'
#
##git
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m ' #$ gm "message here"
alias gam='git add -am ' #$ gcam "message here"
alias gca='git commit --amend --no-edit'
alias gcam='git commit -am'
alias gb='git branch'
#alias gcoh='git checkout HEAD' #$ gco "/path/filename"
alias gcob='git checkout -b' #$ gcob "branch name"
alias gl='git log --pretty=format:"%h - %an, %ar : %s"'
alias glg='git log --graph --oneline --decorate --all'
alias gp='git pull'
alias gpp='git push'
alias gd='git diff'
#alias gdc='git diff --cached'
#alias gcl='git clone'
```
3. Anytime the ~/.bash_profile or ~/.bashrc file is updated it must be reloaded by doing $```source /Users/$USER/.bash_profile ```
