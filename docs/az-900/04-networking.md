# 04 ネットワーキング (Networking)

## この章で学ぶこと
- **Virtual Network (VNet)** とサブネットの基本。
- **ネットワークセキュリティグループ (NSG)** によるトラフィック制御。
- オンプレミスとの接続: **VPN Gateway**（暗号化トンネル）と **ExpressRoute**（専用線）。
- 名前解決: **Azure DNS**。グローバル分散と負荷分散の入口。
- パブリック IP / プライベート IP の違い。

## AZ-900で問われるポイント
- **VNet** はクラウド内のプライベートネットワーク。サブネットで区切る。
- **NSG**: インバウンド/アウトバウンドの許可・拒否ルール（送信元/宛先/ポート/プロトコル）。
- **VPN Gateway vs ExpressRoute** の違い:
  - VPN Gateway = インターネット経由の**暗号化トンネル**（手軽・安価）。
  - ExpressRoute = 通信事業者経由の**専用線**（インターネットを通らない、高帯域・低遅延・高コスト）。
- パブリック IP（インターネット到達可）/ プライベート IP（VNet 内）。

## Microsoft Learnで確認すべき内容
- VNet / サブネット / NSG の公式定義と基本構成。
- VPN Gateway と ExpressRoute の比較表（用途・セキュリティ・コスト）。
- パブリック/プライベートエンドポイントの概念（概要レベル）。

## 自分のAzure利用経験との対応
- 研究 VM に SSH/RDP で接続したとき、裏で **VNet・サブネット・パブリック IP・NSG（ポート許可）**が働いていた。
- 「ポート 22 / 3389 を開けた」経験は、**NSG のインバウンド許可ルール**そのもの。
- 開発経験との対応: PostgreSQL に接続するときのファイアウォール/許可 IP 設定 ≒ NSG の発想。

## 重要用語
- **Virtual Network (VNet)**: Azure 内のプライベートネットワーク。
- **サブネット (Subnet)**: VNet を分割した範囲。
- **ネットワークセキュリティグループ (NSG)**: トラフィックの許可/拒否ルールの集合。
- **VPN Gateway**: インターネット経由の暗号化接続。
- **ExpressRoute**: 専用線によるプライベート接続。
- **Azure DNS**: Azure 上の DNS ホスティング。
- **パブリック IP / プライベート IP**: インターネット到達可 / VNet 内アドレス。

## ハンズオン課題
- `docs/hands-on/networking-basics.md` に沿って、VNet とサブネットを 1 つ作成し、NSG ルールを確認する。
- `az network vnet list -o table` / `az network nsg rule list` で構成を確認し、**削除手順まで**実施。
- ※ VPN Gateway / ExpressRoute は**課金が大きい**ため、本リポジトリでは作成せず概念理解に留める。

## 小テスト
1. インターネットを経由せず専用線でオンプレと接続するサービスは何か。
2. VM の特定ポートへの受信を許可/拒否する仕組みは何か。
3. VNet を区切って用途別に分ける単位を何と呼ぶか。

<details><summary>解答</summary>

1. ExpressRoute。
2. ネットワークセキュリティグループ (NSG)。
3. サブネット (Subnet)。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
