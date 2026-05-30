# 07 セキュリティ (Security)

## この章で学ぶこと
- **ゼロトラスト (Zero Trust)** と **多層防御 (Defense in Depth)** の考え方。
- **Microsoft Defender for Cloud**: セキュリティ態勢の可視化と推奨事項、セキュアスコア。
- **Microsoft Sentinel**: クラウドネイティブな SIEM/SOAR（脅威検知・対応）。
- ネットワーク防御: **Azure Firewall**、**DDoS Protection**、NSG（→ 04 章）。
- 機密情報の保護: **Azure Key Vault**（キー・シークレット・証明書の管理）。

## AZ-900で問われるポイント
- **ゼロトラスト**: 「決して信頼せず、常に検証する」。社内/社外を問わず都度検証。
- **多層防御**: データ/アプリ/コンピュート/ネットワーク/境界/物理 など層ごとに防御を重ねる。
- **Defender for Cloud**: 構成のリスク評価・改善提案（セキュアスコア）。
- **Sentinel**: ログを集約し脅威を検知・自動対応する SIEM/SOAR。
- **Key Vault**: シークレットを安全に集中管理（コードに秘密を埋め込まない）。
- **Azure Firewall vs NSG**: Firewall = マネージドな高機能ファイアウォール / NSG = サブネット・NIC 単位の基本ルール。

## Microsoft Learnで確認すべき内容
- ゼロトラストの原則と多層防御モデルの図。
- Defender for Cloud / Sentinel / Key Vault / Azure Firewall / DDoS Protection の公式概要。
- Firewall と NSG の役割分担。

## 自分のAzure利用経験との対応
- 研究で接続文字列や API キーをどこに置いていたか。**Key Vault** に集約するのがあるべき姿（コード直書きを避ける）。
- `.gitignore` で秘密情報をコミットしない方針（本リポジトリでも徹底）は、セキュリティの基本実践そのもの。
- 開発経験との対応: `.env` / Vercel の環境変数 ≒ Key Vault の発想。GitHub Actions のシークレット管理とも対応。

## 重要用語
- **ゼロトラスト (Zero Trust)**: 常に検証する前提のセキュリティモデル。
- **多層防御 (Defense in Depth)**: 複数層で防御を重ねる考え方。
- **Microsoft Defender for Cloud**: セキュリティ態勢管理（CSPM）と保護。
- **セキュアスコア (Secure Score)**: セキュリティ状態の数値指標。
- **Microsoft Sentinel**: SIEM/SOAR。
- **Azure Key Vault**: キー/シークレット/証明書の集中管理。
- **Azure Firewall / DDoS Protection**: ネットワーク境界防御。

## ハンズオン課題
- **低リスクの確認中心**。Defender for Cloud の「セキュアスコア」画面を Portal で眺め、推奨事項の例を 1 つメモする（設定変更は慎重に）。
- 任意: Key Vault を 1 つ作成 → シークレットを 1 件登録 → `az keyvault secret show` で取得 → **削除**（コストは小さいが、削除手順を必ず実施。論理削除/消去保護に注意）。

## 小テスト
1. 「社内ネットワークだからといって信頼せず、常に検証する」考え方を何と呼ぶか。
2. シークレットや証明書を安全に集中管理する Azure サービスは何か。
3. セキュリティ態勢を可視化し改善提案やセキュアスコアを提供するサービスは何か。

<details><summary>解答</summary>

1. ゼロトラスト (Zero Trust)。
2. Azure Key Vault。
3. Microsoft Defender for Cloud。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
