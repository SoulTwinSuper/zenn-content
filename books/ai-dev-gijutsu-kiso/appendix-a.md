---
title: "付録 A：テンプレート集"
---

# 付録 A　テンプレート集

「AIを使用したシステム開発の技法：基礎編」の付録 A。**そのまま、コピーして使える。** 実習システム（v02-kiso）の**実ファイル**を、載せている（確認日 2026-12-01）。**自分の環境に合わせて、直す。**

---

## A-1　依頼のひな形（第 4 章）

1 回の依頼。目的・成果物・受入基準・範囲・制約・品質。

```markdown
## 目的
（なぜ必要か。誰の、どんな困りごとか）

## 成果物
- （できあがるもの 1）
- （できあがるもの 2）

## 受入基準
- （〜のとき、〜になる）
- （〜のとき、〜になる）

## 範囲
- 触ってよい: （ファイル・フォルダ）
- 触らない: （DB の構造、他の機能、設定ファイル）

## 制約
- （既存の書き方に合わせる）
- （新しいライブラリを入れない）

## 品質
- （性能: 〜件で〜秒以内／方式／アルゴリズム: 全件走査しない／SQL: 1 回で取得）

## 進め方
- 先に、計画（変更するファイルと、手順）と、**処理のフローチャート**を示す。**承認してから、実装**
- 実装したら、テストを実行し、結果を示す
```

## A-2　指示ファイル `CLAUDE.md`（第 5 章）

AI に、毎回読ませる規則。**200 行以内。最重要を先頭に。**

```markdown
# ai-dev-handson 指示（AI への規則）

## 最重要
- **main に直接 push しない。** 作業ブランチ → PR → CI が全て成功 → 人がマージ（本番が壊れるため）
- **認証情報（.env など）を、読まない・出力しない。** 値が必要なら、人に依頼する
- **本番・確認環境への反映は、人の OK を得てから。** 勝手に実行しない

## 開発
- 変更の前後に、`ruff check .` と `pytest -q` を実行し、結果を示す
- 1 PR = 1 目的。差分は、人が読み切れる大きさに
- 既存の書き方に合わせる。新しいライブラリは、承認を得てから
- コミットの前に、`git branch --show-current` で現在のブランチを確認する

## 記録
- 問題を解決したら、`docs/records/issues/` に、ひな形どおり追記する（症状・根本原因・対処・確認・教訓）
- 設計・技術の選択は、`docs/records/decisions/` に、理由つきで記録する
- 日誌・会話の要約・反映の履歴は、`docs/records/templates/` のひな形を使う
- 記録に、認証情報・IP・個人情報を書かない

## 不明な点
- **推測で進めず、質問する。** 確認できていないことは、「未確認」と書く
```

## A-3　記憶のひな形（第 5 章）

1 件 1 ファイル。種類は、user／feedback／project／reference。

```markdown
---
name: deploy-order
description: 反映の順序（確認環境 → 人の OK → PR → 本番）
metadata:
  type: feedback
---

確認環境に先に反映し、人の OK を得てから PR、本番へ。
**理由:** 確認環境を飛ばして本番へ反映した事故があった。
**適用:** 反映の依頼を受けたら、この順序を守る。
```

## A-4　権限の設定 `.claude/settings.json`（第 3 章）

拒否・確認・許可。**書いたら、わざと試して、確かめる。**

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Bash(git push --force *)",
      "Bash(git push origin main *)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(docker compose *)",
      "Bash(ssh *)"
    ],
    "allow": [
      "Bash(pytest *)",
      "Bash(ruff *)",
      "Bash(git status)",
      "Bash(git diff *)"
    ]
  }
}
```

## A-5　実装問題のひな形（第 6 章）

問題を解決するたびに。

```markdown
## #{連番} {問題の要約}

- **発生日**: {日付}
- **フェーズ**: {どの作業の時か}
- **症状**: {利用者の目で、何が、どう見えたか}
- **根本原因**: {なぜ起きたか。直接の原因でなく、構造的な原因}
- **対処**: {何をしたか。コマンド・設定の変更。機密は書かない}
- **確認**: {直ったことを、どう確かめたか}
- **教訓**: {次から、何を規則にするか}
- **ファイル**: {変更したファイル}
```

## A-6　決定の記録のひな形（第 6 章）

設計・技術を選んだ時に。

```markdown
## {番号} {決めたこと（1 行）}

