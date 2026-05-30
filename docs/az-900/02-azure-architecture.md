# 02 Azure のアーキテクチャ (Core Architectural Components)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の冒頭「**コアアーキテクチャコンポーネント**」に対応。
> ✅ Microsoft Learn の公式トレーニング（Describe the core architectural components of Azure）と試験ガイド（Skills measured as of January 14, 2026）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
Azure のコアコンポーネントは **物理インフラ** と **管理インフラ** の 2 つに大別されます。公式の出題サブ項目は次の 7 つです。

1. リージョン / リージョンペア / **ソブリンリージョン**
2. 可用性ゾーン (Availability Zones)
3. Azure データセンター
4. リソース / リソースグループ
5. サブスクリプション
6. 管理グループ
7. リソースグループ・サブスクリプション・管理グループの**階層**

---

## AZ-900で問われるポイント

### A. 物理インフラの階層
**ジオグラフィ (Geography) → リージョン (Region) → 可用性ゾーン (Availability Zone) → データセンター (Datacenter)** の入れ子構造。

- **データセンター**: サーバーをラックに並べ、専用の電源・冷却・ネットワークを備えた施設。利用者は**個々のデータセンターを直接操作しない**（リージョン/AZ にまとめられている）。
- **リージョン**: 地理的なエリアで、**1つ以上**（複数のこともある）のデータセンターを低遅延ネットワークで束ねたもの。リソース作成時にリージョンを選ぶのが基本。
  - 一部のサービス/VM サイズは特定リージョンのみ。一方、**リージョン選択が不要なグローバルサービス**もある（例: **Microsoft Entra ID、Azure Traffic Manager、Azure DNS**）。
- **ジオグラフィ**: 複数リージョンを含む**データ所在地（データレジデンシー）の境界**。法規制・データ主権の要件に対応。

### B. 可用性ゾーン (Availability Zones) ★頻出
- リージョン内で**物理的に分離されたデータセンター**群。各ゾーンは**独立した電源・冷却・ネットワーク**を持つ**分離境界**。1ゾーンが落ちても他は稼働。
- ゾーン間は高速・専用の光ファイバーで接続。
- **AZ 対応リージョンには最低 3 つの独立したゾーン**がある。ただし**すべてのリージョンが AZ をサポートするわけではない**。
- AZ を使うサービスの 3 分類:
  - **ゾーンサービス (Zonal)**: リソースを特定ゾーンに固定（VM、マネージドディスク、IP）。
  - **ゾーン冗長サービス (Zone-redundant)**: プラットフォームが自動でゾーン間複製（ZRS、SQL Database）。
  - **非リージョンサービス (Non-regional)**: 常にジオグラフィから提供され、ゾーン障害にもリージョン障害にも耐える。

### C. リージョンペア (Region Pairs)
- 大半のリージョンは、**同一ジオグラフィ内の別リージョン（300マイル以上離れている）**とペアを組む。広域災害が両方に及ぶリスクを下げる。
- 利点: ①大規模障害時、ペアの片方が**優先的に復旧**される ②計画更新は**ペアの片方ずつ**順次適用 ③データはペアでも**同一ジオグラフィ内に留まる**（Brazil South を除く）。
- 例: West US ↔ East US、Southeast Asia ↔ East Asia。
- 注意点（試験で問われやすい）:
  - **すべてのサービスが自動でレプリケート/フェイルオーバーするわけではない**。多くは**利用者側で構成が必要**。
  - 一部は**一方向ペア**（例: Brazil South → South Central US。逆は成立しない。Brazil South は例外的にジオグラフィ外とペア）。
  - Italy North / Poland Central / Israel Central などは**従来型ペアを持たず**、AZ と GRS で冗長性を確保。

### D. ソブリンリージョン (Sovereign Regions)
- メインの Azure から**隔離された専用インスタンス**。コンプライアンス・法的要件のために使う。
- 例: **US Gov 系**（US DoD Central / US Gov Virginia / US Gov Arizona など。審査済み米国人材が運用、追加の認証）、**China 系**（China East / China North など。**21Vianet** とのパートナーシップで運用され、Microsoft が直接データセンターを保守しない）。

### E. 管理インフラ：リソース階層 ★最頻出
上位から **管理グループ → サブスクリプション → リソースグループ → リソース**。ポリシーとアクセス権は**上位から下位へ継承**される。

- **リソース (Resource)**: Azure の基本構成要素。作成・プロビジョニング・デプロイするものすべて（VM、VNet、DB、AI サービス等）。
- **リソースグループ (Resource Group)**: リソースの入れ物。
  - **すべてのリソースは必ず 1 つの RG に属する**（同時に属せるのは 1 つだけ。移動は可能）。
  - **入れ子にできない / 作成後に改名できない** → 最初に命名規約を決めるのが重要。
  - RG への操作は**中の全リソースに及ぶ**（RG を削除すると中身も全部消える／アクセス権も一括適用）。
- **サブスクリプション (Subscription)**: **管理・課金・スケールの単位**。Azure アカウント（Entra ID 上の ID）に紐づく。1 アカウントに複数サブスクリプション可。2 つの境界:
  - **課金境界**: サブスクリプションごとに**別々の請求書/レポート**。
  - **アクセス制御境界**: アクセス管理ポリシーは**サブスクリプション単位**で適用（例: dev と prod を分け、支出上限や権限を変える）。
