# gitの環境設定を追加していく

---
## Windows 10
* GitHub Desktopを利用中
* XDG_CONFIG_HOME=%CYGWIN_HOME%\\.config
    * Cygwinと共有している、git全体の除外設定

---
## Cygwin
* ${HOME}/.config/git/ignore
    * git全体の除外設定
* Windows側で使っているためXDG_CONFIG_HOMEをunset

```
# file
*.swp
```

### git config
```
--system
alias.st=status
alias.co=checkout
alias.br=branch

--global
user.email=MAIL-ADDRESS
user.name=USERNAME
color.ui=auto
core.pager=LESSCHARSET=utf-8 less
core.quotepath=false
core.autocrlf=false
```
---
## Ubuntu
* ${HOME}/.config/git/ignore

```
# file
*.swp
```
