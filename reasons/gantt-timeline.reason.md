# gantt と timelineの理由

[判断ファイル](../references/gantt-timeline.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. gantt と timeline には、凡例が無い

1. （原因）gantt と timeline で色を分けた図を描いたが、どちらにも凡例は出なかった。（発生日：2026-11-21）

### 2. gantt の色は、`themeVariables` の決まった名前で変える

1. （原因）`themeVariables` を指定しない gantt は、section の背景が紫と黄になった。指定すると、指定した色になった。（発生日：2026-11-21）

### 3. gantt で、同じ section の棒を1行に並べるには `displayMode: compact` にする

1. （原因）`displayMode: compact` にすると、同じ section の、続けて置いた2本の棒が1行に並んだ。（発生日：2026-11-21）

### 4. gantt の軸と左の余白は、設定で整える

1. （原因）`axisFormat %m月` では「01月」と0が付いた。section の名前が長いと、既定の左の余白で切れた。（発生日：2026-11-21）

### 5. gantt は、置かれた所の幅で描かれる

1. （原因）幅を決めていない確かめ用のページで描いたら、gantt だけが幅0になった。幅を決めた所で描くと、正しく描けた。（発生日：2026-11-21）

### 6. timeline の色は、`theme: base` と `cScale0` 〜 で変える

1. （原因）既定の timeline は期間ごとに色が違い、`theme: base` と `cScale0` 〜 を指定すると、指定した色になった。（発生日：2026-11-21）

## 判断定数の理由

なし
