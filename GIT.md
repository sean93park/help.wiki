## Better LOG

From https://coderwall.com/p/euwpig/a-better-git-log

Add
```
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"
```

To use
```
git lg
```
or
```
git lg -p
```


