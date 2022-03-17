# AkkeyBot REST API
## 基本URL
https://akkey57492.ml/api

## GET /guilds
### 説明
Botが参加しているサーバーのリストをjson形式で返答します。
### 必須ヘッダー
無し
### プロトコル
- GET
### パッチ
- /guilds

## POST /guilds
### 説明
Botの招待リンクを取得します。
### 必須ヘッダー
無し
### プロトコル
- POST
### パッチ
- /guilds

## PATCH /setup
### 説明
MuteロールやAMMの、初期化を行います。
これにより、何らかのエラーで行えなかったMuteやammコマンドを実行できるようになる可能性があります。
### 必要ヘッダー
- AdminKey
### プロトコル
- POST
- PATCH(推奨)
### パッチ
- /setup

## PUT /warn/add
### 説明
Warnの追加をAPI経由で行います。
### 必須ヘッダー
- AdminKey
- TouserId
- WarnCount
### プロトコル
- PUT
### パッチ
- /warn/add(推奨)
- /warn/plus
- /warn/give

# AkkeyBot Websocket API
## Websocket URL
ws://websocket.akkey57492.ml:29271

## コード
### 送信
- a: 認証情報
- b: 実行情報
### レスポンス
- a: 認証OK
- b: 認証NG
- c: 実行情報OK
- d: 実行情報NG
- e: イベント
- f: 不明な原因

## 認証
### タイミング
- 接続後すぐ
### 送信内容
```json
{
  "code": "a",
  "adminkey": "AdminKey"
}
```
### 成功レスポンス
```json
{
  "code": "a"
}
```
### 失敗レスポンス
```json
{
  "code": "b",
  "reason": "Reason"
}
```

## イベント受信
### AkkeyBot Tempbanイベント
```json
{
  "code": "e",
  "event": "tempban",
  "info": {
    "username": "Example#0001",
    "userid": "0000"
  }
}
```
### AkkeyBot warnイベント
```json
{
  "code": "e",
  "event": "warn",
  "info": {
    "type": "discord",
    "from": "Example#0001",
    "to": "Example#0002",
    "count": "1",
    "unix": "0"
  }
}
```