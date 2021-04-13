# `.bashrc`

```
# .bashrc

# Source global definitions
if [ -f /etc/bashrc ]; then
        . /etc/bashrc
fi

# Uncomment the following line if you don't like systemctl's auto-paging feature:
# export SYSTEMD_PAGER=

# User specific aliases and functions

# Colors
bold='';
reset="\e[0m";
black="\e[1;30m";
blue="\e[1;34m";
cyan="\e[1;36m";
green="\e[1;32m";
orange="\e[1;33m";
purple="\e[1;35m";
red="\e[1;31m";
violet="\e[1;35m";
white="\e[1;37m";
yellow="\e[1;33m";

function sos_test {
  # TODO - add color
  if ps aux | grep showoff | grep -v grep > /dev/null ; then
    echo "▲"
  else
    echo "▼"
  fi
}

PS1=$'\\[\\033]0;\\W\\007\\]\\[\E[1m\\]\\n\\[\E[38;5;166m\\]\\u\\[\E[97m\\] at \\[\E[38;5;136m\\]\\h\\[\E[97m\\] in \\[\E[38;5;64m\\]\\w\\n\\[\E[97m\\]$(sos_test) $ \\[\E(B\E[m\\]'
PS2=$'\\[\E[38;5;136m\\]\206\222 \\[\E(B\E[m\\]'
PS4='+ '



# Add RVM to PATH for scripting. Make sure this is the last PATH variable change.
export PATH="$PATH:$HOME/.rvm/bin"

alias sos='nohup showoff serve -p 8080 &'
alias gsho='git push origin'
alias gllo='git pull origin'
alias gs='git status'
alias ga='git add .'
alias gco='git checkout'
alias gc='echo "Use gcd(dan) or gck(kyle) to commit!"'
#alias gc='git commit'
alias gcd='git -c "user.name=iversond" -c "user.email=dan@psadmin.io" commit'
alias gck='git -c "user.name=kbens" -c "user.email=kyle@psadmin.io" commit'

alias findsos='ps aux | grep showoff'
alias killsos='kill -9 `pgrep ruby`'

alias tf='terraform'
alias tfp='terraform plan'
alias tfa='terraform apply'
alias tfd='terraform destroy'
```

# `.bash_profile`

```
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs

PATH=$PATH:$HOME/.local/bin:$HOME/bin

export PATH

[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm" # Load RVM into a shell session *as a function*

# ► ○
echo "    _                       _    "
echo " __/ \_____________________/ \__ "
echo "(__   _____________________   __)"
echo "   | |                     | |   "
echo "   | |     showoff box     | |   "
echo "   | |    .............    | |   "
echo "   | |                     | |   "
#echo " __| |_____________________| |__ "
#echo "(__   _____________________   __)"
#echo "   | |                     | |   "
printf '%-21s\n' $(cd ~ && ls -1) | sed 's/^/   | | /' | sed 's/.$/| |/'
echo " __| |_____________________| |__ "
echo "(__   _____________________   __)"
echo "   \_/                     \_/   "
echo ""
```