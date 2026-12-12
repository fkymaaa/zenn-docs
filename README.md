# Zennの記事管理

## 記事の作成

### 記事の新規作成

```sh
npx zenn new:article
```

### 新規作成されたファイルの中身

```markdown
---
title: "" # 記事のタイトル
emoji: "😸" # アイキャッチとして使われる絵文字（1文字だけ）
type: "tech" # tech: 技術記事 / idea: アイデア記事
topics: [] # タグ。["markdown", "rust", "aws"]のように指定する
published: true # 公開設定（falseにすると下書き）
---

ここから本文を書く
```

## プレビュー

```sh
npx zenn preview # プレビュー開始
```

### 公開予約

```markdown
---
published: true # trueを指定する
published_at: 2050-06-12 09:03 # 未来の日時を指定する
---

ここから本文を書く
```

### 過去の公開日時で記事を公開

```markdown
published: true # true/falseどちらでもOKです
published_at: 2010-01-01 08:00 # 過去の日時を指定する
```
