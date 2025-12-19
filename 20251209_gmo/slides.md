---
theme: default
background: https://source.unsplash.com/collection/94734566/1920x1080
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## ORMテスト戦略
  スピードと正確性を両立するテストコード設計
drawings:
  persist: false
transition: slide-left
title: ORMを使ったテスト、どうする？
mdc: true
---

# ORMを使ったテスト、<br/>どうする？

## 〜スピードと正確性を両立する戦略〜

---
layout: two-cols-header
---

# 自己紹介

::left::

<div class="flex flex-col items-center">
  <img src="/self.jpg" alt="つかさ" class="w-48 h-48 object-cover" />
  <div class="mt-4 text-2xl font-bold">つかさ</div>
  <div class="mt-4 text-lg">
    <p>Backend Engineer</p>
    <p>Like: Tennis</p>
  </div>
</div>

::right::

<div class="flex flex-col items-center">
  <img src="/qr.png" alt="X QR Code" class="w-40 h-40" />
  <div class="mt-2 text-lg">X (Twitter)</div>
  <div class="text-lg">@linkaichi</div>
</div>

---
layout: default
---

# Today's Contents

<div class="text-xl">

1. 背景：プロジェクト構成
2. テストツールの選択肢
3. 採用した戦略
4. サンプルと感想
5. まとめ

</div>

---
layout: default
---

# プロジェクト構成

<div class="text-xl">

- ORM: GORM
- マイグレーション: Goose
- DB: PostgreSQL
- 目的: Webメディアサービス開発

</div>

<div class="mt-8 text-xl">

悩んだこと：

ORMを使ったテストコードをどう書くべきか？

</div>

---


# テストで重視したいこと

### 相反する要求:

- スピード: CIの実行時間を短くしたい
- 正確性: 本番環境に近い環境でテストしたい
- コスト: 複雑な環境構築は避けたい

---
layout: default
---

# テストツールの候補

### 検討対象:

1. go-sqlmock - SQLのモック化
2. testcontainer - Dockerコンテナでテスト
3. Docker Compose - 手動でPostgres起動
4. SQLite - インメモリDB


---
layout: default
---

# 1. go-sqlmock

<div class="grid grid-cols-2 gap-4">

<div>

特徴:
- SQLのモック化ライブラリ
- 期待するクエリを事前定義
- 実際のDBは不要

メリット:
- 超高速（DB不要）
- 環境構築不要
- 発行されるクエリの検証が可能

デメリット:
- 実際のDBを動かしていない

</div>

<div>

```go
mock.ExpectQuery(
  "SELECT \* FROM users WHERE id = \$1",
).WithArgs(1).WillReturnRows(
  sqlmock.NewRows([]string{"id", "name"}).
    AddRow(1, "Alice"),
)

// テスト実行
user, err := repo.GetUser(ctx, 1)
```

</div>

</div>

---
layout: default
---

# 2. testcontainer

<div class="grid grid-cols-2 gap-4">


<div class="text-lg">

特徴:
- Go製のDockerコンテナ管理ライブラリ
- テスト実行時に自動でPostgresコンテナ起動

メリット:
- 本番環境と同じDBでテスト可能

デメリット:
- Docker環境が必須
- コンテナの起動に時間がかかる（数秒）
- CIでの実行コストが高い
</div>

<div>

```go
postgres, err := testcontainers.GenericContainer(ctx,
  testcontainers.GenericContainerRequest{
    ContainerRequest: testcontainers.ContainerRequest{
      Image: "postgres:15",
      ExposedPorts: []string{"5432/tcp"},
    },
    Started: true,
  })
```

</div>

</div>

---
layout: default
---

# 3. Docker Compose

<div class="grid grid-cols-2 gap-4">


<div class="text-lg">

特徴:
- docker-compose.ymlでPostgresを起動
- 開発者が手動でコンテナ管理

メリット:
- 本番環境と同じDBでテスト可能

デメリット:
- Docker環境が必須
- CIでのセットアップが煩雑

</div>

<div>
```yaml
services:
  postgres:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: testdb
      POSTGRES_USER: test
```

</div>

</div>

---
layout: default
---

# 4. SQLite (インメモリ)

<div class="grid grid-cols-2 gap-4">


<div class="text-lg">

特徴:
- インメモリDBで超高速
- ORMで抽象化されているから使えるかも？

メリット:
- 超高速（インメモリ）
- 環境構築不要

デメリット:
- PostgreSQLとSQLiteは別物
- Gooseのマイグレーションが使えない
</div>

<div>

```go
db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
db.AutoMigrate(&User{}, &Article{})
```

</div>

</div>

<div class="mt-4 p-4 bg-red-100 dark:bg-red-900 rounded">
本番環境との差異が大きすぎて却下
</div>

---
layout: default
---

# ツール比較表

<div class="text-lg">

| ツール | スピード | 正確性 | Docker要否 | CI適合 |
|--------|---------|--------|-----------|--------|
| go-sqlmock | ✅️ | 🤔 | - | ✅️ |
| testcontainer | 🤔 | ✅️ | 🐳 | 🤔 |
| Docker Compose | 🤔 | ✅️ | 🐳 | 🤔 |
| SQLite | ✅️ | 🤔 | - | ✅️ |

</div>

<div class="mt-8 p-4 bg-blue-100 dark:bg-blue-900 rounded text-xl">

