# 08 コスト管理 (Cost Management)

> 🎓 AZ-900 スキル領域「**Azure の管理とガバナンス (30–35%)**」の**コスト管理**部分に対応。
> ✅ Microsoft Learn の公式トレーニング（Describe cost management in Azure）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。
> ⚠️ 課金事故を防ぐ最重要章。ハンズオン前に `docs/hands-on/cost-checklist.md` を必読。

## この章で学ぶこと
公式の出題サブ項目は次のとおりです。

1. **コストに影響する要因**
2. **Pricing Calculator**（と TCO Calculator）
3. **Microsoft Cost Management** ツール
4. **タグ (Tags)** の目的

---

## AZ-900で問われるポイント

### A. コストに影響する要因（公式の 6 要因）★頻出
| 要因 | 内容 |
| --- | --- |
| **リソースの種類 (Resource type)** | 種類・設定・リージョンで価格が変わる（VM のサイズ/ライセンス、ストレージの種類/冗長性 等）。 |
| **消費 (Consumption)** | 従量課金 (pay-as-you-go)。割引: **Reservations**（1/3年コミット）・**Savings plan**（時間あたり支出をコミット）・**Spot VM**（余剰容量を安価に・ただし退避あり）。 |
| **メンテナンス (Maintenance)** | 不要リソースの放置を防ぐ。VM 削除後も**ストレージ/ネットワークが残る**ことがある（→ ハンズオンの後始末）。 |
| **地理 (Geography)** | リージョンで価格が異なる（電力・人件費・税）。**送信データ転送 (egress)** は**課金ゾーン (billing zone)** に基づき課金。受信(ingress)は一部無料。 |
| **サブスクリプションの種類** | 無料試用などは使用枠・クレジットを含む（12か月無料・30日$200クレジット・常に無料の製品群）。 |
| **Azure Marketplace** | サードパーティ製ソリューション。Azure 利用料＋ベンダー料金（課金体系はベンダー設定）。 |

> 💡 **課金ゾーン (billing zone)** は**可用性ゾーンとは別物**（データ転送価格用の地理的グループ）。混同しやすいので注意。

### B. Pricing Calculator と TCO Calculator ★要注意（最新仕様）
- **Pricing Calculator**: Azure リソースを**デプロイ前に見積もる**ツール。compute/storage/network を組み合わせて月額を試算でき、リージョン・ティア・冗長性で比較できる。**何もプロビジョニングされず課金も発生しない**（あくまで見積もり）。
- ⚠️ **TCO (Total Cost of Ownership) Calculator は公式に「廃止 (retired)」**された（Microsoft Learn の現行記述）。歴史的にはオンプレ vs クラウドの総保有コスト比較に使われたが、**現在は試験対策としても Pricing Calculator が中心**。試験本番で TCO の選択肢が出る可能性に備えつつ、最新の試験ガイドを確認すること。

### C. Microsoft Cost Management
- クラウドコストを**分析・監視・最適化**する FinOps ツール群。billing アカウント/サブスクリプション/RG/管理グループのスコープで利用可。
- 主な機能:
  - **コスト分析 (Cost analysis)**: 実コストと内訳、**予測 (forecast)**。
  - **予算 (Budgets) とアラート**: しきい値超過で通知。**新規サブスクリプションでも予算はすぐ設定可**（他機能は最大48時間かかることがある）。
  - **タグ継承 / コスト割り当て**: チーム/プロジェクト別にコストを按分。
- 関連: **Azure Migrate**（移行時のコスト把握）、**Azure Hybrid Benefit**（既存ライセンスで割引）。

### D. タグ (Tags) ★頻出
- リソースに付与する**名前と値のメタデータ**。1 リソースに複数可。用途（公式 6 つ）:
  - **リソース管理 / コスト管理 / 運用管理 / セキュリティ（データ分類）/ ガバナンス・規制対応 / 自動化**。
