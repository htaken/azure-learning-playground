# ハンズオン: Storage（Blob）の基本

> 対応章: [`docs/az-900/05-storage.md`](../az-900/05-storage.md)
> **着手前に必ず [`cost-checklist.md`](./cost-checklist.md) を読むこと。**

ストレージアカウントを 1 つ作り、Blob コンテナにファイルをアップロード/ダウンロードし、冗長性とアクセス層を確認して削除します。比較的低リスクなハンズオンです。

---

## 🎯 ゴール
- ストレージアカウント → コンテナ → BLOB の構造を理解する。
- 冗長性 (LRS など) とアクセス層 (Hot/Cool) の設定箇所を確認する。
- データを置いて消すサイクルを安全に体験する。

---

## ✅ 実行前チェック
- [ ] [`cost-checklist.md`](./cost-checklist.md) の実行前チェックを通した。
- [ ] 学習用リソースグループを使う（例: `rg-az900-learning`）。
- [ ] 冗長性は**安価な `Standard_LRS`** を選ぶ（学習目的では GRS/GZRS は不要）。
- [ ] アップロードするのは**機密でない小さなテストファイル**にする（研究データや個人情報は使わない）。
- [ ] ストレージアカウント名は**グローバル一意・英小文字+数字**である（例: `staz900<ランダム>`）。

---

## 💴 想定課金（目安）
- **保存容量**: 小さなファイル数個なら**ごくわずか**。
- **トランザクション / 取得**: 学習程度なら極小。
- **送信データ転送 (egress)**: 大量ダウンロードしなければ極小。
- **Archive 層**: 取り出しに別料金 + 時間がかかるため、学習では **Hot/Cool** に留める。
- 正確な見積もりは [Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) で。

---

## 🛠 手順（az CLI 例）

> 最新の認証方式・オプションは `prompts/mcp-research.md` で公式確認すると安全です（`--auth-mode login` 推奨）。

```bash
# 0) サブスクリプション確認 & RG 用意
az account show -o table
az group create --name rg-az900-learning --location japaneast

# 1) ストレージアカウント作成（安価な LRS、Hot）
az storage account create \
  --name staz900demo$RANDOM \
  --resource-group rg-az900-learning \
  --location japaneast \
  --sku Standard_LRS \
  --access-tier Hot

# 2) 作成したアカウント名を控える（以降 <ACCOUNT> に使う）
az storage account list -g rg-az900-learning -o table

# 3) コンテナ作成（ログイン認証を利用）
az storage container create \
  --account-name <ACCOUNT> \
  --name learning \
  --auth-mode login

# 4) テストファイルを 1 つ作ってアップロード
#   （echo の代わりに任意の小さなファイルでよい）
az storage blob upload \
  --account-name <ACCOUNT> \
  --container-name learning \
  --name hello.txt \
  --file ./hello.txt \
  --auth-mode login

# 5) ダウンロードして中身を確認
az storage blob download \
  --account-name <ACCOUNT> \
  --container-name learning \
  --name hello.txt \
  --file ./hello-downloaded.txt \
  --auth-mode login
```

---

## 🔎 確認する場所

### Azure Portal
- **Storage accounts → <アカウント> → コンテナー (Containers)**: `learning` と `hello.txt` を確認。
- **構成 / 冗長性 (Redundancy)**: `Locally-redundant storage (LRS)` になっているか。
- **Blob の層 (Tier)**: Hot / Cool の設定箇所。
- **Cost Management → Cost analysis**: ストレージコストの発生状況。

### az CLI
```bash
# 冗長性 (sku) とアクセス層を確認
az storage account show -g rg-az900-learning -n <ACCOUNT> \
  --query "{name:name, sku:sku.name, tier:accessTier}" -o table

# コンテナと BLOB の一覧
az storage container list --account-name <ACCOUNT> --auth-mode login -o table
az storage blob list --account-name <ACCOUNT> -c learning --auth-mode login -o table
```

---

## 🧹 削除手順（必ず最後に実施）

```bash
# 推奨: リソースグループごと削除
az group delete --name rg-az900-learning --yes --no-wait
az group exists --name rg-az900-learning   # → false で完了

# アカウントだけ消す場合
az storage account delete -g rg-az900-learning -n <ACCOUNT> --yes
```
ローカルに作ったテストファイルも削除:
```bash
rm -f ./hello.txt ./hello-downloaded.txt
```

---

## 🎓 学習ポイント
- 構造は **ストレージアカウント > コンテナ > BLOB**（フォルダ/ファイルのイメージ）。
- **冗長性 (LRS/ZRS/GRS/GZRS)** はデータの守り方、**アクセス層 (Hot/Cool/Cold/Archive)** はコスト最適化の軸。
- 低頻度データを Cool/Archive に移すとコストが下がる（取り出しコスト/遅延とのトレードオフ）。
- 研究で Blob にデータを置いた経験と同じ操作。Azure ML のデータストアが Blob を参照する構図も思い出す。
- **機密データを学習用に置かない**ことは、セキュリティ（07 章）の基本実践。
