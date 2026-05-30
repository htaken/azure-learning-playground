# Azure Learning Playground

> 単なる資格勉強用メモではなく、**Azure を学ぶための環境そのものを自作したポートフォリオ**です。
> AZ-900 の試験範囲を体系化しつつ、Microsoft Learn MCP Server と Claude Code を組み合わせて、
> 公式ドキュメントを参照しながら学び・手を動かし・就活で語れる成果物に育てることを目的にしています。

---

## 目次

- [このリポジトリの目的](#このリポジトリの目的)
- [学習対象](#学習対象)
- [AZ-900 試験範囲との対応](#az-900-試験範囲との対応)
- [リポジトリ構成](#リポジトリ構成)
- [Microsoft Learn MCP Server の使い方](#microsoft-learn-mcp-server-の使い方)
- [Claude Code での推奨ワークフロー](#claude-code-での推奨ワークフロー)
- [毎日の学習ルーティン](#毎日の学習ルーティン)
- [課金リスクへの考え方](#課金リスクへの考え方)
- [就活での説明例](#就活での説明例)
- [次のステップ](#次のステップ)

---

## このリポジトリの目的

Azure を「なんとなく触ったことがある」状態から、**体系立てて説明でき、安全に手を動かせる**状態に引き上げるための学習基盤です。具体的には次の 3 つを同時に満たすことを狙っています。

1. **体系化** — AZ-900 の試験範囲を章ごとに整理し、用語・概念・実務をつなげる。
2. **再現性** — Claude Code と Microsoft Learn MCP Server で、いつでも公式情報に基づいて学び直せる。
3. **証跡化** — 学習の過程・ハンズオン・気づきをリポジトリに残し、就活で「環境ごと作りました」と語れる形にする。

「資格のための暗記」で終わらせず、**研究活動（Azure VM / Azure ML / Blob Storage）と接続した実用知識**にすることを重視しています。

---

## 学習対象

| フェーズ | 対象 | このリポジトリでの扱い |
| --- | --- | --- |
| 現在 | **AZ-900: Microsoft Azure Fundamentals** | `docs/az-900/` で体系化、`docs/hands-on/` で実践 |
| 次 | **AZ-104: Azure Administrator** | ロードマップに拡張枠を用意（`docs/roadmap.md`） |
| 将来 | **Azure AI Engineer (AI-102)** | Azure ML / OpenAI Service を研究と接続して拡張 |

> このリポジトリは AZ-900 を起点に、上位資格・AI 領域へ**増築できる土台**として設計しています。

---

## AZ-900 試験範囲との対応

AZ-900 は大きく 3 つのスキル領域で構成されます（比率は Microsoft の出題ガイドの目安）。本リポジトリの章と次のように対応します。

| AZ-900 スキル領域 | 出題比率の目安 | 対応する章 |
| --- | --- | --- |
| クラウドの概念 (Cloud concepts) | 25–30% | `01-cloud-concepts.md` |
| Azure のアーキテクチャとサービス | 35–40% | `02-azure-architecture.md` / `03-compute.md` / `04-networking.md` / `05-storage.md` / `06-identity.md` |
| Azure の管理とガバナンス | 30–35% | `07-security.md` / `08-cost-management.md` / `09-governance.md` |

> 出題比率は改訂されることがあります。**必ず Microsoft Learn の最新の試験ガイドで確認**してください（→ `prompts/mcp-research.md`）。

---

## リポジトリ構成

```txt
azure-learning-playground/
  README.md                  ← このファイル
  docs/
    roadmap.md               ← 3段階の学習ロードマップ
    az-900/                  ← 試験範囲を章ごとに体系化
      00-overview.md
      01-cloud-concepts.md
      02-azure-architecture.md
      03-compute.md
      04-networking.md
      05-storage.md
      06-identity.md
      07-security.md
      08-cost-management.md
      09-governance.md
      10-practice-notes.md   ← 模試・間違いノート
    hands-on/                ← 課金事故を防ぐ前提の実践手順
      vm-basics.md
      storage-basics.md
      networking-basics.md
      cost-checklist.md
    interview/               ← 就活で語るための素材
      cloud-story.md
      azure-project-summary.md
  prompts/                   ← Claude Code で再利用するプロンプト
    azure-tutor.md
    quiz-generator.md
    mcp-research.md
    daily-study.md
  scripts/                   ← 確認用の az CLI スニペット置き場
    README.md
  .gitignore
```

---

## Microsoft Learn MCP Server の使い方

[Microsoft Learn MCP Server](https://learn.microsoft.com/training/support/mcp) は、Microsoft Learn / Azure 公式ドキュメントを Claude Code から直接検索・取得できる MCP サーバーです。**学習内容を常に一次情報（公式ドキュメント）で裏取りする**ために使います。

### セットアップ（Claude Code）

Claude Code に MCP サーバーを追加します（HTTP トランスポート）。

```bash
# プロジェクトスコープで追加する例
claude mcp add --transport http microsoft-learn https://learn.microsoft.com/api/mcp
```

追加後、Claude Code 内で接続状況を確認します。

```bash
/mcp
```

`microsoft-learn` が `connected` になっていれば準備完了です。

> 接続名やエンドポイントは公式の最新案内が優先です。うまく繋がらない場合は `prompts/mcp-research.md` の冒頭に従い、Claude Code に「Microsoft Learn MCP の現在の正しい登録方法を公式で確認して」と依頼してください。

### 使う場面

- 用語や概念の**定義を一次情報で確認**したいとき
- サービス間の違い（例: Blob vs File、VPN Gateway vs ExpressRoute）を**比較**したいとき
- 試験範囲の最新の比率・名称（例: Azure AD → **Microsoft Entra ID**）を**確認**したいとき
- ハンズオン手順が**現行 UI / CLI と合っているか**を裏取りしたいとき

### 原則

- このリポジトリの記述と公式が食い違ったら、**公式を正**とし、該当ファイルを更新する。
- まとめには**参照したページの URL を残す**（後から自分で再確認できるように）。

---

## Claude Code での推奨ワークフロー

このリポジトリは Claude Code から `prompts/` を呼び出して回すことを前提にしています。

1. **テーマ決め** — `prompts/daily-study.md` を読み込ませ、今日の 1 テーマを決める。
2. **インプット** — `prompts/azure-tutor.md` で、章に沿った説明を受ける（MCP で公式裏取り）。
3. **深掘り** — 疑問が出たら `prompts/mcp-research.md` で公式ドキュメントを横断調査する。
4. **アウトプット** — 学んだ要点を該当する `docs/az-900/NN-*.md` の「重要用語」「復習メモ」に書く。
5. **手を動かす** — `docs/hands-on/` の課題を、**必ず実行前チェックと削除手順を読んでから**実施する。
6. **定着確認** — `prompts/quiz-generator.md` で 4 択問題を解き、間違いを `10-practice-notes.md` に蓄積する。

> Claude Code への依頼例:
> 「`prompts/azure-tutor.md` の役割で、`docs/az-900/05-storage.md` をテーマに進めて。Microsoft Learn MCP で裏取りして、最後に小テスト3問。」

---

## 毎日の学習ルーティン

所要 30–60 分を想定した最小ルーティンです。詳細は `prompts/daily-study.md`。

1. **(5分) 復習** — 前回の `復習メモ` を読み返す。
2. **(15分) インプット** — 今日の章を 1 トピックだけ。公式ドキュメントを 1〜2 ページ読む。
3. **(10分) 要点整理** — 自分の言葉で 3〜5 行にまとめ、`docs/az-900/` に追記。
4. **(15分) ハンズオン or 小テスト** — 日替わりで。ハンズオンの日は**削除手順までを 1 セット**にする。
5. **(5分) 記録** — 次回復習する内容を 1 行で残す。

---

## 課金リスクへの考え方

学習用サブスクリプションでも**操作ミスや消し忘れは課金につながります**。本リポジトリのハンズオンは、安全のため次を必ず守る設計です。

- 着手前に `docs/hands-on/cost-checklist.md` の**実行前チェック**を通す。
- 各ハンズオンには **想定課金 / 削除手順 / 確認場所（Portal・az CLI）** を必ず併記。
- 検証が終わったら**リソースグループごと削除**して、消し忘れを防ぐ。
- 可能なら**予算アラート（Budgets）**を最初に設定する。

> 詳細・チェックリストは [`docs/hands-on/cost-checklist.md`](docs/hands-on/cost-checklist.md)。

---

## 就活での説明例

> 「Azure を勉強しました」ではなく、**「Azure を学ぶ環境を自作しました」**と語るための型です。詳細は `docs/interview/`。

**30秒版（口頭・ガクチカ向け）**

> 研究で Azure の VM や Blob Storage、Azure ML を使う中で、断片的にしか理解できていないと感じ、AZ-900 の範囲を体系化する学習リポジトリを自作しました。Microsoft Learn の公式ドキュメントを MCP 経由で常に裏取りする仕組みと、課金事故を防ぐ削除手順込みのハンズオンを整備し、学んだことを章ごとに資産として残しています。

**1分版（技術面接向け）** は [`docs/interview/cloud-story.md`](docs/interview/cloud-story.md)、
**リポジトリ自体の説明** は [`docs/interview/azure-project-summary.md`](docs/interview/azure-project-summary.md) を参照。

---

## 次のステップ

1. `docs/roadmap.md` を読んで全体像を把握する。
2. Microsoft Learn MCP Server を Claude Code に登録する（上記手順）。
3. `prompts/daily-study.md` で初回セッションを開始する（おすすめの開始章: `01-cloud-concepts.md`）。

> このリポジトリは「育てる」前提です。学ぶたびに該当ファイルへ追記し、コミットを学習ログとして積み上げてください。
