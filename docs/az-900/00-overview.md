# 00 AZ-900 全体像（オーバービュー）

> この章は各章への地図です。学習を始める前に通読し、どの章が何に対応するかを把握してください。

## この章で学ぶこと
- AZ-900 (Microsoft Azure Fundamentals) が何を問う試験かの全体像。
- 3 つのスキル領域と、本リポジトリの章との対応。
- 学習の進め方（このリポジトリの回し方）。

## AZ-900で問われるポイント
AZ-900 は「Azure の基礎概念・主要サービス・管理/ガバナンスを理解しているか」を問う入門資格です。細かい設定手順ではなく、**概念の理解と適切なサービス選択**が中心です。

| スキル領域 | 出題比率の目安 | 対応章 |
| --- | --- | --- |
| クラウドの概念 | 25–30% | `01-cloud-concepts.md` |
| Azure のアーキテクチャとサービス | 35–40% | `02`〜`06`（アーキテクチャ / Compute / Networking / Storage / Identity） |
| Azure の管理とガバナンス | 30–35% | `07`〜`09`（Security / Cost / Governance） |

> 出題比率・範囲は改訂されます。**最新の試験ガイドを Microsoft Learn で必ず確認**してください（`prompts/mcp-research.md` を使用）。

## Microsoft Learnで確認すべき内容
- AZ-900 の最新の**試験ガイド（Skills measured）**。
- Microsoft Learn の **AZ-900 ラーニングパス**（無料）。
- 用語の最新名称（例: Azure AD → **Microsoft Entra ID**）。

## 自分のAzure利用経験との対応
- 研究での VM / Azure ML / Blob Storage / az CLI 利用が、どの章に対応するかを意識して読む。
  - VM → `03-compute.md`、Blob → `05-storage.md`、az CLI → 全章の確認コマンド、ML → 拡張（AI-102）。

## 重要用語
- **AZ-900**: Azure Fundamentals 認定資格。
- **スキル領域 (Skills measured)**: 試験範囲の大分類。
- **Microsoft Learn**: 公式の無料学習プラットフォーム。

## ハンズオン課題
- Azure の**無料アカウント / 学割（Azure for Students）**の有無を確認し、サブスクリプションの状態を `az account show` で確認する。
- `docs/hands-on/cost-checklist.md` を読み、**予算アラート（Budgets）**を設定する。

## 小テスト
1. AZ-900 の 3 つのスキル領域を挙げよ。
2. 出題比率が最も大きい領域はどれか。
3. 「Azure AD」の現在の名称は何か。

<details><summary>解答</summary>

1. クラウドの概念 / Azure のアーキテクチャとサービス / Azure の管理とガバナンス。
2. Azure のアーキテクチャとサービス（35–40%）。
3. Microsoft Entra ID。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
