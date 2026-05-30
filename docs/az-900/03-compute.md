# 03 コンピューティング (Compute Services)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の「**Azure compute and networking services**」のうち**コンピューティング**部分に対応（ネットワークは 04 章）。
> ✅ Microsoft Learn の公式トレーニング（Describe Azure compute and networking services）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
公式の出題サブ項目（コンピューティング部分）は次のとおりです。

1. コンピューティング種別の比較（**仮想マシン / コンテナ / Functions**）
2. VM のオプション（**Azure VM / Virtual Machine Scale Sets / 可用性セット / Azure Virtual Desktop**）
3. VM に必要なリソース（サイズ・ストレージ・ネットワーク）
4. アプリのホスティングオプション（**Web Apps / コンテナ / VM**）

---

## AZ-900で問われるポイント

### A. コンピューティング種別の比較 ★頻出
| 種別 | 抽象度 | 特徴 | 代表サービス |
| --- | --- | --- | --- |
| **仮想マシン (VM)** | IaaS（制御が最大） | OS から上を自分で管理。最も自由・最も運用負荷大 | Azure Virtual Machines |
| **コンテナ** | 中間 | OS の**ユーザーモード部分**を共有し軽量・高密度。VM より弱い分離 | ACI / AKS / Container Apps |
| **Functions** | サーバーレス FaaS（制御が最小） | イベント駆動・**ゼロにスケール**・実行分だけ課金 | Azure Functions |

- **コンテナ vs VM**: VM は**カーネル含む完全な OS**を動かし強い分離だがリソース消費大。コンテナは**OS のユーザーモード部分のみ**で軽量・高密度だが分離は VM より弱い。
- **コンテナサービスの使い分け**:
  - **ACI (Container Instances)**: 単一/少数コンテナを手軽に。**オーケストレーションなし**（5つ動かすなら5インスタンス作る）。
  - **AKS (Kubernetes Service)**: 本格的なマネージド Kubernetes。**Kubernetes API/コントロールプレーンに直接アクセス**できる。
  - **Container Apps**: Kubernetes ベースの**サーバーレスコンテナ**。クラスタ管理不要・ゼロにスケール。K8s API への直接アクセスは不要な場合向け。
- **サーバーレス (Functions)**: インフラ非管理・イベント駆動・従量課金（→ 01章のサーバーレスと対応）。

### B. VM のオプション
- **Azure Virtual Machines**: IaaS の仮想サーバ。OS・ソフトを自分で制御。用途例: **テスト/開発、クラウドアプリのホスティング、データセンター拡張、災害復旧、リフト&シフト移行**。
- **Virtual Machine Scale Sets (VMSS)**: **同一構成の VM 群**を作成・管理。需要やスケジュールで**自動スケールアウト/イン**、ロードバランサと統合。最大 **1,000 VM**（Marketplace/ギャラリーイメージ）/ **600 VM**（カスタムマネージドイメージ）。**スケールセット自体は無料**（VM 分だけ課金）。
- **可用性セット (Availability Set)**: リージョン内で VM の冗長性を高める論理グループ。
  - **更新ドメイン (Update Domain)**: 計画メンテナンスで**まとめて再起動されうる**まとまり。
  - **障害ドメイン (Fault Domain)**: 電源/ネットワークの**共通障害点**を共有するまとまり。
  - **2 台以上**で **99.95% SLA**。セット自体は無料。AZ 対応リージョンでは**可用性ゾーン設計の方が広い障害分離**で好まれることが多い。
- **Azure Virtual Desktop (AVD)**: Windows のデスクトップ/アプリを**クラウドで仮想化**して提供（DaaS）。Windows のマルチセッションに対応し、どこからでもアクセスでき、集中管理しやすい。

### C. VM に必要なリソースとサイズ ★頻出
- VM 作成時に選ぶもの: **サイズ（用途・vCPU 数・RAM）/ ストレージ ディスク / ネットワーク（VNet・パブリック IP・ポート構成）**。
- **サイズファミリ**（用途別）:

| ファミリ | 特性 | 用途例 |
| --- | --- | --- |
| B | バースト・低コスト | 開発/テスト、たまに CPU が跳ねる用途 |
| D | 汎用 | Web サーバ、中小アプリ |
| E | メモリ最適化 | インメモリ DB、分析 |
| F | コンピューティング最適化 | CPU 集約アプリ |
| M | 大容量メモリ | 大規模 DB |
| L | ストレージ最適化 | 高スループットなデータ処理 |
| N | GPU 搭載 | AI 学習/推論、グラフィックス |

- **VM 名の読み方**: 例 `Standard_D2s_v5` → `D`=ファミリ（汎用）/ `2`=vCPU 数 / `s`=Premium SSD 対応 / `v5`=ハードウェア世代。

### D. アプリのホスティングオプション
- **ホスティングのスペクトラム**: **VM（制御が大）→ コンテナ → App Service（運用負荷が小）**。
- **Azure App Service**: インフラ管理なしで **Web アプリ / REST API / モバイルバックエンド / バックグラウンドジョブ**をホスト。**自動スケール・高可用性**、Windows/Linux、.NET/Java/PHP/Python/Node.js 等に対応。GitHub/Azure DevOps/Git からの継続的デプロイ可。
  - App Service のアプリ種別: **Web Apps / API Apps / WebJobs / Mobile Apps**（同一基盤で共通の利点）。

