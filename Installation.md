# 導入方法

***

## 動作要件

### 推奨環境

- OS : Mac OS Ventura 13 以降
- Python : 3.10.5 以降
  - Pythonの標準ライブラリで動作（2025/04/16時点）
  - 内包しているtkinterが8.6以上である必要があります
  - Homebrew + pyenv環境では、Pythonのバージョンに対応したPython-tkが必要です
- その他環境
  - afplayが動作すること

MacBook等のローカル環境に環境構築をしたくない場合、Docker環境を用意しています。

[IPが導入されるPython環境(Docker版)](https://github.com/aais-lab/PythonEnv_docker)

ウィンドウシステムへのアクセス等がWindowsとMacでは異なるため、Windowsでの動作は保証しません。
詳細はリンク先リポジトリをご確認ください。

### 動作確認済み環境

#### Mac OS環境

- CPU : Intel, Apple Silicon
- OS : Mac OS Ventura 13, Sonoma 14, Sequoia 15
- Python : 3.10.5, 3.11.5, 3.12.2

#### Windows OS環境

- OS : Windows10, Windows11
- Python : 3.10.5, 3.11.5, 3.12.2
動作はしますが、完動ではなく、音楽ファイルの再生ができません。
今後可能であれば対応予定です。

#### Linux環境

- OS : Ubuntu 2024.4 LTS
- Python : 3.10.5, 3.11.5, 3.12.2

## インストール方法

1. gitからクローン、もしくはZIPのダウンロード
`git clone https://github.com/aais-lab/IntroductionPrograming-library.git`

2. ライブラリのフォルダへ移動して、`pip install .`
3. Successfully installed IP-x.x.xと表示されれば導入完了

今後、PyPlへの登録も検討中のため、導入手順には変化が生じる可能性があります。

## 既知の環境構築トラブル

### Python 3.10系を使用している場合

tkinter8.5がデフォルトで入っているようですが、[Pythonとtcl/tkの対応問題](https://www.python.org/download/mac/tcltk/)によって実行時にウィンドウが黒く表示される不具合が発生します。

```bash
import tkinter
tkinter.Tcl().eval('info patchlevel')
```

上記をPythonで実行するとtkinterのバージョンを確認することが可能です。

開発・動作確認環境と同様にbrew + pyenv環境の場合は

```bash
pyenv uninstall 3.10.x
brew install python-tk@3.10
pyenv install 3.10.x
```

でおおよその場合解決します。

### import IP 実行時にModuleNotFoundErrorが出て、エラー箇所がimport IP.IPの場合

他にも以下パターンは同様の原因です。
```
ModuleNotFoundError: No module named "IP.mouse"
ModuleNotFoundError: No module named "IP.keyboard"
```

パッケージのダウンロードもしくは展開時(zipでダウンロードした場合)にライブラリ内のIP.py等が欠損したことが原因です。
ダウンロードもしくは展開をやり直して、以下のファイルが全てあることを確認してください。
![IPファイル構成](https://github.com/aais-lab/IntroductionPrograming-library/assets/75377571/97f7fa3f-47e3-4e3f-8c2d-8a0ccf99f1ad)