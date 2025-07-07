このセクションでは、千葉工業大学先進工学部知能メディア工学科の学生に対して公開しているPython環境構築手順に従って、citam_pydrawの仕様想定環境である学科の推奨環境構築手順を示します。

# 学科推奨環境の目的
学科の推奨環境の設定には以下の利点及び目的があります。
- ローカル環境を過度に汚染しない環境を構築すること
- 環境に由来するバグや動作不良の軽減
- 統一環境によるエラー対応の簡単

# 推奨環境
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
## 1. Homebrew