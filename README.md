# AI_RuleTemplates

AI 用の汎用ルール文書。人間が最終判断を担い、AI が安全かつ効率的に開発・研究を進めるための日本語テンプレートです。単独の AI を用いる作業から、複数の担当者による設計・実装・レビューの分担までを想定しています。

## 基本方針

- 人間の承認権限を保ちつつ、担当者の内部実装・局所判断の裁量を尊重する。
- 重要度・優先度・コードの水準・レビュー水準を分け、目的とリスクに見合う労力をかける。
- 検証・レビュー・承認・完了はそれぞれ別の状態として扱う。
- 判断と理由を外部記録に残し、AI の再調査やオーナーの仲介負担を減らす。

## 文書構成

| 文書 | 用途 |
| --- | --- |
| [AGENTS.md](AGENTS.md) | AI 共通の作業指針。プロジェクト固有の設定、権限・役割・承認・安全性 |
| [docs/DEVELOPMENT-EFFICIENCY.md](docs/DEVELOPMENT-EFFICIENCY.md) | S/P/L/R の分類、レビュー・完了条件、検証・資源・記録 |
| [docs/AI-COLLABORATION-GUARDRAILS.md](docs/AI-COLLABORATION-GUARDRAILS.md) | 担当・工程・確認・引き継ぎ・完了操作前の点検 |
| [docs/GITHUB-ISSUE-HANDOFF-LABELS.md](docs/GITHUB-ISSUE-HANDOFF-LABELS.md) | GitHub の Issue 状態ラベル運用（任意） |
| [CLAUDE.md](CLAUDE.md) | Claude Code を使う場合の固有の補足指示（任意） |

## 導入手順

1. 対象のプロジェクトへ必要なファイルをコピーする。共通文書の相対パスを維持するか、参照先を調整する。
2. [AGENTS.md のプロジェクト固有の設定](AGENTS.md#1-プロジェクト固有の設定) を記入する。目的、仕様の参照先、承認権限者、参加 AI、役割、作業環境、言語、公開範囲等を必要に応じて定める。
3. 開発効率化指針の既定値を、プロジェクトの規模・安全性・保守要件に照らし合わせる。承認や安全の必須事項と、調整可能な既定値を区別する。
4. Claude Code を使用する場合は CLAUDE.md を配置する。利用しない場合は、ファイルおよび参照を省略できる。利用する各 AI が共通ルールを参照できるよう、その環境に合わせて設定する。
5. 複数の AI を GitHub Issue で引き継ぐ場合は、必要に応じて状態ラベル運用を採用する。採用しない場合は関連文書・参照を省略できる。
6. 新しい作業から適用し、既に進行中の作業の合意を暗黙に変更しない。実際の運用コスト・効果に合わせて、必要な箇所だけを改訂する。

本テンプレートは小規模から中規模の開発・研究を中心にした既定値を提供するものです。高度な安全保証・法令・外部監査等を求められる領域では、必要な追加規則を定めてください。

### 状態ラベルの一括登録（任意）

GitHub の Issue ラベルは Git の標準コマンドでは管理できないため、[GitHub CLI（`gh`）](https://cli.github.com/) を使用します。GitHub CLI をインストールし、対象リポジトリのラベルを作成できるアカウントで `gh auth login` を済ませてください。

以下は Bash（Windows では Git Bash 等）用の例です。`OWNER/REPO` を導入先のリポジトリ名（例：`your-name/your-project`）に置き換えてから、コードブロック全体をコピーして実行します。

```bash
(
  set -e
  repo='OWNER/REPO'  # 導入先のリポジトリに置き換える
  if [ "$repo" = 'OWNER/REPO' ]; then
    echo '導入先の OWNER/REPO を指定してください。' >&2
    exit 1
  fi

  existing=$(gh api --hostname github.com --paginate "repos/$repo/labels?per_page=100" --jq '.[].name')
  while IFS='|' read -r name color; do
    if printf '%s\n' "$existing" | grep -Fxq -- "$name"; then
      printf '登録済み: %s\n' "$name"
    else
      gh label create "$name" --color "$color" --repo "github.com/$repo"
    fi
  done <<'LABELS'
次: ChatGPT|DCEAFF
作業中: ChatGPT|174EA6
次: Codex|D9F2DF
作業中: Codex|186A35
次: Claude|FBE4D5
作業中: Claude|984A21
次: Gemini|E9DDF8
作業中: Gemini|6B3FA0
LABELS
)
```

[状態ラベルの定義](docs/GITHUB-ISSUE-HANDOFF-LABELS.md#2-状態ラベル) の8つの例を登録します。使用しない AI の行は実行前に削除してください。同名の既存ラベルは色や説明を上書きせず、その他のラベルや Issue へのラベル付与も変更しません。途中で失敗した場合は処理を止めるため、原因を解消してから再実行できます（成功済みのラベルはスキップします）。既存ラベルの色を統一したい場合は、必要に応じて個別に編集してください。

登録結果は `gh label list --repo github.com/OWNER/REPO` または GitHub のリポジトリの Issue ラベル一覧から確認できます。
## ライセンス

ライセンスは [LICENSE](LICENSE) を参照してください。
