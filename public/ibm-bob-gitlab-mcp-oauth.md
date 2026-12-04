---
title: IBM Bob ShellからGitLab公式MCP ServerにOAuth認証で接続してみる
tags:
  - IBMBob
  - GitLab
  - MCP
  - OAuth
private: true
updated_at: '2026-12-04T22:36:09+09:00'
id: 83981b8086e840d5058f
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

GitLab.comでは、公式のリモートMCPサーバーが提供されています。

今回は IBM Bob Shell 2.1.0 からOAuth認証で接続し、GitLabのプロジェクトを参照してみました。

## 1. GitLab側の準備

GitLabの公式ドキュメントで利用条件を確認しました。今回の環境ではデフォルト設定のまま接続でき、グループ配下のプロジェクトも、個人の名前空間にあるプロジェクトも参照できました。[GitLab公式ドキュメント](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)

## 2. Bob ShellのMCP設定

作業ディレクトリで `bob` を実行して、Bob Shellを起動します。

```bash
bob
```

Bobに「GitLab.comの公式MCPサーバーに接続したい」と頼んだところ、プロジェクト配下の `.bob/mcp.json` に次の設定を書いてくれました。

```json
{
  "mcpServers": {
    "gitlab": {
      "url": "https://gitlab.com/api/v4/mcp"
    }
  }
}
```

## 3. OAuth認証

Bob Shellで `/mcp` を入力し、「認証が必要」と表示されている `gitlab` を選んで `Ctrl+A` を押します。

![Bob Shellでgitlabに「認証が必要」と表示されている](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-gitlab-mcp-oauth/01-mcp-auth-required.png)

ブラウザでGitLab.comの認可画面が開きます。ログインして要求された権限を確認し、**Authorize** を押します。

![GitLab.comのOAuth認可画面](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-gitlab-mcp-oauth/02-gitlab-authorize.png)

**Authentication complete** と表示されたら、ターミナルに戻ります。

![ブラウザに表示された認証完了画面](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-gitlab-mcp-oauth/03-authentication-complete.png)

`/mcp` を開くと、`gitlab` が「接続済み」になりました。今回の環境では49個のツールが表示されました。

![gitlabが接続済みになったMCPダイアログ](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-gitlab-mcp-oauth/04-mcp-connected.png)

## 4. GitLabを参照してみる

Bob Shellに「gitlab の repo と issues みれる？」と聞いてみました。`Get User` と `List Projects` が実行され、接続したアカウントの情報と、アクセスできるプロジェクトの一覧が返ってきました。

![Get UserとList Projectsの実行結果とBobの返答](https://raw.githubusercontent.com/optimisuke/qiita-content/main/images/ibm-bob-gitlab-mcp-oauth/05-gitlab-projects-response.png)

Issue番号を指定して内容を読み、その内容に沿って作業ディレクトリのコードを修正してもらう、といった使い方もできます。

## 5. まとめ

Bobに接続設定を書いてもらい、ブラウザでOAuth認証を済ませるだけで、Bob ShellからGitLabの情報を参照できました。Personal Access Tokenの手動発行やローカルMCPサーバーの構築は不要でした。

## 参考資料

- [IBM Bob Shell – MCP OAuth authentication](https://bob.ibm.com/docs/shell/configuration/mcp/mcp-oauth)
- [GitLab – GitLab MCP server](https://docs.gitlab.com/user/model_context_protocol/mcp_server/)