---

## Microsoft Learnで確認すべき内容
- VM / コンテナ / Functions の使い分け（制御 ⇔ 運用負荷のトレードオフ）。
- VMSS の上限（1,000 / 600）と「セット自体は無料」。
- 可用性セットの更新ドメイン / 障害ドメインと 99.95% SLA。
- VM サイズファミリ（B/D/E/F/M/L/N）と VM 名の読み方。
- App Service が扱うアプリ種別。

> 名称・上限は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- 研究で立てた **VM はまさに IaaS**。サイズ（vCPU/RAM）選定や、用途（計算・テスト）が「VM の使い所」に一致。
- **コスト注意（実務直結）**: VM は**単なる OS シャットダウン（停止）だけでは計算課金が続く場合がある**。計算課金を確実に止めるには **「割り当て解除 (Deallocated)」** か削除（`az vm deallocate`）。これが `docs/hands-on/vm-basics.md` の最重要ポイント。
- Azure ML の**コンピューティングクラスター**は内部的に VM 群（VMSS 的なスケール）を使うイメージ。
- 開発経験との対応: **Vercel ≒ App Service / Functions 的な PaaS・サーバーレス**。自前 VM 運用との手間の差で IaaS と PaaS を体感的に整理できる。

---

## 重要用語
- **Azure Virtual Machine (VM)**: IaaS の仮想サーバ（OS から上が自分の責任）。
- **コンテナ / ACI / AKS / Container Apps**: 軽量な実行単位 / 単発コンテナ / マネージド K8s / サーバーレスコンテナ。
- **Azure Functions**: サーバーレス FaaS（イベント駆動・ゼロにスケール・従量課金）。
- **Virtual Machine Scale Sets (VMSS)**: 同一 VM 群の自動スケール（最大1,000/600、セット自体は無料）。
- **可用性セット / 更新ドメイン / 障害ドメイン**: リージョン内の VM 冗長化（2台以上で99.95% SLA）。
- **Azure Virtual Desktop (AVD)**: クラウドのデスクトップ/アプリ仮想化 (DaaS)。
- **VM サイズファミリ**: B/D/E/F/M/L/N（用途別）。
- **App Service**: マネージドな Web/API/モバイル/ジョブのホスティング (PaaS)。
- **割り当て解除 (Deallocated)**: VM の計算リソースを解放し計算課金を止めた状態。

---

## ハンズオン課題
- `docs/hands-on/vm-basics.md` を **実行前チェック → 作成 → 接続確認 → 割り当て解除 → 削除** の順で実施。
- `az vm get-instance-view` で電源状態を確認し、「停止」と「割り当て解除」で表示（`Stopped` vs `Stopped (deallocated)`）がどう変わるか観察する。
- 作成時に選んだ**サイズ名（例: Standard_B1s）**を分解し、ファミリ/vCPU/世代を読み取る。

---

## 小テスト
1. イベント駆動・ゼロにスケール・実行分だけ課金が特徴の種別は何か。
2. オーケストレーションを持たず、単一/少数コンテナを手軽に動かすサービスはどれか。
3. 可用性セットで「計画メンテナンスでまとめて再起動されうる」まとまりを何と呼ぶか。
4. `Standard_D2s_v5` の `s` は何を表すか。
5. VM の計算課金を確実に止めるには、どの状態にすればよいか。

<details><summary>解答</summary>

1. Azure Functions（サーバーレス FaaS）。
2. Azure Container Instances (ACI)。本格的なオーケストレーションは AKS。
3. 更新ドメイン (Update Domain)。共通の電源/NW 障害点は障害ドメイン (Fault Domain)。
4. Premium SSD ストレージ対応。
5. 「停止済み（割り当て解除 / Deallocated）」。OS シャットダウンだけでは課金が続くことがある。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe Azure virtual machines（training unit）](https://learn.microsoft.com/training/modules/describe-azure-compute-networking-services/2-virtual-machines) — VM 用途・必要リソース・サイズファミリ・VMSS・可用性セット。
- [Describe application hosting options（training unit）](https://learn.microsoft.com/training/modules/describe-azure-compute-networking-services/7-describe-application-hosting-options) — ホスティングスペクトラムと App Service のアプリ種別。
- [Choose an Azure compute service](https://learn.microsoft.com/azure/architecture/guide/technology-choices/compute-decision-tree) — IaaS/PaaS/FaaS のホスティングモデルと制御⇔管理のトレードオフ。
- [Comparing Container Apps with other Azure container options](https://learn.microsoft.com/azure/container-apps/compare-options) — ACI / AKS / Container Apps / Functions の違い。
- [What are Virtual Machine Scale Sets?](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview) — VMSS の上限と課金。
- [Availability options for Azure Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/availability) — 可用性セット（更新/障害ドメイン、99.95% SLA）。
