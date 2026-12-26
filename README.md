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
-  [Mery](https://www.haijin-boys.com/)
- [keyhac](https://github.com/crftwr/keyhac/)
    - [Microsoft store](https://apps.microsoft.com/detail/9P8H1PG6PRHH?hl=neutral&gl=JP&ocid=pdpshare)
-  [xefm](https://github.com/crftwr/xefm/)
    - [Microsoft store](https://apps.microsoft.com/detail/9PK2X44W810V?hl=neutral&gl=JP&ocid=pdpshare)

### ツール

[shanselman/winget-tui](https://github.com/shanselman/winget-tui)

```
winget install Hanselman.WingetTUI
```



#### main:

```
winget install --id Microsoft.PowerShell --source winget
winget install -e --id Git.Git

winget install -e --id GitHub.cli
gh extension install kawarimidoll/gh-q

winget install -e --id x-motemen.ghq

winget install -e --id astral-sh.uv
winget install -e --id astral-sh.ty
winget install -e --id astral-sh.ruff

winget install -e --id voidtools.Everything
winget install -e --id voidtools.Everything.Cli
```


■ git

- https://github.com/settings/emails で `@users.noreply.github.com` のメールを確認して設定する。

```
git config --global user.name AWtnb
git config --global user.email （メールアドレス）
git config --global init.defaultBranch main
```


■ ghq

```
git config --global ghq.user AWtnb
```


#### development:

```
uv tool install xefm
uv tool update-shell
```

```
winget install -e --id Microsoft.VisualStudioCode
winget install -e --id 7zip.7zip
winget install -e --id SmoothCSV.SmoothCSV
winget install -e --id XnSoft.XnView.Classic
winget install -e --id NickeManarin.ScreenToGif
winget install -e --id pnpm.pnpm
winget install -e --id dotPDN.PaintDotNet
winget install -e --id Nushell.Nushell
winget install -e --id ImageMagick.ImageMagick.Q16
winget install -e --id gerardog.gsudo
winget install -e --id JesseDuffield.lazygit
winget install -e --id ajeetdsouza.zoxide
winget install -e --id chrisant996.Clink
winget install -e --id DenoLand.Deno
winget install -e --id junegunn.fzf
winget install -e --id sharkdp.bat
winget install -e --id Terrastruct.D2
winget install -e --id GoLang.Go
winget install -e --id jftuga.less
winget install -e --id OpenJS.NodeJS
winget install -e --id vim.vim --custom "/addpath=1"
```

#### optional:

```
winget install -e --id nathancorvussolis.corvusskk

winget install -e --id OliverSchwendener.ueli

winget install -e --id SumatraPDF.SumatraPDF

winget install -e --id Obsidian.Obsidian

winget install -e --id Microsoft.PowerToys

winget install -e --id TrueHumanDesign.Diffinity

winget install -e --id SaeraSoft.CaesiumImageCompressor

winget install -e --id Martchus.syncthingtray

winget install -e --id Gyan.FFmpeg

winget install -e --id ksnip.ksnip
```


#### 各ツールの設定


■ [syncthing](./apps/syncthing.md)


■ [CorvusSKK](./apps/corvusskk.md)


■ Everything

設定ファイルの場所は `AppData\Roaming\Everything\Everything.ini`


■ PowerToys

設定ファイルの場所は `%USERPROFILE%\Documents\PowerToys\Backup`


