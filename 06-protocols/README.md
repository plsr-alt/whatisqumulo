# 06 — プロトコル対応

## Qumulo がサポートするプロトコル

```
                  [Qumulo クラスタ]
                        |
    ┌──────┬───────┬───────┬───────┬─────┐
   NFS    SMB     S3     FTP   REST
  Linux  Windows  AWS   レガシー  API 連携
  Mac    互換
```

単一クラスタ上で**全プロトコルを同時提供**できる。
プロトコルごとにクラスタを分ける必要がない。

---

## NFS（Network File System）

Linux / Mac / UNIX 系クライアント向けの標準プロトコル。

| バージョン | サポート状況 |
|----------|------------|
| NFSv3 | ○ |
| NFSv4.1 | ○ |
| NFS over RDMA | ○（AI/HPC 向け高速通信） |

### 用途例

```
Linux サーバが /data をマウント
  mount -t nfs <cluster-ip>:/data /mnt/data

→ 通常のローカルファイルシステムと同様に読み書き可能
```

---

## SMB（Server Message Block）

Windows クライアント向けの標準プロトコル。

| バージョン | サポート状況 |
|----------|------------|
| SMBv2 | ○ |
| SMBv3 | ○ |

### 特徴

- **Active Directory 連携**：Windows ドメインのユーザー・グループ権限をそのまま適用
- **Windows ACL**：NTFS アクセス許可の完全サポート
- **DFS 名前空間**：既存の UNC パスを変更せずに Qumulo へ移行可能

### 用途例

```
Windows PC から \\cluster\projects にアクセス
→ エクスプローラーで通常のネットワークドライブとして見える
```

---

## S3 互換 API

Amazon S3 と互換性のあるオブジェクトストレージインターフェース。

### できること

- 既存の S3 SDK / ツール（AWS CLI、boto3 等）を変更なしで使用
- オブジェクト単位でのアクセス・管理
- **ファイルと同じデータを S3 API でも読み書き**できる（プロトコル間でデータ共有）

### 用途例

```
Python スクリプトが boto3 で Qumulo に読み書き
→ コードの変更なし
→ S3 バケットと同じ感覚で操作
```

---

## REST API

Qumulo の管理・運用のすべてを REST API で実行できる。

- エンドポイント：`https://<cluster-ip>:8000/v1/`
- OpenAPI（Swagger）仕様に準拠
- `qq` CLI はこの REST API の完全なラッパー

### 主要エンドポイント

```
/v1/files/           ファイルシステム操作
/v1/smb/shares/      SMB 共有管理
/v1/nfs/exports/     NFS エクスポート管理
/v1/files/quotas/    クォータ管理
/v1/snapshots/       スナップショット管理
/v1/analytics/       分析データ取得
/v1/cluster/         クラスタ管理
```

### Python SDK

```python
pip install qumulo_api

from qumulo.rest_client import RestClient
rc = RestClient("qumulo.example.com", 8000)
```

---

## プロトコル間のデータ共有

```
同じディレクトリ /projects を：
  NFS   → Linux サーバが /mnt/projects としてマウント
  SMB   → Windows PC が \\cluster\projects として参照
  S3 API → スクリプトがバケット経由でアクセス

→ すべて同一データを参照・編集している
```

**これが「ユニファイド」の意味**。
従来は NAS と S3 が別々のサイロだったが、Qumulo では 1 つの名前空間に統合される。

---

## 競合との比較

| プロトコル | Qumulo | Dell PowerScale | AWS FSx Windows | AWS EFS |
|----------|--------|----------------|-----------------|---------|
| NFS | ○ | ○ | ✗ | ○ |
| SMB | ○ | ○ | ○（専用） | ✗ |
| S3 API | ○（ネイティブ） | ○ | ✗ | ✗ |
| REST API | ○（全操作） | △（限定的） | ✗ | ✗ |
| FTP | ○ | ○ | ✗ | ✗ |
