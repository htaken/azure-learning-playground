# 01 クラウドの概念 (Cloud Concepts)

> 🎓 AZ-900 スキル領域「**クラウドの概念 (Describe cloud concepts)** = 出題比率 25–30%」に対応。
> ✅ 本章は Microsoft Learn の公式ドキュメントで裏取り済み（試験ガイドは **Skills measured as of January 14, 2026** 版を参照）。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
公式の試験ガイドでは、この領域はさらに 3 つに分かれます。本章はこの構成に沿って学びます。

1. **クラウドコンピューティングの基礎** — 定義、責任共有モデル、クラウドモデル（パブリック/プライベート/ハイブリッド）と適用ユースケース、消費ベースモデル、料金モデルの比較、サーバーレス。
2. **クラウド利用の利点** — 高可用性とスケーラビリティ、信頼性と予測可能性、セキュリティとガバナンス、管理性。
3. **クラウドサービスの種類** — IaaS / PaaS / SaaS と、それぞれの適切なユースケース。

---

## AZ-900で問われるポイント

### A. クラウドコンピューティングとは
- **クラウドコンピューティング** = コンピューティングリソース（計算・ストレージ・ネットワークなど）を、インターネット経由で必要なときに借りる仕組み。自前のデータセンターを持たない。

### B. 責任共有モデル (Shared Responsibility Model) ★頻出
- オンプレミスでは利用者がスタック全体を所有。クラウドに移すほど、Microsoft が担う範囲が増える。
- **デプロイ種別によらず、常に利用者の責任**: **データ / 構成・設定 / ID・ユーザー**。さらに、エンドポイント（クライアント端末）・アカウント・アクセス管理（RBAC/MFA/条件付きアクセス）も利用者が保持。
- **サービスモデルごとの責任の境界**（公式の責任マトリクスより）:

| 責任領域 | オンプレ | IaaS | PaaS | SaaS |
| --- | --- | --- | --- | --- |
| データ / 構成 / ID | 利用者 | 利用者 | 利用者 | 利用者 |
| アプリケーション | 利用者 | 利用者 | 共有 | 共有 |
| ネットワーク制御 | 利用者 | 利用者 | 共有 | Microsoft |
| OS | 利用者 | **利用者** | Microsoft | Microsoft |
| 物理ホスト / 物理ネットワーク / 物理DC | 利用者 | Microsoft | Microsoft | Microsoft |

- **覚え方**: 「**IaaS は OS から上が自分**、PaaS は OS を Microsoft が見る、SaaS はほぼ Microsoft」。ただし**データ・ID・アクセス管理はどのモデルでも必ず自分の責任**。

### C. クラウドモデル（デプロイモデル）
- **パブリッククラウド**: Microsoft などの事業者が所有・運用する共有環境（マルチテナント）。
- **プライベートクラウド**: 単一組織専用のクラウド環境（自社DC や Azure Stack Hub など）。
- **ハイブリッドクラウド**: パブリックとプライベートを組み合わせ。データ主権・既存資産・段階移行などのユースケースに対応。

### D. 消費ベースモデルと料金（CapEx / OpEx）★頻出
- **消費ベースモデル**: 使った分だけ支払う（pay-as-you-go）。前払いのハードウェア投資が不要。
- **CapEx（資本的支出）** = サーバー等の物理インフラへの**前払い**投資。**OpEx（運用支出）** = サービスを使い続けるための**継続的**支出。
- **クラウド = OpEx に分類**される（使った分を運用費として支払うため）。
- 利点: 初期費用なし／遊休キャパシティを抱えない／需要増で追加・需要減で解放できる。

### E. サーバーレス
- インフラを意識せずコードを実行。**イベント駆動・自動スケール・使った分だけ課金**。Azure では **Azure Functions** が代表（→ 03章 でも扱う）。

### F. クラウド利用の利点（公式の4本柱）
- **高可用性 (High Availability)**: 障害やイベントがあっても最大限“使える状態”を維持。保証値は **SLA** で表される（サービスにより異なる）。
- **スケーラビリティ (Scalability)**: 需要に合わせてリソースを増減。
  - **垂直スケーリング (scale up/down)** = CPU/RAM など**能力**を増減。
  - **水平スケーリング (scale out/in)** = VM/コンテナなど**台数**を増減。
- **信頼性 (Reliability)**: 障害から回復し機能し続ける能力。クラウドの**分散・グローバル設計**が支える（Well-Architected Framework の柱の一つ）。
- **予測可能性 (Predictability)**: **性能**（オートスケール・負荷分散・HA）と**コスト**（リアルタイム追跡・Pricing Calculator での見積もり）の両面で予測できる。
- **セキュリティとガバナンス / 管理性**: ポリシーやテンプレートによる統制、Web ポータル/CLI/API/自動スケールなどによる管理のしやすさ。

### G. クラウドサービスの種類（IaaS / PaaS / SaaS）★頻出
| 種類 | 何を借りるか | 利用者が管理する範囲 | Azure の例 |
| --- | --- | --- | --- |
| **IaaS** | 仮想マシン・ストレージ・ネットワーク | OS・ミドルウェア・アプリ（OS から上） | Azure VM、Azure Disk、Virtual Network |
| **PaaS** | アプリ実行環境 | アプリとデータ（OS/基盤は不要） | App Service、Azure Functions、Azure SQL Database |
| **SaaS** | 完成したアプリ | データ・利用設定・ID のみ | Microsoft 365、Dynamics 365 |

