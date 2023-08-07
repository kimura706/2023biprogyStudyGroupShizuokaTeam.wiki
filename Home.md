Welcome to the 2023biprogyStudyGroupShizuokaTeam wiki!
## 通信経路シーケンス図
```mermaid
sequenceDiagram
    autonumber
    actor クライアント
    Note over クライアント: 「予約サイトを見よう」
    participant vue as クライアント<br>(vue.js)
    participant front as フロントエンドサーバ<br>(AppService)
    participant back as バックエンドAPI<br>(AppService)
    participant static as BLOBストレージ
    participant DB as DBサービス
    クライアント->>front : サイト初期表示
    front->>static : 静的コンテンツ取得
    static->>front : 静的コンテンツ返却
    Note left of static: 画像/CSS
    front ->>クライアント : サイトコンテンツ送信
    Note left of front: 画像/CSS
    front ->>vue : クライアントに常駐
    Note left of front: Vue.js
    vue ->> クライアント: レンダリング
    Note over クライアント: 「カレンダー見えた！」
    Note over クライアント: 「12月1日にしよう」
    クライアント ->> vue : 画面操作
    Note over vue: 「12月1日が選択されたぞ」
    Note over vue: 「この日の便の情報が欲しいな・・・」
    vue ->>back : APIリクエスト
    Note left of front: パラメータ[date=12/1]
    back ->> DB : SQLクエリ送信
    Note left of static: SQL
    DB ->> back : 結果返答
    Note left of DB: SQL実行結果
    back ->> vue : APIレスポンス
    Note left of back: json[1便,2便,3便...]
    vue ->> クライアント : jsonの中身を基にレンダリング
    Note over クライアント: 「次の画面が表示された！」
```