**citam_pydraw**では簡単な直線、多角形、楕円などの基本的な図形の描画、文字、画像の表示、音楽の再生、アニメーション表示をサポートします。
また、マウスイベントやキーボードイベントを使用した、インタラクティブな描画も可能です。

tkinterのWrapperで、[Processing](https://processing.org/)ライクに動作させることを目指して作成されました。

千葉工業大学 先進工学部 知能メディア工学科の第2セメスター「プログラミング言語基礎」及び第3セメスター「プロジェクト1」において使用される、Pythonの図形描画ライブラリです。

## Main Function
citam_pydrawがサポートする範囲は以下のとおりです。
- 基本的な図形の描画
  - 直線
  - 三角形
  - 四角形（正方形、任意の四角形）
  - 楕円
  - 点
  - 円弧
- 文字表示
- 画像の表示
- 音楽ファイルの再生
- 任意の図形等のアニメーション表示
- マウス、キーボードのイベントで描画

## Installation

インストールガイドは次のページをご覧ください。
- v2.0以降：[[Installation (v2.0~)]]
- v2.0以前：[[Installation (~v1.5.6)]]

PyPIに登録し、`pip install citam_pydraw`で導入可能なのはv2.0以降です。それ以前のバージョンはGitHubから`clone`もしくはダウンロードし、ローカル環境に導入する必要があります。

## Basic Usage

```python

# v2.0以降
from citam_pydraw import *

# v2.0以前
# from IP import *

# ウィンドウの生成
window = Window(width=400, height=400, backgroundcolor=color(255,255,255))
window.title("図形の描画")

# 点の描画
Point(x=100, y=100, size=5)

# 直線の描画
line = Line(startX=150, startY=150, endX=180, endY=180)
line.lineWeight(lineWeight=5)

# 三角形の描画
triangle = Triangle(200,200,250,250,150,250)
triangle.outlineWidth(5)
triangle.noFill()

# 正方形の描画
rectangle = Rectangle(5,300,50,80)
rectangle.outlineFill(color(255,0,0))
rectangle.outlineWidth(5)
rectangle.noFill()

# 任意の四角形の描画
quad = Quad(100,300,150,270,200,300,150,350)
quad.outlineFill(color(255,0,0))
quad.outlineWidth(5)
quad.noFill()

# 楕円の描画
ellipse = Ellipse(300,100,80,50)
ellipse.outlineFill(color(255,0,0))
ellipse.outlineWidth(5)
ellipse.fill(color(0,0,255))

# 円弧・扇形の描画
arc = Arc(100,100,180,180,90,90)
arc.outlineFill(color(255,0,0))
arc.noOutline()
arc.fill(color(0,255,0))

# ウィンドウの表示
window.show()

```