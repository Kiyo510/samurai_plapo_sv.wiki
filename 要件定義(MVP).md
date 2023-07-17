## 部屋作成機能(ポーカールーム)
1. ユーザー名を都度入力
2. ルーム名を入れて部屋を作成
- 部屋のURLを自動生成
- URLをクリップボードへコピー
## ゲストユーザー機能
- 名前を入れて部屋へ参加
## 投票機能
- フィボナッチ数列からポイントを選択
- 真ん中の「カードをめくる」を選択すると開示されDBへ登録される
- 「リセット」ボタン押下であたらしいポーカーがスタートする

## タイマー
- 好きな時間でタイマーをセットできる

## DB設計
```mermaid
erDiagram
    Users ||--o{ UserRooms : "n"
    Rooms ||--o{ UserRooms : "n"
    Users ||--o{ Votes : "n"
    Rooms ||--o{ Votes : "n"
    Users {
        int id
        string name
        datetime created_at
        datetime updated_at
    }
    Rooms {
        int id
        string name
        string secret_key
        datetime created_at
        datetime updated_at
    }
    UserRooms {
        int id
        int user_id
        int room_id
        datetime created_at
        datetime updated_at
    }
    Votes {
        int id
        int user_id
        int room_id
        int estimated_point
        datetime created_at
        datetime updated_at
    }
```