# 04 ネットワーキング (Networking)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の**ネットワーク**部分に対応。
> ✅ Microsoft Learn の公式トレーニング（Describe Azure networking services）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。

## この章で学ぶこと
公式の出題サブ項目は次のとおりです。

1. 仮想ネットワーク (VNet)・サブネット・**パブリック/プライベートエンドポイント**
2. **VNet ピアリング**
3. **Azure DNS**
4. **VPN Gateway** による接続
5. **ExpressRoute** の使いどころ
6. 基本的なネットワークアクセス制御（**NSG** など）

---

## AZ-900で問われるポイント

### A. 仮想ネットワーク (VNet) の主な機能 ★頻出
VNet は Azure 内のプライベートネットワークの基本ブロック。公式が挙げる主な機能は次の 7 つ。

1. **分離とセグメント化**: プライベート IP アドレス空間（内部のみ・インターネット非ルーティング）を定義し、**サブネット**に分割。
2. **インターネット通信**: リソースに**パブリック IP** を割り当てる／**パブリックロードバランサー**の背後に置くことで受信を許可。
3. **Azure リソース間通信**: VM だけでなく AKS や VMSS なども接続。**サービスエンドポイント**で Azure SQL / ストレージ等にも接続。
4. **オンプレミスとの通信**: P2S VPN / S2S VPN / ExpressRoute（下記 D・E）。
5. **トラフィックのルーティング**: **ルートテーブル / BGP / ユーザー定義ルート (UDR)** で制御。
6. **トラフィックのフィルタリング**: **NSG** や**ネットワーク仮想アプライアンス (NVA)**（ファイアウォール等の専用 VM）。
7. **VNet 同士の接続**: **VNet ピアリング**。

- **スコープ**: VNet は**単一リージョン**かつ**単一サブスクリプション**に属する。別リージョンの VNet 同士はピアリングで接続。

### B. パブリック / プライベートエンドポイント
- **パブリックエンドポイント**: **パブリック IP** を持ち、世界中からアクセス可能。
- **プライベートエンドポイント**: VNet 内に存在し、その**アドレス空間内のプライベート IP** を持つ（外に出さずに内部接続）。

### C. VNet ピアリング (Peering)
- 2 つの VNet を**直接接続**。トラフィックは**プライベート**で **Microsoft バックボーン**を通り、**公衆インターネットを経由しない**。
- ピア同士は**別リージョンでも可**（グローバルに相互接続できる）。

### D. VPN Gateway（オンプレ接続：暗号化トンネル）
- **インターネット経由の暗号化トンネル**でオンプレと接続する仮想ネットワークゲートウェイ。
  - **ポイント対サイト (P2S)**: **1 台のコンピューター**が暗号化 VPN で VNet に接続（開発・お試し向け）。
  - **サイト対サイト (S2S)**: オンプレの **VPN デバイス/ゲートウェイ** ↔ Azure VPN Gateway。拠点全体を接続。

### E. ExpressRoute（オンプレ接続：専用線）★VPN との違いが頻出
- 接続プロバイダー経由の**専用プライベート接続**で、**公衆インターネットを通らない**。より高帯域・低遅延・高セキュリティが必要な環境向け。
- **VPN Gateway vs ExpressRoute**: VPN=インターネット経由の暗号化トンネル（手軽・安価）／ExpressRoute=専用線（インターネット非経由・高帯域・高コスト）。
- （補足）ExpressRoute の「ピアリング」: **プライベートピアリング**＝VNet 内 IaaS への接続、**Microsoft ピアリング**＝Microsoft 365 / PaaS など公開サービスへの接続。

### F. ネットワークセキュリティグループ (NSG)
- インバウンド/アウトバウンドの**許可・拒否ルール**の集合。**送信元/宛先 IP・ポート・プロトコル**でフィルタ。サブネットや NIC に関連付ける。

### G. Azure DNS
- DNS ドメインの**ホスティングサービス**。Microsoft のインフラで名前解決を提供。利点:
  - **信頼性・性能**: グローバルな DNS サーバ群＋**Anycast**（最も近いサーバが応答）。
  - **セキュリティ**: ARM ベースで RBAC・アクティビティログ・リソースロックを活用。
  - **使いやすさ**: Portal / PowerShell / CLI / REST API で管理。Azure の認証・課金と統合。
  - **プライベート DNS ドメイン**（VNet 内で独自ドメイン名）、**エイリアスレコード**（Public IP / Traffic Manager / CDN 等を指し、IP 変化に自動追従）。
  - ⚠️ **Azure DNS でドメイン名は購入できない**（App Service ドメインか外部レジストラで購入し、ホスティングのみ Azure DNS）。
