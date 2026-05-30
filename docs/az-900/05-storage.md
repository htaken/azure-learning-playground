# 05 ストレージ (Storage)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の**ストレージ**部分に対応。
> ✅ Microsoft Learn の公式トレーニング（Describe Azure storage services）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。
> ⚠️ コスト直結の章。ハンズオン前に `docs/hands-on/cost-checklist.md` を併読。

## この章で学ぶこと
公式の出題サブ項目は次のとおりです。

1. ストレージアカウントと**5 つのコアサービス**（Blob / Files / Queue / Disk / Table）
2. **冗長性オプション**（LRS / ZRS / GRS / GZRS と RA- 系）
3. **アクセス層**（Hot / Cool / Cold / Archive）
4. **データ移行**（Azure Migrate / Azure Data Box）
5. **ファイル移動**（AzCopy / Storage Explorer / Azure File Sync）

---

## AZ-900で問われるポイント

### A. ストレージアカウントと 5 つのコアサービス ★頻出
ストレージアカウントは各ストレージサービスを束ねる**共通リソース**。冗長性設定は**アカウント内の全サービスで共有**される。

| サービス | 用途 | 一言で |
| --- | --- | --- |
| **Azure Blob** | 非構造化（テキスト/バイナリ）の**オブジェクトストア** | 画像・動画・ログ・バックアップ・分析データ |
| **Azure Files** | **マネージドファイル共有**（SMB / NFS） | 複数からマウント、オンプレ併用、File Sync でキャッシュ |
| **Azure Queue** | **メッセージング**ストア（最大 **64 KB**/メッセージ） | コンポーネント間の非同期処理（Functions と連携） |
| **Azure Disk** | **VM 用のブロックレベル**ボリューム（マネージドディスク） | VM の OS/データディスク |
| **Azure Table** | **NoSQL**（構造化・非リレーショナル） | キー値的なデータ |

- **アカウント名のルール**: **3〜24 文字・英小文字と数字のみ・グローバルに一意**。
- アカウントの**種類は作成後に変更不可**（移すには新規作成してコピー）。
- 全データは**サービスにより暗号化**（保存時暗号化）。

### B. 冗長性オプション ★最頻出
データは常に複数コピーされる。「①プライマリ内でどう複製するか ②別リージョンへ複製するか（geo）③セカンダリを読み取れるか」で選ぶ。

| オプション | 複製のしかた | 年間耐久性 | 守れる障害 |
| --- | --- | --- | --- |
| **LRS** | 単一データセンター内に 3 コピー | 11 9s | ドライブ/ラック障害（DC 障害には弱い） |
| **ZRS** | 同一リージョンの**複数の可用性ゾーン**に分散 | 12 9s | データセンター（ゾーン）障害 |
| **GRS** | プライマリで LRS＋**別リージョン**へ複製 | 16 9s | リージョン規模の災害 |
| **GZRS** | プライマリで ZRS＋別リージョンへ複製 | 16 9s | ゾーン＋リージョン障害（最も堅牢） |

- **RA- 系（RA-GRS / RA-GZRS）**: セカンダリリージョンからの**読み取り**が可能。
- ⚠️ **GRS/GZRS は通常セカンダリを読めない**。読み取りたいなら RA- 系が必要（または障害時のフェイルオーバー後）。
- ⚠️ **Archive 層は LRS / GRS / RA-GRS のみ対応**（ZRS / GZRS / RA-GZRS では不可）。

### C. アクセス層（Blob のコスト最適化）★頻出
| 層 | 用途 | 最小保持期間 | コスト傾向 | 取り出し |
| --- | --- | --- | --- | --- |
| **Hot** | 頻繁にアクセス | なし | 保存=高 / アクセス=低 | 即時(ms) |
| **Cool** | 低頻度 | 30 日 | 保存=中 / アクセス=高 | 即時(ms) |
| **Cold** | まれ・ただし高速取り出し要 | 90 日 | 保存=低 / アクセス=高 | 即時(ms) |
| **Archive** | ほぼアクセスしない（オフライン） | 180 日 | 保存=最安 / アクセス=最高 | **数時間（リハイドレート必要）** |

- **Smart tier**: 使用パターンに応じて Hot/Cool/Cold を**自動移動**。
- **アカウントレベルで設定できるのは Hot/Cool/Cold**（**Archive はアカウントレベル不可**、BLOB レベルで設定）。BLOB レベルでは 4 層すべて設定可。
- アクセス層は**ブロック BLOB のみ**（追加/ページ BLOB は対象外）。
- **早期削除ペナルティ**: 最小保持期間より前に削除/移動すると課金（按分）。

### D. データ移行（大規模）
- **Azure Migrate**: オンプレからクラウドへの**オンライン移行ハブ**。評価（assessment）とサーバー/DB/Web アプリ移行を一元管理。
- **Azure Data Box**: **物理デバイス**を郵送して**オフラインで大量データ**を転送（最大 **80 TB** 使用可能）。帯域が限られる**数十 TB 級**の一括移行・エクスポート向け。返却後に Azure へ自動アップロード、ディスクは NIST 800-88r1 準拠で消去。