- **管理グループ (Management Group)**: サブスクリプションの**上位**にある統制スコープ。
  - ポリシーやアクセス権をグループに適用すると、配下の**全サブスクリプションが自動継承**。
  - **最大 6 階層**までネスト可（ルートとサブスクリプションの階層は除く）。
  - 各 Entra テナントに**単一の最上位「Tenant Root Group」**があり、すべてがその下に畳み込まれる。
  - 1 ディレクトリで最大 **10,000** 管理グループ。各管理グループ/サブスクリプションの**親は 1 つだけ**。

---

## Microsoft Learnで確認すべき内容
- 物理インフラ階層（ジオグラフィ→リージョン→AZ→データセンター）の図。
- AZ の 3 分類（Zonal / Zone-redundant / Non-regional）。
- リージョンペアの性質（300マイル、一方向ペア、自動フェイルオーバーの可否）。
- リソースグループのルール（1リソース=1RG、ネスト不可、改名不可、削除で一括消去）。
- 管理グループの制限（6階層、Tenant Root Group、親は1つ）。

> 名称・制限値は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- 研究で VM や Blob を作ったとき、**どのリージョン**を選び、**どの RG**に入れたかを振り返る。
- 「使い終わったリソースをまとめて消したい」場面 = **RG 単位の削除**。ハンズオンの安全策（`cost-checklist.md`）の根拠そのもの。
- `az group list` / `az resource list -g <RG>` で、自分のリソース階層を実際に眺める。
- 開発経験との対応: GitHub の Org → Repo の階層感覚が、管理グループ → サブスクリプション → RG の継承イメージに近い。

---

## 重要用語
- **ジオグラフィ (Geography)**: データレジデンシー境界。複数リージョンを含む。
- **リージョン (Region)**: 低遅延で結ばれたデータセンター群の地理的単位。
- **可用性ゾーン (Availability Zone)**: リージョン内の物理分離されたデータセンター（最低3）。
- **データセンター (Datacenter)**: 物理施設。利用者は直接操作しない。
- **リージョンペア (Region Pair)**: 同一ジオグラフィ内・300マイル以上離れた対のリージョン。
- **ソブリンリージョン (Sovereign Region)**: 隔離された専用 Azure（US Gov、China/21Vianet）。
- **リソース / リソースグループ**: 基本構成要素 / その入れ物（1リソース=1RG、ネスト不可、改名不可）。
- **サブスクリプション**: 管理・課金・スケールの単位（課金境界 / アクセス制御境界）。
- **管理グループ / Tenant Root Group**: サブスクリプション上位の統制スコープ（最大6階層）/ 最上位ルート。

---

## ハンズオン課題
- `az group create` で学習用 RG を 1 つ作り、`az group list -o table` で確認 → 何も入れずに `az group delete` で削除（課金ほぼなし）。RG 単位の作成/削除を体感する。
- `az account show -o table` で、自分のサブスクリプション（課金・アクセスの単位）を確認する。
- （任意・無料）Portal で「リソースグループ」を開き、「ネストできない・改名できない」ことを UI で確認する。
- 安全手順は `docs/hands-on/cost-checklist.md` を必読。

---

## 小テスト
1. 物理インフラの階層を上位から 4 つ並べよ。
2. AZ 対応リージョンには最低いくつの可用性ゾーンがあるか。
3. リソースグループは入れ子にできるか。作成後に改名できるか。
4. リソース階層（管理スコープ）を上位から 4 つ並べよ。
5. リージョンペアについて「すべてのサービスが自動でフェイルオーバーする」は正しいか。

<details><summary>解答</summary>

1. ジオグラフィ → リージョン → 可用性ゾーン → データセンター。
2. 最低 3 つ（ただし全リージョンが AZ 対応ではない）。
3. どちらも不可（ネスト不可・改名不可）。RG を削除すると中の全リソースも消える。
4. 管理グループ → サブスクリプション → リソースグループ → リソース。
5. 誤り。自動レプリケート/フェイルオーバーは一部のサービスのみで、多くは利用者の構成が必要。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Study guide for Exam AZ-900（Skills measured as of January 14, 2026）](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900) — 「コアアーキテクチャコンポーネント」の7サブ項目を確認。
- [Describe Azure physical infrastructure（training unit）](https://learn.microsoft.com/training/modules/describe-core-architectural-components-of-azure/5-describe-azure-physical-infrastructure) — リージョン/AZ（最低3・3分類）/リージョンペア/ソブリンリージョンの定義。
- [Describe Azure management infrastructure（training unit）](https://learn.microsoft.com/training/modules/describe-core-architectural-components-of-azure/6-describe-azure-management-infrastructure) — リソース/RG のルール、サブスクリプション境界、管理グループの階層。
- [What are Azure regions?](https://learn.microsoft.com/azure/reliability/regions-overview) — リージョン・ジオグラフィ・ソブリンクラウドの公式概要。
- [Azure region pairs and nonpaired regions](https://learn.microsoft.com/azure/reliability/regions-paired) — ペア/非ペアの扱い。
- [What are Azure management groups?](https://learn.microsoft.com/azure/governance/management-groups/overview) — 管理グループの階層・6階層制限・Tenant Root Group。
