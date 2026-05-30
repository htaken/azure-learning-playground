# ハンズオン: Virtual Machine の基本

> 対応章: [`docs/az-900/03-compute.md`](../az-900/03-compute.md)
> **着手前に必ず [`cost-checklist.md`](./cost-checklist.md) を読むこと。** VM は最も課金事故が起きやすいリソースです。

小さな Linux VM を 1 台作り、接続を確認し、**割り当て解除と削除の違いを体感**して、最後に完全削除します。

---

## 🎯 ゴール
- VM を作成し、電源状態（Running / Stopped / Deallocated）と課金の関係を理解する。
- VM を消した後に**ディスク・パブリック IP・NIC が残らない**ことを確認できる。

---

## ✅ 実行前チェック
- [ ] [`cost-checklist.md`](./cost-checklist.md) の実行前チェックを通した（特に**予算アラート設定**）。
- [ ] 学習用リソースグループ名を決めた（例: `rg-az900-learning`）。
- [ ] **小さく安いサイズ**を選ぶ（例: `Standard_B1s` などバースト系の小型）。大型 GPU/メモリ系は選ばない。
- [ ] リージョンを意図して選んだ。
- [ ] **SSH 公開鍵認証**を使う（パスワードよりも安全）。鍵は `.gitignore` 済みで**コミットしない**。

---

## 💴 想定課金（目安・必ず自分で見積もる）
- **小型 VM (B1s 相当)**: 起動している間だけ時間課金。短時間（数十分〜数時間）の学習なら**ごく少額**。
- **ディスク (OS ディスク)**: VM を割り当て解除しても**ディスクは残り課金が続く**。完全に止めるには削除。
- **パブリック IP（Standard SKU や静的 IP）**: 割り当てている間、少額の課金が続くことがある。
- **正確な金額は [Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) で、選んだサイズ・リージョンで見積もる。**

> ⚠️ 一番のリスクは「**作ったまま放置**」。終わったら必ず削除。

---

## 🛠 手順（az CLI 例）

> 構文は変わることがあります。`prompts/mcp-research.md` で最新の `az vm create` オプションを公式確認してから実行すると安全です。

```bash
# 0) サブスクリプション確認（毎回）
az account show -o table

# 1) 学習用リソースグループ作成
az group create --name rg-az900-learning --location japaneast

# 2) 小型 Linux VM を作成（SSH 鍵を自動生成 or 既存鍵を指定）
az vm create \
  --resource-group rg-az900-learning \
  --name vm-az900 \
  --image Ubuntu2204 \
  --size Standard_B1s \
  --admin-username azureuser \
  --generate-ssh-keys

# 3) パブリック IP を確認して SSH 接続（任意）
az vm list-ip-addresses -g rg-az900-learning -n vm-az900 -o table
# ssh azureuser@<表示されたパブリックIP>
```

### 電源状態と課金の体感（重要）
```bash
# 現在の電源状態を確認
az vm get-instance-view -g rg-az900-learning -n vm-az900 \
  --query "instanceView.statuses[?starts_with(code, 'PowerState')].displayStatus" -o tsv

# 「停止」だけ（OS シャットダウン相当・計算課金が続く可能性）
az vm stop -g rg-az900-learning -n vm-az900

# 「割り当て解除」（計算課金を止める）← VM を使わないときはこちら
az vm deallocate -g rg-az900-learning -n vm-az900
```
> `stop` と `deallocate` で電源状態の表示が `Stopped` と `Stopped (deallocated)` に変わることを確認する。これが 03 章の最重要ポイント。

---

## 🔎 確認する場所

### Azure Portal
- **Virtual machines**: 一覧で VM の **状態 (Status)** を確認（Running / Stopped / Stopped (deallocated)）。
- VM の **概要 (Overview)**: サイズ、パブリック IP、リソースグループ。
- **Cost Management → Cost analysis**: VM 関連コストの発生を確認。

### az CLI
```bash
az vm list -d -o table          # VM と PowerState 一覧
az disk list -g rg-az900-learning -o table          # ディスク
az network public-ip list -g rg-az900-learning -o table   # パブリック IP
az network nic list -g rg-az900-learning -o table   # NIC
```

---

## 🧹 削除手順（必ず最後に実施）

最も確実なのは**リソースグループごと削除**（VM・ディスク・IP・NIC・NSG をまとめて消せる）。

```bash
# グループごと削除（推奨）
az group delete --name rg-az900-learning --yes --no-wait

# 完了確認
az group exists --name rg-az900-learning    # → false で完了
```

VM だけ消してグループを残す場合は、**孤立リソースの掃除**を忘れずに:
```bash
az vm delete -g rg-az900-learning -n vm-az900 --yes
# 残りがちなものを点検して削除
az disk list -g rg-az900-learning -o table
az network public-ip list -g rg-az900-learning -o table
az network nic list -g rg-az900-learning -o table
```

---

## 🎓 学習ポイント
- **停止 (Stopped) ≠ 課金停止**。計算課金を止めるには**割り当て解除 (Deallocated)** か削除。
- VM を消しても **OS ディスク / パブリック IP / NIC が残る**ことがある → 課金継続の盲点。
- VM は IaaS。OS から上は自分の責任（→ 責任共有モデル、01 章）。
- サイズ（vCPU/メモリ）とリージョンで料金が変わる → コスト管理（08 章）と直結。
- 研究での VM 利用と同じ操作を、**安全な作って消すサイクル**で再体験できる。