- ⚠️ **リソースはサブスクリプション/RG からタグを継承しない**（レベルごとに独立。階層で別々のタグ体系を作れる）。
- **Azure Policy でタグ付けを強制**できる（必須タグの付与、削除されたタグの再適用 等）。
- 推奨スターターセット: `Environment` / `Owner` / `CostCenter` / `Workload`。

---

## Microsoft Learnで確認すべき内容
- コストに影響する 6 要因と、消費の割引オプション（Reservations / Savings plan / Spot）。
- Pricing Calculator は見積もり専用（課金されない）。**TCO Calculator は廃止**された点。
- Cost Management の予算・アラート・コスト分析。
- タグの 6 用途、**継承されない**点、Policy での強制。

> 名称・仕様は改訂されうる。`prompts/mcp-research.md` で最新確認すること（特に TCO の扱い）。

---

## 自分のAzure利用経験との対応
- 研究で「気づいたら課金されていた」経験があれば、原因は **VM 割り当て解除し忘れ**や**ストレージ放置**の可能性大（→ 03/05章、メンテナンス要因）。
- 学習では**最初に Budgets を設定**するのが最大の防御（`cost-checklist.md`）。
- 開発経験との対応: Vercel の使用量ダッシュボード ≒ Cost Management。GitHub Actions の従量課金 ≒ 消費ベース。

---

## 重要用語
- **コストに影響する 6 要因**: リソース種類 / 消費 / メンテナンス / 地理 / サブスクリプション種類 / Marketplace。
- **Reservations / Savings plan / Spot VM**: 予約割引 / 支出コミット割引 / 余剰容量の格安（退避あり）。
- **送信データ転送 (egress) / 課金ゾーン**: 外向き通信の課金 / データ転送価格用の地理グループ。
- **Pricing Calculator**: デプロイ前の見積もり（課金なし）。
- **TCO Calculator**: （廃止済み）かつてのオンプレ vs クラウド比較。
- **Microsoft Cost Management / Budgets**: コスト分析・最適化 / 予算アラート。
- **タグ (Tags)**: 名前と値のメタデータ（継承されない・Policy で強制可）。

---

## ハンズオン課題
- **最優先**: `docs/hands-on/cost-checklist.md` に沿って **Budgets（予算アラート）を 1 件設定**。
- **Pricing Calculator** で、ハンズオンの VM/ストレージ構成の**想定月額**を見積もり、`hands-on` の「想定課金」と突き合わせる。
- 既存リソースに `Environment=Dev` などのタグを付与し、`az tag list` 等で確認。Portal の Cost analysis でタグ別表示を見る。

---

## 小テスト
1. コストに影響する公式の 6 要因のうち 3 つを挙げよ。
2. 余剰容量を安価に使えるが退避されうる VM の購入オプションは何か。
3. Azure リソースをデプロイ前に見積もるツールは何か。また TCO Calculator の現在の扱いは？
4. リソースはサブスクリプションや RG からタグを継承するか。

<details><summary>解答</summary>

1. リソース種類 / 消費 / メンテナンス / 地理 / サブスクリプション種類 / Azure Marketplace（から3つ）。
2. Spot Virtual Machines。
3. Pricing Calculator（見積もり専用）。TCO Calculator は**廃止 (retired)**。
4. 継承しない（レベルごとに独立。Policy で付与を強制できる）。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe factors that can affect costs in Azure（training unit）](https://learn.microsoft.com/training/modules/describe-cost-management-azure/2-describe-factors-affect-costs-azure) — 6 要因、Reservations/Savings/Spot、課金ゾーン。
- [Explore the pricing calculator（training unit）](https://learn.microsoft.com/training/modules/describe-cost-management-azure/3-compare-pricing-total-cost-of-ownership-calculators) — Pricing Calculator は見積もり専用・**TCO Calculator は廃止**。
- [Describe the purpose of tags（training unit）](https://learn.microsoft.com/training/modules/describe-cost-management-azure/7-describe-purpose-of-tags) — タグの 6 用途・継承されない・Policy で強制。
- [What is Microsoft Cost Management](https://learn.microsoft.com/azure/cost-management-billing/costs/overview-cost-management) — コスト分析・予算・アラート・コスト割り当て。
