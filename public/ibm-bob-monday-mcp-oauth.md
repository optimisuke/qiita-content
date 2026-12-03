---
title: IBM Bobからmonday.comのMCPサーバーにOAuthで接続してみた
tags:
  - IBMBob
  - MCP
  - OAuth
  - monday.com
private: true
updated_at: '2026-12-03T11:20:17+09:00'
id: b4d195d3ef3b8207598d
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

IBM Bobから、OAuthに対応したmonday.comのリモートMCPサーバーに接続してみました。

今回手動で設定したのは、MCPサーバーのURLと通信方式だけです。APIキーを発行したり、OAuthクライアントを自分で事前登録したりする必要はありませんでした。ブラウザでアクセスを許可すると、IBM BobのMCP設定画面で「接続済み」になりました。

検証環境は IBM Bob 2.3.0 です。

## MCPサーバーを設定する

IBM BobのMCP設定に、以下を追加します。すでに `mcpServers` がある場合は、その中に `monday` の項目を追加します。

```json
{
  "mcpServers": {
    "monday": {
      "type": "streamable-http",
      "url": "https://mcp.monday.com/mcp"
    }
  }
}
```

設定を保存して `monday` の詳細を開くと、ステータスに「認証が必要です」と表示されます。ここで右側の「認証」をクリックします。

![IBM BobのMCP設定で「認証が必要です」と表示された状態](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-monday-mcp-oauth/01-bob-auth-required.png)

## ブラウザでmonday.comへのアクセスを許可する

「認証」をクリックするとブラウザが開きます。必要に応じてmonday.comにログインすると、`Connect IBM Bob to monday.com` という認可画面が表示されます。

画面には、IBM Bobがログインしたユーザーの権限を引き継ぎ、ボードやワークスペースにアクセスできると表示されます。内容を確認し、`Authorize` をクリックします。

![monday.comでIBM Bobへのアクセスを許可する画面](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-monday-mcp-oauth/02-monday-authorize.png)

ブラウザに `Authentication complete` と表示されたら、タブを閉じてIBM Bobに戻ります。

![ブラウザに表示された認証完了画面](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-monday-mcp-oauth/03-authentication-complete.png)

`monday` のステータスが「接続済み」に変わりました。

![IBM BobのMCP設定でmondayが「接続済み」になった状態](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-monday-mcp-oauth/04-bob-connected.png)

## 接続の流れをシーケンス図で見る

ブラウザでアクセスを許可した後、IBM Bobは認可コードを受け取り、アクセストークンと交換します。そのトークンを使ってMCPサーバーにアクセスします。主なやり取りを図にすると、以下のようになります。

```mermaid
sequenceDiagram
    actor User as ユーザー
    participant Bob as IBM Bob
    participant Browser as ブラウザ
    participant OAuth as monday.com OAuth
    participant MCP as monday.com MCPサーバー

    User->>Bob: MCPサーバーを設定し「認証」をクリック
    Bob->>Browser: 認可URLを開く
    Browser->>OAuth: 認可リクエスト
    OAuth-->>Browser: ログイン・認可画面
    User->>Browser: ログインしてアクセスを許可
    OAuth-->>Browser: 認可コード付きのリダイレクト
    Browser->>Bob: コールバックで認可コードを渡す
    Bob->>OAuth: 認可コードをトークンに交換
    OAuth-->>Bob: アクセストークン
    Bob->>MCP: アクセストークン付きでMCPリクエスト
    MCP-->>Bob: レスポンス
    Bob-->>User: 「接続済み」と表示
```

## 接続後に試せること

接続後は、IBM Bobのチャットからmonday.comの情報を自然言語で問い合わせられます。たとえば、まずはボードの一覧を取得する依頼から試せます。

> monday.comで自分がアクセスできるボードを取得して、名前を一覧にしてください。

## 補足：OAuthクライアントの登録

OAuthでは、認可サーバーがクライアントを識別するためにクライアントIDを使います。monday.comのMCPサーバーは、利用者による事前登録を省ける方式として、次の2つに対応しています。

- **DCR（Dynamic Client Registration）**では、クライアントが認可サーバーに登録リクエストを送り、クライアントIDを取得します。
- **CIMD（Client ID Metadata Documents）**では、クライアントのメタデータを公開したHTTPS URLをクライアントIDとして使います。

monday.comの開発者向けドキュメントではCIMDが推奨されています。今回の検証で確認したのはIBM Bobの画面上の接続手順までで、Bobが内部でどちらの方式を使ったかは確認していません。

## まとめ

IBM Bobにmonday.comのMCPサーバーを追加し、ブラウザでアクセスを許可するだけで接続できました。APIキーやクライアントIDを手動で設定せず、普段使っているアカウントで連携を始められるのが便利でした。

## 参考資料

- [IBM Bob – MCP OAuth authentication](https://bob.ibm.com/docs/ide/configuration/mcp/mcp-oauth)
- [monday.com – MCP Dynamic Client Registration](https://developer.monday.com/api-reference/docs/mcp-dynamic-client-registration)
- [Model Context Protocol – Authorization](https://modelcontextprotocol.io/specification/latest/basic/authorization)