### E. ファイル移動（小〜中規模）
- **AzCopy**: blob/file をコピー・同期する**コマンドラインツール**。同期は**一方向**（双方向ではない）。他クラウドとの転送も可。
- **Azure Storage Explorer**: blob/file を管理する**GUI アプリ**（Win/Mac/Linux）。裏で AzCopy を使用。
- **Azure File Sync**: Windows ファイルサーバーと **Azure Files を双方向同期**。クラウド階層化で「よく使うファイルはローカル、それ以外はクラウド」。

---

## Microsoft Learnで確認すべき内容
- 5 サービスの用途（Blob=オブジェクト / Files=共有 / Queue=メッセージ / Disk=VM ディスク / Table=NoSQL）。
- LRS/ZRS/GRS/GZRS の違いと「GRS は通常読めない（RA- 系が必要）」。
- Archive 層が ZRS/GZRS で使えないこと、層ごとの最小保持期間。
- Azure Migrate vs Data Box、AzCopy/Storage Explorer/File Sync の役割。

> 仕様・数値は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- 研究データを **Blob Storage** に置いた経験そのもの。コンテナ＝フォルダ的、BLOB＝ファイル的に対応づける。
- 「あまり使わない過去データ」を **Cool/Archive** に移すとコスト削減（取り出しコスト/遅延とのトレードオフ）。
- Azure ML のデータストアが Blob を参照していた点（ML × ストレージ）。
- 研究データの大量移行が必要なら **Data Box**、日常の小ファイル転送は **AzCopy/Storage Explorer** が対応。
- 開発経験との対応: S3 / Vercel Blob ≒ Azure Blob。SMB 共有 ≒ Azure Files。

---

## 重要用語
- **ストレージアカウント**: 各ストレージサービスを束ねる共通リソース（名前は3–24字・英小文字+数字・一意）。
- **Blob / Files / Queue / Disk / Table**: オブジェクト / ファイル共有 / メッセージ / VMディスク / NoSQL。
- **コンテナ (Container)**: BLOB を入れる単位。
- **LRS / ZRS / GRS / GZRS / RA-系**: 局所〜地理冗長＋読み取りアクセス。
- **アクセス層 (Hot/Cool/Cold/Archive) / Smart tier**: コスト最適化の軸 / 自動移動。
- **リハイドレート (Rehydrate)**: Archive から取り出せる状態に戻す操作（数時間）。
- **Azure Migrate / Data Box**: オンライン移行ハブ / 物理デバイスでのオフライン大量移行。
- **AzCopy / Storage Explorer / File Sync**: CLI / GUI / Windowsサーバ双方向同期。

---

## ハンズオン課題
- `docs/hands-on/storage-basics.md` に沿って、ストレージアカウント（安価な **Standard_LRS / Hot**）を作成し、Blob コンテナにファイルを 1 つアップロード/ダウンロード。
- `az storage account show --query "{sku:sku.name, tier:accessTier}"` で**冗長性とアクセス層**を確認し、**削除手順まで**実施。
- 学習データに**機密ファイルを使わない**（セキュリティの基本実践 → 07章）。

---

## 小テスト
1. メッセージング（最大64KB）に適したストレージサービスは何か。
2. 同一リージョン内の複数の可用性ゾーンに分散する冗長性オプションはどれか。
3. 「GRS にすればセカンダリリージョンから読み取れる」は正しいか。
4. Archive 層に対応していない冗長性オプションを 1 つ挙げよ。
5. Windows ファイルサーバーと Azure Files を双方向同期するツールは何か。

<details><summary>解答</summary>

1. Azure Queue（Queue Storage）。
2. ZRS（ゾーン冗長ストレージ）。
3. 誤り。読み取りには **RA-GRS**（または障害時フェイルオーバー後）が必要。
4. ZRS / GZRS / RA-GZRS のいずれか（Archive は LRS/GRS/RA-GRS のみ）。
5. Azure File Sync。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe Azure storage services（training unit）](https://learn.microsoft.com/training/modules/describe-azure-storage-services/4-describe-azure-storage-services) — 5 サービスとアクセス層の概要。
- [Identify Azure data migration options（training unit）](https://learn.microsoft.com/training/modules/describe-azure-storage-services/6-identify-azure-data-migration-options) — Azure Migrate / Data Box。
- [Identify Azure file movement options（training unit）](https://learn.microsoft.com/training/modules/describe-azure-storage-services/7-identify-azure-file-movement-options) — AzCopy / Storage Explorer / File Sync。
- [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy) — LRS/ZRS/GRS/GZRS の耐久性と「GRS は読めない」点。
- [Access tiers for blob data](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview) — Hot/Cool/Cold/Archive の最小保持期間とコスト。
- [Overview of storage accounts](https://learn.microsoft.com/azure/storage/common/storage-account-overview) — アカウントの種類・命名規則・課金要因。
