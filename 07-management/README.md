# 07 — 管理インターフェース

Qumulo には 3 つの管理手段が用意されている。
どれを使っても**同一の操作結果**が得られる（すべて REST API 経由）。

```
[Web UI]  ─┐
[qq CLI]  ─┼─→  [REST API]  →  [Qumulo クラスタ]
[SDK]     ─┘
```

---

## 1. Web UI（ブラウザ管理画面）

### アクセス方法

```
http://<クラスタ IP アドレス>
```

### 画面構成（6 セクション）

```
Dashboard
├── クラスタの健全性・ステータス（Cluster Overview）
├── 容量使用推移（72 時間・Capacity Trends）
│   └── メタデータ / データ / スナップショット別の変化量 Top4
├── クラスタ活動（Cluster Activity）
│   └── IOPS / スループット / レイテンシのグラフ（24 時間）
└── クライアント接続状況（Client Activity）

Analytics
└── リソース消費量の多いクライアント・ディレクトリの一覧

Sharing
├── SMB Shares（SMB 共有の追加・削除・設定変更）
├── NFS Exports（NFS エクスポート管理）
├── S3 Buckets（S3 バケット管理）
└── Quotas（クォータ一覧・設定）

Cluster
├── Nodes（ノード一覧・健全性）
├── Network（IP 設定・VLAN）
└── Active Directory（AD 参加設定）

API & Tools
└── API エクスプローラ・ドキュメントへのリンク

Support
└── ログ・診断情報のダウンロード
```

### 更新頻度

- **5 秒ごとに自動更新**（ページリロード不要）
- グラフのスクラバーで過去データを参照可能（1 分 / 5 分 / 1 時間 / 3 時間）

---

## 2. qq CLI（コマンドラインツール）

### インストール

```bash
# Python 3.8〜3.11 が必要
pip install qumulo_api
```

### ログイン

```bash
qq --host <クラスタ IP> login -u admin -p <パスワード>
```

### よく使うコマンド

```bash
# クラスタ情報
qq nodes_list
qq version

# ファイルシステム統計
qq fs_get_stats

# ディレクトリ一覧
qq fs_read_dir --path /

# SMB 共有の一覧
qq smb_list_shares

# NFS エクスポートの一覧
qq nfs_list_exports

# クォータ一覧
qq quota_list_quotas

# スナップショット一覧
qq snapshot_list_snapshots

# 全コマンド一覧
qq --help
```

### デバッグ（REST リクエスト内容を確認）

```bash
qq --host <クラスタ IP> --debug smb_settings_get
```

---

## 3. REST API

### 認証

```bash
# Bearer トークンを取得してから各エンドポイントを叩く
curl -X POST https://<cluster-ip>:8000/v1/session/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"<password>"}'
```

### 操作例（SMB 共有の作成）

```bash
curl -X POST https://<cluster-ip>:8000/v1/smb/shares/ \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"share_name":"projects","fs_path":"/projects"}'
```

---

## 外部監視との連携

| ツール | 方法 |
|-------|------|
| **Prometheus + Grafana** | OpenMetrics API でメトリクスをエクスポート |
| **Qumulo Trends** | クラウドベースの長期トレンド監視サービス |
| **CloudWatch（AWS）** | CNQ on AWS では CloudWatch に統合可能 |

公式の Grafana ダッシュボードテンプレートが GitHub で公開されている。

---

## API アクセスレベル（RBAC）

Qumulo は **ロールベースアクセス制御（RBAC）** を提供。

| ロール | 権限 |
|-------|------|
| **Admin** | 全操作 |
| **Observers** | 読み取りのみ |
| **Data-Administrators** | ファイル・共有の管理（クラスタ設定は不可） |
| **カスタムロール** | 任意の権限を組み合わせ可能 |

---

## まとめ

| 使い方 | 向き先 |
|--------|--------|
| Web UI | 普段の運用・監視・トラブルシュート |
| qq CLI | 繰り返し作業・バッチ処理・スクリプト化 |
| REST API | 自動化・外部システムとの連携・Terraform |
