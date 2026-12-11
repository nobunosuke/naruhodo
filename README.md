<p align="center">
  <img src="./assets/before-after.png" alt="Claude Code に同じ依頼を送って作ったページ。左はスキルなし、右は naruhodo を使ったもの" width="900">
</p>

# naruhodo（なるほど）

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

[English](./README.en.md)

AI に「〜を説明するページを作って」と頼むと、手順の説明や表が縦に並んだ、文章の多いページになりがちです。naruhodo は開いた瞬間に「なるほど」と分かる、図解が主役のページを作らせるスキルです。

上の画像は Claude Code に同じ依頼「ふるさと納税の仕組みを、知らない人に説明するページを HTML で作って」を送ってできた 2 つのページです。左はスキルなし、右は頭に `/naruhodo` を付けて送ったものです。どちらも CLAUDE.md・メモリ・設定が空の Claude Code で、モデルは Opus 5.5、エフォートは高です。

| | スキルなし | naruhodo |
|---|---:|---:|
| 図・グラフ | 1 | 7 |
| 本物の素材（ロゴ・申請書・サイトの画面） | 0 | 6 |
| 出典リンク | 1 | 15 |
| 作るのにかかった時間 | 2 分 20 秒 | 15 分 |

naruhodo は素材を集めて画面を確かめる分、時間が長くかかります。図・グラフの数は目で数えた値です。

<details>
<summary>ページ全体を見る</summary>
<p align="center"><img src="./assets/full-page.jpg" alt="2 つのページの全体" width="800"></p>
</details>

## naruhodo が AI にやらせること

- 図は中身に合わせて毎回ゼロから描く。カードに文章を置くだけで済ませない
- 文章は抑えて、補足はツールチップやトグルに入れる
- 素材は本物を取りに行く。人なら写真、サービスなら実際の画面、ロゴは公式サイトから、数字は一次ソースから
- 絵文字は使わない。アイコンは線画のものにする
- 渡す前に実際の画面を見て、崩れや読みにくさを直す

スキルの中身は [`skills/naruhodo/SKILL.md`](./skills/naruhodo/SKILL.md) の 20 行ほどです。

## 入れ方

### Claude Code のプラグイン

```text
/plugin marketplace add nobunosuke/naruhodo
/plugin install naruhodo@naruhodo
```

### npx skills add

```bash
npx skills add nobunosuke/naruhodo
```

Claude Code、Codex、Cursor など、スキルを読めるエージェントに入ります。

### Claude.ai（Web・デスクトップアプリ）

[naruhodo.zip](https://github.com/nobunosuke/naruhodo/releases/latest/download/naruhodo.zip) をダウンロードし、解凍せずに「設定」のスキルの画面からアップロードします。

## 使い方

名前を出して頼んだときだけ動きます。

```text
/naruhodo 新しい経費精算の流れを、チームに説明するページを作って
```

プラグインで入れたときは `/naruhodo:naruhodo` で呼びます。Claude のアーティファクトが使える環境ではアーティファクトで、使えない環境では HTML 1 ファイルで作ります。

## ライセンス

[MIT](./LICENSE)
