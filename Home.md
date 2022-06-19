# BreakBlock Wiki

## 参考資料
- https://github.com/frankkopp/Tetris/blob/master/2009%20Tetris%20Design%20Guideline.pdf

## コーディングスタイル

### class vs struct

#### class

class を使うときは以下を満たす

* コンストラクタを定義する
* アクセス指定子をを明示する

#### struct

struct を使うときは以下を満たす

* コンストラクタを定義しない
* デストラクタを定義しない
* アクセス指定子を書かない
* 継承しない
