# Windows Setup Memo

## フォントのインストール

- [IBM-Plex-Sans](https://github.com/IBM/plex/releases)
- [HackGen](https://github.com/yuru7/HackGen/releases)
- [InGenUI](https://github.com/yuru7/InGenUI/releases)
- [PlemolJP](https://github.com/yuru7/PlemolJP/releases)
- [UDEVGothic](https://github.com/yuru7/udev-gothic/releases)


## Windows 設定

[システム設定](./apps/windows_system.md)


## 各種アプリのインストール・設定

Windows11以降であればWinGetは標準でインストールされているはず。
もし未インストールであれば [Microsoft Store](https://apps.microsoft.com/detail/9nblggh4nns1) からインストールしておく。

### ブラウザ等

- [Chrome](https://www.google.com/chrome/)
    - [プロファイル設定](./apps/chrome.md)
- [Firefox](https://www.firefox.com/ja/)
    - [`about:config`などを設定](./apps/firefox.md)
- [Dropbox](https://www.dropbox.com/home)
- [ThunderBird](https://www.thunderbird.net/ja/)
    - [Thunderbird のデータを新しいコンピューターに移動する | Thunderbird ヘルプ](https://support.mozilla.org/ja/kb/moving-thunderbird-data-to-a-new-computer?redirectslug=moving-thunderbird-data-new-computer&redirectlocale=ja)
    - [アドオン設定](./apps/thunderbird.md)


### ツール

#### ■ [xefm](https://github.com/crftwr/xefm/)

[Microsoft store](https://apps.microsoft.com/detail/9PK2X44W810V?hl=neutral&gl=JP&ocid=pdpshare)

```
uv tool install xefm
```


#### ■ PowerShell

https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.5

```
winget install --id Microsoft.PowerShell --source winget
```


#### ■ git

https://github.com/settings/emails で `@users.noreply.github.com` のメールを確認して設定する。

```
winget install -e --id Git.Git
git config --global user.name AWtnb
git config --global user.email （メールアドレス）
git config --global init.defaultBranch main
```

#### ■ gh

```
winget install -e --id GitHub.cli
gh extension install kawarimidoll/gh-q
```

#### ■ ghq

```
winget install -e --id x-motemen.ghq
git config --global ghq.user AWtnb
```


#### ■ uv / ty / ruff

```
winget install -e --id astral-sh.uv
winget install -e --id astral-sh.ty
winget install -e --id astral-sh.ruff
```


#### ■ ueli

```
winget install -e --id OliverSchwendener.ueli
```



#### ■ [Martchus/syncthingtray](https://github.com/Martchus/syncthingtray)


```
winget install Martchus.syncthingtray
```

- [設定](./apps/syncthing.md)


#### ■ [CorvusSKK](https://nathancorvussolis.github.io/)


```
winget install -h corvusskk -s winget
```

- [設定](./apps/corvusskk.md)


#### ■ [SumatraPDF](https://www.sumatrapdfreader.org/download-free-pdf-viewer)

```
winget install -e --id SumatraPDF.SumatraPDF
```

- [設定](https://github.com/AWtnb/SumatraPDF-setting)


#### ■ [Everything](https://www.voidtools.com/downloads/)

```
winget install -e --id voidtools.Everything
winget install -e --id voidtools.Everything.Cli
```

- 設定ファイルの場所は `AppData\Roaming\Everything\Everything.ini`


#### ■ Obsidian

```
winget install -e --id Obsidian.Obsidian
```

#### ■ PowerToys

```
winget install -e --id Microsoft.PowerToys
```

- 設定ファイルの場所は `%USERPROFILE%\Documents\PowerToys\Backup`



### その他

#### ■ scoop

```PowerShell
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
scoop bucket add extras
```

#### ■ [Mery](https://www.haijin-boys.com/)

[設定](https://github.com/AWtnb/mery-macros) `ghq get https://github.com/AWtnb/mery-macros`


#### ■ [keyhac](https://github.com/crftwr/keyhac/)

[Microsoft store](https://apps.microsoft.com/detail/9P8H1PG6PRHH?hl=neutral&gl=JP&ocid=pdpshare)

- [設定](https://github.com/AWtnb/keyhac-config) `ghq get https://github.com/AWtnb/keyhac-config`





