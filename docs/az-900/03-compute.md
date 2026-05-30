# 03 コンピューティング (Compute Services)

## この章で学ぶこと
- Azure の主要なコンピューティングサービスと使い分け。
  - **Virtual Machines (VM)**: IaaS。OS ごと自分で管理。
  - **Virtual Machine Scale Sets / 可用性セット**: VM の冗長・自動スケール。
  - **App Service**: PaaS。Web アプリ/API をマネージドにホスト。
  - **Azure Functions**: サーバーレス。イベント駆動・従量課金。
  - **Azure Container Instances (ACI) / Azure Kubernetes Service (AKS)**: コンテナ実行。
- VM のサイズ、停止と「割り当て解除」の違い、課金との関係。

## AZ-900で問われるポイント
- 各サービスの**抽象度と使い分け**: VM(IaaS) ↔ App Service(PaaS) ↔ Functions(サーバーレス) ↔ コンテナ。
- **サーバーレス**の特徴（インフラ管理不要・イベント駆動・使った分だけ課金）。
- **VM の課金の落とし穴**: 「停止 (Stopped)」だけでは課金が続く場合があり、**「停止済み (割り当て解除 / Deallocated)」**にしないと計算リソースの課金が止まらない。
- コンテナ: **ACI = 手軽な単発/軽量**、**AKS = 本格的なオーケストレーション**。

## Microsoft Learnで確認すべき内容
- VM / App Service / Functions / ACI / AKS の公式比較。
- VM の電源状態（Running / Stopped / Stopped-deallocated）と課金の関係。
- 可用性セット・可用性ゾーン・Scale Sets の違い。

## 自分のAzure利用経験との対応
- 研究で立てた **VM はまさに IaaS**。サイズ選定（vCPU/メモリ）と料金の関係を実感したはず。
- 「使い終わったのに課金されていた」経験があれば、**割り当て解除し忘れ**が原因の可能性。本章の最重要ポイント。
- 開発経験との対応: **Vercel ≒ App Service/Functions 的な PaaS/サーバーレス**。自前 VM 運用との手間の差で理解する。
- Azure ML の**コンピューティングクラスター**は、内部的に VM 群を使うイメージ。

## 重要用語
- **Virtual Machine (VM)**: IaaS の仮想サーバ。
- **可用性セット (Availability Set)**: 同一データセンター内での障害分散（更新/障害ドメイン）。
- **可用性ゾーン (Availability Zone)**: ゾーン間での冗長配置。
- **Virtual Machine Scale Sets**: 同一構成 VM を自動スケール。
- **App Service**: マネージドな Web アプリ/API ホスティング (PaaS)。
- **Azure Functions**: サーバーレス関数 (FaaS)。
- **ACI / AKS**: コンテナインスタンス / Kubernetes サービス。
- **割り当て解除 (Deallocated)**: VM の計算リソースを解放し、計算課金を止めた状態。

## ハンズオン課題
- `docs/hands-on/vm-basics.md` を**実行前チェック → 作成 → 接続確認 → 割り当て解除 → 削除**の順で実施。
- `az vm get-instance-view` などで電源状態を確認し、「停止」と「割り当て解除」で表示がどう変わるかを観察する。

## 小テスト
1. インフラ管理不要・イベント駆動・従量課金が特徴のサービスは何か。
2. VM の計算課金を確実に止めるには、どの状態にすればよいか。
3. 本格的なコンテナオーケストレーションに使うサービスは ACI / AKS のどちらか。

<details><summary>解答</summary>

1. Azure Functions（サーバーレス）。
2. 「停止済み（割り当て解除 / Deallocated）」。単なる OS シャットダウンでは課金が続くことがある。
3. AKS（Azure Kubernetes Service）。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
