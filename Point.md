**Point**は、任意の座標位置に任意の大きさの点を描画するクラスです。


## 初期設定（コンストラクタ）
新しく**Point**クラスのインスタンスを生成し、任意の点を描画します。

**Syntax**:
```python
point = Point(x, y, size) #  -> Pointインスタンス
```
**戻り値**：新しく作成されたWindowインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| x | int, float | 必須 | 点を描画したいx座標 |  |
| y | int, float | 必須 | 点を描画したいy座標 |  |
| size | int, float | 必須 | 点の大きさ |  |

## 関数（メソッド）
***
### fill
すでに宣言されたPointインスタンスの塗りつぶし色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
point.fill(color) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 塗りつぶしの色 | |

Note:

塗りつぶしの色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

***
### noFill
すでに宣言されたPointインスタンスの塗りつぶしの色を取り消します。

Syntax:
```python
Point.noFill() # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：なし

Note：

塗りつぶしの色を取り消した場合、デフォルトの`Black(#0000000)`ではなく、**色なし**となり透明化されたのと同じ状態になります。
色の変更には`fill`メソッドを使用してください。

また、`noFill`メソッドはPointインスタンスの削除は行わないため、図形を削除する目的の場合は`delete`メソッドを利用してください。

***
### changeBasePoint
すでに宣言されたPointインスタンスの回転の中心点となる座標を変更します。

`changeBasePoint`メソッドを利用しない場合、回転の中心点は点の中心座標となります。

Syntax:
```python
Point.changeBasePoint(base_x, base_y) # -> 変更されたPointインスタンス
```
戻り値：変更されたPointインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| base_x | int, float | 必須 | 回転の中心に設定する | |

Note:

背景色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

***
### getInfo

呼び出されたWindowインスタンスに設定されている情報を出力します。

Syntax:
```python
window.getInfo() # -> Windowインスタンスに設定されている情報(dict)
```
戻り値：Windowインスタンスに設定されている情報(dict)

引数：なし

***
### show

このメソッドが呼び出されるまでに実行された、画像や文字の描画、イベント処理等による変更を反映したウィンドウを画面に表示します。

Syntax:
```python
window.show() # -> None
```
戻り値：None

引数：なし
