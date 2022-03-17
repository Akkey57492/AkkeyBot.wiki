# コマンドリスト
## say
### 説明
Botに通常のメッセージ、またはEmbedを送信させることができます。
### 権限
ADMINISTRATOR
### 構文
say <type(msg / embed)(require)> <message(require)>

## roleper
### 説明
メンションしたロールの権限を確認できます。
### 権限
EVERYONE
### 構文
roleper <role(mention)(require)>

<hr>

## memberper
### 説明
メンションしたメンバーの権限を確認できます。
### 権限
EVERYONE
### 構文
memberper <member(mention)(require)>

## getmcsv
### 説明
指定したJava版サーバーのステータスを確認します。
### 権限
EVERYONE
### 構文
getmcsv <type(normal / query)(require)> <server address(require)> <port(server port/ query port)(require)>

## serach
### 説明
指定したユーザーの情報を確認します。<br>
サーバーのメンバーを指定すると詳細な情報を...<br>
サーバー外のメンバーだと基本情報を取得できます。
### 権限
EVERYONE
### 構文
serach <user(mention / id / "me")(require)>

## banlist
### 説明
実行したサーバーのbanユーザーを全員表示します。
### 権限
ADMINISTRATOR
### 構文
banlist

## kick
### 説明
メンションしたユーザーをサーバーからKickします。
### 権限
KICK_MEMBERS
### 構文
kick <member(mention)(require)>

## tempban
### 説明
指定したユーザーを一時Banします。<br>
指定した時間後にBanが自動解除されます。
### 権限
BAN_MEMBERS
### 構文
tempban <user(mention / id)(require)> <time(example: 1d)(require)> <reason(recommended)>

## ban
### 説明
指定したユーザーをBanします。
### 権限
BAN_MEMBERS
### 構文
ban <user(mention / id)(require)> <reason(recommended)>

## unban
### 説明
指定したユーザーがBanされている場合Unbanします。
### 権限
ADMINISTRATOR
### 構文
unban <user(id)(require)>

## report
### 説明
Botのバグをその場で簡単に報告します。
### 権限
EVERYONE
### 構文
report <content(require)>

## ping
### 説明
BotからDiscordまでのPing値を計測します。
### 権限
EVERYONE
### 構文
ping

## slowmode
### 説明
チャンネルの低速モードを設定します。
### 権限
ADMINISTRATOR
### 構文
slowmode <seconds(example: 60 / max: 21600)(require)>

## lookup
### 説明
IPの情報を特定します。
### 権限
EVERYONE
### 構文
lookup <ip(ip / domain)>

## mute
### 説明
ミュートに関する設定を行います。
### 権限
ADMINISTRATOR
### 構文
mute <type(set / mute / unmute)(require)> <id(roleid / userid)(require)>

## qi
### 説明
Botの招待リンクを取得します。
### 権限
EVERYONE
### 構文
qi <bot(mention)(require)> <permissions(recommended)>

## dupe
### 説明
カテゴリおよびロールを複製します。
### 権限
ADMINISTRATOR
### 構文
dupe <type("Role" / "Category")(require)> <categoryid(or roleid)> <new name>