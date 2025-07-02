**citam_pydraw**では簡単な直線、多角形、楕円などの基本的な図形の描画、文字、画像の表示、音楽の再生、アニメーション表示をサポートします。
また、マウスイベントやキーボードイベントを使用した、インタラクティブな描画も可能です。

tkinterのWrapperで、[Processing](https://processing.org/)ライクに動作させることを目指して作成されました。

千葉工業大学 先進工学部 知能メディア工学科の第2セメスター「プログラミング言語基礎」及び第3セメスター「プロジェクト1」において使用される、Pythonの図形描画ライブラリです。

## 主要な機能
citam_pydrawは、Pythonで実装されたビジュアルプログラミングライブラリです。

*シンプルな図形の描画：直線や円、四角形などの基本的な図形を簡単な指定で描画することができます。*

*画像の表示：PNG画像、JPEG画像を簡単にキャンバス内に描画することができます。*

*音楽の再生：音楽ファイルを簡単に読み込み、再生することができます。MacOSのみ対応です。*

*柔軟なイベントハンドリング：マウス操作やキーボード入力といったイベントに簡単に反応するアプリケーションを作成できます。*

## Installation

インストールガイドは次のページをご覧ください。
- v2.0以降：[[Installation (v2.0~)]]
- v2.0以前：[[Installation (~v1.5.6)]]

PyPIに登録し、`pip install citam_pydraw`で導入可能なのはv2.0以降です。それ以前のバージョンはGitHubから`clone`もしくはダウンロードし、ローカル環境に導入する必要があります。

## このマニュアルの構成
このwikiにはいくつかのセクションとマニュアルが含まれますが、ここでは**Users Guide**について扱います。

Users Guideは、citam_pydrawを活用するための情報を提供します。

- **[[クイックスタートガイド]]**：すぐにコードを書いて試したい方向けの簡単なチュートリアルです。
- **Installation**：インストールの方法や、インストール時の既知の問題について説明します。
- **Reference**：citam_pydrawで使用できる機能について詳細に解説します。
  - **Class**：クラスの機能と対応するメソッドの概要
  - **Function & Method**：呼び出し可能な関数と、クラスないメソッドの詳細
  - **Variables**：アクセス可能な変数や定数の詳細
  - **Setting**：イベントハンドラを設定するためのデコレータと、設定を変更/確認するための関数や定数の詳細
- **Error Handling**：送出される可能性があるエラーとその詳細

## Sample Code

```python

# v2.0以降
import citam_pydraw as cp

# v2.0以前
# import IP as cp

# ウィンドウの生成
window = cp.Window(width=400, height=400)
window.background(color(255,255,255)).title("図形の描画")

# 点の描画
cp.Point(x=100, y=100, size=5)

# 直線の描画
line = cp.Line(startX=150, startY=150, endX=180, endY=180)
line.lineWeight(lineWeight=5)

# ウィンドウの表示
window.show()

```