# 07 セキュリティ (Security)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の「**Identity, access, and security**」のうち**セキュリティ概念**部分に対応（ID・アクセスは 06 章）。
> ✅ Microsoft Learn の公式トレーニング（Describe Azure identity, access, and security）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
公式の出題サブ項目（セキュリティ部分）は次の 3 つです。

1. **ゼロトラスト (Zero Trust)** の概念
2. **多層防御 (Defense in Depth)** モデルの目的
3. **Microsoft Defender for Cloud** の目的

---

## AZ-900で問われるポイント

### A. ゼロトラスト (Zero Trust) ★頻出
- 「**侵害を前提 (assume breach)** とし、各リクエストを**信頼できないネットワークから来たもの**として検証する」セキュリティモデル。
- 3 つの指針:
  - **明示的に検証する (Verify explicitly)**: 利用可能な全データポイントに基づき毎回認証・承認する。
  - **最小権限アクセス (Use least privilege)**: JIT/JEA（必要なときだけ・必要な分だけ）、リスクベースの適応的ポリシー、データ保護。
  - **侵害を想定する (Assume breach)**: 影響範囲を限定しアクセスをセグメント化、エンドツーエンド暗号化、分析で可視化・脅威検知。
- **境界型からの転換**: 「社内ネットワークだから安全」ではなく、**場所ではなく認証に基づいてアクセスを許可**する。
- 例: 未管理デバイス・公衆ネットワークからのサインインでも、ID・デバイス状態・リスクを評価し、低リスクアプリは許可／機微なシステムは MFA 要求／高リスクはブロック。

### B. 多層防御 (Defense in Depth) ★頻出
- 目的: **データを不正アクセスから守る**。複数の防御層を重ね、攻撃の進行を遅らせる。1 層が破られても次の層が守る（単一の層に依存しない）。
- **7 層**（外側 → 中心の**データ**へ）:

| 層 | 役割（公式） |
| --- | --- |
| **物理セキュリティ** | データセンターのハードウェアへの物理アクセスを保護（最初の防御線） |
| **ID とアクセス** | SSO・MFA、アクセス制御、サインイン/変更の監査 |
| **境界 (Perimeter)** | **DDoS 保護**、境界ファイアウォールで大規模攻撃を検知・緩和 |
| **ネットワーク** | リソース間通信の制限、**既定で拒否**、受信/送信アクセスの制限、オンプレへの安全な接続 |
| **コンピューティング** | VM への安全なアクセス、エンドポイント保護、パッチ適用 |
| **アプリケーション** | 脆弱性のないアプリ、機密は **Azure Key Vault** に保存、セキュリティを設計要件に |
| **データ** | データへのアクセス制御、**保存時/転送時の暗号化**、キー/シークレットは Key Vault で管理 |

- 攻撃者の最終目的はほぼ常に**データ**（DB、VM のディスク、SaaS、クラウドストレージ）。

### C. Microsoft Defender for Cloud ★頻出
- **セキュリティ態勢管理 (CSPM) ＋脅威保護**サービス。クラウド/オンプレ/ハイブリッド/マルチクラウド（AWS・GCP も）を監視し、推奨事項とアラートを提供。
- Azure ネイティブで追加デプロイなしに多くのサービスを監視。非 Azure マシンは **Azure Arc** で対象に拡張。
- **3 つの柱（Assess / Secure / Defend）**:
  - **継続的に評価 (Continuously assess)**: 態勢を把握し脆弱性を追跡（VM・コンテナレジストリ・SQL）。
  - **セキュリティ強化 (Secure)**: **Microsoft cloud security benchmark (MCSB)** に沿って強化。**Azure Policy がベース**で、推奨事項を**セキュリティコントロール**にまとめ**セキュアスコア (Secure Score)** を算出。
  - **防御 (Defend)**: 脅威検知時に**セキュリティアラート**を生成、kill-chain 分析で関連アラートを相関。**高度な脅威保護**（JIT VM アクセス、適応型アプリ制御など）。