- 単体テスト: スピード重視 → go-sqlmock
- 結合テスト: 正確性重視 → Docker + Postgres

</div>

---
layout: default
---

#  採用した戦略

<div class="text-2xl mt-8">

## 単体テスト: go-sqlmock

<div class="text-lg mt-4">

根拠:

- 実行速度が最優先
- CI時間を短縮したい
- ビジネスロジックのテストに集中

外部制約のためにセットアップするコストを排除


```go
// リポジトリ層の単体テスト
mock.ExpectQuery("SELECT \* FROM users").
  WillReturnRows(sqlmock.NewRows(...))
```

</div>

</div>

---
layout: default
---

# 結合テスト: Docker + Postgres

<div class="text-2xl mt-8">

## Docker + Gooseマイグレーション

<div class="text-lg mt-4">

根拠:
- 本番環境と同等の状態でテスト
- マイグレーションも含めてテスト
- リレーションなど制約の動作を保証

```bash
docker-compose up -d postgres
goose -dir migrations postgres "$DATABASE_URL" up
go test -tags=integration ./...
```

</div>

</div>


---
layout: two-cols-header
---

# テスト戦略の全体像

::left::

## 単体テスト (go-sqlmock)

対象:
- リポジトリ層
- ビジネスロジック
- 頻繁に実行するテスト

実行頻度:
- 毎回のコミット
- Pull Request時

実行時間:
- < 1秒

::right::

## 結合テスト (Docker)

対象:
- E2Eフロー
- マイグレーション検証
- リレーションを含むSQL

実行頻度:
-  main / release/* branch へのmerge
- デプロイ前

実行時間:
- 数秒〜数十秒

---
layout: center
class: text-center
---

# 享受できたメリット

<div class="text-left text-xl mx-auto max-w-3xl">

バランスの取れた開発体験:

- 開発速度: 単体テストが高速で開発サイクルが速い
- 品質保証: 結合テストで本番環境を再現
- CIコスト: 単体テストは超軽量、結合テストは必要時のみ
- 保守性: テストの役割が明確で保守しやすい

</div>

<div class="mt-12 text-2xl text-green-500 font-bold">

段階分けして両メリットを享受

</div>

---
layout: default
---

# 実装例：go-sqlmock

<div class="text-lg">

```go
func TestGetUser(t *testing.T) {
    db, mock, err := sqlmock.New()
    require.NoError(t, err)
    defer db.Close()

    gormDB, err := gorm.Open(postgres.New(
        postgres.Config{Conn: db}), &gorm.Config{})

    // 期待するクエリを定義
    rows := sqlmock.NewRows([]string{"id", "name", "email"}).
        AddRow(1, "Alice", "alice@example.com")
    mock.ExpectQuery(`SELECT \* FROM "users"`).
        WithArgs(1).
        WillReturnRows(rows)

    // テスト実行
    repo := NewUserRepository(gormDB)
    user, err := repo.GetUser(ctx, 1)

    assert.NoError(t, err)
    assert.Equal(t, "Alice", user.Name)
}
```

</div>

---

#  実装例：結合テスト

<div class="grid grid-cols-2 gap-4">



```go
// +build integration

func TestE2E(t *testing.T) {
    dsn := os.Getenv("TEST_DATABASE_URL")
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    require.NoError(t, err)

    server := setupTestServer(t, db)
    defer server.Close()

    setupTestData(t, db)
    defer cleanupTestData(t, db)

    resp, err := http.Get(server.URL + "/users")
    require.NoError(t, err)
    defer resp.Body.Close()

    assert.Equal(t, http.StatusOK, resp.StatusCode)

    var user User
    json.NewDecoder(resp.Body).Decode(&user)
    assert.Equal(t, "Alice", user.Name)
}
```


```bash
docker-compose up -d postgres
goose up
go test -tags=integration ./...
```

</div>


---
layout: default
---

#  実際に使ってみた感想

<div class="grid grid-cols-2 gap-8 text-lg">

<div>

良かった点
- 単体テストが爆速で開発体験が良い
- 結合テストで本番の問題を早期発見
- テストの役割が明確で保守しやすい
- CIのコストが最小限

</div>

<div>

困った点
- go-sqlmockのExpectは書くのが面倒

</div>

</div>

<div class="mt-8 p-4 bg-yellow-100 dark:bg-yellow-900 rounded text-xl">

スピードと正確性、両方のテストを使い分けることが可能に

</div>

---
layout: center
class: text-center
---

# まとめ

<div class="text-2xl mt-8">

  テストもトレードオフ

<div class="mt-8">

スピードと正確性を使い分ける

</div>

<div class="mt-8 grid grid-cols-2 gap-8 text-xl">

<div class="p-4 bg-blue-100 dark:bg-blue-900 rounded">

単体テスト

go-sqlmock
(高速・頻繁に実行)

</div>

<div class="p-4 bg-green-100 dark:bg-green-900 rounded">

結合テスト

Docker + Postgres
(正確・重要時に実行)

</div>

</div>

</div>

---
layout: end
class: text-center
---

# Thank you for listening!

<div class="flex flex-col items-center">
  <img src="/qr.png" alt="X QR Code" class="w-40 h-40" />
  <div class="mt-2 text-lg">X (Twitter)</div>
  <div class="text-lg">@linkaichi</div>
</div>