- **日付・決めた人**: {日付}、{名前}
- **背景**: {なぜ、決める必要があったか}
- **選択肢**:
  1. {案 A}: 利点／欠点
  2. {案 B}: 利点／欠点
- **決定と理由**: {なぜ、これを選び、他を捨てたか}
- **見直す条件**: {どんな時に、見直すか}
```

## A-7　日誌のひな形（第 6 章）

開始・終了・話題の切替で。

```markdown
# {日付} 業務日誌

## 経過
- {HH:MM} {何をしたか}

## 本日の成果
- {完成したもの、決まったこと}

## 残タスク（優先順）
1. {明日以降にすること}

## KPT
- **Keep（続ける）**:
- **Problem（問題）**:
- **Try（次に試す）**:
```

## A-8　反映の履歴のひな形（第 6 章）

反映するたびに。

```markdown
## {日付} — PR #{番号} {環境}（{版}）

| 項目 | 内容 |
|---|---|
| 変更の要約 | |
| マイグレーション | あり／なし（番号）|
| 確認 | 確認環境で、{誰が}、{何を}確認。CI: 全て成功 |
| 反映のコマンド | （機密を含まない）|
| 結果・戻し方 | |
```

## A-9　会話の要約のひな形（第 6 章）

話題が変わった時に。

```markdown
# 会話の要約 — {日付}

## {話題 1}
- 決まったこと:
- 未決・次にすること:
- 学んだこと:
```

## A-10　PR のひな形 `.github/pull_request_template.md`（第 7 章）

目的・変更の要約・確認方法・影響・AI の関与。

```markdown
## 目的
（なぜ、この変更が必要か）

## 変更の要約
-

## 確認方法
- [ ] ローカルで、`ruff check .` と `pytest -q` が通る
- [ ] （確認環境で、何を確認したか）

## 影響
- DB の変更（マイグレーション）: あり／なし
- 互換性:

## AI の関与
- AI が作成した範囲:
- 人が、全差分を読んだ: [ ]
```

## A-11　CI `.github/workflows/ci.yml`（第 7 章）

lint、テスト、ビルドの確認。**アクションの版は、書く時点の公式で確認する。**

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements-dev.txt
      - run: ruff check .
      - run: pytest -q

  docker-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker compose config -q
      - run: docker compose build
```

## A-12　公開前の機密検査 `scripts/check_publish.sh`（第 9 章）

全履歴を含む。**該当があれば、無効化・除去してから、公開する。**

```bash
#!/usr/bin/env bash
# 公開前の機密検査（全履歴を含む。このスクリプト自身は、検索の対象から除く）。該当があれば、内容を確認し、無効化・除去してから公開する。
# 使い方: bash scripts/check_publish.sh
# 自分で決めた語（個人のメールの一部、社名など）は、EXTRA に、| でつなげて指定する。
#   例: EXTRA='会社名|個人名' bash scripts/check_publish.sh
set -u
revs=$(git rev-list --all)
EXTRA="${EXTRA:-__none__}"
status=0

echo "== 1. IP アドレス（127.0.0.1 と 0.0.0.0 は、確認の上、許容）"
git grep -nIE '[0-9]{1,3}(\.[0-9]{1,3}){3}' $revs -- . ':!scripts/check_publish.sh' | grep -vE '127\.0\.0\.1|0\.0\.0\.0' && status=1

echo "== 2. 鍵・トークンの典型"
git grep -nIE 'ghp_|sk-[A-Za-z0-9]|AKIA|BEGIN (RSA|OPENSSH|PRIVATE)' $revs -- . ':!scripts/check_publish.sh' && status=1

echo "== 3. 個人のパス・指定した語"
git grep -nIE "C:\\Users\\|${EXTRA}" $revs -- . ':!scripts/check_publish.sh' && status=1

echo "== 4. コミットの作者情報（全て匿名か、目で確認）"
git log --all --format='%an <%ae>' | sort -u

echo "== 5. 追跡されている .env"
git ls-files | grep -E '(^|/)\.env($|\.)' | grep -v '\.env\.example' && status=1

if [ "$status" -eq 0 ]; then
  echo "結果: 該当なし（作者情報は、上の 4 を確認）"
else
  echo "結果: 該当あり。内容を確認し、無効化・除去してから公開する"
fi
exit 0
```
