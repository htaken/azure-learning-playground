# ハンズオン: Networking（VNet / サブネット / NSG）の基本

> 対応章: [`docs/az-900/04-networking.md`](../az-900/04-networking.md)
> **着手前に必ず [`cost-checklist.md`](./cost-checklist.md) を読むこと。**

VNet・サブネット・NSG を作って構成を確認します。**VNet・サブネット・NSG 自体は基本的に無料**で、課金リスクの低いハンズオンです（高額な VPN Gateway / ExpressRoute は作りません）。

---

## 🎯 ゴール
- VNet とサブネットの関係を理解する。
- NSG のインバウンド/アウトバウンドルールの構造を理解する。
- 「VM に SSH するためにポートを開ける」のが NSG ルールだと体感する。

---

## ✅ 実行前チェック
- [ ] [`cost-checklist.md`](./cost-checklist.md) の実行前チェックを通した。
- [ ] 学習用リソースグループを使う（例: `rg-az900-learning`）。
- [ ] **VPN Gateway / ExpressRoute / Application Gateway / Azure Firewall は作らない**（高額）。今回は VNet/サブネット/NSG のみ。
- [ ] NSG で**不必要に広いポート開放をしない**（例: SSH は自分の IP からのみ許可）。

---

## 💴 想定課金（目安）
- **VNet / サブネット / NSG**: 基本的に**無料**。
- 注意: これらに**パブリック IP や VM、ゲートウェイ**を組み合わせると、そちらが課金される。今回は単体で作るのでほぼ無料。

---

## 🛠 手順（az CLI 例）

```bash
# 0) サブスクリプション確認 & RG 用意
az account show -o table
az group create --name rg-az900-learning --location japaneast

# 1) VNet とサブネットを作成
az network vnet create \
  --resource-group rg-az900-learning \
  --name vnet-az900 \
  --address-prefix 10.0.0.0/16 \
  --subnet-name subnet-app \
  --subnet-prefix 10.0.1.0/24

# 2) NSG を作成
az network nsg create \
  --resource-group rg-az900-learning \
  --name nsg-az900

# 3) インバウンドで SSH(22) を「自分の IP からのみ」許可するルール
#    <MY_IP> を自分のグローバル IP に置き換える（広く 0.0.0.0/0 にしない）
az network nsg rule create \
  --resource-group rg-az900-learning \
  --nsg-name nsg-az900 \
  --name allow-ssh-from-me \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --destination-port-ranges 22 \
  --source-address-prefixes <MY_IP>/32

# 4) NSG をサブネットに関連付け
az network vnet subnet update \
  --resource-group rg-az900-learning \
  --vnet-name vnet-az900 \
  --name subnet-app \
  --network-security-group nsg-az900
```

> 自分のグローバル IP は、検索や `curl ifconfig.me` 等で確認できます（環境により異なる）。

---

## 🔎 確認する場所

### Azure Portal
- **Virtual networks → vnet-az900**: アドレス空間とサブネット (`subnet-app`)。
- **Network security groups → nsg-az900 → インバウンドのセキュリティ規則**: 追加したルールと既定ルール。
- サブネットの **NSG 関連付け**: `subnet-app` に `nsg-az900` が紐づいているか。

### az CLI
```bash
az network vnet list -g rg-az900-learning -o table
az network vnet subnet list -g rg-az900-learning --vnet-name vnet-az900 -o table
az network nsg list -g rg-az900-learning -o table
az network nsg rule list -g rg-az900-learning --nsg-name nsg-az900 -o table
```

---

## 🧹 削除手順（必ず最後に実施）

```bash
# 推奨: リソースグループごと削除
az group delete --name rg-az900-learning --yes --no-wait
az group exists --name rg-az900-learning   # → false で完了
```
個別に消す場合は、関連付けを外してから NSG/VNet を削除する（依存関係に注意）。

---

## 🎓 学習ポイント
- **VNet > サブネット**の入れ子。アドレス空間 (CIDR) でネットワーク範囲を決める。
- **NSG = 許可/拒否ルールの集合**。優先度 (priority) の小さい番号が先に評価される。既定ルールも存在する。
- 「ポート 22 を開ける」= **インバウンド許可ルール**。研究 VM に SSH した経験の裏側がこれ。
- **送信元を絞る (自分の IP のみ)** のはセキュリティの基本（07 章のゼロトラスト/最小権限の発想）。
- VNet/サブネット/NSG は**無料**でも、組み合わせる VM やゲートウェイで課金が発生する点に注意（08 章）。
