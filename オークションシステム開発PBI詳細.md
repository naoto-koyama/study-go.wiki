# オークションシステム開発PBI詳細

## Phase 1: 基盤構築

### 1. プロジェクト初期設定
- Goプロジェクト構造作成
  - cmd/api/main.go: エントリーポイント
  - internal/: ビジネスロジック
  - pkg/: 共通ユーティリティ
- 依存関係の設定(go.mod)
  - gin-gonic/gin
  - gorm.io/gorm
  - gorilla/websocket
- Docker開発環境の構築
  - Dockerfile
  - docker-compose.yml (Go, PostgreSQL, Redis)

### 2. フロントエンド初期設定
- Next.jsプロジェクト作成
  - App Router採用
  - TypeScript設定
- Tailwind CSS導入
  - カスタムテーマ設定
  - 基本コンポーネント作成

### 3. CI/CD設定
- GitHub Actions基本設定
  - Go: lint/test
  - Next.js: build/test
  - Docker build確認

## Phase 2: データ構造と基本API

### 4. DBセットアップ
- 商品テーブル設計
  ```sql
  CREATE TABLE items (
    id SERIAL PRIMARY KEY,
    title VARCHAR(100) NOT NULL,
    description TEXT,
    start_price INTEGER NOT NULL,
    current_price INTEGER NOT NULL,
    start_at TIMESTAMP NOT NULL,
    end_at TIMESTAMP NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL
  );
  ```
- 入札テーブル設計
  ```sql
  CREATE TABLE bids (
    id SERIAL PRIMARY KEY,
    item_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    price INTEGER NOT NULL,
    created_at TIMESTAMP NOT NULL
  );
  ```

- ユーザーテーブル
  ```sql
  CREATE TABLE users (
	id bigserial NOT NULL,
	email varchar(100) NOT NULL,
	"password" varchar(100) NOT NULL,
	username varchar(100) NOT NULL,
	created_at timestamptz NOT NULL,
	CONSTRAINT uni_users_email UNIQUE (email),
	CONSTRAINT users_pkey PRIMARY KEY (id)
  );
  ```
- マイグレーションファイル作成

### 5. 商品登録機能(バックエンド)
- 商品登録API実装
  - エンドポイント: POST /api/items
  - 画像アップロード処理
  - バリデーション
- テストコード作成

### 6. 商品登録機能(フロントエンド)
- 登録フォームコンポーネント
  - react-hook-form使用
  - 画像プレビュー機能
  - バリデーション実装

### 7. 商品一覧機能(バックエンド)
- 一覧取得API実装
  - エンドポイント: GET /api/items
  - フィルタリング
  - ソート
  - ページネーション

### 8. 商品一覧機能(フロントエンド)
- 一覧表示UIコンポーネント
  - カード形式表示
  - 無限スクロール
  - ソート機能UI

## Phase 3: WebSocket基盤

### 9. WebSocketサーバー
- 接続処理実装
  ```go
  func (h *Handler) handleWS(c *gin.Context) {
    conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
    if err != nil {
      return
    }
    client := &Client{
      conn: conn,
      send: make(chan []byte, 256),
    }
    h.register <- client
  }
  ```
- ブロードキャスト処理
- エラーハンドリング

### 10. WebSocketクライアント
- 接続処理実装
  ```typescript
  const connectWebSocket = () => {
    const ws = new WebSocket(WS_URL);
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      updateState(data);
    };
    return ws;
  };
  ```
- 再接続ロジック
- エラーハンドリング

## Phase 4: オークション機能

### 11. 入札処理(バックエンド)
- 入札API実装
  - エンドポイント: POST /api/items/:id/bids
  - 価格チェック
  - 競合制御
- Redisでのロック処理

### 12. 入札UI
- 入札フォーム実装
  - 金額入力
  - 確認モーダル
  - 入札結果表示

### 13. リアルタイム更新(バックエンド)
- WebSocketでの配信処理
  - 価格更新イベント
  - 入札履歴更新
  - 参加者数更新

### 14. リアルタイム更新(フロントエンド)
- 状態管理実装
  - Zustand使用
  - WebSocket更新反映
  - UI自動更新

## Phase 5: タイマーと状態管理

### 15. タイマー機能(バックエンド)
- 終了時刻管理
- 自動延長処理
- 終了処理実装

### 16. タイマー機能(フロントエンド)
- カウントダウンコンポーネント
- 終了時のUI更新
- 状態管理連携

## Phase 6: キャッシュと最適化

### 17. Redisセットアップ
- Redis環境構築
  - キャッシュ設定
  - 永続化設定

### 18. キャッシュ実装
- WebSocket接続管理
- 入札履歴キャッシュ
- パフォーマンス計測

### 19. UI/UX改善
- エラーメッセージ改善
- ローディング表示
- レスポンシブ対応
  - ブレークポイント設定
  - モバイル最適化
