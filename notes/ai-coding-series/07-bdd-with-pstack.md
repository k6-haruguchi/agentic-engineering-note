# AIのゴミコードをBDDで防ぐ：pstackに学ぶ「振る舞いを先に決める」開発

Dec 19, 2026

## はじめに

AIのゴミコードは、テストを先に書かせるだけでは防げません。**利用者から見える振る舞いを先に決め、本物を動かして証明させる**ことで防ぎます。この資料は、その考え方を pstack というSkill集から学ぶためのものです。対象は Claude Code を使う開発者です。

**pstack とは**: React コアチームのメンバーで Cursor で働く Lauren Tan（poteto）さんが公開した、コーディングAI向けのSkill集です。README の冒頭で「AIはゴミ（slop）コードを書きすぎる。自分は20人のゴミ職人チームのように出荷したくない」と書き、目標は**コード行数を増やすことではなく、少なく質の高いコードを書くこと**だとしています。

- 置き場所: GitHub の [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack) リポジトリ（MITライセンス）。2026-12-18 時点の内容を確認。
- 中身: 36のSkill、24の原則（principle）、22のプレイブック（作業手順書）、2つのサブエージェント。
- Claude Code でも公式に使えます: `/plugin marketplace add cursor/plugins` のあと `/plugin install pstack@cursor-plugins`。コマンドは `/pstack:poteto-mode` のように `pstack:` が付きます。

**BDD という言葉について**: pstack 自身は「BDD」という言葉を使っていません。TDD 用のSkill（`/tdd`）はありますが、「バグ修正で安くテストが書けるときだけ」使う脇役です。主役は「振る舞いをテストする」「本物で証明する」という原則で、これは BDD（振る舞い駆動開発）の考え方と同じです。この資料では pstack のやり方を BDD として整理しています。

## 基本の考え方: なぜTDDだけでは足りないのか

**テストを先に書くことより、利用者から見える振る舞いを先に決めて本物で確かめることが、AIのゴミコードを防ぎます。**

### AIのゴミコードとは

- 動くが余計なコード: 起きない状態へのガード、処理を言い換えただけのコメント、使われない互換用の分岐、頼んでいない箇所の編集。
- 実装に貼り付いたテスト: 内部の関数呼び出しを確かめるだけ、モックを試すだけ、期待値をテスト対象のコードで計算している。
- 証拠のない「完了」: 「コンパイルが通った」「テストが緑」だけで終わりにする。

### AIにTDDをさせると起きること

TDDは人間には良い習慣ですが、AIにテストと実装の両方を書かせると、テストが実装をなぞる形になりがちです。テストは緑なのに、利用者が困る振る舞いは守られていない状態が生まれます。テストが失敗したとき、AIがテストの方を実装に合わせて書き換えることもあります。テストの数が増えるほど、コード量とレビュー量も増えます。

### pstackの答え: 3つの原則

1. **振る舞いを先に決める**: 依頼の最初に「何ができれば完了か」「何を変えてはいけないか」「何を証拠にするか」を書く。
2. **振る舞いをテストする**（principle-test-behavior-not-implementation）: テストは利用者が観察できること（戻り値、エラー、読み返せる状態、外部への影響）だけを主張する。
3. **本物で証明する**（principle-prove-it-works）: 機能を実際に動かし、実際の値を読み、差分を見る。「コンパイルが通った」や自己申告は証拠にならない。

これに「少なく書く」原則（Laziness Protocol、Subtract Before You Add）が加わり、最小の変更で振る舞いを満たすよう促します。

### TDDとBDD（pstack流）の違い

| 観点 | TDD | BDD（pstack流） |
| --- | --- | --- |
| 最初に書くもの | 失敗するテスト | 利用者から見える振る舞いと完了条件 |
| 視点 | コードの単位 | 利用者（画面、コマンド、API の呼び出し側） |
| 完了の証拠 | テストが緑 | 本物を動かした結果（コマンド出力、画面、保存された値） |
| AIで起きやすい失敗 | 実装をなぞるテスト、テストの書き換え | 振る舞いの書き方があいまいだと検証もあいまいになる |
| pstackでの位置づけ | `/tdd` はバグ修正で安くテストが書けるときだけ | すべてのプレイブックの土台 |

## pstack の仕組みと流れ

