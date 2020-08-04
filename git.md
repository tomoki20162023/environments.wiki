# gitの環境設定を追加していく

## Windows 10
* GitHub Desktopを利用中
* XDG_CONFIG_HOME=%CYGWIN_HOME%\\.config\\git\\ignore
    * Cygwinと共有している、git全体の除外設定

## Cygwin
* ${HOME}/.config/git/ignore
    * git全体の除外設定
* Windows側で使っているためXDG_CONFIG_HOMEをunset

```
# file
*.swp
```


## Ubuntu
* ${HOME}/.config/git/ignore

```
# file
*.swp
```
