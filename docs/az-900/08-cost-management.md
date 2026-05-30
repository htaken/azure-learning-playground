# 08 コスト管理 (Cost Management)

> この章は**課金事故を防ぐ最重要章**。ハンズオン前に必ず通読し、`docs/hands-on/cost-checklist.md` と併せて使うこと。

## この章で学ぶこと
- Azure のコストに影響する要因（リソース種別・リージョン・使用量・送信データ転送・冗長性など）。
- **Pricing Calculator**（見積もり）と **TCO Calculator**（総保有コスト比較）。
- **Microsoft Cost Management**（コストの分析・可視化）と **Budgets**（予算アラート）。
- **タグ (Tags)** によるコスト按分・整理。
- コスト最適化の考え方（適切なサイズ・予約・割り当て解除・不要リソース削除）。

## AZ-900で問われるポイント
- **コストに影響する要因**: どのサービスを、どのリージョンで、どれだけ使うか。**送信（egress）データ転送**は課金対象になりやすい。
- **Pricing Calculator vs TCO Calculator**: 前者は Azure 利用の見積もり、後者はオンプレ vs クラウドの総コスト比較。
- **Cost Management + Budgets**: 実コストの分析と、しきい値での**アラート通知**。
- **タグ**: リソースに付けるキー/値。コスト分類・ガバナンスに使う（→ 09 章とも関連）。

## Microsoft Learnで確認すべき内容
- コストに影響する要因の公式整理。
- Pricing Calculator / TCO Calculator の違いと使い方。
- Cost Management と Budgets（予算とアラート）の設定方法。
- リソースタグの目的と適用。

## 自分のAzure利用経験との対応
- 研究で「気づいたら課金されていた」経験があれば、原因は **VM 割り当て解除し忘れ**や**ストレージの放置**の可能性大（→ 03/05 章）。
- 学習では**最初に Budgets を設定**しておくのが最大の防御。本章の実践が一番リターンが大きい。
- 開発経験との対応: Vercel の使用量ダッシュボード ≒ Cost Management の発想。

## 重要用語
- **Pricing Calculator**: Azure サービス利用の事前見積もりツール。
- **TCO Calculator**: オンプレとクラウドの総保有コスト比較ツール。
- **Microsoft Cost Management**: コストの監視・分析・可視化サービス。
- **Budgets（予算）**: しきい値超過時にアラートする仕組み。
- **タグ (Tags)**: リソースに付与するメタデータ（コスト按分・整理）。
- **送信データ転送 (Egress)**: 外向き通信。課金対象になりやすい。

## ハンズオン課題
- **最優先**: `docs/hands-on/cost-checklist.md` に沿って **Budgets（予算アラート）を 1 件設定**する。
- Pricing Calculator で、ハンズオンで使う VM/ストレージ構成の**想定月額**を見積もり、`hands-on` の「想定課金」と突き合わせる。
- `az consumption budget list` 等でコスト関連の確認コマンドを試す（`scripts/README.md` 参照）。

## 小テスト
1. オンプレとクラウドの総保有コストを比較するためのツールは何か。
2. 月の支出がしきい値を超えたときに通知する仕組みは何か。
3. 課金対象になりやすい「外向きの通信」を何と呼ぶか。

<details><summary>解答</summary>

1. TCO Calculator。
2. Budgets（予算）。Cost Management の機能。
3. 送信（egress）データ転送。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
