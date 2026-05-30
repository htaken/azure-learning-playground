# 00 AZ-900 全体像（オーバービュー）

> この章は各章への**地図**です。学習を始める前に通読し、どの章が何に対応するか・試験はどんなものかを把握してください。
> ✅ Microsoft Learn の公式（試験ガイド / 認定ページ / 学習パス）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
- AZ-900 (Microsoft Azure Fundamentals) が何を問う試験かの全体像。
- 3 つのスキル領域と、本リポジトリの章・公式サブ項目との対応。
- 試験のロジスティクス（合格点・練習評価・有効期限など）。
- このリポジトリの回し方。

## AZ-900で問われるポイント
AZ-900 は「Azure の基礎概念・主要サービス・管理/ガバナンスを理解しているか」を問う**入門（Beginner）資格**です。前提資格は不要で、より上位（AZ-104 等）への**任意の出発点**。細かい設定手順ではなく、**概念の理解と適切なサービス選択**が中心です。

### スキル領域と章・公式サブ項目の対応
| スキル領域 | 比率 | 公式サブグループ | 対応章 |
| --- | --- | --- | --- |
| クラウドの概念 | 25–30% | クラウドコンピューティング / 利点 / サービス種別 | `01` |
| Azure のアーキテクチャとサービス | 35–40% | コアコンポーネント | `02` |
| 〃 | 〃 | コンピューティング・ネットワーク | `03`（compute）/ `04`（network） |
| 〃 | 〃 | ストレージ | `05` |
| 〃 | 〃 | ID・アクセス・セキュリティ | `06`（identity）/ `07`（security） |
| Azure の管理とガバナンス | 30–35% | コスト管理 | `08` |
| 〃 | 〃 | ガバナンスとコンプライアンス | `09` |
| 〃 | 〃 | （管理/デプロイツール・監視ツール） | ※下記「本リポジトリの範囲」参照 |

> 出題比率・範囲は改訂されます。現行は **「Skills measured as of January 14, 2026」** 版（直近改訂は ID/アクセス/セキュリティと「管理/デプロイツール」が *Minor* 変更）。必ず最新の試験ガイドを確認してください（`prompts/mcp-research.md`）。

### 本リポジトリの範囲について（正直な注記）
第 3 領域には公式上さらに「**管理・デプロイのツール**（Azure portal / Cloud Shell / CLI / PowerShell / Arc / ARM・Bicep）」と「**監視ツール**（Azure Advisor / Service Health / Azure Monitor）」のサブグループがあります。本リポジトリの章立て（07=セキュリティ, 08=コスト, 09=ガバナンス）はこれらを独立章にしていません。**`10-practice-notes.md` のカバレッジ表**でこの 2 グループも自己チェックできるようにしているので、学習時はそちらで補完してください（将来、章を追加してもよい）。

## 公式の3つの学習パス（Microsoft Learn・無料）
AZ-900 対策は次の 3 部構成の無料ラーニングパスに対応します。本リポジトリの章はこれを日本語で体系化＋自分の経験と接続したものです。

1. **Part 1: Describe cloud concepts**（3 モジュール）→ `01`
2. **Part 2: Describe Azure architecture and services**（4 モジュール）→ `02`〜`07`
3. **Part 3: Describe Azure management and governance**（4 モジュール）→ `08`〜`09` ＋管理/監視ツール

## 試験のロジスティクス（公式）
- **合格点**: **700 点以上**（スコアレポート方式）。
- **練習評価 (Practice Assessment)**: **無料**。何度でも受験可。各設問に正答・根拠・追加学習リンクが付く（`10` に URL）。
- **試験サンドボックス**: 本番の操作環境を事前に体験できる（https://aka.ms/examdemo）。
- **有効期限**: Fundamentals 認定は**有効期限なし**（associate/expert/specialty は年次更新が必要）。
- **対象者**: 技術背景の有無を問わず、クラウド/Azure の基礎を示したい人。

## Microsoft Learnで確認すべき内容
- AZ-900 の**最新の試験ガイド（Skills measured）**と変更履歴 (change log)。
- 3 つの無料ラーニングパスと、各モジュールの「Module assessment（知識チェック）」。
- 無料 Practice Assessment と試験サンドボックス。

## 自分のAzure利用経験との対応
- 研究での VM / Azure ML / Blob Storage / az CLI 利用が、どの章に対応するかを意識して読む。
  - VM → `03`、Blob → `05`、az CLI → 全章の確認コマンド、ID/サインイン → `06`、ML → 拡張(AI-102)。

## 重要用語
- **AZ-900**: Azure Fundamentals 認定資格（Microsoft Certified: Azure Fundamentals）。
- **スキル領域 (Skills measured)**: 試験範囲の大分類（3 つ）。
- **Practice Assessment**: 公式の無料練習問題。
- **合格点 700**: 合格に必要なスコア。

## ハンズオン課題
- Azure の**無料アカウント / 学割（Azure for Students）**の状態を確認し、`az account show -o table` でサブスクリプションを確認する。
- `docs/hands-on/cost-checklist.md` を読み、**予算アラート（Budgets）**を設定する。
- 公式 **Practice Assessment** を一度受けて、現状の弱点領域を `10-practice-notes.md` に記録する。

## 小テスト
1. AZ-900 の 3 つのスキル領域を挙げよ。
2. 出題比率が最も大きい領域はどれか。
3. AZ-900 の合格点は何点か。
4. Fundamentals 認定に有効期限はあるか。

<details><summary>解答</summary>

1. クラウドの概念 / Azure のアーキテクチャとサービス / Azure の管理とガバナンス。
2. Azure のアーキテクチャとサービス（35–40%）。
3. 700 点以上。
4. なし（Fundamentals は無期限。associate/expert/specialty は年次更新）。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

## 参照（Microsoft Learn）
- [Study guide for Exam AZ-900（Skills measured as of January 14, 2026）](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900) — 範囲・比率・合格点700・練習評価・変更履歴。
- [Microsoft Certified: Azure Fundamentals（認定ページ）](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/) — 認定の概要・受験手続き。
- [Part 1: Describe cloud concepts](https://learn.microsoft.com/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) / [Part 2: architecture and services](https://learn.microsoft.com/training/paths/azure-fundamentals-describe-azure-architecture-services/) / [Part 3: management and governance](https://learn.microsoft.com/training/paths/describe-azure-management-governance/) — 3 つの無料ラーニングパス。
- [AZ-900 無料 Practice Assessment](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/practice/assessment?assessment-type=practice&assessmentId=23) — 公式の練習問題。
