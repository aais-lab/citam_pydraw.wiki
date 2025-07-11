このセクションでは、千葉工業大学先進工学部知能メディア工学科の学生に対して公開しているPython環境構築手順に従って、citam_pydrawの仕様想定環境である学科の推奨環境構築手順を示します。

# 学科推奨環境の目的
学科の推奨環境の設定には以下の利点及び目的があります。
- ローカル環境を過度に汚染しない環境を構築すること
- 環境に由来するバグや動作不良の軽減
- 統一環境によるエラー対応の簡単

# 推奨環境
知能メディア工学科ではMacを推奨PCとしています。

Homebrew + pyenv環境で、VSCodeをエディタとして利用することを推奨します。
- Homebrew
  - 環境構築時の最新
  - 管理下にpython-tk、pyenv、VSCodeを持つ
- PyEnv
  - Python 3.11.5以上を導入する
- VSCode
  - 公式サイトからではなくHomebrewで導入する
  - Python拡張機能をインストールして実行可能にする

# 自動環境構築
簡便に推奨環境を構築するためのサポートとして以下の環境をGitHubで公開しています。
- [自動ローカル環境構築用スクリプト PythonEnv_local](https://github.com/aais-lab/PythonEnv_local)
- [Docker環境構築用スクリプト PythonEnv_docker](https://github.com/aais-lab/PythonEnv_docker)

これらのリポジトリにあるスクリプトを利用した場合、citam_pydrawも自動的に導入されます。

また、.commandというMacOS系のスクリプトファイルを利用しているため、Macでのみ使用可能です。
他のOSを使用する場合やカスタマイズする場合は**手動環境構築**を参照してください。

# 手動環境構築
M1以降のMacでの導入を仮定して環境構築手順を示します。
## 1. Homebrewのインストールと環境設定
[Homebrew](https://brew.sh/ja/)はMacOSもしくはLinux用のパッケージ管理ソフトウェアです。
***
以下のコマンドをターミナルにコピー&ペーストして、Returnキーを押下して実行してください。Homebrewが導入されます。
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
実行中に`Password:`と表示された場合、パスワードの入力を要求されていますので、入力してください。

入力すると`Press RETURN/ENTER to continue or any other key to abort:`と表示されるのでReturnキーを押してください。

***

しばらくすると導入が完了し、次のようなフォルダパスを含む文字列が表示されます。
```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> /Users/xxx/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```
`/Users/xxx/.zprofile`の部分は個々で異なるので、自分のターミナルに表示されたものを実行してください。

> .zprofile（という設定用のファイル）に書き込む必要があるのですが、存在しない場合もあります。
> 念の為、次のコマンドを実行してから、ターミナルに表示されたコマンドを実行した方が安全です。
> ```bash
> touch ~/.zprofile
> ```
***
次のコマンドを実行し、バージョンが表示されれば、Homebrewの導入は完了です！
```bash
brew -v
```
## 2. python-tkとpyenvの導入
導入したばかりのbrewコマンドを使っていきましょう。
***
python-tkはこの後導入するPythonのバージョンに合わせる必要があります。
citam_pydrawが対応している動作確認済みバージョンは3.10系、3.11系、3.12系です。

次のコマンドを実行して、任意のPython-tkとpyenv、xzをインストールしてください。
```bash
brew install pythontk@3.x pyenv xz
```
> 例えば、Python 3.11.5をインストールしたい場合は次のようになります。
> ```bash
> brew install pythontk@3.11 pyenv xz
> ```

***
インストールが終わったら環境変数を設定する必要があります。
> brewのインストール時とは異なる`.zshrc`というファイルに書き込む必要がありますが、こちらもない場合があります。
> 念の為、次のコマンドを実行してから、ターミナルに表示されたコマンドを実行した方が安全です。
> ```bash
> touch ~/.zshrc
> ```
次のコマンドを1行ずつ実行しましょう。何も出力されませんが、それで正常です。
```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo 'export PATH="$PYENV_ROOT/bin:$PYENV_ROOT/shims:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
source ~/.zshrc
```
***
次のコマンドを実行し、バージョンが表示されれば、pyenvの導入は完了です！
```bash
pyenv -v
```
## 3. Pythonの導入
pyenvを使ってPythonをインストールしましょう。
***
インストールすることのできるPythonのバージョンは次のコマンドで確認できます。
```bash
pyenv install --list
```
***
いよいよPython本体を導入しましょう。

citam_pydrawが対応している動作確認済みバージョンは3.10系、3.11系、3.12系です。

次のコマンドを導入したいバージョンに合わせて変更し、実行してください。
```bash
pyenv install 3.xx.x
```
> 例えば、Python 3.11.5を導入する場合は次のようになります。
> ```bash
> pyenv install 3.11.5
> ```
インストールにはしばらく時間がかかります。
***
インストールが完了したら次のコマンドを実行してみてください。
行頭に*がついているものが現在アクティブなバージョンです。
```bash
pyenv versions
```
> アクティブバージョンを切り替えるためには次のコマンドを実行します。
> ```bash
> pyenv global 3.xx.x
> ```
***
次のコマンドを実行し、バージョンが表示されれば、Pythonの導入は完了です！Vが大文字であることに注意してください。
```bash
python -V
```
***
これで環境の導入は完了です！

続けてcitam_pydrawをインストールする場合は[[Installation (v2.0~)]]をご覧ください。