---

## Microsoft Learnで確認すべき内容
- AZ-900 試験ガイドの「クラウドの概念」の最新サブ項目（比率 25–30%）。
- 責任共有モデルの**責任マトリクス**（どの行が誰の責任か）。
- CapEx/OpEx の定義と、クラウドが OpEx である理由。
- スケーラビリティの**垂直 vs 水平**、HA と SLA の関係。

> 名称・比率は改訂される。`prompts/mcp-research.md` で随時最新を確認すること。

---

## 自分のAzure利用経験との対応
- 研究で立てた **VM は IaaS** の典型。OS のパッチやミドルウェアを自分で入れた経験が、責任マトリクスの「IaaS では OS から上が利用者」に一致。
- **Azure ML / Blob Storage は PaaS 寄り**。基盤運用は Azure 任せで、自分はデータとジョブに集中できた → 責任の境界が IaaS と違う。
- **必要なときだけ VM を立て、終わったら消した**経験 = 消費ベースモデル・水平スケーリング（台数の増減）・OpEx の実感。
- 開発経験との対応: **Vercel は PaaS/SaaS 的**（インフラ運用が不要）。自前サーバ運用=IaaS、Vercel=PaaS で整理できる。GitHub Actions の従量課金も消費ベースの一例。

---

## 重要用語
- **クラウドコンピューティング**: リソースをネット越しに従量で借りる仕組み。
- **責任共有モデル**: 事業者と利用者で責任を分担。データ/ID/アクセス管理は常に利用者。
- **CapEx / OpEx**: 前払いの設備投資 / 継続的な運用支出。クラウドは OpEx。
- **消費ベースモデル / pay-as-you-go**: 使った分だけ支払う。
- **スケーラビリティ**: 垂直 (scale up/down=能力) / 水平 (scale out/in=台数)。
- **高可用性 (HA) / SLA**: 使える状態の維持 / 可用性の保証値。
- **信頼性 (Reliability)**: 障害から回復し機能し続ける能力。
- **予測可能性 (Predictability)**: 性能とコストを予測できる性質。
- **IaaS / PaaS / SaaS**: 借りる抽象度の違い（インフラ / プラットフォーム / 完成アプリ）。
- **サーバーレス**: インフラ非管理・イベント駆動・従量課金（例: Azure Functions）。
- **パブリック / プライベート / ハイブリッド**: クラウドのデプロイモデル。
- （関連）**弾力性 (Elasticity)**: 需要変化に合わせ素早く増減する性質。スケーラビリティと併せて語られる。

---

## ハンズオン課題
- 手を動かす前の概念整理回。**IaaS / PaaS / SaaS の Azure サービスを 2 つずつ**自分で挙げ、上表と突き合わせる。
- 責任マトリクスを見ながら「**VM の OS パッチは誰の責任か / Azure SQL Database では誰か**」を自分の言葉で説明する。
- （任意・無料）Azure Pricing Calculator を開き、小型 VM を 1 つ選んで「消費ベース＝使った分だけ」の料金イメージを掴む。

---

## 小テスト
1. OS のパッチ適用が利用者の責任になるのは IaaS / PaaS / SaaS のどれか。
2. クラウドが CapEx ではなく OpEx に分類される理由を一言で。
3. VM の CPU/RAM を増やすのは垂直 / 水平スケーリングのどちらか。
4. どのデプロイモデルでも**常に利用者の責任**である領域を 3 つ挙げよ。

<details><summary>解答</summary>

1. IaaS（PaaS/SaaS では OS は Microsoft の責任）。
2. ハードを前払いで買うのではなく、使った分を継続的な運用費として支払うため。
3. 垂直スケーリング（scale up）。台数を増やすのは水平 (scale out)。
4. データ / 構成・設定 / ID・ユーザー（加えてアカウント・アクセス管理・エンドポイントも利用者が保持）。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Study guide for Exam AZ-900（Skills measured as of January 14, 2026）](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900) — クラウド概念の出題範囲・比率（25–30%）とサブ項目を確認。
- [Learning Path: Describe cloud concepts](https://learn.microsoft.com/training/paths/microsoft-azure-fundamentals-describe-cloud-concepts/) — 本章全体の公式ラーニングパス。
- [Shared responsibility in the cloud](https://learn.microsoft.com/azure/security/fundamentals/shared-responsibility) — 責任共有モデルと責任マトリクス（常に利用者責任=データ/構成/ID）。
- [Describe the consumption-based model](https://learn.microsoft.com/training/modules/describe-cloud-compute/6-describe-consumption-based-model) — CapEx/OpEx、pay-as-you-go、容量計画。
- [Describe the benefits of high availability and scalability](https://learn.microsoft.com/training/modules/describe-benefits-use-cloud-services/2-high-availability-scalability-cloud) — HA/SLA、垂直 vs 水平スケーリング。
- [Describe the benefits of reliability and predictability](https://learn.microsoft.com/training/modules/describe-benefits-use-cloud-services/3-reliability-predictability-cloud) — 信頼性（障害からの回復）と予測可能性（性能・コスト）。
- [Describe cloud service types (IaaS/PaaS/SaaS)](https://learn.microsoft.com/training/modules/describe-cloud-service-types/) — 各サービス種別の定義とユースケース。
