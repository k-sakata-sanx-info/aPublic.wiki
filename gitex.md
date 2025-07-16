```bash
git config --global user.name "xname"
git config --global user.email "xname@example.com"
git config --global core.autocrlf false
git config --global core.quotepath false
git config --global color.ui auto
git config --global init.defaultBranch main
```

```ini
xconfig = !git --no-pager config --list --show-origin --show-scope
xed = !git config --global -e
alias = !git --no-pager config --global --get-regexp alias.
st = status -sb
sw = switch
br = branch
pwd = !git branch --show-current
lsb = !git --no-pager branch -vv
swc = !git switch -c $(git config user.work)/x$(date +%Y%m%d-%H%M%S)
xdevelop = !git branch -f develop origin/develop
xdevelop-log = !git log develop --oneline -n 10
xdevelop-merge = !git merge develop
xarchive = !f() { git branch -m \"$1\" \"$(git config user.archive)/$(date +%Y%m%d-%H%M%S)_${1##*/}\"; }; f
xlog = "!f() { git --no-pager log --no-merges --pretty=format:'%C(yellow)%h %C(blue)%ad%Creset %s %C(green)%an <%ae>%Creset' --date=format:'%Y/%m/%d %H:%M' --since='3 days ago' \"$@\"; }; f"
xlogme = "!git log develop..HEAD --author=\"$(git config user.email)\" --no-merges --pretty=format:'%C(yellow)%h %C(blue)%ad%Creset %s' --date=format:'%Y/%m/%d %H:%M'"
xmsg = !git log --author=$(git config user.email) --no-merges -1 --pretty=%
xdiff = !git --no-pager diff -U0
xgrep = !git --no-pager grep -n
xpush = !git --no-pager push --set-upstream origin HEAD
xpull = !git xfetch && git xreset
xfetch = !git fetch --all --prune
xreset = !git reset --hard $(git rev-parse @{upstream})
xresetall = !git for-each-ref refs/heads --format='%(refname:short) %(upstream:short)' | awk '$2 != \"\" && $1 !~ /^feature\\// { print \"git branch -f \"$1\" \"$2 }' | sh
xstash = !git stash push -m $(date +%Y%m%d-%H%M%S) $(git branch --show-current)
xstash-drop = !git stash list | tail -n +11 | cut -d: -f1 | tac | xargs -r -n 1 git stash drop
xclean = !git clean -df
xundo = !git reset --soft HEAD
xabort = !git merge --abort
xautocommit = "!git add -A && git commit -m \"Auto commit: $(date +'%Y-%m-%d %H:%M:%S')\""
xcode1 = !git ls-files --others --exclude-standard -z | xargs -0 -r code
xcode2 = !git diff --name-only -z | xargs -0 -r code
xcode3 = !git diff --cached --name-only -z | xargs -0 -r code
```