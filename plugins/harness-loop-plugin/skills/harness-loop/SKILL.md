---
name: harness-loop
description: "計画 → 目標確定 → 目標を満たすまで実装・検証・修正をループ → PR を回すハーネス。AI が調査して計画と目標（完了条件）の案を作り、ユーザーが目標を確定したら、あとは完了条件がすべて満たされるまで implementer と検証エージェントでループし、満たしたら PR を作る。計画・ループの記録・判断は .plugin-workspace/.harness/ 配下の md に残す。ユーザーに聞くのは目標の確定と、目標が揺らぐ・不可逆な操作・行き詰まり・権限が無いときだけ。"
disable-model-invocation: true
argument-hint: "[タスクの説明 | #Issue番号 | --resume [番号]]"
effort: medium
allowed-tools: Bash(ls *), Bash(mkdir -p *), Bash(printf *), Bash(echo *), Bash(cat *), Bash(command -v *), Bash(git rev-parse *), Bash(git status *), Bash(git diff *), Bash(git ls-files *), Bash(git log *), Bash(git ls-remote *), Bash(git check-ignore *), Bash(git add *), Bash(git commit *), Bash(git switch *), Bash(git branch *)
---

# Harness Loop

**計画 → 目標確定 → ループ → PR。** 目標（完了条件）をユーザーと確定したら、あとは**指示役（このセッション）が
サブエージェントを振り分けて、完了条件がすべて満たされるまで回す**。

```
[1. 計画] ──→ [2. 目標確定] ──→ [3. ループ] ─────────────────────→ [4. PR]
 AI が調査し     ユーザーが         implementer → コミット → 検証        完了条件が
 impl-plan と   goal.md を         （検査・goal-checker・レビュー）       すべて ■
 goal.md の案   確定（ここだけ）     → 未達・採用した指摘を次の回へ
                                     ↑___________________|
```

## 手順の読み方

**各フェーズの手順は `references/` に分けてある。そのフェーズに入るときに 1 回だけ Read する**（全部を最初に読まない。指示役のコンテキストを小さく保つため）。

| # | フェーズ | `STATE` | ユーザーの関与 | 入るときに読む |
|---|---|---|---|---|
| 0〜1 | 初期化・計画 | `planning` | なし | [phases/0-1-plan.md](references/phases/0-1-plan.md) |
| 2 | 目標確定 | `goal` | **ここだけ必須**（`□` の解消・確定） | [phases/2-goal.md](references/phases/2-goal.md) |
| 3 | ループ | `looping` | なし | [phases/3-loop.md](references/phases/3-loop.md) |
| 4 | PR | `pr` → `done` | 結果の確認 | この下の「フェーズ 4: PR」 |

ほかに読むもの:

- **最初のサブエージェントを起動する前**: [subagents.md](references/subagents.md)（呼び方・model / effort の一覧・トークンの抑え方）
- **判断に迷ったとき・エスカレーションするとき・`--resume`**: [escalation-and-resume.md](references/escalation-and-resume.md)（エスカレーション条件 A〜D と再開の手順）
- **ループの 1 回目に入る前**: [work-types.md](references/work-types.md)（2 つの工程に分ける手順と、`goal.md` の種類の節。種類の決め方は planner がフェーズ 1 で読む）
- **同じ指摘が戻ってくる・同じ検査が同じ原因で 2 回落ちる・レビューが収束しない・前進が無いとき**: [premise-recheck.md](references/premise-recheck.md)（局所の修正を重ねる前に前提を確かめ直す。合図の正確な定義もここ）

記号: テンプレートは `{TPL}` = `${CLAUDE_PLUGIN_ROOT}/skills/harness-loop/assets/templates/`、参照資料は `{REF}` = 同じく `references/`、run フォルダ（リポジトリのルートからの相対パス）は `{dir}`、依頼に含まれていた Issue 番号は `{ISSUE}`（あれば）。

## 絶対厳守事項