- （補足）リージョン選択が不要な**グローバルサービス**（→ 02章。Entra ID / Traffic Manager / Azure DNS）。

---

## Microsoft Learnで確認すべき内容
- VNet の 7 機能と、パブリック/プライベートエンドポイントの違い。
- ピアリングが「Microsoft バックボーン経由・インターネット非経由」である点。
- P2S と S2S の違い、VPN Gateway と ExpressRoute の使い分け。
- NSG のフィルタ条件（送信元/宛先 IP・ポート・プロトコル）。
- Azure DNS の利点と「ドメインは買えない」点。

> 名称・仕様は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- 研究 VM に SSH/RDP で接続したとき、裏で **VNet・サブネット・パブリック IP・NSG（ポート許可）**が働いていた。
- 「ポート 22 / 3389 を開けた」経験 = **NSG のインバウンド許可ルール**そのもの（→ `docs/hands-on/networking-basics.md`）。
- 研究データ用ストレージへのアクセス制御 = **サービスエンドポイント / プライベートエンドポイント**の発想。
- 開発経験との対応: PostgreSQL の許可 IP 設定 ≒ NSG。独自ドメインの DNS 設定経験 ≒ Azure DNS のレコード管理。

---

## 重要用語
- **Virtual Network (VNet)**: Azure 内のプライベートネットワーク（単一リージョン・単一サブスクリプション）。
- **サブネット (Subnet)**: VNet のアドレス空間を分割した範囲。
- **パブリック/プライベートエンドポイント**: パブリック IP で公開 / VNet 内のプライベート IP。
- **VNet ピアリング**: VNet 同士の直接接続（Microsoft バックボーン経由）。
- **VPN Gateway / P2S / S2S**: 暗号化トンネル接続 / 単一PC接続 / 拠点間接続。
- **ExpressRoute**: 専用プライベート接続（インターネット非経由）。
- **NSG / NVA**: 許可/拒否ルール集合 / ファイアウォール等の専用 VM。
- **ルートテーブル / UDR / BGP**: ルーティング制御の手段。
- **サービスエンドポイント**: VNet から Azure PaaS（SQL/ストレージ等）への安全な経路。
- **Azure DNS**: DNS ドメインのホスティング（Anycast・プライベートDNS・エイリアスレコード）。

---

## ハンズオン課題
- `docs/hands-on/networking-basics.md` に沿って、VNet とサブネットを 1 つ作成し、NSG ルール（自分の IP からの SSH のみ許可）を確認する。
- `az network vnet list -o table` / `az network nsg rule list` で構成を確認し、**削除手順まで**実施。
- ※ **VPN Gateway / ExpressRoute は課金が大きい**ため、本リポジトリでは作成せず概念理解に留める。

---

## 小テスト
1. インターネットを経由せず専用線でオンプレと接続するサービスは何か。
2. VNet 同士を直接つなぎ、トラフィックを Microsoft バックボーンに保つ機能は何か。
3. VM の特定ポートへの受信を許可/拒否する仕組みは何か。
4. P2S VPN と S2S VPN の違いを一言で。
5. Azure DNS でドメイン名そのものを購入できるか。

<details><summary>解答</summary>

1. ExpressRoute（専用プライベート接続・インターネット非経由）。
2. VNet ピアリング。
3. ネットワークセキュリティグループ (NSG)。
4. P2S=単一コンピューターからの接続 / S2S=オンプレ VPN デバイス(拠点)と Azure VPN Gateway の接続。
5. できない（App Service ドメインか外部レジストラで購入し、ホスティングのみ Azure DNS）。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe Azure virtual networking（training unit）](https://learn.microsoft.com/training/modules/describe-azure-networking-services/2-virtual-network) — VNet の7機能、パブリック/プライベートエンドポイント、ルーティング、フィルタ、ピアリング。
- [Describe Azure DNS（training unit）](https://learn.microsoft.com/training/modules/describe-azure-networking-services/5-domain-name-system) — Azure DNS の利点・プライベートDNS・エイリアスレコード・「ドメインは買えない」。
- [What is Azure Virtual Network?](https://learn.microsoft.com/azure/virtual-network/virtual-networks-overview) — VNet の用途とオンプレ接続（P2S/S2S/ExpressRoute）。
- [Azure virtual network peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview) — ピアリングのプライベート性・バックボーン経由。
- [Network security groups](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview) — NSG のルールとフィルタ条件。
- [ExpressRoute circuits and peering](https://learn.microsoft.com/azure/expressroute/expressroute-circuit-peerings) — プライベートピアリング / Microsoft ピアリング。
