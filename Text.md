**Text**は、任意の座標に文字を描画するクラスです。

## 初期設定（コンストラクタ）
新しく**Text**クラスのインスタンスを生成し、任意の座標に文字を描画します。

**Syntax**:
```python
text = Text(text, x, y) #  -> Textインスタンス
```
**戻り値**：新しく作成されたTextインスタンス

**引数**：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| text | str | 必須 | 表示したいテキスト |  |
| x | int, float | 必須 | テキストを表示するx座標 |  |
| y | int, float | 必須 | テキストを表示するy座標 |  |


**Sample**:
```python
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 0 51 19" src="https://github.com/user-attachments/assets/3dd53817-f215-40a7-8777-8a1635f2dfbd" />

## 関数（メソッド）
***
### font
すでに宣言されたTextインスタンスのフォントおよび文字サイズを変更します。

`font`メソッドを使用しない場合、フォントはデバイスのデフォルトとしてtkinterが保持しているフォントで、文字サイズは20です。

Syntax:
```python
text.font(fontName, fontSize) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| fontName | str | 必須 | 使用するフォントのフォント名 | |
| fontSize | int | 必須 | 文字サイズ | |

Note:

文字サイズだけを変更したい場合、`fontName`を空白文字`""`で指定することで、フォントを変更せず文字サイズのみを変更することが可能です。

フォントのみを変更したい場合は、現在のフォントサイズを`fontSize`に指定してください。

また、使用可能なフォントは各環境によって異なります。使用可能なフォントは[[availableFonts]]関数で確認できます。

Sample:
```python
# フォントをImpactに、文字サイズを10に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.font("Impact", 10)

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 1 36 58" src="https://github.com/user-attachments/assets/4d281531-44ba-41ba-9663-5bfa69bfd5f2" />

***
### fill
すでに宣言されたTextインスタンスの文字色を変更します。

`fill`メソッドを使用しない場合、塗りつぶし色は`Black(#000000)`です。

Syntax:
```python
text.fill(color) # -> 変更されたTextインスタンス
```
戻り値：変更されたTextインスタンス

引数：
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| color | str | 必須 | 文字色 | |

Note:

文字色として使用できるのは色名(white,redなど)、カラーコード(#FFFFFF,#000000など)、[[color]]関数です。

使用可能な色名は[[availableColors]]関数で確認できます。

Sample:
```python
# 塗りつぶしの色を赤に変更
import citam_pydraw as cd

window = cd.Window(200, 200)
window.title("Textクラス")

text = cd.Text("テストテキスト", 100, 120)
text.fill("red")

window.show()
```
<img width="312" height="340" alt="スクリーンショット 2025-09-09 0 56 50" src="https://github.com/user-attachments/assets/b714596d-6f46-4e5f-a26d-937eaf3d8706" />

