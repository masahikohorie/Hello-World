# Claude Code 概要ガイド

Claude Codeは、Anthropic社が開発したAIベースのコーディングアシスタントです。この記事では、Claude Codeの概要と主な機能について解説します。

## Claude Codeとは

Claude Codeは、ターミナルで動作するエージェンシック・コーディング・ツールです。自然言語の指示をコードに変換し、ソフトウェア開発の様々なタスクを支援します。

### 主な特徴

- **ターミナルベース**: 開発者が普段使うターミナル環境に統合
- **エージェント型**: 自律的に判断し、複数のツールを組み合わせてタスクを実行
- **マルチプラットフォーム**: ターミナル、VS Code、JetBrains IDEなど複数環境で動作
- **企業対応**: AWS Bedrock、Google Vertex AI、Microsoft Foundryとも統合可能

## できること

Claude Codeを使うと、以下のようなタスクを自然言語で指示できます：

| タスク | 説明 |
|-------|------|
| 機能実装 | 「ログイン画面にパスワードリセット機能を追加して」 |
| バグ修正 | エラーメッセージを貼り付けるだけで原因特定と修正 |
| コードベース理解 | 大規模プロジェクトの構造を分析・説明 |
| テスト作成 | テストコードの自動生成と実行 |
| リファクタリング | コードの品質改善と最適化 |
| Git操作 | コミット、ブランチ作成、PR作成などの自動化 |

## インストール方法

### macOS / Linux / WSL

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://claude.ai/install.ps1 | iex
```

### 代替方法

```bash
# Homebrew (macOS/Linux)
brew install --cask claude-code

# WinGet (Windows)
winget install Anthropic.ClaudeCode
```

## 基本的な使い方

### 対話モードで開始

```bash
# プロジェクトディレクトリで起動
cd your-project
claude

# 初期プロンプト付きで開始
claude "このプロジェクトの構造を説明してください"
```

### 非対話モード（ワンショット）

```bash
# 単一の質問を実行して終了
claude -p "この関数の目的を説明してください"

# パイプで入力
cat error.log | claude -p "このエラーを分析してください"
```

### セッション再開

```bash
# 直前のセッションを再開
claude --continue

# 特定のセッションを再開
claude --resume my-feature
```

## 主要なキーボードショートカット

| ショートカット | 機能 |
|---------------|------|
| `Ctrl+C` | 入力キャンセル / 生成停止 |
| `Ctrl+D` | セッション終了 |
| `Shift+Tab` | 許可モード切り替え |
| `Esc + Esc` | 変更を巻き戻す |
| `Ctrl+L` | 画面クリア |

## スラッシュコマンド

セッション中に使える便利なコマンド：

```
/clear      # 会話履歴をクリア
/compact    # コンテキストを圧縮
/cost       # トークン使用統計
/model      # AIモデル選択
/init       # CLAUDE.md を初期化
/mcp        # MCPサーバー管理
/hooks      # フック設定
```

## 許可モード

Claude Codeは安全性のため、ファイル編集やコマンド実行時に確認を求めます。`Shift+Tab`で以下のモードを切り替えられます：

| モード | 動作 |
|-------|------|
| Default | ファイル編集・コマンド実行時に確認 |
| Auto-accept Edits | ファイル編集は自動許可 |
| Plan Mode | 実行前に計画を提示して確認 |
| Bypass | すべて自動許可（注意が必要） |

## IDE連携

### VS Code

VS Codeの拡張機能として利用可能です：

1. `Cmd+Shift+X`（Mac）/ `Ctrl+Shift+X`（Windows）で拡張機能を開く
2. "Claude Code" を検索してインストール

主な機能：
- インラインdiff表示
- ファイル参照（`@filename`）
- 過去のセッション再開

### JetBrains IDE

IntelliJ IDEA、PyCharm、WebStormなど主要なJetBrains IDEに対応：

1. `Settings → Plugins` を開く
2. "Claude Code" を検索してインストール
3. IDEを再起動

## MCP（Model Context Protocol）

MCPを使うと、外部ツールやデータソースとClaude Codeを連携できます：

```bash
# MCPサーバーを追加
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# サーバー一覧を表示
claude mcp list

# サーバーを削除
claude mcp remove github
```

連携可能なサービス例：
- GitHub / GitLab
- Jira / Linear
- PostgreSQL / MongoDB
- Slack / Discord
- Figma / Sentry

## フック機能

Claude Codeのライフサイクルに合わせて自動実行されるシェルコマンドを設定できます：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

主なフックイベント：
- `SessionStart` - セッション開始時
- `PreToolUse` - ツール実行前（ブロック可能）
- `PostToolUse` - ツール実行後
- `Notification` - 通知送信時

## セキュリティ機能

### 権限ベースのセキュリティ

許可・拒否するコマンドを明示的に設定できます：

```json
{
  "permissions": {
    "allow": ["Bash(git *)", "Bash(npm test)", "Read"],
    "deny": ["Bash(rm -rf)", "Bash(sudo)"]
  }
}
```

### サンドボックス

ファイルシステムとネットワークアクセスを制限できます：

```bash
/sandbox
```

### チェックポイント

ファイル編集前に自動でスナップショットが作成され、`Esc + Esc`で巻き戻し可能です。

## まとめ

Claude Codeは、自然言語でコードを生成・修正できる強力なツールです。主なメリット：

- 自然言語でコーディングタスクを指示可能
- ファイル操作、コマンド実行、Web検索を統合
- VS Code / JetBrains IDEとシームレスに連携
- MCPで外部サービスと連携可能
- フックによる自動化・カスタマイズ
- サンドボックスによる安全な実行環境

詳しくは [Claude Code 公式ドキュメント](https://docs.anthropic.com/claude-code) を参照してください。
