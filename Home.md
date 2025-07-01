
# 図形描画ライブラリ　citam_pydraw

# Overview

千葉工業大学 先進工学部 知能メディア工学科の第2セメスター「プログラミング言語基礎」及び第3セメスター「プロジェクト1」において使用される、Pythonの図形描画ライブラリです。
tkinterのWrapperで、[Processing](https://processing.org/)ライクに動作させることを目指して作成されました。

簡単な直線、多角形、楕円などの基本的な図形の描画、文字、画像の表示、音楽の再生、アニメーション表示が簡単な指定で可能です。

# Main Function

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

# Basic Usage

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

# Target User

基本的には大学1年生の後期「プログラミング言語基礎」です。
その後、大学2年生の前期科目「知能メディアプロジェクト1」、後期科目「知能メディアプロジェクト2」での使用も想定されていますが、メインとなる使用者は「プログラミング言語基礎」の受講者となります。

それぞれの使用場面について、それぞれに特徴があるので修正要求があった場合に優先するのは「知能メディアプロジェクト2」の受講者となります。

## それぞれの使用場面

### プログラミング言語基礎

講義の前半に、今回使用する関数の説明があり、その後、個人で課題に取り組みます。
教育補助員が課題に取り組んでいる間に循環し、不明点やエラーの解消、相談にのることがあります。

「どのような状態にするのか」は、課題として与えられ、それを再現しようと試みるという形式になります。

### 知能メディアプロジェクト1

グループワーク主体の講義です。
制作物そのものの出来や機能ではなく、作成するための体制やコミュニケーションを重視します。

4〜5人の班で、アナログ時計の企画・設計・制作を行います。
この際、分担されることが多いためグループ内で比較的プログラムに苦手意識がない人が使用する傾向があります。

企画されたアナログ時計の機能がライブラリの対応範囲を超える場合があるため注意が必要です。

### 知能メディアプロジェクト2

「知能メディアプロジェクト1」で作成した時計を個人作業で改善していく講義です。
ライブラリ開発者がTAを請け負ったことのない講義のため、詳細は不明です。判明し次第追記してください。

前期に使用していなかった人がプログラムを書くことになるため、環境構築において注意が必要です。

# Author

このライブラリは千葉工業大学 今野研究室13期生 山之内七穂が、指導教員である今野将教授の依頼を受けて作成しました。

2026年度までの改修・保守・管理は[山之内七穂](https://github.com/ClairdelunaEve)が担当し、それ以後17期生の誰かに引き継ぐ予定です。

# Licence

The source code is licensed 3-Clause BSD.