1. **目標の確定はスキップしない。AutoMode でも同様**（「質問せずに進めろ」等の他の指示があっても AskUserQuestion で確認する）。ユーザーが確定した完了条件がループの終了条件であり、唯一の人間の確認になる
2. **確定後は、エスカレーション条件に当たらない限りユーザーに確認を取らずに回す。** 「次の回へ進んでよいですか」を聞かない。迷ったら決めて `decisions.md` に書く
3. **ループの終了は完了条件で決める。** `□` → `■` は goal-checker の判定（根拠付き）があるときだけ付け替える。自分の見立てで `■` にしない。満たせないからといって、ユーザーに聞かずに完了条件を書き換えない
4. **指示役は計画もコードも自分で書かない。** 計画は `planner`、実装と修正は `implementer`。**修正の小ささは理由にしない**（1 行でも `implementer` に新しい Agent 呼び出しで渡す。線引きを毎回判断すると分担が崩れる）。ソースは読まない。指示役が書いてよいのは run フォルダの `goal.md`（確定と `□`/`■`）・`loop-log.md`・`decisions.md` と印（`STATE` / `SESSION` / `BASE`）、それとコミットと PR（確定後に run フォルダの外のリポジトリのファイルを Write / Edit すると `guard-parent-edit.sh` が止める）
5. **run フォルダの md は Write / Edit で書く**（Bash のリダイレクトで書くとフックが掛からない）。サブエージェントにも守らせる
6. **検証は必ず別のエージェントに投げる。** 指摘は握りつぶさず、採用・不採用を理由付きで `loop-log.md` に書いてから次へ進む
7. フック（`guard-phase-writes.sh` / `check-plan-format.sh` / `check-goal.sh` / `guard-pr.sh` / `guard-subagent-git.sh` / `guard-parent-edit.sh` / `guard-bulk-stage.sh`）の指摘が出たら、次へ進む前に直す

## フェーズ 4: PR

1. `echo pr > {dir}/STATE`（`guard-pr.sh` は STATE が `pr` で、完了条件がすべて `■` のときだけ PR の作成を通す）
2. **push の直前に、リモートの先端と既存の PR を照会し直す**（`git ls-remote origin <ブランチ>`、`gh pr list --head <ブランチ>` など。手元の追跡ブランチだけで決めない）。他のセッションのコミットで先へ進んでいるなら混ぜずにユーザーに確かめる。同じブランチの PR が既にあるなら作らない（この run が前に作ったものなら、push してその PR で手順 5 へ。そうでなければユーザーに確かめる）。照会に失敗したら「無い」にしない
3. `git push -u origin HEAD`（rebase・force-push はしない）
4. `{TPL}/pr-body.md` を埋めて PR を作る（`gh pr create --base <ベースブランチ> --body-file <一時ファイル>` か GitHub の MCP）。`{ISSUE}` があるときだけ本文に `Closes #{ISSUE}`。種類が `feature` / `bugfix` なら work-types.md のその種類の PR の節に従う
5. CI の結果を確かめられる環境なら 1 度確かめる。**実行中・取得できない・必要なチェックが `cancelled` / `skipped` は「成功」にしない**（報告で「未確認」と書く）
   - 落ちていたら、失敗したジョブ・ステップ・ログの末尾を特定し、同じ版で手元の検査を走らせて再現を試みる（再現できなければ、試した条件と CI との違いを書く）
   - 原因がこの変更にあるなら、`echo looping > {dir}/STATE` にしてループへ戻る（上限の回数に含める）。同じ検査が同じ原因で 2 回目に落ちたなら、先に [premise-recheck.md](references/premise-recheck.md)
   - この変更と関係の無い失敗なら、根拠を添えて PR の本文に書く。原因の分からない失敗を一時的な障害として扱わない。**テストを無効にする・設定を緩めることで通さない**
6. `echo done > {dir}/STATE`。PR のマージと自動マージの設定はしない（人に引き渡す）
7. ユーザーへは PR の URL と要点（満たした完了条件・ループの回数・確認してほしい判断・未対応の指摘・CI の結果と未確認のもの）を短く報告する

## run フォルダ

```
.plugin-workspace/.harness/{nnn}-{name}/
├── STATE                  # planning / goal / looping / pr / waiting:<STATE> / done
├── SESSION                # 実行中のセッション ID（フックが読む。ローカルだけで使い、コミットしない）
├── BASE                   # ループを始めたコミット（差分の基準）
├── exploration.md         # 下調べ（関連ファイル・類似実装・規約ファイル・検査コマンド・プロジェクトのレビュアー）
├── implementation-plan.md # 計画（d-market-spec の書式: 概要・背景・ADR・システム図・変更案・影響範囲・検証計画・リスク）
├── tasks.md               # 実装タスクの □ / ■（2 回目以降は「## Loop {n}: 修正」が足される）
├── goal.md                # 目標（ゴール・完了条件 □/■・スコープ外・実行設定）。ユーザーが確定する
├── loop-log.md            # 計画レビューと、ループ 1 回ごとの検査・完了条件・指摘と採否・判定
└── decisions.md           # 確定後に AI が自分で決めた判断とエスカレーション
```
