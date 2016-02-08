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


## Import SVN

for example, freertos from http://sourceforge.net/p/freertos/code/HEAD/tree/trunk/
* source url is svn://svn.code.sf.net/p/freertos/code/trunk
* fetch svn with base url not the `trunk` itself, as using `-s` option.
```
git svn -s svn://svn.code.sf.net/p/freertos/code freertos.svn
```
* create a repo in github.com homepage.
* add origin and push
```
git remote add origin git@github.com:sean93park/freertos.git
git push origin --all
git push origin --tags
```
* sync with svn
```
git svn rebase
git push origin --all
git push origin --tags
```