---

## Microsoft Learnで確認すべき内容
- ゼロトラストの 3 指針と「場所ではなく認証で許可」の転換。
- 多層防御の 7 層と、各層の代表的な対策（境界=DDoS/FW、データ=暗号化）。
- Defender for Cloud の 3 つの柱（Assess/Secure/Defend）とセキュアスコア・MCSB。

> 名称・仕様は改訂されうる。`prompts/mcp-research.md` で最新確認すること。
> 補足: **Azure Key Vault**（シークレット/キー/証明書管理）は多層防御のアプリ/データ層に登場。Microsoft Sentinel（SIEM/SOAR）・Azure Firewall・DDoS Protection は関連サービスだが、本セクションの中心は上記 3 トピック。

---

## 自分のAzure利用経験との対応
- 研究で接続文字列や API キーをどこに置いていたか。**コード直書きを避け Key Vault に集約**するのがあるべき姿（多層防御の「アプリ/データ層」）。
- このリポジトリの `.gitignore` で秘密情報をコミットしない方針＝多層防御の実践そのもの。
- `az login` のたびに ID・デバイス・リスクで判定される（条件付きアクセス → 06章）＝ゼロトラストの「明示的に検証」。
- 開発経験との対応: `.env` / Vercel 環境変数 / GitHub Actions シークレット ≒ Key Vault の発想。最小権限は RBAC（06章）と一体。

---

## 重要用語
- **ゼロトラスト (Zero Trust)**: 侵害前提・常に検証。3指針=明示的に検証/最小権限/侵害を想定。
- **多層防御 (Defense in Depth)**: 物理→ID→境界→ネットワーク→コンピュート→アプリ→データ の 7 層。
- **DDoS 保護 / 境界ファイアウォール**: 境界層の対策。
- **Microsoft Defender for Cloud**: CSPM＋脅威保護。Assess/Secure/Defend。
- **セキュアスコア (Secure Score)**: セキュリティ態勢の数値指標。
- **MCSB (Microsoft cloud security benchmark)**: 強化の基準。
- **Azure Key Vault**: キー/シークレット/証明書の集中管理（アプリ/データ層）。

---

## ハンズオン課題
- **低リスクの確認中心**。Defender for Cloud の「セキュアスコア」画面を Portal で眺め、推奨事項の例を 1 つメモする（設定変更は慎重に）。
- 多層防御の 7 層を紙に書き、これまでのハンズオン（NSG=ネットワーク層、VM=コンピュート層、Blob 暗号化=データ層）がどの層に当たるか対応づける。
- 任意: Key Vault を作成 → シークレットを 1 件登録 → `az keyvault secret show` で取得 → **削除**（論理削除/消去保護に注意。削除手順を必ず実施）。

---

## 小テスト
1. ゼロトラストの 3 つの指針を挙げよ。
2. 多層防御で中心に置かれ、最終的に守りたいものは何か。
3. DDoS 保護や境界ファイアウォールはどの層の対策か。
4. Defender for Cloud の 3 つの柱を挙げよ。
5. セキュリティ態勢を数値で示す指標を何と呼ぶか。

<details><summary>解答</summary>

1. 明示的に検証する / 最小権限アクセス / 侵害を想定する。
2. データ。
3. 境界 (Perimeter) 層。
4. 継続的に評価 (Assess) / セキュリティ強化 (Secure) / 防御 (Defend)。
5. セキュアスコア (Secure Score)。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe Zero Trust model（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/7-describe-zero-trust-model) — 侵害前提と 3 指針。
- [Describe defense-in-depth（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/8-describe-defense-depth) — 7 層と各層の役割。
- [Describe Microsoft Defender for Cloud（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/9-describe-microsoft-defender-for-cloud) — Assess/Secure/Defend、セキュアスコア、MCSB。
