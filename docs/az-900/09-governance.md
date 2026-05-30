# 09 ガバナンスとコンプライアンス (Governance & Compliance)

> 🎓 AZ-900 スキル領域「**Azure の管理とガバナンス (30–35%)**」の**ガバナンスとコンプライアンス**部分に対応。
> ✅ Microsoft Learn の公式トレーニング（Describe features and tools in Azure for governance and compliance）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
公式の出題サブ項目は次の 4 つです。

1. **Microsoft Purview** の目的
2. **Azure Policy** の目的
3. **リソースロック (Resource locks)** の目的
4. **Service Trust Portal** の目的

---

## AZ-900で問われるポイント

### A. Azure Policy ★頻出
- リソースを**ルールに準拠させる/監査する**サービス。ポリシーを作成・割り当て・管理し、構成を標準に保つ。
- **非準拠リソースの作成を防ぐ**ことも、既存リソースの**準拠状況を評価・監視**することもできる（ポリシー作成前から存在する VM も評価対象）。
- **イニシアチブ (Initiative)**: 関連する複数ポリシーをまとめたもの（大きな目標の準拠状況を追跡）。
- **スコープと継承**: 任意のレベル（リソース / RG / サブスクリプション）に設定でき、**上位に設定すると下位に継承**される。
- **組み込み定義**あり（Storage / Networking / Compute / Security Center / Monitoring など）。例: 「許可された VM サイズのみ」。
- **自動修復 (remediation)**: 例として欠けている必須タグ（`AppName` 等）を自動付与。例外指定も可能。
- ⚠️ **Azure Policy vs RBAC**: **Policy＝リソースの「状態/構成」を統制**（許可リージョン、必須タグ等）。**RBAC＝「人の操作権限」を統制**（→ 06章）。補完関係。

### B. リソースロック (Resource Locks) ★頻出
- **誤削除・誤変更を防ぐ**。RBAC で権限があっても、ロックがあれば重要リソースを守れる。リソース / RG / サブスクリプションに適用でき、**継承される**。
- 2 種類:
  - **Delete**: 読み取り・変更は可、**削除は不可**。
  - **ReadOnly**: 読み取りのみ可、**変更も削除も不可**（Reader ロール相当）。
- ⚠️ **ロックは RBAC より優先**。**所有者 (Owner) でも、まずロックを外してから**でないと操作できない（2 ステップ）。
- 補足: トレーニング/Portal では **Delete / ReadOnly** と表記。az CLI / ARM では `CanNotDelete` / `ReadOnly` という値を使う。

### C. Microsoft Purview
- **データガバナンス・リスク・コンプライアンス**のソリューション群。オンプレ/マルチクラウド/SaaS のデータを**単一のビューで統合**。
- 特長: **自動データ検出 / 機密データの分類 / エンドツーエンドのデータ系譜 (lineage)**。
- 2 つの柱:
  - **リスクとコンプライアンス**: Microsoft 365（Teams/OneDrive/Exchange 等）のデータを管理・監視し、機密データ保護や規制対応を支援。
  - **統合データガバナンス**: データエステート全体の**マップ**（分類＋系譜）を作成、機密データの所在把握、安全なデータ活用環境の提供。

### D. Service Trust Portal
- Microsoft の**セキュリティ・プライバシー・コンプライアンスの実践に関するコンテンツ/ツール/監査資料**を提供するポータル。
- Microsoft がクラウドと顧客データを守る**統制と手順**の詳細を確認できる。一部資料は**認証サインイン（Entra 職場/学校アカウント）と NDA への同意**が必要。
- 主要メニュー: **Service Trust Portal（ホーム）/ My Library（資料のピン留め・更新通知）/ All Documents（資料の一覧）**。資料は公開後**最低 12 か月**は入手可能。

### （関連・他章）
- **タグ (Tags)**: ガバナンスにも使うが出題区分は**コスト管理（08章）**。
- **管理グループ (Management Group)**: ポリシー/RBAC をサブスクリプション横断で適用（→ 02章）。

---

## Microsoft Learnで確認すべき内容
- Azure Policy の「準拠の強制・非準拠作成の防止・イニシアチブ・継承・自動修復」。
- リソースロックの 2 種類（Delete / ReadOnly）と「RBAC より優先・Owner でも外す必要」。
- Microsoft Purview の 2 つの柱と「検出/分類/系譜」。
- Service Trust Portal が「監査・コンプライアンス資料の入手先」である点。

> 名称・仕様は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- 「許可リージョンだけ使わせたい」「全リソースに owner タグ必須」というニーズ = **Azure Policy**。
- 研究の重要リソースを誤って消さないために **リソースロック（Delete）** が有効。
- 大学/研究での規制・監査対応の証跡が必要なとき = **Service Trust Portal** で Microsoft 側の統制資料を取得。
- 開発経験との対応: GitHub のブランチ保護ルール ≒ Policy/ロックの「ルールで守る」発想。

---

## 重要用語
- **Azure Policy**: リソースをルールに準拠させる/監査する（非準拠作成の防止・自動修復）。
- **イニシアチブ (Initiative)**: 複数ポリシーの束。
- **リソースロック (Delete / ReadOnly)**: 誤削除/誤変更の防止（RBAC より優先・継承される）。
- **Microsoft Purview**: データガバナンス/リスク/コンプライアンス（検出・分類・系譜）。
- **Service Trust Portal**: Microsoft の監査・コンプライアンス資料のポータル。
- （関連）**タグ**=08章 / **管理グループ**=02章。

---

## ハンズオン課題
- **低リスク**。学習用 RG に **Delete ロック**を付けて削除を試し、ブロックされることを確認 → ロック解除 → 削除まで実施。
  - `az lock create --lock-type CanNotDelete` / `az lock list` / `az lock delete`。
- Portal で Azure Policy の「コンプライアンス」ダッシュボードや組み込みイニシアチブの例を眺める（割り当ては慎重に）。
- Service Trust Portal（https://servicetrust.microsoft.com/）を開き、どんな監査資料があるか見てみる。

---

## 小テスト
1. 「許可されたリージョン以外でのリソース作成を禁止する」のは Policy / RBAC のどちらか。
2. リソースロックの 2 種類と、それぞれ何を禁止するか。
3. ロックは RBAC の所有者権限より優先されるか。
4. データの検出・分類・系譜を提供するデータガバナンスのサービスは何か。
5. Microsoft の監査・コンプライアンス資料を入手できるポータルは何か。

<details><summary>解答</summary>

1. Azure Policy（RBAC は人の操作権限）。
2. Delete=削除のみ禁止（読み取り/変更は可）/ ReadOnly=変更も削除も禁止（Reader 相当）。
3. 優先される。Owner でもまずロックを外す必要がある。
4. Microsoft Purview。
5. Service Trust Portal。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe the purpose of Azure Policy（training unit）](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/3-describe-purpose-azure-policy) — 準拠強制・非準拠作成防止・イニシアチブ・継承・自動修復。
- [Describe the purpose of resource locks（training unit）](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/4-describe-purpose-resource-locks) — Delete / ReadOnly、RBAC より優先。
- [Describe the purpose of Microsoft Purview（training unit）](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/2-describe-purpose-microsoft-purview) — データガバナンス/リスク/コンプライアンスの 2 つの柱。
- [Describe the purpose of the Service Trust portal（training unit）](https://learn.microsoft.com/training/modules/describe-features-tools-azure-for-governance-compliance/6-describe-purpose-service-trust-portal) — 監査・コンプライアンス資料のポータル。
