# scripts/

ハンズオンや日々の確認で使う **az CLI スニペット置き場**です。
ここは「**安全に確認するためのコマンド**」を中心に育てます。破壊的な操作（削除など）は、必ず対象を確認してから実行してください。

> このディレクトリにスクリプトを追加するときの方針:
> - **秘密情報を書かない**（サブスクリプション ID やキーは引数 / 環境変数で渡す。`.gitignore` 済み）。
> - **削除系は確認とセット**（まず `list` で対象を見てから消す）。
> - 自分が実際に使ったコマンドを残し、学習ログとして育てる。

---

## 前提: az CLI のセットアップ確認

```bash
az version              # az CLI のバージョン
az login                # サインイン（ブラウザが開く）
az account show -o table        # 現在のサブスクリプション
az account list -o table        # 利用可能なサブスクリプション一覧
# 切り替えるとき:
# az account set --subscription "<サブスクリプション名 or ID>"
```

> 対話ログインが必要なときは、Claude Code のプロンプトで `! az login` のように `!` を付けて実行すると、その出力がこのセッションに取り込めます。

---

## 消し忘れ点検（コスト事故防止・毎回おすすめ）

```bash
az group list -o table                       # リソースグループ一覧
az resource list -o table                     # 全リソース
az vm list -d -o table                        # VM と電源状態(PowerState)
az disk list -o table                         # 孤立しがちなディスク
az network public-ip list -o table            # 孤立しがちなパブリック IP
az network nic list -o table                  # 孤立しがちな NIC
az storage account list -o table              # ストレージアカウント
```

---

## 学習用リソースグループの作成 / 削除

```bash
# 作成
az group create --name rg-az900-learning --location japaneast

# 中身の確認
az resource list -g rg-az900-learning -o table

# グループごと削除（最も確実な後始末）
az group delete --name rg-az900-learning --yes --no-wait
az group exists --name rg-az900-learning      # → false で削除完了
```

---

## コスト確認

```bash
az account show -o table
az consumption budget list -o table           # 予算（Budgets）一覧
# 詳細なコスト分析は Azure Portal の「Cost Management → Cost analysis」が見やすい
```

---

## 各ハンズオンの個別コマンド

具体的な作成コマンドは、各ハンズオン資料に記載しています。

- VM: [`../docs/hands-on/vm-basics.md`](../docs/hands-on/vm-basics.md)
- Storage: [`../docs/hands-on/storage-basics.md`](../docs/hands-on/storage-basics.md)
- Networking: [`../docs/hands-on/networking-basics.md`](../docs/hands-on/networking-basics.md)
- コスト安全: [`../docs/hands-on/cost-checklist.md`](../docs/hands-on/cost-checklist.md)

---

## 今後ここに足すとよいもの（メモ）
- 自分がよく使う確認コマンドのエイリアス集。
- 将来: Bicep / Terraform による検証環境の構築・破棄スクリプト（IaC 学習時）。
- 将来: GitHub Actions から定期的に「孤立リソースが無いか」を点検するワークフロー。
