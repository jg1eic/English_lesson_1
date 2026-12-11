# English_lesson_1

中学1年生向けの英語練習アプリ「ならべかえ英作文」です。日本語を見て、単語カードをタップして英文を作ります。
教科書（NEW CROWN 1）の Lesson 1〜9 に合わせて、Lesson ごとに練習できます。

- 最初の画面で Lesson をえらび、Part・否定文・疑問文・苦手だけ、で絞り込めます
- 「まとめ」をえらぶと、全 Lesson からまぜて出題します
- 問題は全部で 243 問。記録（今日の回数・苦手な問題）は、使っている端末のブラウザ内にだけ保存されます
- サーバー不要。`index.html` を開くだけで動きます

## Lesson ごとの URL

`…/index.html#L1` 〜 `#L9` で、その Lesson を直接開けます（`#all` はまとめ）。
今習っている Lesson をスマホのホーム画面に追加しておくと便利です。

| Lesson | タイトル | 文法 |
|---|---|---|
| 1 | About Me | be動詞・一般動詞（I / you）、What ～? |
| 2 | My Hero | can |
| 3 | My Treasure | is、what、who、him / her |
| 4 | My Summer Plans | went / ate / saw / enjoyed -ing、want to |
| 5 | Ms. Brown's Family | 3人称単数現在形、Whose ～? |
| 6 | School Life in the U.S.A. | 現在進行形、Which ～? |
| 7 | Athletes with Spirit | 一般動詞の過去形 |
| 8 | Discover Japan | was / were、過去進行形、look ～ |
| 9 | Emergency Food | will / be going to |

## 問題を追加・修正する

問題は `lessons/lesson1.js` 〜 `lesson9.js` に Lesson ごとに入っています。1行が1問です。

```
[番号, Part, '日本語', '英文（句読点なし）', '句読点', '肯定/否定/疑問', [ひっかけ単語], [別解], 'ヒント']
```

例：`[1,1,'彼は速く走ることができます。','He can run fast','.','肯定',['runs'],[],'can のあとの動詞は形を変えません。']`

番号は同じ Lesson の中で重ならないようにしてください（記録のIDに使っています）。

## スマホで使う（GitHub Pages）

1. リポジトリの Settings → Pages を開く
2. Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にして Save
3. 数分後に表示される URL をスマホで開く
