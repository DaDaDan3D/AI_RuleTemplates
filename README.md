# AI_RuleTemplates

AI と人間が共同で開発・研究を進めるための日本語テンプレートです。単独の AI を使う場合にも、設計・実装・レビューを分担する場合にも利用できます。

**最小限の工夫で最大限の自由を得る。** オーナーと設計担当が「今、何ができれば十分か」をすり合わせ、その判断を実装とレビューの両方で使えるようにします。

## 誰がどこから読むか

| 役割・場面 | 入口 |
| --- | --- |
| 全 AI | [AGENTS.md](AGENTS.md) と今回の Issue・PR・作業指示。共通の設定、権限、普段の進め方 |
| オーナー・設計担当 | [docs/DESIGN.md](docs/DESIGN.md)。開発段階の選び方、要求品質の決め方、作業依頼の例、成果の評価 |
| 実装・レビュー担当 | [docs/WORK.md](docs/WORK.md)。S/P/L/R の意味、変更に応じた検証、レビュー、完了条件、記録を必要な節から |
| 実機操作を依頼するとき | [docs/HOST-VERIFICATION.md](docs/HOST-VERIFICATION.md)。ホスト上の操作の安全確認、対話による共同作業、中断と再開 |
| 担当の引き継ぎ・完了操作 | [docs/AI-COLLABORATION-GUARDRAILS.md](docs/AI-COLLABORATION-GUARDRAILS.md)。担当変更や引き継ぎ、取り込みなどの手順 |
| GitHub で次の担当を見えるようにしたいとき | [docs/GITHUB-ISSUE-HANDOFF-LABELS.md](docs/GITHUB-ISSUE-HANDOFF-LABELS.md)（任意） |
| Claude Code を使うとき | [CLAUDE.md](CLAUDE.md)。共通指針の取り込みと会話の再開方法 |

役割は依頼ごとに選べます。実装・レビュー担当には、設計の経緯をたどらずに済むよう、今回使う判断を作業の入口に置きます。

> **Issue の例**　検索欄を空にするボタンを追加する。押すと入力が空になり、全件表示に戻れば完成。ボタンの形は任せる。検索条件の保存は対象外。L2 / R2、確認結果は Draft PR へ。

この例なら、実装者もレビュー担当も「全件表示に戻るか」を確認できます。ボタンの形の好みや将来の保存機能が、今回の完了条件に加わることも防げます。

## 導入手順

1. 対象プロジェクトへ必要な文書をコピーします。相対パスを保ち、省略した任意文書への参照は調整してください。
2. [プロジェクト固有の設定](AGENTS.md#1-プロジェクト固有の設定)に、正式仕様の所在、担当、承認範囲、環境、検証手順などを記入します。既存の記録を参照しても構いません。実機操作を依頼する場合は、検証を進行する担当と実行環境を、共通設定や作業指示で明確にします。環境固有の注意事項は導入先に合わせて調整してください。
3. [設計担当の指針](docs/DESIGN.md#2-判断を作業担当へ渡す)を使い、よくある作業の既定値を決めます。個々の依頼には目的と受入条件を置き、迷いそうな点だけ補足します。
4. 各 AI の共通の入口を `AGENTS.md` にします。Claude Code では `CLAUDE.md` がこれを取り込みます。各役割の詳細文書は必要なときに開けるようにしておきます。
5. 試しに設計者用の文書を見ずに、短い Issue から作業を再開してみます。目的・検証範囲・完了条件・次の担当が分かれば、普段の依頼は短くできます。

既定値はプロジェクトに合わせて調整できます。承認・安全上の必須事項、正式仕様、合意済みの受入条件は維持します。新しい作業から適用し、進行中の合意を変更する際は対象と範囲を明示します。高度な安全保証や外部監査等が必要な場合は、その要件を反映してください。

### 旧版からの移行

旧 `docs/DEVELOPMENT-EFFICIENCY.md` の内容は設計用の `docs/DESIGN.md` と作業用の `docs/WORK.md` に分かれました。旧版の参照や自動読み込みがあれば、用途に合わせて差し替えてください。既存のプロジェクト固有の設定や指示は引き継ぎます。導入済みの開発・運営規則を改訂する際は、[レビュー水準](docs/WORK.md#31-レビュー水準)と[承認の条件](AGENTS.md#21-承認が必要な操作)に従ってください。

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
