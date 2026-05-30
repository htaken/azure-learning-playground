# 10 模試・間違いノート / 学習トラッカー

このファイルは、AZ-900 の**進捗管理・間違いの蓄積・学習ログ**を集約する場所です。
`prompts/quiz-generator.md` や `prompts/daily-study.md` で生成したメモをここに追記し、下の**カバレッジ表**で範囲の網羅状況を可視化します。

> 使い方: ①公式練習リソースで力試し → ②間違いを「間違いノート」へ → ③毎日のセッションを「学習ログ」へ → ④習得したらカバレッジ表にチェック。

---

## 公式の練習リソース（Microsoft Learn）

- **無料 Practice Assessment（必ず活用）**: [AZ-900 練習評価](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/practice/assessment?assessment-type=practice&assessmentId=23) — 何度でも無料。各設問に正答・根拠・追加リンク付き。**高得点は本番合格の可能性を高める**（公式 FAQ）。
- **試験サンドボックス**: [aka.ms/examdemo](https://aka.ms/examdemo) — 本番の操作環境を事前体験。
- **各モジュールの知識チェック (Module assessment)**: 3 つの学習パス（→ `00-overview.md`）の各モジュール末尾。
- **合格点**: 700 点以上。目安として、本リポジトリ内の `quiz-generator` 小テストで**各領域 70% 以上を 2 回連続**を中間目標にする。

---

## ドメイン別カバレッジ自己チェック

公式の出題サブ項目（Skills measured as of 2026-01-14）。「自分の言葉で説明でき、小テストで安定して正解できる」状態になったらチェックを入れる。

### 1. クラウドの概念 (25–30%) → `01`
- [ ] クラウドコンピューティングの定義
- [ ] 責任共有モデル
- [ ] クラウドモデル（パブリック/プライベート/ハイブリッド）と適用ユースケース
- [ ] 消費ベースモデル / 料金モデルの比較
- [ ] サーバーレス
- [ ] 利点: 高可用性とスケーラビリティ
- [ ] 利点: 信頼性と予測可能性
- [ ] 利点: セキュリティとガバナンス
- [ ] 利点: 管理性
- [ ] IaaS / PaaS / SaaS と各ユースケース

### 2. Azure のアーキテクチャとサービス (35–40%) → `02`〜`07`
**コアコンポーネント → `02`**
- [ ] リージョン / リージョンペア / ソブリンリージョン
- [ ] 可用性ゾーン
- [ ] データセンター
- [ ] リソース / リソースグループ
- [ ] サブスクリプション
- [ ] 管理グループ
- [ ] 階層（管理グループ→サブスクリプション→RG→リソース）

**コンピューティング・ネットワーク → `03` / `04`**
- [ ] コンピューティング種別の比較（コンテナ / VM / Functions）
- [ ] VM のオプション（VM / VMSS / 可用性セット / Azure Virtual Desktop）
- [ ] VM に必要なリソース
- [ ] アプリのホスティング（Web Apps / コンテナ / VM）
- [ ] 仮想ネットワーク（VNet / サブネット / ピアリング / DNS / VPN Gateway / ExpressRoute）
- [ ] パブリック / プライベートエンドポイント

**ストレージ → `05`**
- [ ] ストレージサービスの比較（Blob/Files/Queue/Disk/Table）
- [ ] ストレージ階層（Hot/Cool/Cold/Archive）
- [ ] 冗長性（LRS/ZRS/GRS/GZRS）
- [ ] ストレージアカウントのオプション・種類
- [ ] ファイル移動（AzCopy / Storage Explorer / File Sync）
- [ ] 移行（Azure Migrate / Data Box）

**ID・アクセス・セキュリティ → `06` / `07`**
- [ ] ディレクトリサービス（Entra ID / Entra Domain Services）
- [ ] 認証方式（SSO / MFA / パスワードレス）
- [ ] 外部 ID とゲストアクセス
- [ ] 条件付きアクセス
- [ ] Azure RBAC
- [ ] ゼロトラスト
- [ ] 多層防御
- [ ] Microsoft Defender for Cloud

### 3. Azure の管理とガバナンス (30–35%) → `08` / `09`（＋管理/監視ツール）
**コスト管理 → `08`**
- [ ] コストに影響する要因
- [ ] Pricing Calculator（TCO Calculator は廃止）
- [ ] Microsoft Cost Management
- [ ] タグの目的

**ガバナンスとコンプライアンス → `09`**
- [ ] Microsoft Purview
- [ ] Azure Policy
- [ ] リソースロック
- [ ] Service Trust Portal

**管理・デプロイのツール（※本リポジトリに独立章なし → 公式モジュールで補完）**
- [ ] Azure portal / Azure Cloud Shell（CLI・PowerShell）
- [ ] Azure Arc
- [ ] Azure Resource Manager (ARM) / Bicep（IaC）
- 補完先: [Describe features and tools for managing and deploying Azure resources](https://learn.microsoft.com/training/modules/describe-features-tools-manage-deploy-azure-resources/)

**監視のツール（※本リポジトリに独立章なし → 公式モジュールで補完）**
- [ ] Azure Advisor
- [ ] Azure Service Health
- [ ] Azure Monitor（Log Analytics / Application Insights / アラート）
- 補完先: [Describe monitoring tools in Azure](https://learn.microsoft.com/training/modules/describe-monitoring-tools-azure/)

> ⚠️ サブ項目は改訂されうる。`prompts/mcp-research.md` で最新の Skills measured と突き合わせて更新すること。

---

## 間違いノート（テンプレート）

新しく間違えたら、以下をコピーして上から追記。

```md
### 復習: {{テーマ}}（{{AZ-900領域}}）
- **間違えた内容**:
- **正しい理解**:
- **覚え方 / 区別のコツ**:
- **参照**: {{公式URL}}
- 状態: 未克服 / 克服済み（{{日付}}）
```

### （ここに間違いノートを追記）

<!-- 例:
### 復習: VM の停止と割り当て解除（アーキテクチャとサービス）
- **間違えた内容**: 「停止」すれば課金は止まると思っていた。
- **正しい理解**: OS シャットダウンだけでは計算課金が続く場合がある。「割り当て解除 (Deallocated)」で計算課金が止まる。
- **覚え方**: az では `az vm deallocate`。Portal の「停止」は割り当て解除も行うことが多い。
- **参照**: docs/az-900/03-compute.md
- 状態: 未克服
-->

---

## 学習ログ（テンプレート）

```md
## {{YYYY-MM-DD}} の学習ログ
- テーマ:
- 学んだ要点:
- ハンズオン: 実施 / 未実施（{{内容}}）
- 次回復習:
- 参照: {{公式URL}}
```

### （ここに学習ログを追記）

---

## 模試 / Practice Assessment スコア記録

| 日付 | 範囲 | 正答率 | 弱点領域 | メモ |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

> 目標: 公式 Practice Assessment と `quiz-generator` 小テストで、**各領域 70% 以上を 2 回連続**。本番合格点は 700。

---

## 克服済みリスト

2 回連続正解できた項目をここに移して、自信の記録にする。

-

---

## 参照（Microsoft Learn）
- [AZ-900 無料 Practice Assessment](https://learn.microsoft.com/credentials/certifications/azure-fundamentals/practice/assessment?assessment-type=practice&assessmentId=23) — 公式練習問題（無料・回数無制限）。
- [Practice Assessments の FAQ](https://learn.microsoft.com/credentials/certifications/frequently-asked-questions#practice-assessments-frequently-asked-questions) — 高得点が合格可能性を高める旨。
- [Study guide for Exam AZ-900](https://learn.microsoft.com/credentials/certifications/resources/study-guides/az-900) — 最新の Skills measured（カバレッジ表の出典）。
- [試験サンドボックス](https://aka.ms/examdemo) — 本番環境の体験。
