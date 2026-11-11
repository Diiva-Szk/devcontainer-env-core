# devcontainer-env-core

プロジェクトに組み込んで使う、Dev Container の開発環境一式です。

- **2つのコンテナで権限を分離:** 作業者用の `user` コンテナと、AI エージェント用の `ai` コンテナを分け、AI エージェントには sudo・Docker ソケット・クラウドの認証情報を渡しません。どちらのコンテナにも Docker ソケットは渡さず、`user` から `ai` へは ssh で入ります。
- **検証済みのツールだけを導入:** CLI ツールや言語ランタイムは [mise](https://mise.jdx.dev/) の lockfile でバージョンとチェックサムを固定してインストールします。
- **VS Code の拡張機能を許可リストで管理:** Dev Container Feature として、共通設定と拡張機能の許可リスト（`extensions.allowed`）を提供します。

## 目次

- [構成](#構成)
- [同梱ツール](#同梱ツール)
- [必要なもの](#必要なもの)
- [使い方](#使い方)
- [VS Code の Feature](#vs-code-の-feature)
- [git worktree のタスク](#git-worktree-のタスク)
- [クラウドの CLI へのログイン](#クラウドの-cli-へのログイン)
- [ツールの追加・バージョンの上書き](#ツールの追加バージョンの上書き)
- [設定項目](#設定項目)
- [AI ツールの状態の保存](#ai-ツールの状態の保存)
- [ビルドキャッシュ](#ビルドキャッシュ)
- [注意事項](#注意事項)
- [ライセンス](#ライセンス)

## 構成

プロジェクトの `.devcontainer/devcontainer-env-core` に配置すると、プロジェクトルートが両方のコンテナの `/home/dev/work` にマウントされます。

```mermaid
flowchart LR
    vscode["VS Code"] -->|アタッチ| user
    subgraph host["ホスト（Docker）"]
        user["user コンテナ<br/>作業者用"]
        ai["ai コンテナ<br/>AI エージェント用"]
        ws[("プロジェクトルート<br/>/home/dev/work")]
    end
    user -->|"ssh（ai コマンド）"| ai
    user --- ws
    ai --- ws
```

| | `user` コンテナ | `ai` コンテナ |
| --- | --- | --- |
| 用途 | 作業者が使う。VS Code がアタッチする | AI エージェント（Claude Code / Codex など）を動かす |
| ワークスペース（プロジェクトルート） | 読み書き可 | 読み書き可 |
| sudo | あり（パスワード必須） | なし |
| Docker ソケット | なし（コンテナの操作はホストで行う） | なし |
| 入り方 | VS Code がアタッチする | `user` から ssh（`ai` コマンド） |
| ワークスペースの `mise.toml` | `mise trust` するまで読み込まない | そのまま読み込む |

## 同梱ツール

バージョンは各設定ファイルで固定され、定期的に更新されます。

**共通（`user` / `ai`）** — [docker-images/dev-base/etc/mise/config.toml](docker-images/dev-base/etc/mise/config.toml)

| 分類 | ツール |
| --- | --- |
| 言語 | Python、Node.js（LTS のバージョンのみ） |
| Python パッケージ | uv、ipykernel、pandas、pyarrow |
| 汎用 | git、Worktrunk（wt）、curl、wget、jq、yq、GitHub CLI（gh）、tmux、build-essential、dig・nslookup（bind9-dnsutils） |
| ローカルメール | [Local Markdown Mail](https://github.com/szk302/local-markdown-mail)（lmm。ローカルのファイルだけで AI エージェントと人が Markdown のメッセージをやり取りする） |
| Lint | hadolint、secretlint |
| Terraform | tfenv、tflint、terraform-docs |
| クラウド | AWS CLI、AWS Session Manager plugin（`aws ssm start-session` などで使う）、Google Cloud CLI、Azure CLI（`az`。テレメトリは無効にしてある）、Cloudflare Wrangler（`wrangler`。テレメトリは無効にしてある） |

**`ai` コンテナ** — [docker-images/ai/opt/mise/config.toml](docker-images/ai/opt/mise/config.toml)

Claude Code、OpenAI Codex CLI、GitHub Copilot CLI、GitHub Copilot Language Server、Amazon Kiro CLI、Google Antigravity CLI、rulesync、Dagu（`dagu`。YAML で定義したワークフロー（DAG）を実行する）、Playwright CLI・agent-browser（ブラウザは Google Chrome を使う）、Context7 CLI（ctx7）、d-png-cli（`.drawio.png` の図面の読み書き・検証。描画には Google Chrome を使う。旧 drawio-png-cli（dip））

d-png-cli はライブラリ（図に `dpng-ref` の参照で入れる図形・アイコン）を同梱しないため、次のライブラリをイメージのビルド時に作り、取得元 `/opt/d-png-libraries` に置いています（ライブラリ自体はリポジトリに含めていません）。スコープはユーザーの設定（`~/.config/d-png-cli/config.toml`）で割り当て済みです。

| ライブラリ | 中身 |
| --- | --- |
| `@drawio/<パレット>` | VS Code の draw.io 拡張の図形パレット（draw.io のサイドバー）の図形。パレットごとに1つのライブラリで、`general`・`flowchart`・`uml`・`aws4-compute`・`azure2-compute`・`gcp2-compute`・`kubernetes` など488個あります。版は draw.io の版（26.0.2） |
| `@simple-icons/simple-icons` | [Simple Icons の draw.io ライブラリ](https://github.com/mondeja/simple-icons-drawio)。版は Simple Icons の版 |

取得元の全ライブラリは、イメージのビルド時にグローバルのライブラリ（`~/.config/d-png-cli/libraries/`）として取り込んであります。プロジェクト（`.d-png/`）が無い場所でも、そのまま参照できます。

```sh
d-png-cli library search lambda         # 先頭の列が XML に書く参照（@drawio/aws4-compute/lambda）
d-png-cli library list --global         # グローバルのライブラリの一覧
```

VS Code 拡張のライブラリ欄に出す場合や、参照（`dpng-ref`）を含む XML をリポジトリで共有する場合は、プロジェクトにも取り込んでください。グローバルのライブラリは `library vscode` の対象にならず、ほかの環境にもないためです。プロジェクトに取り込むと `.d-png/` が作られ、`config.toml` の `[dependencies]` と `lock.json` に記録されます。取り込んだファイルは `.d-png/.gitignore` で Git から除外されます。プロジェクトに同じ名前のライブラリがあれば、d-png-cli はグローバルのものよりそちらを使います。

```sh
d-png-cli init
ls /opt/d-png-libraries/@drawio/        # 取り込めるパレットの一覧
d-png-cli library install @drawio/aws4-compute @simple-icons/simple-icons
d-png-cli library vscode --write        # VS Code 拡張のライブラリ欄にも出す場合（Simple Icons など）
```

- 取得元は `ai` コンテナの中にあるため、取り込んだライブラリをほかの環境（CI など）で `library install` により復元することはできません。
- `~/.config` は volume ではないため、ユーザーの `config.toml` に手で足したスコープや、自分で `--global` を付けて登録・取り込みしたライブラリは、イメージを更新してコンテナを作り直すと消えます。作り直した後に、もう一度設定・登録してください。
- イメージの更新で版が上がると（Simple Icons の更新など）、取得元には新しい版だけが残ります。取り込み済みのファイルはそのまま使えますが、取り込み直す場合は `d-png-cli library update` で新しい版にしてください。
- 各社のアイコン・ブランドのロゴの利用は、それぞれの商標・利用条件に従ってください。

AWS・Google Cloud・Azure などの draw.io 標準の図形（`shape=mxgraph.aws4.*` や `image=img/lib/azure2/...` など）も描画できるよう、draw.io の Web 資材を `/opt/drawio-webapp` に入れ、`D_PNG_DRAWIO_WEB_PATH` で指しています。d-png-cli の既定のレンダラー（`vscode`）用の資材のため、`--renderer raw` / `desktop-compat` ではこれらの図形は描けません。

VS Code の draw.io 拡張（`hediet.vscode-drawio`）で編集した `.drawio.png` を `ai` コンテナの AI エージェントに修正してもらう使い方を想定しています。資材は拡張（1.9.0）に入っている draw.io と同じ版で、拡張の図形パレットの図形は `ai` 側の d-png-cli でも描画できます。ただし次の点に注意してください。

- Web フォント（Google Fonts など）を指定した文字や、URL で参照している画像を含む図は、d-png-cli が外部への通信を既定で止めているため描画に失敗します（`--allow-network` が必要というエラーになります）。`d-png-cli write` に `--allow-network` を付けると描画できます。拡張で挿入した画像（貼り付け・ファイルから）やライブラリの画像は図に埋め込まれるため、そのまま描画できます。
- 拡張の画像はホスト側の VS Code が描くため、ホストとコンテナのフォントの違いによる細かな画素の差は残ります。

デスクトップ: KasmVNC、Openbox、Google Chrome、1Password（git の署名に使う。[git の署名](#git-の署名)）、st（ターミナル）、fcitx5-mozc（日本語入力）

Playwright CLI・agent-browser の使い方スキル、Context7 CLI（ctx7）のドキュメント検索スキル（find-docs）、d-png-cli の `.drawio.png` 編集スキル（d-png）は、各 CLI・公式リポジトリが配布しているものをビルド時に取得し、rulesync で Claude Code・Codex・Copilot・Kiro・Antigravity のグローバル設定へ展開しています。drawio-png-cli（dip）の頃から使っているコンテナでは、古いスキル（drawio-png）が volume に残るため、`sync-home-defaults` で入れ替えてください（[イメージが管理する設定の更新](#イメージが管理する設定の更新)）。

**`user` コンテナ** — [docker-images/user/opt/mise/config.toml](docker-images/user/opt/mise/config.toml)

Renovate CLI、sudo、`ai` コンテナに ssh で入る `ai`、`ai` コンテナのデスクトップを開く `ai-desktop`（`aid`）、Google Chrome（デスクトップなし。VS Code の拡張機能がヘッドレスで使う）

## 必要なもの

- Docker（Docker Desktop for Mac、または WSL2 上の Docker）
- [VS Code](https://code.visualstudio.com/) と [Dev Containers 拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## 使い方

### 1. プロジェクトに配置する

プロジェクトの `.devcontainer/devcontainer-env-core` に配置します。Git のサブモジュールとして追加すると、使うバージョン（コミット）を固定できます。

```sh
git submodule add https://github.com/Diiva-Szk/devcontainer-env-core.git .devcontainer/devcontainer-env-core
```

### 2. `.env` を作成する

`compose.yml` と同じディレクトリに `.env` を作成し、設定を書きます（[設定項目](#設定項目)）。省略すると既定値で動きますが、`user` コンテナの `sudo` のパスワード（`USER_PASS`、既定: `dev`）は変更してください。既定値のままでは、`user` コンテナで動いた悪意あるスクリプトが、既知のパスワードで root になれます。

```sh
# .devcontainer/devcontainer-env-core/.env
USER_PASS=<任意のパスワード>
```

### 3. `devcontainer.json` を作成する

`.devcontainer/devcontainer.json` を作成します。

```jsonc
{
  "name": "my-project",
  "dockerComposeFile": "devcontainer-env-core/compose.yml",
  "service": "user",
  "runServices": ["user", "ai"],
  "workspaceFolder": "/home/dev/work",
  "remoteUser": "dev",
  "features": {
    // 共通設定と拡張機能の許可リスト（他の vscode-* Feature を使う場合も必須）
    "ghcr.io/diiva-szk/devcontainer-env-core/vscode-common:1": {},
    // 必要に応じて追加
    "ghcr.io/diiva-szk/devcontainer-env-core/vscode-python:1": {},
    "ghcr.io/diiva-szk/devcontainer-env-core/vscode-terraform:1": {}
  }
}
```

プロジェクトのディレクトリ構成は次のようになります。

```text
my-project/
├── .devcontainer/
│   ├── devcontainer.json
│   └── devcontainer-env-core/   # このリポジトリ
│       ├── compose.yml
│       └── .env                 # 手順 2 で作成
└── ...
```

### 4. コンテナを開く

VS Code でプロジェクトを開き、コマンドパレットから **Dev Containers: Reopen in Container** を実行します。

初回はイメージをビルドします。このリポジトリの CI が `main` のビルドキャッシュを公開しているため、内容が同じ層はダウンロードで済み、変更のあった層だけがローカルでビルドされます（[ビルドキャッシュ](#ビルドキャッシュ)）。

### 5. AI エージェントを使う

`user` コンテナのターミナルで `ai` コマンドを実行すると、このプロジェクトの `ai` コンテナに ssh で入れます。どのディレクトリからでも実行でき、**`ai` コンテナでも同じディレクトリで起動します**（例: `~/work/src` で実行すると、`ai` コンテナの `~/work/src` で起動します）。

```sh
ai               # ai コンテナで bash を起動する
ai claude        # ai コンテナで直接 Claude Code を起動する（引数はそのまま渡る）

# ai コンテナ内で
claude     # Claude Code
codex      # OpenAI Codex CLI
copilot    # GitHub Copilot CLI
kiro-cli   # Amazon Kiro CLI
agy        # Google Antigravity CLI
rulesync   # AI エージェント向けのルール・設定の生成
sync-home-defaults  # イメージが管理する設定をイメージ側の内容に合わせる
playwright-cli  # ブラウザ操作（Playwright CLI）
agent-browser   # ブラウザ操作（agent-browser）
ctx7            # ライブラリの最新ドキュメントを引く（Context7 CLI）
d-png-cli       # .drawio.png の図面の読み書き・検証（d-png-cli）
dagu            # YAML で定義したワークフロー（DAG）の実行（Dagu）
```

- 各ツールのログイン（認証）は、初回に `ai` コンテナ内で行ってください。**ログイン情報と会話履歴は、コンテナを作り直しても残ります**（[AI ツールの状態の保存](#ai-ツールの状態の保存)）。
- `ctx7` は認証なしでも使えますが、レート制限が厳しくなります。`ctx7 login`（OAuth）か `CONTEXT7_API_KEY` 環境変数で認証してください（`ctx7 setup` は実行しないでください。各ツールのグローバル設定はこのイメージが管理しているため）。
- `ai` コンテナと共有していないディレクトリ（`~` など）で実行した場合は、`ai` コンテナの `~/work` で起動します。
- `ai` コマンドは、`ai` コンテナの ssh サーバー（`ai:2222`、ホストには公開していません）へ公開鍵で接続します。鍵は初回に `user` コンテナの `~/.ssh/ai_ed25519` に作られ、公開鍵とホスト鍵は volume で受け渡されます。手作業の設定は要りません。
- 接続できない場合は、`ai` コンテナの ssh サーバーが止まっている可能性があります。ホストから `ai` コンテナに入って `start-sshd` を実行すると起動し直せます（ログは `ai` コンテナの `~/.local/state/ai-sshd/`）。ホストから入る方法は [Docker の操作はホストで行う](#docker-の操作はホストで行う)を参照してください。
- mise のタスクとしても実行できます（`mise run ai`、`mise run ai claude`）。ただし、trust していない `mise.toml` があるディレクトリでは mise がエラーになるため、`ai` コマンドを直接実行してください（[`mise trust` が必要](#user-コンテナでは-mise-trust-が必要)）。

### 6. `ai` コンテナのデスクトップを見る

`ai` コンテナではデスクトップ（KasmVNC）が起動しており、AI エージェントが操作するブラウザ（Google Chrome）の画面をホストのブラウザで見られます。`user` コンテナのターミナル（VS Code）で `ai-desktop`（短縮形: `aid`）を実行すると、ホストのブラウザでデスクトップが開きます。

```sh
ai-desktop            # ポートの転送を開始して、ホストのブラウザで開く
ai-desktop status     # 転送の状態を表示する
ai-desktop stop       # 転送を止める
ai-desktop -p 18444   # user コンテナで待ち受けるポートを変える（既定: 8444）
```

```mermaid
flowchart LR
    browser["ホストのブラウザ<br/>https://localhost:8444"] -->|"VS Code のポート転送"| user
    subgraph host["ホスト（Docker）"]
        user["user コンテナ<br/>localhost:8444（ai-desktop）"]
        ai["ai コンテナ<br/>KasmVNC :8444"]
    end
    user -->|"Compose のネットワーク"| ai
```

- `ai` コンテナのポートはホストに公開していません。`ai-desktop` が `user` コンテナの `localhost:8444` を `ai` コンテナへ転送し、VS Code がそれをホストへ転送します。転送はバックグラウンドで続き、ターミナルを閉じても止まりません。
- ログインのユーザー名は `dev`、パスワードは `.env` の `KASMVNC_PASSWORD`（既定: `dev`）です（[設定項目](#設定項目)）。
- 証明書は `ai` コンテナの起動時に作る自己署名証明書のため、初回はブラウザに警告が表示されます。
- ブラウザが自動で開かない場合（VS Code 以外のターミナルなど）は、VS Code の「ポート」タブで 8444 が転送されていることを確認し、表示された URL を開いてください。
- mise のタスクとしても実行できます（`mise run ai-desktop`、短縮形 `mise run aid`、`mise run aid stop`）。ただし、trust していない `mise.toml` があるディレクトリでは mise がエラーになるため、`ai-desktop` コマンドを直接実行してください（[`mise trust` が必要](#user-コンテナでは-mise-trust-が必要)）。
- デスクトップが起動していない場合は、`ai` コンテナで `start-desktop` を実行すると起動し直せます（ログは `ai` コンテナの `~/.vnc/`）。日本語入力が効かない場合は、`start-dbus`（D-Bus のセッションバスの起動。動いていれば何もしません）を実行してから `start-desktop` を実行してください。
- git の署名に 1Password を使う設定では、1Password もこのデスクトップで起動します。ロックの解除や署名の承認はここで行います（[1Password で署名する](#1password-で署名する)）。
- `ai` コンテナのシェルから起動した GUI アプリ（`google-chrome` など）も、このデスクトップに表示されます。Chrome は DevTools Protocol（`127.0.0.1:9222`、`ai` コンテナ内のみ）で AI エージェントから操作できます。

## VS Code の Feature

| Feature | 内容 |
| --- | --- |
| `ghcr.io/diiva-szk/devcontainer-env-core/vscode-common` | 共通の VS Code 設定と拡張機能（日本語化、Git、Markdown、CSV、OpenAPI など）、および全 Feature の拡張機能の許可リスト（`extensions.allowed`） |
| `ghcr.io/diiva-szk/devcontainer-env-core/vscode-python` | Python 開発用の拡張機能（Python、Jupyter、Data Wrangler など） |
| `ghcr.io/diiva-szk/devcontainer-env-core/vscode-terraform` | Terraform 開発用の拡張機能 |

- 許可リストにない拡張機能は VS Code にインストールできません。`vscode-python` / `vscode-terraform` を使う場合も、許可リストを提供する `vscode-common` を必ず併用してください。
- `vscode-common` は Markdown Preview Enhanced の `chromePath` に `user` コンテナの Google Chrome（`/usr/local/bin/google-chrome`）を設定します。PDF・PNG などのエクスポートで使われます。
- `:1` と指定すると、メジャーバージョン 1 の最新版が使われます。

## git worktree のタスク

`user` / `ai` の両方のコンテナに [Worktrunk](https://worktrunk.dev/)（`wt`）が入っており、`.worktrees/` に git worktree を作る mise タスクが使えます（定義は [docker-images/dev-base/etc/mise/config.toml](docker-images/dev-base/etc/mise/config.toml)）。タスク名の後の引数・オプションは、そのまま Worktrunk に渡します。

```sh
mise run wt:add feat/foo                    # 現在のブランチ（HEAD）から feat/foo と .worktrees/feat-foo を作る
mise run wt:add feat/foo -b dev             # 分岐元を指定する（省略時は現在の HEAD）
mise run wt:switch feat/foo                 # 既存のブランチの worktree を用意する（無ければ作る）
mise run wt:list                            # worktree と変更状況の一覧
mise run wt:rm feat/foo                     # worktree を削除し、統合済みならブランチも削除する
mise run wt:rm feat/foo --no-delete-branch  # worktree だけを削除し、ブランチを残す
```

- `wt:add` は `wt switch --create --no-cd` に、`-b` / `--base` の指定がない場合だけ `--base HEAD` を付けて実行します。`wt:switch` は `wt switch --no-cd`、`wt:list` は `wt list`、`wt:rm` は `wt remove --foreground` を実行します。`mise run wt:add --help` のように、Worktrunk のヘルプも表示できます。
- **mise タスクは親シェルのディレクトリを変更できません。** 作った worktree へは `cd .worktrees/feat-foo` のように移動してください。
- 配置先の既定値は `.worktrees/{{ branch | sanitize }}` です。`feat/foo` は `.worktrees/feat-foo` となり、worktree 同士が入れ子になりません。リポジトリ内のどのディレクトリ（worktree の中を含む）で実行しても、メインの worktree 直下の `.worktrees/` を使います。設定は `/etc/xdg/worktrunk/config.toml` にあり、`~/.config/worktrunk/config.toml` で上書きできます。以前のタスクで作った `.worktrees/feat/foo` も Git の登録情報から見つけるため、そのまま `wt:switch` / `wt:rm` で扱えます。
- 既存のブランチ（ローカル・`origin`）には `wt:add` ではなく `wt:switch` を使います。他の人が push したブランチを使うときは、先に `git fetch` してください。
- プロジェクトの `.config/wt.toml` に hooks があると、Worktrunk が実行の承認を求めます。内容を確認してから承認してください。hooks を実行しない場合は `--no-hooks` を付けます。
- `wt:rm` は未コミットの変更があると止まります。未マージのブランチは残しますが、worktree 自体は削除します。`-f`（`--force`）は未コミットの変更の破棄、`-D` は未マージのブランチの削除を許可します（以前の `wt:rm -f` と異なり、`-f` だけでは未マージのブランチは消えません）。詳しくは [Worktrunk の削除仕様](https://worktrunk.dev/remove/)を参照してください。
- `.worktrees/` は git の管理対象外にしてください（プロジェクトの `.gitignore` に `.worktrees/` を追加する）。
- worktree はコンテナ内の絶対パス（`/home/dev/work/...`）で記録されるため、ホストの git からは使えません。
- `user` コンテナでは、trust していない `mise.toml` があるディレクトリで実行すると mise がエラーになります（[`mise trust` が必要](#user-コンテナでは-mise-trust-が必要)）。`wt` を直接実行する場合も mise の shim を経由するため同じです。trust はファイルのパスごとに必要なため、メインの worktree で trust していても、`wt:add` で作った worktree の `mise.toml` は trust されていません。worktree で作業する前に内容を確認して `mise trust` してください。

## クラウドの CLI へのログイン

コンテナの中では、CLI がブラウザを起動できなかったり、ブラウザから localhost へのリダイレクトが戻ってこなかったりして、ログインに失敗することがあります。`user` / `ai` の両方のコンテナに、ブラウザを使わずにログインする mise タスクを用意しています（定義は [docker-images/dev-base/etc/mise/config.toml](docker-images/dev-base/etc/mise/config.toml)）。表示された URL を手元のブラウザで開いて認証します。タスク名の後の引数・オプションは、そのまま各 CLI に渡します。

| タスク | 実行するコマンド | 認証の終え方 |
| --- | --- | --- |
| `mise run login:gh` | `gh auth login --hostname github.com --git-protocol https --web` の後に `gh auth setup-git --hostname github.com` | 表示されたコードを URL の画面に入力する |
| `mise run login:aws-sso` | `aws sso login --use-device-code --no-browser` | 表示されたコードを URL の画面で確認する |
| `mise run login:aws` | `aws login --remote` | ログイン後にブラウザに表示される認可コードを端末に貼り付ける |
| `mise run login:gcloud` | `gcloud auth login --no-launch-browser --update-adc` | ログイン後にブラウザに表示される認可コードを端末に貼り付ける |
| `mise run login:gcloud-only` | `gcloud auth login --no-launch-browser` | ログイン後にブラウザに表示される認可コードを端末に貼り付ける |
| `mise run login:gcloud-adc` | `gcloud auth application-default login --no-launch-browser` | ログイン後にブラウザに表示される認可コードを端末に貼り付ける |
| `mise run login:az` | `az login --use-device-code` | 表示されたコードを URL の画面に入力する |

```sh
mise run login:aws-sso --profile dev   # プロファイルを指定する
mise run login:az --tenant <テナントID>  # テナントを指定する
```

- `login:gh` は Enter を押してもブラウザを開きません（`GH_BROWSER` を何もしないコマンドにしています）。表示された URL を手で開いてください。ssh で操作する場合は `--git-protocol ssh` を付けます。
- `login:gh` は、ログインできたら `gh auth setup-git` で git の操作（https）にも gh の認証を使うよう設定します（途中の「Authenticate Git with your GitHub credentials?」で No を選んでも設定されます。`--git-protocol ssh` を付けた場合は設定しません）。gh は `~/.gitconfig` に自身の場所（mise ではバージョンを含むパス）を書き込みます。`gh auth login` だけでは、その場所が古くなっていても書き直されないため、ログインした後も clone や push で `.../gh: not found` のように失敗することがありました。同じエラーが出たら `gh auth setup-git` を実行してください。
- `login:aws-sso` で使うプロファイルは、先に `aws configure sso --use-device-code --no-browser` で作ってください（この設定もブラウザなしで行えます）。
- `login:aws` は AWS マネジメントコンソールの認証情報でログインします（`aws login`）。リージョンは `AWS_REGION`（`user` コンテナの既定は `ap-northeast-1`）か `--region` で決まります。
- `login:gcloud` は、1 回の認証で次の両方を作ります。ADC は、前に作ったものがあっても上書きされます。ADC を変えずに `gcloud` だけにログインする場合は `login:gcloud-only` を使います。
  - `gcloud` コマンドが使う認証情報
  - Google Cloud のクライアントライブラリを使うプログラム（Terraform など）が使う、アプリケーションのデフォルト認証情報（ADC、`~/.config/gcloud/application_default_credentials.json`）
- `login:gcloud` で作った ADC には、クォータのプロジェクトが書かれません。API によってはこれが無いとエラーになるので、その場合は `gcloud auth application-default set-quota-project <プロジェクト ID>` で足してください。`login:gcloud` を実行し直すと、足したクォータのプロジェクトも消えます。
- `login:gcloud-adc` は ADC だけを作ります（`gcloud` コマンドの認証情報は変えません）。ADC だけを作り直す場合や、ADC のスコープ（`--scopes`）を指定する場合に使います。ADC には、gcloud の設定のプロジェクト（`gcloud config set project` で設定したもの）がクォータのプロジェクトとして書かれます（権限がある場合）。
- Microsoft Entra の条件付きアクセスでデバイスコードのフローを禁止しているテナントでは、`login:az` ではログインできません。
- ログインの状態（`~/.config/gh`・`~/.aws`・`~/.config/gcloud`・`~/.azure` など）はコンテナの中に保存されます。コンテナを作り直すと消えます。
- `ai` コンテナでログインすると、AI エージェントがその認証情報を使えるようになります。必要なときだけにしてください。
- `user` コンテナでは、trust していない `mise.toml` があるディレクトリで実行すると mise がエラーになります（[`mise trust` が必要](#user-コンテナでは-mise-trust-が必要)）。

## ツールの追加・バージョンの上書き

プロジェクトルートに `mise.toml` を置くと、イメージに入っているツールより優先されます。イメージに無いツールの追加もできます。

例: プロジェクトでは Node.js 22 を使う場合

```toml
# <プロジェクトルート>/mise.toml
[tools]
node = "22"
```

| カレントディレクトリ | 使われる Node.js |
| --- | --- |
| プロジェクトルート（`~/work`）とその配下 | 22（プロジェクトの `mise.toml`） |
| プロジェクト外（`~` など） | イメージのバージョン |

- **ファイル名は `mise.toml`** にしてください。`.mise.toml`、`.config/mise.toml`、`mise/config.toml` も使えますが、プロジェクト直下の `config.toml` は認識されません。
- イメージに入っていないバージョンは、初めてコマンドを実行したときに自動でインストールされます（明示的に入れる場合は `mise install`）。
- チェックサムを固定したい場合は、プロジェクトで `mise lock` を実行し、`mise.lock` もコミットしてください。

### `user` コンテナでは `mise trust` が必要

`user` コンテナは、ワークスペースの `mise.toml` を **`mise trust` するまで読み込みません**。trust するまでは、その配下で mise のツール（`node`、`python` など）が使えません。

ワークスペースは `ai` コンテナと共有しているため、AI エージェントが `mise.toml` を書き換える可能性があります。sudo と AWS の認証情報を持つ `user` コンテナで、確認していない設定が黙って読み込まれないようにしています。

```sh
mise trust --show     # 内容を確認する
mise trust mise.toml  # 確認してから trust する
```

- trust はファイルの内容に紐づくため、`mise.toml` を編集すると再度 trust が必要です。
- trust の記録はコンテナ内にあるため、コンテナを作り直すと再度 trust が必要です。
- `ai` コンテナでは trust は不要です。

### 別の Node.js を指定したときの注意

プロジェクトで別の Node.js を指定したディレクトリでは、次のコマンドがそのままでは使えなくなります。

イメージの Node.js のバージョンは [docker-images/dev-base/etc/mise/config.toml](docker-images/dev-base/etc/mise/config.toml) の `core:node` で確認できます（以下では `<イメージの版>` と表記します）。

- **イメージの Node.js に `npm install -g` したコマンド:** `No version is set for shim` エラーになります。イメージと同じバージョンも併せて指定すると使えます（先頭のバージョンが優先されます）。

  ```toml
  [tools]
  node = ["22", "<イメージの版>"]
  ```

- **`user` コンテナの `renovate`:** Renovate CLI はイメージの Node.js を前提にしています。そのディレクトリで有効な Node.js（上の例では先頭の 22）で起動すると失敗するため、イメージの Node.js を明示して実行してください。

  ```sh
  mise exec node@<イメージの版> -- renovate --version
  ```

## 設定項目

`.devcontainer/devcontainer-env-core/.env` に書くと、イメージのビルドとコンテナの起動に反映されます。変更後はコンテナをリビルドしてください（**Dev Containers: Rebuild Container**）。

| 変数 | 既定値 | 内容 |
| --- | --- | --- |
| `USER_PASS` | `dev` | `user` コンテナの `sudo` のパスワード。**変更を推奨します**（イメージの最後の層で設定するため、変更してもビルドキャッシュは使われます） |
| `AWS_REGION` | `ap-northeast-1` | `user` コンテナの AWS リージョン |
| `KASMVNC_PASSWORD` | `dev` | `ai` コンテナのデスクトップ（KasmVNC）のログインパスワード。コンテナの起動時に反映する |
| `GIT_SIGNING_PUBLIC_KEY` | （空） | `ai` コンテナの git の署名を 1Password で行うときの SSH の公開鍵（1行）。コンテナの起動時に反映する（[git の署名](#git-の署名)） |
| `GIT_SIGNING_1PASSWORD_VAULT` | （空） | 1Password の SSH エージェントに使わせる vault の名前。コンテナの起動時に反映する（[git の署名](#git-の署名)） |
| `GIT_SIGNING_KEY` | （空） | 1Password を使わずに `ai` コンテナの git の署名をするときの SSH の秘密鍵の中身。`GIT_SIGNING_PUBLIC_KEY` も空なら署名しない。コンテナの起動時に反映する（[git の署名](#git-の署名)） |
| `UID` / `GID` | `1000` | コンテナ内ユーザーの UID / GID。**通常は変更しないでください**（下記） |
| `USER_NAME` | `dev` | コンテナ内のユーザー名。**通常は変更しないでください**（下記） |

- **`UID` / `GID` / `USER_NAME` を変更すると、ビルドキャッシュがほぼ使われず、すべてをローカルでビルドします。** Linux ホストでは、Dev Containers がコンテナの作成時にユーザーの UID / GID をホストのユーザーに合わせるため（`updateRemoteUserUID`、既定で有効）、ファイルの所有者を合わせる目的で変更する必要はありません。
- `USER_NAME` を変更した場合は、`devcontainer.json` の `workspaceFolder`（`/home/<USER_NAME>/work`）と `remoteUser` も合わせて変更してください。

### git の署名

`user` コンテナの署名は、VS Code がホストの git の設定を転送するかどうかに任せており、このリポジトリでは対応していません（GnuPG は入っていないため GPG 署名は使えません。SSH 署名は `user.signingkey` を `key::` 形式で書き、ssh-agent を転送している場合などに限り動きます）。`ai` コンテナでは、次のどちらかでコミットとタグに SSH 署名を付けます（どちらも設定しなければ署名しません。両方設定した場合は 1Password を使います）。

| 方式 | `.env` に書くもの | 秘密鍵の置き場所 |
| --- | --- | --- |
| [1Password](#1password-で署名する)（推奨） | `GIT_SIGNING_PUBLIC_KEY`（公開鍵）と `GIT_SIGNING_1PASSWORD_VAULT`（vault の名前） | 1Password の中だけ。`ai` のデスクトップで動く 1Password の SSH エージェントが署名する |
| [秘密鍵](#秘密鍵を-env-に書く) | `GIT_SIGNING_KEY`（秘密鍵の中身） | `.env` と、`ai` コンテナに書き出したファイル（`~/.ssh/git_signing_key`） |

- GitHub で Verified と表示されるには、コミットのメールアドレス（`user.email`）が鍵を登録したアカウントのものである必要があります。

#### 1Password で署名する

AI エージェント用の 1Password のユーザー（ゲストなど）を作り、署名用の鍵だけを入れた vault をそのユーザーに共有して使います。`ai` コンテナでサインインするのはそのユーザーだけなので、AI エージェントから見えるのはその vault だけになり、ほかの鍵には届きません。

1. 署名用の vault を作り、AI エージェント用のユーザーに共有します。vault には署名用の鍵だけを入れてください。
2. その vault に SSH 鍵を作ります（**New Item → SSH Key**、種類は Ed25519）。公開鍵を GitHub の **Settings → SSH and GPG keys → New SSH key** で、Key type を **Signing Key** にして登録します。
3. `.env` に公開鍵（1行）と vault の名前を書きます。`GIT_SIGNING_KEY` を書いていた場合は消してください。

   ```sh
   # .devcontainer/devcontainer-env-core/.env
   GIT_SIGNING_PUBLIC_KEY="ssh-ed25519 AAAA... git signing (devcontainer ai)"
   GIT_SIGNING_1PASSWORD_VAULT="AI Signing"
   ```

4. コンテナを作り直します（**Dev Containers: Rebuild Container**）。起動時に `setup-git-signing` が公開鍵を `~/.ssh/git_signing_key.pub` に書き出し、`~/.gitconfig` に `gpg.format=ssh`・`user.signingkey`・`gpg.ssh.program`（`git-sign-1password`）・`commit.gpgsign=true`・`tag.gpgsign=true` を設定します。vault の名前は、1Password の SSH エージェントの設定（`~/.config/1Password/ssh/agent.toml`）に書きます（エージェントは既定では自分の Personal / Private / Employee vault の鍵しか使わないため）。
5. **初回だけ:** `ai-desktop`（`aid`）でデスクトップを開くと、1Password が起動しています。AI エージェント用のユーザーでサインインし、次のように設定します。サインインの状態と設定は volume（`~/.config/1Password`）に残ります（設定の表記は 1Password の版によって異なることがあります）。
   - **Settings → Developer:** SSH エージェントを有効にします（**Use the SSH agent**）。**Ask approval for each new** は **application**、**Remember key approval** は **until 1Password quits** にします。
   - **Settings → Security:** 自動ロック（**Lock after the computer is idle**）をできるだけ長くし、**Lock when computer locks** は外します。
6. **コンテナを起動するたび:** デスクトップで 1Password のロックを解除します。最初の署名で承認を求められたら、**Approve for all applications** にチェックを入れて承認します。以後は 1Password が終了する（コンテナを止める）まで、承認を求められません。

- ロックの解除や承認を待っている間、AI エージェントの `git commit` は止まります。コンテナを起動したら、先にデスクトップでロックを解除してください。1Password はロック中も承認を覚えていますが、秘密鍵を使うにはロックの解除が必要です。
- 1Password のウィンドウは閉じずに最小化してください（デスクトップにトレイが無いため、閉じると終了して SSH エージェントも止まることがあります）。閉じた場合は、デスクトップの 1Password のアイコンから起動し直せます。
- **AI エージェント用のユーザーが使える鍵は、AI エージェントが取り出せる前提で扱ってください。** 1Password の **View and Copy Passwords** の権限はアプリの画面で隠すだけで、復号できるデータは端末（`ai` コンテナ）にあります（[How vault permissions are enforced](https://support.1password.com/permission-enforcement/)）。署名用の鍵だけを共有し、漏れた疑いがあれば共有を外して GitHub から鍵を削除します。
- 1Password の SSH エージェントを使うのは git の署名だけです。`SSH_AUTH_SOCK` はコンテナ全体には設定していないため、ssh の接続（`git fetch` など）では使われず、承認を求められることもありません。

#### 秘密鍵を `.env` に書く

1Password を使わない場合は、`.env` の `GIT_SIGNING_KEY` に SSH の秘密鍵を書きます。

1. 署名専用の鍵を作ります（パスフレーズは付けないでください。付けると起動時に読めず、署名は無効のままになります）。

   ```sh
   # ホストで実行する
   ssh-keygen -t ed25519 -N '' -C 'git signing (devcontainer ai)' -f ~/.ssh/id_ed25519_git_signing
   ```

2. 公開鍵（`~/.ssh/id_ed25519_git_signing.pub`）を GitHub の **Settings → SSH and GPG keys → New SSH key** で、Key type を **Signing Key** にして登録します。
3. 秘密鍵の中身を `.env` に書きます。改行を含むため、ダブルクォートで囲みます。

   ```sh
   # .devcontainer/devcontainer-env-core/.env
   GIT_SIGNING_KEY="-----BEGIN OPENSSH PRIVATE KEY-----
   ...
   -----END OPENSSH PRIVATE KEY-----"
   ```

4. コンテナを作り直します（**Dev Containers: Rebuild Container**）。起動時に `setup-git-signing` が鍵を `~/.ssh/git_signing_key` に書き出し、`~/.gitconfig` に `gpg.format=ssh`・`user.signingkey`・`commit.gpgsign=true`・`tag.gpgsign=true` を設定します。

- **`ai` コンテナの AI エージェントは書き出された秘密鍵を読めます**（`docker exec` で入ったシェルからは環境変数 `GIT_SIGNING_KEY` も見えます。`ai` コマンドの ssh のセッションには引き継ぎません）。普段の認証用の鍵や他の署名鍵を使い回さず、署名専用の鍵にしてください。漏れた疑いがあれば GitHub から鍵を削除します。

## AI ツールの状態の保存

`ai` コンテナの AI ツールの設定ディレクトリは Docker の volume にしてあり、**ログイン情報と会話履歴はコンテナを作り直しても残ります**。volume はプロジェクトごとに分かれるため、別のプロジェクトとは混ざりません（実際の名前は `<プロジェクト名>_devcontainer_ai-claude` のようになります）。

| ツール | volume にしているパス |
| --- | --- |
| Claude Code | `~/.claude` |
| Codex CLI | `~/.codex` |
| Copilot CLI | `~/.copilot` |
| Kiro CLI | `~/.kiro` と `~/.local/share/kiro-cli`（認証情報は後者の `data.sqlite3`） |
| Antigravity CLI | `~/.gemini` |
| Context7 CLI（ctx7） | `~/.config/context7`（認証情報は `credentials.json`） |
| 1Password（git の署名） | `~/.config/1Password`（サインインの状態・設定・SSH エージェントの設定 `ssh/agent.toml`） |

- Claude Code のアカウント情報を持つ `.claude.json` は、既定ではホーム直下に置かれて volume に入らないため、`CLAUDE_CONFIG_DIR` で `~/.claude/.claude.json` に移しています。

### イメージが管理する設定の更新

設定の一部はイメージが持ち主です（下表）。これらも volume に残るため、**イメージを更新しても古いままになります**。反映するタイミングは利用者が決められるよう、`ai` コンテナの `sync-home-defaults` で明示的に実行する形にしています。

```sh
# ai コンテナ内で
sync-home-defaults --check   # イメージ側と違うところを一覧する（何も変更しない）
sync-home-defaults           # 反映する
```

| | 対象 |
| --- | --- |
| `sync-home-defaults` で入れ替わる | `~/.claude/settings.json`、`~/.codex/config.toml`、`~/.kiro/settings/cli.json`、`~/.gemini/antigravity-cli/settings.json`、rulesync が生成した各ツールの `skills/` |
| 触られない | ログイン情報、会話履歴・セッション、上記と同じディレクトリにある実行時の状態（`~/.kiro/settings/feed_state.json` など） |

- **コンテナの起動時に勝手に上書きされることはありません。** 起動時に配られるのは「まだ無いファイル」だけです（イメージ側に増えた設定やスキルは自動で配られ、既にあるファイルは利用者が書き換えたものも含めてそのまま残ります）。
- 恒久的に変えたいときは、コンテナ内ではなくイメージ側（`docker-images/ai/home-config/` など）を変更してください。

### 状態を消す

ログインし直したい・状態をまっさらにしたいときは、コンテナを止めてから volume を削除します。

```sh
# ホストで実行する
docker volume ls | grep '_ai-'                     # 名前を確認する
docker volume rm <プロジェクト名>_devcontainer_ai-claude
```

ログイン情報は volume の中に平文で置かれます（コンテナ内と同じ扱いです）。

## ビルドキャッシュ

このリポジトリの CI は、`main` のイメージ定義からビルドした各層のキャッシュを GHCR（`ghcr.io/diiva-szk/devcontainer-env-core/build-cache`）に公開しています（amd64 / arm64）。`compose.yml` がこれを参照するため、ビルド時にキャッシュがある層はダウンロードされ、無い層だけがローカルでビルドされます。

- 使うテンプレートのコミットが `main` の最新でなくても動作します。`main` と内容が同じ層はダウンロードされ、異なる層以降だけがビルドされます。
- **キャッシュが使われるのは、Docker の containerd image store が有効な場合です。** 無効な場合はキャッシュが無視され、すべてをローカルでビルドします（動作に問題はありません）。Docker Desktop 4.34 以降と、Docker Engine 29 以降の新規インストールでは既定で有効です。次のコマンドで確認できます。

  ```sh
  docker info -f '{{ .DriverStatus }}'
  # [[driver-type io.containerd.snapshotter.v1]] と表示されれば有効
  ```

  無効な場合に有効にする方法:
  - **Docker Desktop:** Settings → General → **Use containerd for pulling and storing images** を有効にする
  - **Docker Engine（WSL2 など）:** `/etc/docker/daemon.json` に次を追加し、Docker を再起動する（`sudo systemctl restart docker`）

    ```json
    {
      "features": {
        "containerd-snapshotter": true
      }
    }
    ```

  > 切り替えると、それまでの保存方式で作ったイメージとコンテナは表示されなくなります（ディスク上には残り、元に戻すと再び表示されます）。

## 注意事項

### Docker の操作はホストで行う

`user` コンテナにも `ai` コンテナにも Docker ソケットを渡していないため、コンテナの中から Docker は使えません。`user` コンテナで動いたスクリプト（ビルドや依存パッケージのインストールなど）に、ホストの Docker を操作させないためです（Docker ソケットを使えると、ホストの root と同じことができてしまいます）。

コンテナの操作（イメージのビルド、プロジェクトのアプリの `docker compose up` など）は、ホストのターミナルで行ってください。`ai` コマンドが使えないときは、ホストから `ai` コンテナに直接入れます。

```sh
# ホストで実行する
docker ps --filter label=com.docker.compose.service=ai   # ai コンテナの名前を調べる
docker exec -it <ai コンテナの名前> bash
```

### その他

- **AI エージェントは確認なしで動作します。** `ai` コンテナの Claude Code・Codex などは、コマンド実行やファイル編集の確認プロンプトを出さない設定です。sudo・Docker ソケット・クラウドの認証情報を持たないことを前提にしているため、この設定を `user` コンテナやホストへ持ち出さないでください。
- **ワークスペースの内容は AI エージェントから読み書きできます。** API キーなどの秘密情報を、プロジェクトルート配下に置かないでください。
- **AI ツールのログイン情報は volume に平文で残ります。** コンテナを作り直しても消えないため、共有マシンで使う場合は [AI ツールの状態の保存](#ai-ツールの状態の保存)の手順で volume を削除してください。
- `ai` コンテナはネットワークに接続できます（外部 API の利用やパッケージの取得のため）。

## ライセンス

[MIT License](LICENSE)

このリポジトリの保守・開発に関する情報は [docs/MAINTAINING.md](docs/MAINTAINING.md) を参照してください。
