
`availableFonts` 関数は、このライブラリで使用可能なフォントの名前を確認するために使用します。利用可能なフォントの一覧を視覚的に表示したり、特定のフォントが使用可能かどうかをチェックしたりできます。

使用可能なフォントは環境によって異なるため、使用前に確認することを推奨します。また、フォント名の指定は正確である必要があります。

## 使い方

```python
availableFonts(fontname) # -> Window表示、もしくはコンソール出力
```

### 機能

- `fontname` 引数を指定しない場合、または `"all"` を指定した場合、使用可能なすべてのフォント名とそのフォント見本を新しいウィンドウに表示します。
- `fontname` に特定のフォント名（文字列）を指定した場合、そのフォントが使用可能かどうかをコンソールに表示します。

### 引数
| name | type | | 概要 | default |
|:------|:---|:----|:-----|:----|
| _fontname_ | str | 任意 | 確認したいフォント名 | `"all"` |

### 戻り値
なし

## 使用例

### 利用可能なフォント名とフォント見本を一覧で表示

```python
import citam_pydraw as cd

# 利用可能なすべてのフォントを表示
cd.availableFonts()
```
<img width="1538" height="1056" alt="スクリーンショット 2025-09-10 17 40 14" src="https://github.com/user-attachments/assets/0595e826-4586-474e-af49-822413b31ce2" />

### 指定したフォントが利用可能かコンソールに表示

```python
import citam_pydraw as cd

# "Arial"が使用可能か確認
cd.availableFonts("Arial")
# -> Arialは使用可能です

# "YuGothic"が使用可能か確認
cd.availableFonts("YuGothic")
# -> YuGothicは使用可能です

# "創英角ポップ体"が使用可能か確認
cd.availableFonts("創英角ポップ体")
# -> 創英角ポップ体は使用できません
```