**人がやるのは最初の「振る舞いを決める」だけで、残りはプレイブックがAIに順番どおり進めさせ、証拠がそろうまでPRにさせません。**

**図: pstack の作業の流れ（7ステップ、1つの判定）**

```mermaid
flowchart LR
  A["振る舞いを決める<br/>人が書く完了条件"] --> B["手順書を選ぶ<br/>poteto-mode"]
  B --> C["データの形を決める<br/>architect"]
  C --> D["最小の変更で実装<br/>サブエージェント"]
  D --> E["本物で検証<br/>機能マップどおり操作"]
  E --> Q{"証拠がある?"}
  Q -->|"いいえ: 直して再検証"| D
  Q -->|"はい"| F["差分を掃除<br/>deslop・no-comments"]
  F --> G["PRを出す<br/>証拠を添えて"]
```

検証で証拠がそろわなければ実装に戻ります。「いいえ」の線が、ゴミコードを外に出さない関所です。

### ゴミコードを防ぐ主な部品

| 部品 | 中身 | 防げるゴミ |
| --- | --- | --- |
| [test-behavior-not-implementation](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) | テストを「振る舞いを壊したら落ちるか」「内部だけ変えても通るか」の2つの編集で判定し、両方満たすものだけ残す | 実装をなぞるテスト、何も証明しないテスト |
| [prove-it-works](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md) | 機能を実際に動かし、実際の値と差分を見る。確認はできればスクリプトにする | 「コンパイルが通った」だけの完了報告 |
| [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md) | アプリを利用者と同じ操作で動かす検証Skillと、機能ごとの振る舞いを書いた機能マップを作る | 画面やコマンドで確かめていない変更 |
| [tdd](https://github.com/cursor/plugins/blob/main/pstack/skills/tdd/SKILL.md) | バグ修正で安くテストが書けるときだけ、失敗するテストを先に書く。悪いテストより、テストなしを選ぶ | 再発するバグ（ただし対象は限定） |
| laziness-protocol / subtract-before-you-add | 最小の差分で解決し、足す前に削れないか考える | 不要な抽象化、余計なガードや分岐 |
| no-comments / deslop | 書いた本人ではないレビュアーがコメントや不要なコードを削る | 処理を言い換えただけのコメント、無関係な編集 |
| correct | 同じミスの繰り返しを、設計・型・Lint・CI・テストの順で仕組みとして防ぐ | 何度も指摘しているミス |

## テクニック集

**依頼文に「振る舞い・変えてはいけないこと・証拠」の3点を書けば、プレイブックが残りの手順（再現、データの形の決定、検証）を補ってくれます。**

下のプロンプト例は pstack ガイドの例を日本語にしたものです。Claude Code では `/pstack:` を付けて呼びます。

| 場面 | プロンプト例 | ポイント |
| --- | --- | --- |
| バグ修正 | `/pstack:poteto-mode このコマンドはリトライ後にレコードを2件出力する。まず再現してから直し、検証して。` | 症状を書き、再現を先に求める |
| 新機能 | `/pstack:poteto-mode --json フラグを追加して。テキスト出力は1バイトも変えない。両方の形式で検証して。` | 新しい振る舞いと「変えてはいけない振る舞い」を両方書く |
| リファクタリング | `/pstack:poteto-mode パース処理を1つのモジュールにまとめて。振る舞いは変えない。先に今の出力を記録し、変わっていないことを証明して。` | 構造を動かす前に今の振る舞いを固定する |
| 完了条件を先に渡す | `/pstack:poteto-mode このコマンドに JSON 出力を追加。テキスト出力は変えない、JSON はパースできる、どちらもサンプルプロジェクトで動く。証拠を見せて。` | 「気分」ではなく実行できるチェックを3つ渡す |
| テストの見直し | `このテストを2つの編集で判定して。(1) 振る舞いを壊しても通るなら役に立たない。(2) 内部だけ変えて落ちるなら実装に貼り付いている。残すべきものだけ残して。` | principle-test-behavior-not-implementation の判定法をそのまま使う |
| 安くテストが書けるバグ | `/pstack:tdd implement` | 失敗するテスト→修正→再実行。高くつくなら別のチェックに切り替えてよい |
| 検証手段がないプロジェクト | `/pstack:create-verification-skill` | アプリを利用者と同じ操作で動かす検証Skillを作る |
| コメントの掃除 | `/pstack:no-comments the diff` | 書いた本人ではないレビュアーにコメントを削らせる |

### 振る舞いの書き方（BDD のシナリオに相当）

pstack の検証Skillは、機能ごとに「機能マップ」を作ります。各機能を利用者の目線で「どう辿り着くか」「どう操作するか」「どの最終状態が見えれば動いたと言えるか」で書きます。これは BDD の Given / When / Then と同じ形です。

| BDD | pstack の機能マップ | 例（メモアプリの「メモ作成」） |
| --- | --- | --- |
| Given（前提） | Preconditions | アプリが起動している。「リリース手順」というメモはまだない |
| When（操作） | How to get to it / Driving it | 「新規メモ」を押し、タイトルと本文を入れて「保存」を押す |
| Then（結果） | 観察できる最終状態 | 一覧に戻ってメモを開き直すと、保存した内容が表示される |
| 落とし穴 | Gotchas | 「保存しました」の表示だけでは証拠にならない。開き直して確かめる |

最後の行が大事です。**「保存しました」と出たことではなく、開き直して中身が残っていることを確かめる**のが、本物で証明するということです。

## 用途別の使い方

**どの用途でも「先に決める振る舞い」と「それを確かめる本物のチェック」を対にして渡します。**

| 用途 | 先に決める振る舞い | 証拠にするもの（本物のチェック） |
| --- | --- | --- |
| バグ修正 | 正しい振る舞いと、今の誤った振る舞い。最小の再現手順 | 修正前に再現が失敗し、修正後に通る記録。安くテストが書けるなら `/tdd` |
| 新機能 | 新しい振る舞いと、変えてはいけない既存の振る舞い | 実際のコマンド実行や画面操作の結果。保存系は書いた値を読み戻す |
| リファクタリング | 「振る舞いは変えない」。今の出力を先に記録する | 特性テスト、スナップショット、変更前後の出力比較スクリプト |
| 性能改善 | 計測する数値と目標 | 変更前後のプロファイル。`/benchmark-checklist` で数字の妥当性を確認 |
| UI変更 | 変わった操作の流れと見た目 | 起動したアプリでその流れを操作した記録やスクリーンショット |
| パーサー・移行処理 | 入力と期待する出力 | 保存した入力を再生して出力を比べる |

pstack のガイドは、チェックを変更の種類に合わせるよう求めています。CLI の変更なら実際のコマンドを実行し、UI の変更なら起動したアプリで流れを歩き、保存の変更なら書いた値を読み戻します。

## Claude Code での使い方と他の機能との組み合わせ

**pstack を入れなくても、「振る舞い・変えてはいけないこと・証拠」を CLAUDE.md と検証Skillに置けば同じ効果の大半が得られます。**

### pstack をそのまま入れる場合

1. `/plugin marketplace add cursor/plugins` と `/plugin install pstack@cursor-plugins` で入れる。
2. `/pstack:setup-pstack` で推論の強さと使うモデルを選ぶ。設定は `~/.claude/rules/pstack-models.md` に書かれる。
3. 厳密さが必要な作業は `/pstack:poteto-mode` から始める。他のSkillは必要なときに poteto-mode が呼ぶ。

Cursor 専用の機能（Bugbot、Automations など）を使う手順は、Claude Code では1行の注記を出して飛ばされます。Cursor の `.cursor/skills/` は Claude Code では `.claude/skills/` に、常時適用のルールは CLAUDE.md に対応します。

### 考え方だけ取り入れる場合

| Claude Code の機能 | 置くもの | pstack で対応するもの |
| --- | --- | --- |
| CLAUDE.md | 「完了報告には実行したコマンドと出力を付ける。確認できないものは未確認と書く」「テストは振る舞いを主張する」 | prove-it-works、test-behavior-not-implementation |
| プロジェクトのSkill（`.claude/skills/`） | アプリの起動・操作・証拠の取り方と、機能ごとの振る舞い（機能マップ） | create-verification-skill |
| Hook（Stop） | 完了時に証拠の有無を確かめ、なければ差し戻す | prove-it-works を仕組みで強制する |
| Linter・型・CI | 繰り返し指摘しているミスをルールとして強制 | correct、no-prose（文章よりコードで強制する） |

このシリーズの他の資料ともつながります。「プロンプトとSkillの自動最適化」のHook簡易版は、ここでいう Stop の差し戻しと同じ仕組みです。「Rattle 入門」の「契約を先に書かせる」も、「振る舞いを先に決める」と同じ発想です。

また pstack のレビューSkill（`/interrogate`）は、指摘を「対応する・検討する・記録だけ・却下」に分け、ファイルを編集しません。レビュー結果をすべて鵜呑みにしないというこのシリーズの方針と一致しています。

## 注意点

**振る舞いの書き方があいまいだと、検証もあいまいになります。「いい感じに」ではなく、観察できる結果で書きます。**

- **テストが落ちたとき、テストを実装に合わせて書き換えさせない。** 期待する振る舞いが本当に変わったときだけ、理由を明記して直します。
- **「ビルドが通った」「テストが緑」だけで完了にしない。** 本物を動かした結果を出させ、確認できなかったものは「未確認」と書かせます。
- **すべての作業にTDDを強制しない。** pstack の `/tdd` も、テストに大がかりな準備や壊れやすいモックが必要なら作らず、別の確認手段に切り替えます。悪いテストは、無いテストより害があります。
- 「振る舞いの確認」は「ダブルチェックして」とは別物です。同じ回答を読み直させるのではなく、本物を1回動かして結果を見せてもらいます。
- BDD といっても、Cucumber などのBDDツールを入れる話ではありません。依頼文と検証Skillに振る舞いを書けば十分です。
- pstack の初期設定では、レビューの比較に Claude 以外のモデル（Gemini）も入っています。組織のルールに合わせて `/pstack:setup-pstack` で使うモデルを選びます。
- Claude Code では他社のマーケットプレイスは自動更新が切れた状態で入ります。入れた版のまま固定されるので、更新するときは差分を確認してから上げます。
- 夜間に PR をマージまで進めるプレイブック（shipping、autopilot）は強力です。**本番に影響するリポジトリで、承認なしにマージまで任せない。**

## テンプレートと練習課題

**このテンプレートを依頼の最初に貼るだけで、AIに振る舞いを先に決めさせ、証拠付きで報告させられます。**

```markdown
/pstack:poteto-mode <やりたいこと>（pstack を入れていなければこの行は省略）

振る舞い（利用者から見えること）:
- 前提: <どんな状態から始まるか>
- 操作: <利用者が何をするか>
- 結果: <何が見えれば完了か。画面・出力・保存された値で書く>

変えてはいけないこと:
- <既存の出力や動作で、1つも変わってはいけないもの>

証拠:
- 実行したコマンドと出力、または操作の記録とスクリーンショットを付ける
- 確認できなかったものは「未確認」と書く
- テストを書く場合は、振る舞いを主張するテストにする（内部の呼び出しを確かめない）
```

### 練習課題

1. 最近AIに頼んだ修正を1つ選び、テンプレートの「結果」欄を、観察できる最終状態で書き直してみる。「正しく動く」のような書き方が残っていないか確認する。
2. 手元のテストを3つ選び、「振る舞いを壊しても通るか」「内部だけ変えたら落ちるか」の2つの編集で判定する。残す・書き直す・消すに分ける。
3. 自分のプロジェクトで主要な機能を1つ選び、前提・操作・結果・落とし穴の4項目で機能マップを書く。書けたら Claude Code に「この手順どおりアプリを動かして証拠を残して」と頼み、実際に動くか確かめる。

## 出典

- [pstack README（cursor/plugins）](https://github.com/cursor/plugins/tree/main/pstack)
- [principle-test-behavior-not-implementation](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-test-behavior-not-implementation/SKILL.md)
- [principle-prove-it-works](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-prove-it-works/SKILL.md)
- [tdd Skill](https://github.com/cursor/plugins/blob/main/pstack/skills/tdd/SKILL.md)
- [create-verification-skill と機能マップの例](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)
- [pstack ガイド: Build the change and clean the diff](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/05-build-and-clean.md)
- [pstack ガイド: Verify the result and open a PR](https://github.com/cursor/plugins/blob/main/pstack/docs/guide/06-verify-and-ship.md)
- [Claude Code アダプター](https://github.com/cursor/plugins/blob/main/pstack/docs/harness/claude-code.md)
- [A deep dive into pstack（Flavio Copes）](https://flaviocopes.com/pstack/)
