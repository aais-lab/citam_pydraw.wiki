`availableColors` 関数は、このライブラリで使用可能な色の名前を確認するために使用します。利用可能な色の一覧を視覚的に表示したり、特定の色が使用可能かどうかをチェックしたりできます。

使用可能な色名は環境によって異なるため、使用前に確認することを推奨します。

## 使い方

```python
availableColors(colorname: str) # -> Window表示、もしくはコンソール出力
```

### 機能

- `colorname` 引数を指定しない場合、または `"all"` を指定した場合、使用可能なすべての色名とその色見本を新しいウィンドウに表示します。
- `colorname` に特定の色名（文字列）を指定した場合、その色が使用可能かどうかをコンソールに表示します。

### 引数
    | name | type | | 概要 | default |
    |:------|:---|:----|:-----|:----|
    | _colorname_ | str | 任意 | 確認したい色名 | "all" |

### 戻り値
    なし

## Sample

### 利用可能な色名と色見本を一覧で表示

```python
import citam_pydraw as cd

# 利用可能なすべての色を表示
cd.availableColors()
```
<img width="1182" height="769" alt="スクリーンショット 2025-09-10 16 09 18" src="https://github.com/user-attachments/assets/c88c2a41-f78d-4781-9f40-87133eb793c3" />

### 指定した色が利用可能かコンソールに表示

```python
import citam_pydraw as cd

# "red"が使用可能か確認
cd.availableColors("red")
# -> redは使用可能です

# "skyblue"が使用可能か確認
cd.availableColors("skyblue")
# -> skyblueは使用できません

# "grayishblue"が使用可能か確認
cd.availableColors("grayishblue")
# -> grayishblueは使用できません
```
