# {{APP_NAME}}

{{一行で「何をするアプリか」。SETUP.md の手順で埋めること}}

## 共通の決まり

開始に読む物・判断の記録・進捗表・引き継ぎ・開発ドキュメントの役割は `../CLAUDE.md`（「開発ドキュメント」ほか）に従う。
技術スタック・Git運用・コーディング規則も同じ。上位ディレクトリの CLAUDE.md は自動でロードされる。
このアプリだけの追加は以下。

- {{個人データを扱うアプリなら「実データが必要な作業なら `PRIVATE.md` を読む（.gitignore 対象）」。扱わないなら、この行ごと削除する}}
- `docs/` は人間向け（要件定義・アーキテクチャの解説）。ほかの開発ドキュメントは AI 向け
- **同じ事実を AI 用と人間用の両方に書かない。** AI 用から人間用へリンクする。

## 守ること

{{このアプリ固有の制約をここに書く。以下は雛形の例。該当しないものは消す}}

- **秘密情報・個人の実数値をリポジトリに入れない。** サンプル・プリセットはすべてダミー値。
  実データは `PRIVATE.md` と gitignore 対象の `*.local.json` で扱う
- **`{{ドメインロジックのディレクトリ}}` は純粋関数のみ。** React・DOM・localStorage を import しない
- **外部由来の数値（税率・料金表・制度の閾値）をコードに直書きしない。**
  JSON に分離し、`source` と `checkedAt` を記録する
- ロジックを変更したら、対応する単体テストを同時に更新する

## Claude Code の設定

共通のフック・スキル・エージェントの一覧は [apps-workflow プラグイン](https://github.com/n-yoshida-dev/claude-plugins)の [README](https://github.com/n-yoshida-dev/claude-plugins/blob/main/plugins/apps-workflow/README.md) にあり、ここには写さない（写すと古くなる）。
`.claude/settings.json` の `enabledPlugins` に書くだけでは入らず、アプリごとに project スコープの install が要る（手順は `../app-template/SETUP.md` §2）。

このアプリ固有のフック・スキルは `.claude/` に置く。固有のルールが増えたら `.claude/rules/` に切り出し、CLAUDE.md からはリンクだけにする。
