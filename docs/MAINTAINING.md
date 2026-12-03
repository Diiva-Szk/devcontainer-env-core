# 保守・開発ガイド

このリポジトリのイメージ・Feature・CI/CD を保守する人向けの資料です。利用方法は [README](../README.md) を参照してください。

## 目次

- [ディレクトリ構成](#ディレクトリ構成)
- [ツール管理 (mise)](#ツール管理-mise)
- [イメージ内のその他の依存](#イメージ内のその他の依存)
- [ビルドキャッシュ](#ビルドキャッシュ)
- [CI/CD パイプライン](#cicd-パイプライン)
- [Renovate](#renovate)
- [サードパーティ Action と実行時の依存](#サードパーティ-action-と実行時の依存)
- [セキュリティ上の設計](#セキュリティ上の設計)

## ディレクトリ構成

このリポジトリは、2つの独立した成果物を生成・配信します。

| パス | 成果物 |
| --- | --- |
| `docker-images/` | Dev Container のベースイメージ（`compose.yml` からビルド） |
| `devcontainer-features/` | Dev Container Features（GHCR へ publish） |

Feature（`devcontainer-features/` 配下）には `Dockerfile` を含めず、イメージと Feature の関心を分離してください。

```text
.
├── compose.yml                   # user / ai コンテナの定義
├── docker-images/
│   ├── Dockerfile                # base → dev-base → ai / user のマルチステージ
│   ├── dev-base/                 # ai / user 共通
│   │   ├── etc/mise/             # mise の設定と lock（system スコープ）
│   │   ├── etc/profile.d/        # ログインシェルで mise shims の PATH を復元
│   │   ├── etc/xdg/worktrunk/    # Worktrunk の共通設定（worktree の配置先）
│   │   ├── opt/python/           # Python パッケージ（requirements.in / requirements.txt）
│   │   ├── opt/azure-cli/        # Azure CLI（requirements.in / requirements.txt。専用の venv に入れる）
│   │   └── usr/local/bin/        # entrypoint.sh / google-chrome（共通の起動オプションを付けるラッパー。user 用）
│   ├── ai/
│   │   ├── opt/mise/             # mise の設定と lock（global スコープ）
│   │   ├── opt/rulesync/         # AI ツールのスキルの取得と各ツールへの展開（rulesync.jsonc / rulesync.lock / find-docs.version / find-docs・d-png の vendoring）
│   │   ├── opt/agent-browser-skills/ # agent-browser のスキル本体の取得（rulesync.jsonc / rulesync.lock）
│   │   ├── opt/drawio-webapp/    # d-png-cli に渡す draw.io の Web 資材の取得対象のパス（sparse-checkout）
│   │   ├── opt/d-png-libraries/  # d-png-cli のライブラリの取得元を作るスクリプト（draw.io のサイドバーの図形）と、一緒に配置するライセンス表記
│   │   ├── usr/local/bin/        # ai-entrypoint.sh / start-dbus（D-Bus のセッションバスの起動）/ start-desktop（デスクトップの起動）/ start-sshd（ssh サーバーの起動）/ setup-git-signing（git の署名の設定）/ git-sign-1password（git の署名で 1Password の SSH エージェントを使う）/ sync-home-defaults / google-chrome（ai 用のラッパー。dev-base のものを置き換える）/ 1password（1Password のラッパー）
│   │   ├── usr/share/icons/st/   # st のアイコン
│   │   └── home-config/          # AI エージェントとデスクトップ（KasmVNC / Openbox / idesk）、d-png-cli（ライブラリのスコープ）の設定ファイル
│   └── user/
│       ├── opt/mise/             # mise の設定と lock（global スコープ）
│       ├── opt/renovate/         # ローカル確認用の Renovate CLI（package-lock.json）
│       └── usr/local/bin/        # ai（ai コンテナに ssh で入るコマンド）/ ai-desktop（aid）
├── devcontainer-features/        # vscode-common / vscode-python / vscode-terraform
├── scripts/                      # lock 更新・検査・Feature の version 更新
├── renovate.json5
└── .github/
    ├── workflows/
    │   └── actions.lock          # Action のコミットの固定（gh actions-lock が生成。手で編集しない）
    ├── ci/compose.cache.yml      # CI でビルドキャッシュを書き出すための compose の上書き
    └── tools/devcontainer-cli/   # CI で使う Dev Containers CLI（package-lock.json）
```

## ツール管理 (mise)

CLI ツールと言語ランタイム（Python / Node.js）は [mise](https://mise.jdx.dev/) で管理します。

- mise 本体は、Dockerfile の `mise` ステージで公式イメージ `jdxcode/mise`（タグ + digest 固定）から取り出します。
- mise shims は Dockerfile の `ENV PATH` で有効にし、ログインシェルでは `/etc/profile.d/mise.sh` で復元します。Debian の `/etc/profile` が継承した `PATH` を上書きするため、Codex の shell snapshot などでもこの復元が必要です。設定変更後はイメージを再ビルドしてコンテナを再作成し、Codex も起動し直してください。
- Python は python-build-standalone、Node.js は nodejs.org の公式バイナリで、どちらも `mise.lock` のチェックサムで検証されます。
- ツールは backend を明示して記述します（例: `"aqua:jqlang/jq"`）。短縮名は mise のレジストリ次第で解決先の backend が変わり得るため使いません。`aqua:` は mise に組み込まれた aqua レジストリを使う backend で、aqua 本体は使いません。

### 設定の配置

| ステージ | リポジトリ内のパス | イメージ内のパス | mise のスコープ |
| --- | --- | --- | --- |
| dev-base（ai / user 共通） | `docker-images/dev-base/etc/mise/` | `/etc/mise/` | system |
| ai | `docker-images/ai/opt/mise/` | `/opt/mise/`（`MISE_GLOBAL_CONFIG_FILE`） | global |
| user | `docker-images/user/opt/mise/` | `/opt/mise/`（`MISE_GLOBAL_CONFIG_FILE`） | global |
| ワークスペース | 利用者のプロジェクトの `mise.toml` | `~/work/mise.toml` 等 | project |

- イメージ内の設定と `mise.lock` は root 所有・読み取り専用で配置し、コンテナ内のユーザー（特に ai）からは書き換えられません。パーミッションはビルドコンテキストに依存させず、Dockerfile で明示しています（`mise lock` は `mise.lock` を `0600` で書き出すため）。
- `locked = true` により、`mise.lock` に記録されていないツールのインストールを拒否し、記録済みのチェックサムで検証します。mise 自体はチェックサムの欠落を拒否しないため、欠落は `build-images.yml` で検出します。
- ワークスペースの `mise.toml` は利用者が実行中にツールを足す用途のため、lock を必須にしていません（`locked_scopes = ["system", "global"]`）。
- **user コンテナは `paranoid = true`** です。ワークスペースは ai コンテナと共有しており、ai 側がワークスペースの `mise.toml` に任意のツール（http backend の任意 URL 等）を書き込めるためです。paranoid モードの trust はファイル内容のハッシュに紐づくため、書き換えられた設定は再度 trust されるまで読み込まれません。
- **Node.js は LTS のみ**を使います。Renovate は LTS 以外へは更新せず、`build-images.yml` が `scripts/check-node-lts.sh` で指定中の版が LTS であることを検査します。
- **npm backend のツール**（ai の Playwright CLI）は、`mise lock` が依存グラフを integrity 付きで `mise.lock` と同じディレクトリの `.mise/locks/npm-<name>/<version>/`（`package.json` / `aube-lock.yaml`）にサイドカーとして書き出し、`mise.lock` にはその digest が記録されます。`mise install` はこのグラフを再生するため、推移的依存まで固定されます。サイドカーも `mise.lock` と一緒にコミットしてください（mise 2026.9.7 以上が必要）。
- **AWS Session Manager plugin**（dev-base）は、Linux 向けの配布物が配布元（S3）の `.deb` / `.rpm` だけです（aqua レジストリの定義は macOS 専用で、GitHub リリースにも成果物がありません）。mise は `.deb` を展開しないため、http backend で `.deb` を取得し、`postinstall` で `dpkg-deb -x` によりインストール先へ展開します。`.deb` はダウンロード時に `mise.lock` のチェックサム（配布元が提供しないため `fill-mise-lock-checksums.sh` が補う）で検証されます。`bin_path` を指定すると、ダウンロードしたファイルが `bin_path` の下に置かれるため、展開後に `.deb` を消しています（残すと `session-manager-plugin.deb` の shim ができます）。

### ツールを追加・更新する

1. 対象ステージの `config.toml` を編集する（backend を明示する）。
2. `mise.lock` を作り直す。PR 上では `update-mise-lock.yml` が自動で行うため、手元での実行は任意です。

   ```sh
   bash scripts/update-mise-locks.sh
   ```

   mise はイメージと同じバージョンを使ってください（user コンテナ内の mise で実行するのが簡単です）。GitHub API を多用するため、`GITHUB_TOKEN` を設定して実行することを推奨します。

`scripts/update-mise-locks.sh` は次を行います。

- lock を作り直す（古いエントリが残らないようにするため）。ただし npm backend のツールのエントリは、先頭の `lockfile_version` と一緒に旧 lock から引き継ぐ。`mise lock` は lock が参照している依存グラフを、ツールの版が同じなら再利用するためで、ゼロから作ると版が同じでも間接依存を解決し直し、関係のない PR に間接依存の更新が混ざる。版が変わったツールのエントリは置き換えられ、設定から消したツールのエントリは消える。
- npm backend の間接依存を解決するときは、公開から7日以上経った版だけを使う（`MISE_MINIMUM_RELEASE_AGE=7d`。Renovate の `minimumReleaseAge` と揃える）。設定で版を固定したツール自体には効かないため、AI ツールの1日の待機（Renovate の設定）はそのまま。
- 間接依存を最新にし直したいとき（脆弱性の修正を取り込むときなど）は、`UPDATE_MISE_LOCKS_FRESH=1 bash scripts/update-mise-locks.sh` で npm backend のエントリも含めてゼロから作る。mise の更新で lock の形式（mise 2026.10.25 では `lockfile_version = 3`）が上がったときも同じ（引き継ぐと旧 lock の版が残るため）。`update-mise-lock.yml` はこの版を検証しているため、合わせて更新する。
- 配布元がチェックサムを提供しない成果物（aws-cli, google-cloud-sdk, claude-code など）は `mise lock` がチェックサムを記録しないため、`scripts/fill-mise-lock-checksums.sh` で成果物をダウンロードして sha256 を補完する。URL が変わっていなければ旧 lock の値を再利用する。
- linux-x64 / linux-arm64 のどちらかのエントリが無いツールや、linux-arm64 に x86_64 向けの成果物が記録されたエントリがあれば失敗する。mise 2026.10.19 以降の既定（`lockfile_mode = "generate"`）では `mise lock` が解決できなかった件数（skipped）を出力しないため、生成された lock の中身で確認する。npm backend のツールはプラットフォーム別の成果物を持たないため対象外とし、代わりに依存グラフ（`aube`）の記録があることを確認する。
- npm backend のサイドカー（`.mise/locks/`）は消さずに残し、`mise lock` に再利用・整理させる（lock が参照している依存グラフは再利用され、参照されなくなった版のディレクトリは `mise lock` が消す）。
- エントリの並び順だけが変わった場合は旧 lock を残す（mise lock は複数エントリの並び順が実行ごとに揺れるため）。

**プラットフォーム別の成果物を指定する場合の注意:** github backend の `asset_pattern` に `{{ arch() }}` を使うと、`mise lock` を実行したマシンのアーキテクチャで展開され、全プラットフォームに同じ成果物が記録されます。`[tools."github:owner/repo".platforms]` でプラットフォームごとに指定してください（`openai/codex` の設定を参照）。

## イメージ内のその他の依存

| 依存 | 定義 | 導入方法 |
| --- | --- | --- |
| Python パッケージ | `docker-images/dev-base/opt/python/requirements.in`（直接依存） / `requirements.txt`（推移的依存とハッシュ） | `uv pip install --system --require-hashes` |
| Azure CLI | `docker-images/dev-base/opt/azure-cli/requirements.in`（直接依存） / `requirements.txt`（推移的依存とハッシュ） | `uv pip install --require-hashes` で専用の venv（`~/.local/share/azure-cli`）に入れ、`~/.local/bin/az` にリンクを置く |
| Renovate CLI（user） | `docker-images/user/opt/renovate/package.json` / `package-lock.json` | `npm ci --ignore-scripts` |
| draw.io の Web 資材（ai） | `docker-images/Dockerfile` の `DRAWIO_WEBAPP_COMMIT` と `docker-images/ai/opt/drawio-webapp/sparse-checkout` | 固定したコミットから git の sparse checkout で必要なパスだけを取得し、`/opt/drawio-webapp` に配置（[draw.io の Web 資材](#drawio-の-web-資材ai)を参照） |
| KasmVNC（ai） | `docker-images/Dockerfile` の `KASMVNC_VERSION` / `KASMVNC_SHA256_*` | GitHub リリースの `.deb` を sha256 で検証して `apt-get install` |
| ブラウザ操作 CLI のスキル（ai） | `docker-images/ai/opt/rulesync/` / `docker-images/ai/opt/agent-browser-skills/`（`rulesync.jsonc` と `rulesync.lock`） | `rulesync install --frozen` で取得し `rulesync generate --global` で各ツールへ展開 |
| find-docs スキル（ai） | `docker-images/ai/opt/rulesync/.rulesync/skills/find-docs/SKILL.md`（vendoring） | `rulesync generate --global` で各ツールへ展開（取得は `scripts/update-find-docs-skill.sh`。PR 上では `update-find-docs-skill.yml` が実行する。[find-docs の vendoring](#find-docs-の-vendoring)を参照） |
| d-png-cli のライブラリ（ai。draw.io の図形パレット・Simple Icons） | `docker-images/ai/opt/d-png-libraries/build-drawio-libraries.py`（draw.io の Web 資材から生成）、`docker-images/ai/opt/mise/config.toml`（`github:mondeja/simple-icons-drawio`）と `mise.lock` | ビルド時に `d-png-cli library pack` で取得元 `/opt/d-png-libraries` を作り、ユーザーの `config.toml` でスコープに割り当てて、全ライブラリを `library install --global` で取り込む（[d-png-cli のライブラリ](#d-png-cli-のライブラリai)を参照） |
| d-png スキル（ai） | `docker-images/ai/opt/rulesync/.rulesync/skills/d-png/SKILL.md`（vendoring） | `rulesync generate --global` で各ツールへ展開（取得は手動。[d-png の vendoring](#d-png-の-vendoring)を参照） |
| デスクトップ（ai）、socat（user） | `docker-images/Dockerfile` | Debian のパッケージ（`apt-get`） |
| Google Chrome（ai / user） | `docker-images/Dockerfile` | Google の apt リポジトリ（署名鍵の主鍵のフィンガープリントを `GOOGLE_LINUX_SIGNING_KEY_FPR` で照合）から `apt-get install` |
| 1Password（ai。git の署名） | `docker-images/Dockerfile` の `ONEPASSWORD_SIGNING_KEY_FPR` | 公式の tar.gz を、署名（`.sig`）を `sqv` で検証し、署名した鍵のフィンガープリントを照合してから `/opt/1Password` に展開 |

- Python パッケージ・Azure CLI を変更したら、`docker-images/dev-base/opt/python`・`docker-images/dev-base/opt/azure-cli` で次を実行して `requirements.txt` を再生成します。オプションは Renovate がヘッダーから解釈できるよう `=` でつなぎます。

  ```sh
  uv pip compile --universal --generate-hashes --python-version=3.14 --output-file=requirements.txt requirements.in
  ```

- Python のマイナーバージョンを上げた場合は、両方の `--python-version` を合わせて `requirements.txt` を再生成してください。
- Azure CLI は依存（azure-mgmt-* など）の版を細かく固定しているため、`/opt/python` のパッケージとは別の venv に入れます。PyYAML は Python 3.15 向けの wheel が無く（6.0.3 時点）、3.15 ではソースからビルドされます（libyaml の C 拡張は無く、純 Python 版になります）。
- Renovate CLI はインストールスクリプトを実行しないため、re2 のネイティブ拡張は入らず、標準の RegExp にフォールバックします。
- KasmVNC は Renovate の更新対象外です（アーキテクチャごとの sha256 を合わせて更新する必要があるため）。更新するときは Dockerfile のコメントの手順で、`KASMVNC_VERSION` と amd64 / arm64 の sha256 を書き換えてください。
- KasmVNC の TLS 証明書は、`ai` コンテナの起動時に `start-desktop` がコンテナごとに生成します。`ssl-cert` の証明書（snakeoil）はビルド時に作られ、公開しているビルドキャッシュを通じて全利用者で同じ秘密鍵になるため使いません。
- `ai` コンテナの D-Bus のセッションバスは、コンテナ全体で 1 つを共有します。`start-dbus` が起動時に Dockerfile の `ENV DBUS_SESSION_BUS_ADDRESS`（`~/.local/state/ai-dbus/bus`）で起動し、ssh・`docker exec` のシェルとデスクトップ（`~/.vnc/xstartup`）が同じバスを使います。
  - `DBUS_SESSION_BUS_ADDRESS` が無いと、Go の D-Bus ライブラリ（godbus）を使うプログラムは接続のたびに `dbus-launch` で新しいバスを起動し、終了後も残します。未ログインの gh は keyring にトークンを探しに行くため、Claude Code が定期的に実行する `gh auth token` のたびに `dbus-daemon` が増え、数日で数百個（1 GB 近く）になっていました。
  - アドレスは `unix:path=/...` の単純な形にします。Claude Code の実行ファイルには、この形（と `unix:abstract=/...`）だけを通す検査があります。
  - `ENV` はステージの最後で設定します。ビルド中の `RUN`（Chrome を使う処理など）の D-Bus の挙動を変えないためです。
  - `xstartup` は共有のバスに接続できなければ、これまでどおり `dbus-launch --exit-with-session` で専用のバスを作ります。共有のバスはデスクトップを起動し直しても残るため、autostart の fcitx5 は `-r`（既存のものを置き換える）で起動します。
  - `dbus-daemon` は同じパスのソケットがあると消して待ち受け直すため、動いているバスに重ねて起動すると前のバスに接続できなくなります。`start-dbus` は接続できれば何もしません。
  - `start-dbus` は、接続の確認から起動までを `flock`（`~/.local/state/ai-dbus/start-dbus.lock`）で排他にしています。排他にしないと、同時に実行された `start-dbus` が両方とも確認を通り抜け、`dbus-daemon` が複数残ってバスが分かれます。ロックのファイル記述子は `dbus-daemon` に引き継ぎません（`9>&-`）。引き継ぐと、常駐している間ずっとロックを持ち続け、次の `start-dbus` がロックを取れなくなるためです。
  - AI エージェントのコマンドもデスクトップと同じバス（fcitx5 など）に接続できますが、同じユーザーで動いており、以前から `/tmp` のデスクトップ用のバスに接続でき、`DISPLAY` も渡しているため、新たに渡る権限はありません。
- `ai` コンテナは `compose.yml` の `init: true` で PID 1 を Docker の init（tini）にしています。PID 1 が `sleep` のままだと、親が先に終了したプロセス（AI ツールが起動した `dbus-launch` など）を回収せず、ゾンビとして残り続けるためです。
- ブラウザは Google Chrome を使います。`dev-base` で入れるため `ai` と `user` の両方にあります（`ai` はデスクトップで AI エージェントが操作するブラウザ、`user` は VS Code の拡張機能（Markdown Preview Enhanced の `chromePath`）がヘッドレスで使うブラウザ）。日本語・絵文字のフォント（`fonts-noto-cjk` / `fonts-noto-color-emoji`）も同じ層で入れます（2026年7月から Linux arm64 版も Google の apt リポジトリで提供されています。それまでは arm64 版が無かったため Debian の Chromium を使っていました）。
- Google Chrome は版を固定しません（Debian のパッケージと同じく、層を作り直したときの stable が入ります）。Google のリポジトリは古い版の `.deb` を残さないため、版と sha256 を固定すると新しい版が出た時点でビルドできなくなります。リポジトリの署名鍵は、Google が署名用のサブ鍵をほぼ毎年追加するため、リポジトリに置かずビルド時に取得し、主鍵のフィンガープリントだけを照合します。導入後は apt のソースと鍵（postinst が書き出す `/usr/share/keyrings/google-chrome.gpg` を含む）を消し、postinst が独自のソースを追加しないよう `/etc/default/google-chrome` に `repo_add_once="false"` を書きます。
- Chrome には Debian の Chromium（`/etc/chromium.d/`）のような起動オプションの設定ファイルが無いため、ラッパー `/usr/local/bin/google-chrome` で付けます。`dev-base` では共通のラッパー（`docker-images/dev-base/usr/local/bin/google-chrome`。サンドボックスの無効化など）を置き、`ai` ステージで、リモートデバッグ用ポート・専用プロファイルも付ける `ai` 用のラッパー（`docker-images/ai/usr/local/bin/google-chrome`）に置き換えます。共通の起動オプションを変えるときは両方を合わせてください。`/usr/bin/google-chrome-stable` は `dpkg-divert` で退避してラッパーを指すようにしているため、`google-chrome` / `x-www-browser` の alternatives やデスクトップファイル（`xdg-open`）から起動しても同じ設定になります。
- `chrome-sandbox` の setuid ビットは外しています。コンテナ内では SUID のサンドボックスも使えず（`--no-sandbox` で起動します）、root への権限昇格の経路になり得る SUID バイナリを置かないためです。
- Playwright CLI・agent-browser（ai）も、同梱のブラウザはダウンロードせず、Google Chrome を `PLAYWRIGHT_MCP_EXECUTABLE_PATH` / `AGENT_BROWSER_EXECUTABLE_PATH`（ともに `/opt/google/chrome/chrome`）で使います。ラッパーはリモートデバッグ用ポートやプロファイルを指定し、デスクトップの Chrome と衝突するため実体を指定しています。
- 1Password（ai）は、ai の git の署名を 1Password の SSH エージェントで行うためのデスクトップアプリです（使い方は README の「1Password で署名する」）。
  - **tar.gz を使う理由:** 1Password の apt リポジトリは、arm64 には CLI（`1password-cli`）しかなく、デスクトップアプリがありません。両アーキテクチャで同じ手順にするため、公式の tar.gz（`downloads.1password.com/linux/tar/stable/<x86_64|aarch64>/1password-latest.tar.gz`）を使います。
  - **検証:** tar.gz の署名（`.sig`）を `sqv`（Debian の apt が使う署名検証ツール。ベースイメージに入っている）で検証し、`sqv` が出力する署名した鍵のフィンガープリントを `ONEPASSWORD_SIGNING_KEY_FPR`（1Password の公開している `3FEF9748469ADBE15DA7CA80AC2D62742012EA22`）と照合します。鍵は配布元から取得するため、取得した鍵ではなく、実際に署名した鍵で照合します。1Password が署名の鍵を変えたらビルドが失敗するため、公式の案内（[Install 1Password on Linux](https://support.1password.com/install-linux/)）で新しいフィンガープリントを確認して更新してください。
  - **版:** Google Chrome と同じく固定しません（`latest` の tar.gz を使い、層を作り直したときの版が入ります）。Renovate の対象外です。
  - **after-install.sh は実行しない:** 付属の `after-install.sh` は、`chrome-sandbox` に SUID、`1Password-BrowserSupport` / `1password-mcp` に SGID を付け、apt のリポジトリを追加します。Chrome の `chrome-sandbox` と同じく SUID / SGID のバイナリを置かないため実行せず、展開後に SUID / SGID の付いたファイルが無いことを確かめます。サンドボックスは使えないため、ラッパー `/usr/local/bin/1password` が `--no-sandbox`（ほかは Chrome のラッパーと同じ `--disable-dev-shm-usage --disable-gpu`）を付けます。ブラウザ連携（BrowserSupport）と MCP サーバーは使いません。
  - **依存:** 1Password の `.deb` の `Depends` と同じパッケージを、trixie での名前（`libasound2t64` など）で入れます。多くは Chrome のために入っています。`.deb` の `Depends` が変わったら合わせてください（`downloads.1password.com/linux/debian/amd64/dists/stable/main/binary-amd64/Packages` で確認できます）。
  - **起動:** git の署名に 1Password を使う設定（`setup-git-signing` が `gpg.ssh.program` に `git-sign-1password` を設定する）のときだけ、デスクトップ（`~/.config/openbox/autostart`）が起動します。サインインの状態・設定・SSH エージェントの設定（`ssh/agent.toml`）は `~/.config/1Password`（volume `ai-1password`）に残ります。
- d-png-cli（ai）も同じ理由で `D_PNG_CHROME_PATH=/opt/google/chrome/chrome` を指定します（指定しないと PATH のラッパーを先に見つけます）。実体を直接起動するとラッパーの起動オプションが付かないため、`D_PNG_CHROME_ARGS` で `--no-sandbox --disable-dev-shm-usage --disable-gpu` を渡します（d-png-cli は sandbox を自動で無効にしないため、`--no-sandbox` が無いと、setuid ビットを外した `chrome-sandbox` の検査で起動直後に落ちます）。ヘッドレス・専用プロファイル・ループバック限定のデバッグポートは d-png-cli が自分で付けます。

### Worktrunk と git worktree のタスク

Worktrunk は dev-base の mise 設定で `aqua:max-sixty/worktrunk` のバージョンを固定し、`mise.lock` に amd64 / arm64 の成果物とチェックサムを記録します。worktree の配置先（`.worktrees/{{ branch | sanitize }}`）は `/etc/xdg/worktrunk/config.toml` で設定します。

dev-base の mise 設定には `wt:add`・`wt:switch`・`wt:list`・`wt:rm` を定義しています。`dir = "{{cwd}}"` と `raw_args = true` で、呼び出したディレクトリと引数（`--help` を含む）を Worktrunk に渡します。タスクは親シェルを移動できないため switch には `--no-cd`、削除の完了を待つため remove には `--foreground` を付けます。hooks の承認を自動で行う指定は付けません。

`wt:add` は分岐元を省略すると現在の `HEAD` から作成します。Worktrunk は `--base` の重複を拒否するため、タスク内の Bash スクリプトで `-b` / `--base` の指定を確認し、指定がない場合だけ `--base HEAD` を補います。`--` 以降は `--execute` 先の引数として扱います。

`scripts/test-worktrunk-mise.py` は、既存の Worktrunk を隔離した mise 環境に登録し、実際の shim とタスクで一時的な Git リポジトリを操作します。現在の HEAD からの作成（別 worktree 内を含む）、明示した分岐元の優先、サブディレクトリからの作成、引数の転送、未コミットの変更がある worktree の削除保護、ブランチを残す削除と再作成を検証します。`mise`・`wt`・`git`・`python3` が必要です。Build images ワークフローでも、ビルドした user イメージで実行します。

```sh
python3 scripts/test-worktrunk-mise.py
```

### クラウドの CLI のログインのタスク

dev-base の mise 設定には `login:gh`・`login:aws-sso`・`login:aws`・`login:gcloud`・`login:gcloud-only`・`login:gcloud-adc`・`login:az` を定義しています（使い方は README の「クラウドの CLI へのログイン」）。コンテナでは、CLI がブラウザを起動できなかったり、ブラウザから localhost のコールバックへ戻れなかったりしてログインに失敗しやすいため、どれも localhost のコールバックを使わない方式（デバイスコード、または認可コードの貼り付け）に固定しています。`raw_args = true` で追加の引数（`--help` を含む）を各 CLI に渡します。

- gh はデバイスコード方式で、Enter を押すとブラウザを開こうとします。開けないと失敗のメッセージが出て紛らわしいため、タスクの `env` で `GH_BROWSER=true`（何もしないコマンド）にしています。
- gcloud の `--no-browser` は、gcloud の入った別のマシンで続きのコマンドを実行する方式です。手元に gcloud が無くても使えるよう、URL を開いて認可コードを貼り付ける `--no-launch-browser` を使います（`login:gcloud`・`login:gcloud-only`・`login:gcloud-adc` とも）。
- `login:gcloud` には、1 回の認証で ADC も作れるよう `--update-adc` を付けています（gcloud 562.0.0 のソースと実行で確認）。ADC を変えずにログインするタスクとして、`--update-adc` を付けない `login:gcloud-only` も用意しています。
  - 外部 ID 連携（Workforce Identity Federation）のログイン設定を使っていると、`--update-adc` はエラーになります。その場合は `login:gcloud-only` を使います。
  - `--update-adc` は ADC のファイルを丸ごと書き直し、クォータのプロジェクトを書きません（以前に `set-quota-project` で足したものも消えます）。書くための `--add-quota-project-to-adc` は gcloud の隠しオプションです。将来の版で無くなると、タスクがエラーになるため付けていません。
- CLI の版を上げてオプションが変わった場合は、タスクも合わせて直してください（AWS CLI の `aws login --remote` は 2.37.10 で動作を確認済み）。

### AI ツールのスキル（ai）

スキルの内容は書きません。各 CLI・公式リポジトリが配布しているものをそのまま使い、mise が固定したツールの版と一致させます（自作すると CLI の更新で陳腐化するため）。

- **playwright-cli** — npm パッケージ内の `SKILL.md` をイメージ内から取ります。
- **agent-browser** — GitHub リリースの素のバイナリにはスキルが入らないため、リポジトリから取ります。スキルは2層構造で、両方が必要です。
  - `skills/` … 各ツールへ渡す discovery stub（frontmatter に `hidden: true`）
  - `skill-data/` … stub が `agent-browser skills get core` で読ませる本体。`AGENT_BROWSER_SKILLS_DIR` から CLI が配る
- **find-docs（Context7 CLI / ctx7）** — 下記「find-docs の vendoring」を参照。
- **d-png（d-png-cli）** — 下記「d-png の vendoring」を参照。

取得は rulesync の宣言的ソースで行い、`rulesync.lock` がコミット SHA と成果物ごとのハッシュを固定します。ビルドは `rulesync install --frozen` なので、lock とズレていれば失敗します。GitHub API は匿名だと 60回/時で制限されビルドが落ちるため、**git transport** を使います。

`skill-data` 側（`docker-images/ai/opt/agent-browser-skills/`）は取得専用で、`rulesync generate` には通しません。`core` や `slack` という汎用名のスキルが全ツールに並び、stub の案内とも二重になるためです。

`rulesync.jsonc` の `ref` は Renovate の customManager が更新します（mise の agent-browser と同じ周期・同じグループになるよう `renovate.json5` で揃えています）。`ref` を変えたら lock を作り直す必要がありますが、PR 上では `update-rulesync-lock.yml` が自動で行うため、手元での実行は任意です。

```sh
bash scripts/update-rulesync-locks.sh
```

このスクリプトは作業用のコピーで `rulesync install --update` を実行し、生成された lock だけを書き戻します（取得結果 `.rulesync/` は作業ツリーに残しません）。書き戻す前に `--frozen` が通ることも確かめます。

`--update` は必須です。付けないと rulesync は lock にある解決済みコミットを再利用するため、`ref` を変えても lock が追従しません。また `rulesync.lock` は解決した時刻（`resolvedAt`）を持つので、時刻を除いた内容が同じなら旧 lock を残します。これをしないと、lock を push するワークフローが毎回差分を作り、その push がワークフロー自身を再び起動して止まらなくなります（`mise.lock` の並び順を握り潰しているのと同じ理由です）。

`update-rulesync-lock.yml` は `update-mise-lock.yml` と同じ構成です。PR のコードを実行する `generate` ジョブと、書き込み用トークンを扱う `push` ジョブを分離し、`push` 側は受け取った lock の形式（`lockfileVersion`、解決済みコミットが40桁の16進であること、成果物ごとの integrity が sha256 であること）を検証してから決まったパスにだけ書き込みます。rulesync は mise で管理しているため、`generate` ジョブは Dockerfile の mise ステージと同じイメージから mise を取り出して `mise x` を使い、ai の設定に書かれたバージョンの rulesync で lock を作り直します。

#### find-docs の vendoring

`find-docs`（Context7 CLI / ctx7 のドキュメント検索スキル）は、他のスキルと違い `rulesync.jsonc` の `sources` に無く、`docker-images/ai/opt/rulesync/.rulesync/skills/find-docs/SKILL.md` へ直接コミットしています（vendoring）。

**理由:** 本来は agent-browser と同じく git transport で、公式リポジトリ（`upstash/context7`）の `ctx7@<版>` タグから取得するべきです。しかし `ctx7@<版>` は**注釈付きタグ**で、rulesync 24.0.0 の git transport はこれを解決できません（`git ls-remote` の出力の1行目（タグオブジェクトの SHA）を `resolvedRef` にしてしまい、チェックアウト後の `git rev-parse HEAD`（コミットの SHA、`ls-remote` では2行目の `^{}` 側）と一致せず `GitClientError: Checked out commit ..., expected locked commit ...` で失敗します）。agent-browser のタグ（`v0.38.1`）は軽量タグのためこの問題が起きません。

**改変元とライセンス表記:** `docker-images/ai/opt/rulesync/.rulesync/skills/find-docs/SKILL.md` は `upstash/context7` の `ctx7@<版>` タグ（版は `find-docs.version` に記録）の `skills/find-docs/SKILL.md` を、`patch-find-docs.py` で `npx ctx7@latest` を `ctx7` に置き換えた改変版です。上流リポジトリは MIT ライセンス（Copyright (c) 2021 Upstash, Inc.）で、`skills/` 配下に個別のライセンスファイルは無くリポジトリルートの MIT が適用されます。MIT の唯一の条件（著作権表示とライセンス文を複製物に含めること）を満たすため、上流の `LICENSE` をそのまま同じディレクトリ（`.rulesync/skills/find-docs/LICENSE`）に置いています。`rulesync generate` はスキルのディレクトリをまるごと複製するため、`LICENSE` も `SKILL.md` と一緒に、リポジトリ・`/opt/ai-home-defaults`・各ツールの `skills/find-docs/` のすべてに付きます。

**版のずれの検出:** `npm:ctx7` は Renovate が CLI 本体の版を自動で上げますが、vendoring した `SKILL.md` は連動して更新されません。CLI とスキルの版がずれたまま黙って通ることを防ぐため、取得元の版を `docker-images/ai/opt/rulesync/find-docs.version` に記録しています。このファイルは `.rulesync/skills/find-docs/` の**外**に置いています（中に置くと `rulesync generate` が各ツールのスキルのディレクトリへ一緒にコピーしてしまうため）。Dockerfile のビルドステップで `find-docs.version` の内容と `ctx7 --version` の出力を比較し、ずれていればビルドを失敗させます。

**自動での取り直し:** Renovate が ctx7 の版を上げた PR では、`update-find-docs-skill.yml` が同じ版のタグからスキルを作り直し、PR ブランチへ push します（`update-mise-lock.yml` と同じく、lock 更新用の App のトークンで署名付きのコミットを作ります。コミットの見出しは `chore(deps): find-docs スキルを ctx7 <版> に揃える`）。上流の `SKILL.md` の変更は、この push の差分として PR 上で確認できます。手元では次のスクリプトで同じことができます。

```sh
bash scripts/update-find-docs-skill.sh
```

このスクリプトは次の処理を行います。

1. ai の mise 設定（`docker-images/ai/opt/mise/config.toml`）の `npm:ctx7` から版を読み、`upstash/context7` のタグ `ctx7@<版>` を partial clone で取得します（必要な2ファイルだけを取り出します。注釈付きタグでも `git clone --branch` は問題なく取得できます）。
2. 上流の `LICENSE`（リポジトリルート）が `.rulesync/skills/find-docs/LICENSE` と同じことを確かめます。**変わっていた場合は何も書き換えずに失敗します。** 著作権表示の年やライセンスの種類が変わっていないかを人が確認し、`LICENSE` を置き換えたうえで、この節の記載も合わせて直してください。
3. 取得した `SKILL.md` に `patch-find-docs.py` を適用します。上流のスキルはすべてのコマンドを `npx ctx7@latest ...` で実行させる前提で書かれているため、これをそのまま配ると mise で固定した版ではなく実行時に npm から最新版を取得してしまいます。このスクリプトが、インストール手順の段落を「`ctx7` はイメージに入っている」という1文へ置き換え、残りの `npx ctx7@latest` を `ctx7` へ置換します。
4. 結果を `.rulesync/skills/find-docs/SKILL.md` に、版を `find-docs.version` に書き込みます。内容は毎回タグから作り直すため、版が変わっていなければ差分は出ません（`patch-find-docs.py` を変えた場合も、このスクリプトで作り直します）。

ワークフローの `push` ジョブは PR のコードを実行せず、受け取った `SKILL.md` と `find-docs.version` を検証してから決まったパスにだけ書き込みます（`find-docs.version` が mise 設定の ctx7 の版と一致すること、`SKILL.md` が UTF-8 で `name: find-docs` の frontmatter を持ち、`npx ctx7` / `ctx7@latest` / `npm install -g` が残っていないこと）。

**置換が失敗したとき:** `patch-find-docs.py` は、想定した文字列（`Run commands with `npx ctx7@latest` ...` の段落など）が見つからない場合に失敗します。これは上流のスキルの文言が変わったことを意味するため、黙って `npx ctx7@latest` が残ることはありません。このとき `update-find-docs-skill.yml` が失敗し、スキルが古いままなのでビルドも落ちます。取得した新しい `SKILL.md` の文言を見て `patch-find-docs.py` の正規表現を直し、PR に push してください（`patch-find-docs.py` の変更でワークフローが再実行され、スキルが作り直されます）。

**rulesync が直った場合:** rulesync の git transport が注釈付きタグを解決できるようになったら、vendoring をやめて agent-browser と同じ形（`rulesync.jsonc` の `sources` に git transport のエントリを追加）へ移行してください。移行後は次の変更が必要です。

- `.rulesync/skills/find-docs/` の手動配置、`find-docs.version` と版の照合チェック、`scripts/update-find-docs-skill.sh` と `update-find-docs-skill.yml` は削除します（lock がコミット SHA を固定し、ref は Renovate の customManager が更新するため不要になります）。`rulesync` の `sources` は `path: "skills"` で `skills/find-docs/` 配下だけを取得し、そこには `SKILL.md` しかありません（`LICENSE` はリポジトリルートにしかなく、`ctx7@0.6.0` で確認済み）。そのため移行後も `LICENSE` は取得対象に含まれず、取得後にリポジトリルートの `LICENSE` を付け足す処理を残す必要があります。
- `npx ctx7@latest` の置換自体は引き続き必要です。ビルドで取得したあとに `patch-find-docs.py` を呼ぶ処理を Dockerfile に追加してください（取得元が変わるだけで、置換そのものは今と同じ理由で必要です）。

#### d-png の vendoring

`d-png`（d-png-cli で `.drawio.png` を扱うスキル）も、`find-docs` と同じ理由で `rulesync.jsonc` の `sources` に無く、`docker-images/ai/opt/rulesync/.rulesync/skills/d-png/` へ直接コミットしています。取得元の `szk302/d-png-cli` のリリースタグ（`v0.2.0` など）が注釈付きタグのため、rulesync 24.0.0 の git transport では `GitClientError: Checked out commit ..., expected locked commit ...` で失敗します（前身の `szk302/drawio-png-cli` の `v0.1.0` で確認済み。`v0.2.0` も注釈付きタグです）。

**改変元とライセンス表記:** `SKILL.md` は `szk302/d-png-cli` の `v0.2.0` タグの `skills/d-png/SKILL.md` を無改変で置いています。上流は MIT ライセンス（Copyright (c) 2026 Szk302）で、`skills/` 配下に個別のライセンスファイルが無いため、リポジトリルートの `LICENSE` を同じディレクトリに置いています（`find-docs` と同じ扱い）。

**版の照合をしない理由:** このスキルは案内だけで、手順の本文はインストールされている d-png-cli が `d-png-cli skill` で出力します（上流が「版によって変わらない」作りにしています）。そのため `find-docs.version` のような版の照合は置かず、Renovate が `github:szk302/d-png-cli` の版を上げても通常はスキルを取り直す必要はありません。代わりに Dockerfile のビルドステップで `d-png-cli skill` が動くことを確かめます。

**取り直すとき:** 上流の `skills/d-png/SKILL.md` が変わった場合は、そのリリースタグから `skills/d-png/SKILL.md` と `LICENSE`（リポジトリルート）を取得し、同じディレクトリに上書きしてください（例: `git clone --depth 1 --branch v<版> https://github.com/szk302/d-png-cli.git`）。スキルの名前（ディレクトリ名）が変わった場合は、Dockerfile の `test -f .../skills/<名前>/SKILL.md` も合わせて直します。上流のタグが軽量タグになるか、rulesync が注釈付きタグに対応したら、agent-browser と同じ git transport の `sources` へ移行してください（`LICENSE` を付け足す処理が必要な点は `find-docs` と同じです）。

### d-png-cli のライブラリ（ai）

d-png-cli（v0.2.0 以降）はライブラリ（`<mxlibrary>` 形式の draw.io のカスタムライブラリ）を同梱せず、プロジェクトの `.d-png/` か、ユーザー領域（`~/.config/d-png-cli/`。v0.2.1 以降のグローバルのライブラリ）に登録・取り込みしたものだけを参照します。そこで、イメージのビルド時にライブラリの取得元（`file:` のディレクトリ）を `/opt/d-png-libraries` に作り、ユーザーの `config.toml`（`docker-images/ai/home-config/.config/d-png-cli/config.toml`。`~/.config` は volume ではないため、イメージを作り直せば反映されます）でスコープに割り当て、取得元の全ライブラリを `d-png-cli library install --global` でグローバルに取り込んでいます。AI エージェントは、プロジェクトで `init` や取り込みをしなくても図形を参照できます。VS Code 拡張のライブラリ欄に出す場合や、参照を含む XML をリポジトリで共有する場合は、利用者がプロジェクトにも `d-png-cli library install @drawio/<パレット>` などで取り込みます。ライブラリ自体はリポジトリに置きません。

| スコープ | 中身 | 版 |
| --- | --- | --- |
| `@drawio/<パレット>` | draw.io のサイドバーの図形（VS Code の draw.io 拡張の図形パレットと同じもの）。パレットごとに1つのライブラリ（488個・13,507図形） | draw.io の版（26.0.2） |
| `@simple-icons/simple-icons` | [mondeja/simple-icons-drawio](https://github.com/mondeja/simple-icons-drawio) のリリースの `simple-icons.xml`（全アイコン版） | mise の版 |

- **draw.io の図形の生成:** `/opt/drawio-webapp`（[draw.io の Web 資材](#drawio-の-web-資材ai)。拡張 1.9.0 と同じ draw.io 26.0.2）の `js/app.min.js` にあるサイドバーのコード（`Sidebar.initPalettes`）を、`build-drawio-libraries.py` がヘッドレスの Chrome（`--dump-dom`）で動かし、各パレットのエントリーを取り出して `d-png-cli library pack` で取得元に置きます（約30秒、約17MB）。方法は d-png-cli の開発版にあった組み込みライブラリの生成スクリプト（`scripts/shape_catalog.py`。v0.2.0 で削除）と同じで、UI に関わる処理だけを差し替えています（`drawio-sidebar.html`）。ページは Web 資材だけを読み、外部への名前解決は止めています。
  - ライブラリ名はパレットの ID から作ります（`aws4Compute` → `aws4-compute`）。表示名が draw.io の文言のキー（`general` など）のままになるパレットは、`resources/dia.txt` の英語の値で補っています。エントリー ID は d-png-cli がタイトルから作ります（同じタイトルは `-2`、`-3`…）。
  - 開発版と違い、図に埋め込まれた画像（`data:image`）のエントリー（Google Cloud・SAP のアイコンなど836個）も含めます。拡張のパレットにあるものと同じにするためです。
  - Web 資材に無い画像（`img/...`）や、上流に定義の無いステンシル（`mxgraph.aws4.piop`）を使うエントリーは除きます（26.0.2 では Azure の4個と AWS の1個）。拡張でも描けず、d-png-cli では描画が失敗するためです。
  - サイドバーの作りが変わってパレットが空になったことに気づけるよう、主要なパレット（`general`・`aws4-compute`・`azure2-compute`・`gcp2-compute`・`kubernetes` など）ができなければ失敗します。
- **Simple Icons の取得:** ツールではなくデータですが、lock によるチェックサムの固定と Renovate の追従（github-releases。ai の mise ツールと同じグループ・周期）を他のツールと同じ仕組みで行うため、ai の mise 設定に `github:mondeja/simple-icons-drawio` として書いています。プラットフォームに依存しないため、`asset_pattern` は1つです。版は `mise where` の配置先（`.../<版>`）から取ります。
- **shim:** mise の github backend は単体ファイルを実行ファイルとして扱うため、`simple-icons.xml` という shim が PATH に1つできます（`bin_path` を指定しても避けられないことを確認済み）。実行しても何も起きず無害なため、そのままにしています。避けるには取得専用の mise 設定を別に置く必要があり、`update-mise-locks.sh`・`update-mise-lock.yml`・`build-images.yml` の対象を広げる改修が要るためです。
- **配置と検証:** 取得元はほかの `/opt` 配下と同じく root 所有・読み取り専用です（`library install` は読むだけです）。グローバルのライブラリ（`~/.config/d-png-cli/libraries/`）は、home-config の配置の後に、ユーザーの `config.toml` のスコープを通して取得元の全ライブラリ（`@*/*`）を取り込んで作ります（約25秒・約18MB）。d-png-cli がユーザーの `config.toml` に `[dependencies]` を書き足し、`~/.config/d-png-cli/lock.json` を作ります（コメントは保たれます）。取得元のキャッシュは一時ディレクトリに置いて消します。続けて、プロジェクトの無い一時ディレクトリで、参照（`dpng-ref`）で置いた図を描いて、グローバルのライブラリでの参照と描画が通ることを確かめます（[draw.io の Web 資材](#drawio-の-web-資材ai)の検証を兼ねます）。
- **グローバルにした理由:** v0.2.1 の `d-png-cli skill` は、登録済みのライブラリを探し、無ければユーザーに登録を依頼するようエージェントに指示します。グローバルに取り込んでおけば、`.d-png/` の無いリポジトリでもエージェントが止まらずに図形を使えます。全部を取り込むのは、どのパレットを入れるかを選ぶ手間と比べて、時間・容量（約25秒・約18MB）と `library search` の速さ（約0.8秒）に問題が無いためです。
- **版を上げたとき:** 取得元にはビルドした時点の版だけが置かれます。グローバルのライブラリはイメージを作り直すと取得元と同じ版になります。プロジェクトに取り込み済みのファイルはそのまま使えますが、`lock.json` の版が取得元から消えるため、取り込み直すときは利用者が `d-png-cli library update` で新しい版にします。
- **ライセンス:** draw.io の図形は draw.io（Apache-2.0）由来のため、`/opt/drawio-webapp/LICENSE` を `/opt/d-png-libraries/LICENSE-drawio` として置いています。Simple Icons の取得元のリポジトリは BSD 3-Clause（Copyright (c) 2022, Álvaro Mondéjar Rubio）で、リリースにはライセンス表記のファイルが無いため、リポジトリの `LICENSE.md` を `docker-images/ai/opt/d-png-libraries/LICENSE-simple-icons-drawio.md` に置き、`/opt/d-png-libraries/` へ配置しています（d-png-cli は取得元の `@<スコープ>/` の下だけを読むため、直下のファイルは影響しません）。アイコン自体は Simple Icons（CC0 1.0）由来です。各社のアイコン・ブランドのロゴの利用には、各社の商標・利用条件が別にかかります。
- **ライブラリを追加するとき:** Dockerfile の生成ステップで `d-png-cli library pack <ファイル> --name @<スコープ>/<名前> --version <版> --to /opt/d-png-libraries` を実行し、スコープを `home-config/.config/d-png-cli/config.toml` の `[scopes]` に足します。取得方法は Simple Icons と同じく mise と lock で固定し、ライセンス表記も `/opt/d-png-libraries/` に置いてください。

### draw.io の Web 資材（ai）

d-png-cli の同梱資材は基本図形だけで、AWS・Google Cloud・Azure などの draw.io 標準の図形は描けません（`ASSET_MISSING` や `resource failed (404)` で失敗します）。draw.io 本体の Web 資材（`jgraph/drawio` の `src/main/webapp`）のうち必要なパスだけを `/opt/drawio-webapp` に置き、`D_PNG_DRAWIO_WEB_PATH` で渡しています。[d-png-cli のライブラリ](#d-png-cli-のライブラリai)の `@drawio/*` も、この資材から作ります。

- **版:** `DRAWIO_WEBAPP_COMMIT`（Dockerfile）は、d-png-cli の `vscode` レンダラー（既定）が互換性を確認した上流コミット `96a916a337d13fc8bf622c8a67d422bd284eabe5`（draw.io 26.0.2。VS Code の draw.io 拡張 1.9.0 と同じ）です。d-png-cli の README の「互換性を確認した上流コミット」に合わせて手で更新します（Renovate の対象外）。
- **取得方法:** 取得するパスを `docker-images/ai/opt/drawio-webapp/sparse-checkout`（git の sparse-checkout のパターン。non-cone）に書き、ビルドで git の sparse checkout と partial clone（`--depth 1 --filter=blob:none`）を使って、固定したコミットの該当ファイルだけを取り出します（約5秒）。中身はコミット SHA で固定され、git がオブジェクトのハッシュを検証します。取得後に `HEAD` が `DRAWIO_WEBAPP_COMMIT` と一致することも確かめます。ファイルごとに sha256 を記録する方式は、`img/lib` が1,800ファイルを超えるため採りませんでした。
- **取得するパスを絞った理由と方法:** webapp 全体は約111MB ありますが、描画で読まれるのは一部です（取得するのは約31MB・1,876ファイル）。全体を置いた状態で図を描き、読まれたファイル（アクセス時刻で確認）を調べて選んでいます。試した図は、AWS（グループ・resourceIcon・productIcon・単体の図形・接続線）、数式（MathJax の拡張を使う `\color`・`\cancel`・`\ce` など20種類を1式ずつ）、Google Cloud（`mxgraph.gcp2.*`）、Azure（`img/lib/azure2`・`img/lib/mscae` の画像と `mxgraph.azure.*`）です。この構成で描いた PNG は、全体を置いた場合とバイト単位で一致することを確認済みです。
  - `export3.html`・`js/app.min.js` など: 描画の本体です。
  - `js/shapes-14-6-5.min.js`・`js/stencils.min.js`: AWS・Google Cloud・旧 Azure などの図形の定義です。d-png-cli の `vscode` レンダラーは、これらがあれば描画前に読み込みます。Google Cloud のアイコンはこの定義か、図に埋め込まれた `data:` の画像で描かれるため、追加の資材は要りません。
  - `math/es5/` の一部: 数式を使わない図でも毎回読まれ、無いと `resource failed (404): .../math/es5/startup.js` で失敗します。数式の入力側（`math/es5/input/`。約1.6MB）はディレクトリごと入れています。MathJax は `\color`・`\bbox`・`\cancel`・`\ce` などを使う数式で `input/tex/extensions/` 配下を必要なときだけ読み込み（遅延ロード）、無いと図全体の描画が `resource failed (404): .../math/es5/input/tex/extensions/color.js` などで失敗するためです。単純な数式では読まれないため、読まれたファイルを調べる際は拡張を使う数式を1式ずつ別の図で試してください（1枚の図にまとめると、MathJax が途中の数式で止まり、後続の拡張が読まれないことがあります）。出力は SVG だけを使うため、`output/` は `svg.js` と `svg/fonts/tex.js` だけです。
  - `img/lib/`（約11MB）: 画像で描く図形（Azure の `azure2`・`mscae`、IBM、SAP、Atlassian など）の画像です。アイコンごとに個別の SVG を読むため、ディレクトリごと入れています。draw.io のサイドバーの図形が参照する画像は、次の1つを除いてすべて `img/lib` 配下です。
  - `img/clipart/Gear_128x128.png`: サイドバーの Misc の Image・Icon・Label と UML の Item 2 が使う画像です（`@drawio/misc/icon` など）。`img/clipart/` のほかのファイルは使われないため、このファイルだけを入れています。
  - `styles/fonts/ArchitectsDaughter-Regular.ttf`: 手書き風のフォント（Architects Daughter）です。サイドバーの Atlassian・iOS UI・Material Design の一部の図形が `fontSource` に Google Fonts の URL を指定していますが、draw.io はこのフォントだけをローカルのファイルに読み替えるため、無いと `resource failed (404)` で描画が失敗します。
  - 含めていないもの: `shapes/`、`templates/`、`resources/`、`images/`（エディターの UI 用）など。図形の描画で `resource failed (404)` が出た場合は、そのパスを `sparse-checkout` に足してください。
- **VS Code 拡張との関係:** VS Code の draw.io 拡張（`hediet.vscode-drawio`。`devcontainer-features/vscode-common/` で 1.9.0 に固定）で編集した図を、`ai` 側の d-png-cli で読み書きする使い方を想定しています。拡張 1.9.0 が同梱する draw.io は `DRAWIO_WEBAPP_COMMIT` と同じ 26.0.2 です。拡張の図形パレットにある図形のスタイル3,882種類を draw.io 本体（`js/app.min.js`）から抜き出して描画し、断片的なスタイル36種類（全資材でも描けないもの）を除く3,846種類で、この構成の PNG が全資材の場合とバイト単位で一致することを確認済みです。拡張の版を変えるときは、拡張が同梱する draw.io の版と d-png-cli の互換コミットを確認し、`DRAWIO_WEBAPP_COMMIT` と `sparse-checkout` も見直してください（拡張の版は Renovate の対象外のため、手で揃えます）。
- **外部の資材:** Web フォント（`fontSource` に指定した Google Fonts など）や URL で参照する画像は資材に含まれず、d-png-cli は外部への通信を既定で止めているため、描画に失敗します（`--allow-network` が必要というエラーになり、付ければ描画できます）。拡張で挿入した画像やライブラリの画像（Simple Icons、Google Cloud のアイコンなど）は `data:` URL で埋め込まれるため影響しません。
- **raw / desktop-compat レンダラー:** この資材は `vscode` レンダラー用です。`--renderer raw` / `desktop-compat` は別の版（draw.io 31.4.5）の資材を前提にしており、AWS などの図形は描けません（基本図形だけの図は描けます）。
- **検証:** ライブラリの取得元を作った後に、AWS の図形（Lambda）、Azure のアイコン（`img/lib` の画像）、Google Cloud のアイコン（`data:` の画像）、Misc のアイコン（`img/clipart` の画像）、Simple Icons のアイコン、MathJax の拡張を遅延ロードする数式（`\color`）を含む図を、ライブラリの参照で置いて Chrome で描き、資材が足りていることを確かめます。
- **ライセンス:** draw.io は Apache-2.0 です。リポジトリルートの `LICENSE` も同じコミットから取得し、`/opt/drawio-webapp/LICENSE` に置いています。`math/` は MathJax（Apache-2.0）ですが、このコミットの `math/` にはライセンスファイルがありません（`math/package.json` に記載があります）。`img/lib` の各社のアイコンの利用には、各社の商標・利用条件が別にかかります。

**更新するとき（d-png-cli の互換コミットが変わったとき）:**

1. Dockerfile の `DRAWIO_WEBAPP_COMMIT` を新しいコミットに書き換えます。VS Code の draw.io 拡張の版も、同梱する draw.io がそのコミットと揃うよう合わせて見直します（`devcontainer-features/vscode-common/devcontainer-feature.json`）。
2. ファイルの構成が変わっていないか確認し、変わっていれば上と同じ方法（全体を置いて描画し、読まれたファイルを調べる）で `sparse-checkout` を見直します。
3. `docker compose build ai` で、取得、ライブラリ（`@drawio/*`）の生成、図形の描画の確認が通ることを確かめます。サイドバーの図形のタイトルが変わると、エントリー ID（参照）も変わります。ビルドの確認で使う参照（`@drawio/aws4-compute/lambda` など）が見つからなければ、`d-png-cli library search` で探して直してください。

## ビルドキャッシュ

利用者のビルドを速くするため、`main` のイメージ定義からビルドした各層のキャッシュを GHCR に公開しています。イメージ自体は配布しません。

| 項目 | 内容 |
| --- | --- |
| 公開先 | `ghcr.io/diiva-szk/devcontainer-env-core/build-cache:{user,ai}-{amd64,arm64}` |
| 書き出し | `publish-build-cache.yml`（`main` への push 時）。amd64 は `ubuntu-24.04`、arm64 は `ubuntu-24.04-arm` のランナーでネイティブにビルドし、`mode=max` で中間ステージの層も書き出す |
| 読み込み | `compose.yml` の `cache_from`（利用者のビルドと `build-images.yml`） |

- 利用者のビルドは、`main` と内容が同じ層をダウンロードし、異なる層以降だけをローカルでビルドします。テンプレートのコミットが古くても壊れず、自然にローカルビルドへフォールバックします。
- 既定の `docker` ドライバーは containerd image store が有効な場合にのみレジストリキャッシュを使います。CI では `docker-container` ドライバーの builder（`moby/buildkit`、バージョン + digest 固定）を使います。
- キャッシュから取得した層では、mise のチェックサム検証などのビルド処理は再実行されません。「`main` から CI が書き出したキャッシュを信頼する」前提のため、書き出しは `main` からのみ行います。

### Dockerfile を変更するときのルール

キャッシュが利用者に効くかどうかは、Dockerfile の書き方で決まります。

- **利用者ごとに値が変わるビルド引数は、ステージの最後で宣言・使用する。** `ARG` は宣言以降のすべての `RUN` のキャッシュキーに含まれるため、途中で宣言すると、値を変えた利用者はそれ以降の層をキャッシュから取得できません（`USER_PASS` を user ステージの最後に置いているのはこのため）。
- **ホストごとに変わる値は、できるだけビルドせず起動時に渡す。** ユーザーの UID / GID は Dev Containers の `updateRemoteUserUID` で起動時に合わせています。
- `base` ステージの `UID` / `GID` / `USER_NAME` / `TZ` は全層に影響します。既定値を変えると、利用者のキャッシュがすべて外れます。
- `compose.yml` と `publish-build-cache.yml` は同じ compose ファイル（同じビルド引数の既定値）でビルドし、キャッシュキーを一致させています。ビルド引数を追加・変更したときは両方で一致していることを確認してください。

## CI/CD パイプライン

`.github/workflows/` の8ワークフローは、以下のように連鎖して動作します。

```mermaid
flowchart TD
    cron["⏰ schedule (毎日 04:07 JST)"] --> renovate

    subgraph renovate_wf["renovate.yml"]
        renovate["Renovate 実行<br/>(GitHub App token で PR 作成)"]
        bump["postUpgradeTasks:<br/>scripts/bump-feature-version.sh"]
        renovate --> bump
    end

    renovate -->|依存更新 PR を作成| PR{"PR の変更パス"}

    PR -->|"docker-images/**"| build["build-images.yml<br/>lock の検査 + Node LTS の検査 + user / ai をビルド検証"]
    PR -->|"docker-images/**/mise/config.toml"| lock["update-mise-lock.yml<br/>generate: mise.lock とサイドカーを作り直す<br/>push: 検証して PR ブランチへ push（別 runner）"]
    PR -->|"docker-images/**/rulesync.jsonc"| rlock["update-rulesync-lock.yml<br/>generate: rulesync.lock を作り直す<br/>push: 検証して PR ブランチへ push（別 runner）"]
    PR -->|"docker-images/ai/opt/mise/config.toml"| fdocs["update-find-docs-skill.yml<br/>generate: find-docs スキルを ctx7 と同じ版のタグから作り直す<br/>push: 検証して PR ブランチへ push（別 runner）"]
    PR -->|".github/workflows/**"| vlock["verify-actions-lock.yml<br/>actions.lock の検証（gh actions-lock --verify）"]
    PR -->|"devcontainer-features/**"| validate["release-features.yml : validate<br/>features package のパース検証<br/>拡張機能の版が Marketplace に存在するかの検査"]

    lock -->|"App token の push が再トリガー"| build
    rlock -->|"App token の push が再トリガー"| build
    fdocs -->|"App token の push が再トリガー"| build

    merge(["main へマージ"]) --> publish["release-features.yml : publish<br/>GHCR へ Feature を publish（main のみ・Environment release）"]
    merge --> cache["publish-build-cache.yml<br/>amd64 / arm64 のビルドキャッシュを GHCR へ push（main のみ）"]
    validate -. "needs" .-> publish
```

- **Renovate が起点:** `GITHUB_TOKEN` 発の push は他ワークフローを起動しないため、GitHub App のトークンで PR を作ります。これにより生成された PR が下流の CI を起動できます。
- **実行間隔:** `renovate.yml` は毎日 04:07 JST に実行します。新しい更新 PR を作るのは、AI ツールは毎日、それ以外は火曜のみです（[更新のタイミング](#更新のタイミング)）。
- **lock → build の連鎖:** mise は `locked = true` のため、`config.toml` だけ更新すると `mise.lock` と不一致になりビルドが失敗します。Renovate には lock を更新させず（`skipArtifactsUpdate`）、`update-mise-lock` が PR ブランチへ lock を push します。コミットは lock 更新用の GitHub App（`diiva-szk-lock-updater`）のトークンで GraphQL の `createCommitOnBranch` から作るため、GitHub による署名が付き（Verified）、そのコミットが改めて `build-images` を起こします。コミットの作者はその App の bot になり、`gitIgnoredAuthors` により Renovate から「人の編集」とみなされません。
- **rulesync の lock → build の連鎖:** ビルドは `rulesync install --frozen` のため、`rulesync.jsonc` の `ref` だけ更新すると `rulesync.lock` と不一致になり失敗します。Renovate は `ref` だけを更新し、`update-rulesync-lock` が mise と同じ仕組みで lock を PR ブランチへ push します。
- **find-docs スキル → build の連鎖:** ビルドは vendoring した find-docs スキルの版（`find-docs.version`）と `ctx7 --version` を照合するため、Renovate が ctx7 の版だけを上げると失敗します。`update-find-docs-skill` が同じ版のタグからスキルを作り直し、mise と同じ仕組みで PR ブランチへ push します（[find-docs の vendoring](#find-docs-の-vendoring)）。
- **actions.lock:** Renovate は Action の版を上げる PR で `actions.lock` も作り直してコミットするため、mise のような push 用のワークフローはありません。`verify-actions-lock` は検証だけを行います（[サードパーティ Action と実行時の依存](#サードパーティ-action-と実行時の依存)）。
- **validate → publish:** `publish` は `needs: validate` かつ `if: github.event_name != 'pull_request' && github.ref == 'refs/heads/main'` です。PR ではパース検証のみ行い、`main` からのみ GHCR へ publish します（手動実行で別ブランチを選んでも publish しません）。
- **version bump との連動:** Feature の `version` を上げないと `publish` は何も配信しません。Renovate の `postUpgradeTasks` が `scripts/bump-feature-version.sh` で patch を上げます。手作業で Feature を変更した場合は `version` を上げてください。

### 使用するシークレット

| シークレット | 内容 | 利用ワークフロー |
| --- | --- | --- |
| `RENOVATE_APP_CLIENT_ID` | Renovate 用 GitHub App（`diiva-szk-version-bumper`）の Client ID | renovate |
| `RENOVATE_APP_PRIVATE_KEY` | Renovate 用 GitHub App の秘密鍵 | renovate |
| `LOCK_UPDATER_APP_CLIENT_ID` | lock 更新用 GitHub App（`diiva-szk-lock-updater`。権限は Contents:write のみ）の Client ID | update-mise-lock / update-rulesync-lock / update-find-docs-skill |
| `LOCK_UPDATER_APP_PRIVATE_KEY` | lock 更新用 GitHub App の秘密鍵 | update-mise-lock / update-rulesync-lock / update-find-docs-skill |

## Renovate

### 更新のタイミング

| 対象 | 新しい PR を作る曜日（`schedule`） | 待機期間（`minimumReleaseAge`） |
| --- | --- | --- |
| AI ツール（`docker-images/ai/opt/mise/config.toml`、`docker-images/ai/opt/*/rulesync.jsonc`） | 毎日 | 1日（Kiro CLI はなし） |
| VS Code 拡張機能（`devcontainer-features/`） | 火曜 | 14日 |
| その他（Docker イメージ・mise の他のツール・Node.js・npm・PyPI など） | 火曜 | 7日 |
| 脆弱性修正（`vulnerabilityAlerts`） | 毎日（Renovate の既定で `schedule` の制限を受けない） | なし |

- `renovate.yml` は毎日実行し、`renovate.json5` の `schedule`（`* 0-11 * * 2` = 火曜 0〜11時 JST）で AI ツール以外の PR 作成を火曜に限定しています。GitHub Actions のスケジュール実行は遅れることがあるため、枠を広めに取っています。
- `schedule` は新しいブランチ・PR の作成を制限するもので、既存 PR のリベースなどは時間外でも行われます。
- `renovate.yml` を手動実行しても、火曜以外は AI ツールと脆弱性修正以外の新しい PR は作られません。
- 1時間あたりの PR 作成数の上限（`prHourlyLimit`）は外しています（`0`）。AI ツール以外の PR は火曜の1回の実行でまとめて作られるため、既定の `2` のままだと週に2件しか PR にならず、残りの更新が Dependency Dashboard の「Awaiting Schedule」に積み残されます。同時に開く PR の上限（`prConcurrentLimit`）は既定の `10` のままです。
- AI ツールのルールは、Kiro CLI の `minimumReleaseAge: null` より前に置いています。packageRules は後のルールが優先されるため、順序を入れ替えると Kiro にも待機期間が適用され、リリース日時の無い Kiro の更新が永久に pending になります。

### 待機期間 (minimumReleaseAge)

公開直後の版は取り込まず、上表の待機期間を経た版だけを PR にします。`internalChecksFilter: strict` のため、待機中は PR を作らず Dependency Dashboard に表示されます。

待機期間はリリース日時を取得できるデータソースでしか機能しません。Renovate 42 以降の既定（`minimumReleaseAgeBehaviour: timestamp-required`）では、リリース日時が取れない版は **永久に pending** になり、既存の PR ブランチも更新されなくなります。新しい依存を追加する際は、データソースがリリース日時を返すことを確認してください。

- **Docker Hub のページング上限:** Docker Hub のタグ一覧 API は匿名だと 1000 件（10ページ）を超えると 403 を返します。`library/debian` のようにタグが多いイメージではリリース日時を取得できなくなるため、`renovate.yml` で `RENOVATE_DOCKER_MAX_PAGES=10` を設定しています（一覧は更新日時の新しい順のため、更新候補となる新しいタグは先頭側に含まれます）。
- **GHCR:** リリース日時を取得できないため、Renovate 本体のコンテナは Docker Hub の `renovate/renovate` を使っています。
- **Kiro CLI:** 配布元のマニフェストにリリース日時が無いため、待機期間を設定していません。
- **Python の推移的依存:** Renovate が `requirements.txt` を再生成する際、推移的依存はその時点の最新版に解決され、待機期間は直接依存（`requirements.in`）にのみ適用されます。

### 追跡方法の補足

| 依存 | 追跡方法 |
| --- | --- |
| mise の aqua / github / core backend のツール | Renovate の mise マネージャ（lock は `skipArtifactsUpdate` で更新させない） |
| Kiro CLI（http backend） | `customManagers` の正規表現 + `customDatasources`（latest マニフェスト） |
| AWS Session Manager plugin（http backend） | `customManagers` の正規表現（`aws/session-manager-plugin` の github-releases。版が `1.2.896.0` のような4桁のため、`# renovate:` コメントの `versioning=loose` で比較する）。lock は `update-mise-lock.yml` が作り直す |
| mise の npm backend のツール（Playwright CLI、ctx7、Wrangler） | Renovate の mise マネージャ（npm データソース）。依存グラフのサイドカー（`.mise/locks/`）は Renovate の対象外にし、`update-mise-lock.yml` が作り直す |
| rulesync の取得元の `ref`（agent-browser のスキル） | `customManagers` の正規表現（`// renovate:` コメント）。lock は `update-rulesync-lock.yml` が作り直す |
| draw.io の Web 資材（d-png-cli 用） | Renovate の対象外。d-png-cli の互換コミットに合わせて手で更新する（[draw.io の Web 資材](#drawio-の-web-資材ai)）。ライブラリ `@drawio/*` もこの版から作る |
| d-png-cli のライブラリ（Simple Icons） | Renovate の mise マネージャ（github-releases）。lock は `update-mise-lock.yml` が作り直す |
| d-png スキル（d-png-cli、vendoring） | Renovate の対象外。スキルは版によって変わらない案内のため通常は取り直さない（[d-png の vendoring](#d-png-の-vendoring)） |
| find-docs スキル（ctx7、vendoring） | Renovate の対象外。Renovate が ctx7 の版を上げた PR で、`update-find-docs-skill.yml` が同じ版のタグから作り直す（[find-docs の vendoring](#find-docs-の-vendoring)）。rulesync の git transport が注釈付きタグに対応したら、agent-browser と同じ `customManagers` の正規表現に移行する |
| Renovate 本体のコンテナ / BuildKit | `customManagers` の正規表現（`CLI_IMAGE_TAG` / `BUILDKIT_IMAGE_TAG` のバージョン + digest） |
| ワークフローの Action（`uses:`） | Renovate の github-actions マネージャ（版のタグ）。`actions.lock` は Renovate が `gh actions-lock` で作り直す |
| gh actions-lock（CLI 拡張） | `customManagers` の正規表現（`// renovate:` / `# renovate:` コメント）。`renovate.json5` の `constraints.ghActionsLock`（Renovate が使う版）と `verify-actions-lock.yml` の `LOCK_EXTENSION_VERSION`（CI が使う版）を1つの PR で更新する |
| Python パッケージ / Azure CLI | pip-compile マネージャ（`requirements.txt` のヘッダーのコマンドで再生成）。Azure CLI は Python パッケージとは別の PR（グループ）にする |
| VS Code 拡張機能 | `customManagers` の正規表現（`// renovate:` コメント）。Marketplace は参照できないため GitHub のリリースを代理指標にし、`release-features.yml` が `scripts/check-vscode-extensions.sh` で指定の版が Marketplace に存在することを検査する（未公開の版は `renovate.json5` の `allowedVersions` で除外する） |

## サードパーティ Action と実行時の依存

ワークフローで利用している Action は、GitHub の [workflow dependency lockfile](https://docs.github.com/actions/concepts/security/workflow-dependency-lockfiles)（`.github/workflows/actions.lock`）でコミットを固定しています。`uses:` には版のタグ（`@v7.0.1` など）を書き、lock がそのタグの指すコミットと取得元リポジトリの ID（`owner_id` / `repo_id`）を記録します。Action が内部で使う Action（推移的な依存）も固定されます。実行時は lock に記録したコミットが使われ、lock に無い Action を使うジョブは失敗します。

以前は `uses:` をコミット SHA で固定していました（`helpers:pinGitHubActionDigests`）。lock は SHA の固定と違い、推移的な依存とリポジトリの同一性まで固定できるため移行しました。`gh actions-lock` は SHA の固定をタグに書き換えるため、Renovate の `helpers:pinGitHubActionDigests` は外しています（残すと Renovate が SHA に戻す PR を作ります）。

- **Renovate の更新:** Action の版を上げる PR で、Renovate が `gh actions-lock` を実行して lock を作り直します。拡張機能の版は `renovate.json5` の `constraints.ghActionsLock` で固定し、CI の検証と揃えています。
- **手でワークフローを追加・変更したとき:** `uses:` を変えたら lock を作り直し、ワークフローと一緒にコミットします。lock は手で編集しないでください。新しいワークフローも lock に載せる必要があります（載っていないと `verify-actions-lock` が失敗します）。

  ```bash
  gh extension install github/gh-actions-lock   # 初回のみ（gh auth login 済みであること）
  gh actions-lock                               # .github/workflows/ を検査し、lock とワークフローを更新する
  gh actions-lock --verify                      # 書き換えずに検査だけ行う（CI と同じ）
  ```

- **CI の検証:** `verify-actions-lock.yml` が、`.github/workflows/` を変えた PR で `gh actions-lock --verify` を実行します。lock の漏れ（lock に無い `uses:` やワークフロー）と、固定したコミットが上流のタグ・ブランチから外れていないか（タグの付け替え・履歴の書き換え）を検査します。
- **lock の差分のレビュー:** `commit` の変更は依存の更新としてレビューしてください。`owner_id` / `repo_id` が変わった場合は、リポジトリの移管や乗っ取りを疑って調べてください。
- **lock の対象外:** 他のリポジトリの再利用可能ワークフロー（`jobs.<job_id>.uses`）、コンテナイメージ（`docker://`・`container:`・`services:`）、ローカルの Action（`uses: ./…`）は lock の対象外です。いずれも現在は使っていません。使う場合は、再利用可能ワークフローはコミット SHA、イメージは digest で固定してください。

| Action | 利用ワークフロー |
| --- | --- |
| [`actions/checkout`](https://github.com/actions/checkout) | build-images / publish-build-cache / release-features / update-mise-lock / update-rulesync-lock / update-find-docs-skill / verify-actions-lock |
| [`actions/upload-artifact`](https://github.com/actions/upload-artifact) | update-mise-lock / update-rulesync-lock / update-find-docs-skill |
| [`actions/download-artifact`](https://github.com/actions/download-artifact) | update-mise-lock / update-rulesync-lock / update-find-docs-skill |
| [`devcontainers/action`](https://github.com/devcontainers/action) | release-features |
| [`actions/create-github-app-token`](https://github.com/actions/create-github-app-token) | renovate / update-mise-lock / update-rulesync-lock / update-find-docs-skill |
| [`renovatebot/github-action`](https://github.com/renovatebot/github-action) | renovate |

Action のコミットを固定しても、Action が実行時に取得するものまでは固定されません。以下は個別に固定しています。

| 対象 | 固定方法 | 利用ワークフロー |
| --- | --- | --- |
| Renovate 本体のコンテナ | `renovate.yml` の `CLI_IMAGE_TAG` でバージョン + digest を指定 | renovate |
| BuildKit（docker-container ドライバー） | `BUILDKIT_IMAGE_TAG` でバージョン + digest を指定 | build-images / publish-build-cache |
| Dev Containers CLI | `.github/tools/devcontainer-cli/package-lock.json` の integrity で固定し `npm ci` で事前導入 | release-features |
| gh actions-lock（CLI 拡張） | `LOCK_EXTENSION_VERSION` のタグを `gh extension install --pin` で指定（リリースは immutable のため、公開後にタグや成果物は差し替えられない） | verify-actions-lock |
| mise | Dockerfile と同じ `jdxcode/mise` イメージ（タグ + digest 固定）から mise のバイナリを取り出し、runner の上で `mise lock`（update-mise-lock）や `mise x` による rulesync（update-rulesync-lock）を実行 | update-mise-lock / update-rulesync-lock |

## セキュリティ上の設計

- **user / ai の権限分離:** ai コンテナには sudo・Docker ソケット・クラウドの認証情報を渡しません。そのうえで AI エージェントは確認プロンプトなしで動作する設定にしています（`docker-images/ai/home-config/`）。この前提を崩す変更（ai への Docker ソケットのマウント等）をしないでください。
- **Docker ソケットはどのコンテナにも渡さない:** user コンテナでは、ビルドや依存パッケージのインストールで第三者のスクリプトが動きます。Docker ソケットを使えるとホストの root と同じことができるため、user にも渡さず、コンテナの操作はホストで行います。user のパスワード付き sudo も、ソケットを通れば意味を失います。
- **user から ai へは ssh で入る:** ai コンテナの `start-sshd` が、root を使わずに（コンテナのユーザーのまま）sshd を `2222` で動かします。ポートは KasmVNC と同じく `expose` だけで、ホストへは公開しません。
  - 鍵の受け渡しは 2 つの volume で行い、それぞれ片方のコンテナだけが書き込めます。`ai-ssh-client`（user の `ai` コマンドが書くクライアントの公開鍵。ai では読み取り専用）と `ai-ssh-host`（ai が書くホスト鍵の公開鍵。user では読み取り専用）です。AI エージェントは、ログインできる鍵を足すことも、user が信頼するホスト鍵を別の場所に向けることもできません。
  - 鍵はどちらもコンテナで作ります（イメージに入れると、公開しているビルドキャッシュを通じて全利用者で同じ秘密鍵になるため）。`openssh-server` の導入時に作られる `/etc/ssh/ssh_host_*` も消しています。
  - エージェント・ポート・X11 の転送とトンネルは、sshd と `ai` コマンドの両方で禁止しています。ai から user 側へさかのぼる経路を作らないためです。user に sshd は置かないため、ai から user へは入れません。
  - user が乗っ取られた場合、ai には入れます（ワークスペースはもともと共有しているため、新たに届くのは主に ai の volume にある AI ツールの認証情報です）。ホストの Docker を操作されるよりも被害の範囲はずっと小さくなります。
  - volume のマウント先（`/var/lib/ai-ssh/{client,host}`）は、両方のイメージで `0777` にしています。volume は最初にマウントしたときにイメージのディレクトリの権限を引き継ぎます。また、Dev Containers が user のユーザーの UID をホストに合わせて変えることがあるため、所有者では書き込みを許せません。sticky ビット（`1777`）は付けません。付けると、UID が変わった後に前の UID が書いた鍵のファイルを置き換えられなくなります（どちらの volume も書き込めるのは片方のコンテナだけなので、sticky ビットで守る相手はいません）。そのため sshd は `StrictModes no` で動かしています（書き込めるのは rw でマウントした片方のコンテナだけです）。
  - sshd はセッションの環境変数を作り直すため、`start-sshd` が起動時の環境変数を `~/.ssh/environment` に書き出し、`PermitUserEnvironment` で引き継いでいます（`docker exec` で入っていたときと同じ PATH・`DISPLAY` などにするため）。`start-sshd` の `umask 077` は鍵を作る部分（サブシェル）に限っています。sshd に引き継ぐと、ssh のセッションで作るファイルまで `600` になるためです。
- **ai の git の署名鍵:** 1Password で署名する場合（README の「1Password で署名する」）、秘密鍵は 1Password の中だけに置き、ai でサインインする AI エージェント用のユーザーには、署名用の鍵だけを入れた vault を共有します。
  - 共有した鍵は ai コンテナで復号できます（1Password の View and Copy Passwords の権限はアプリの画面で隠すだけです）。AI エージェントが取り出せる前提で扱い、署名用の鍵以外を共有しないでください。
  - 1Password の SSH エージェントを使うのは git の署名（`gpg.ssh.program` の `git-sign-1password`）だけです。`SSH_AUTH_SOCK` はコンテナ全体に設定しません。設定すると ssh の接続でもエージェントが使われ、そのたびに承認を求められるためです。
  - user から ai への ssh ではエージェントを転送しないため（上記）、user 側の鍵や ssh-agent には届きません。
- **ai のデスクトップはホストに公開しない:** KasmVNC のポート（8444）は `compose.yml` の `expose` で同じネットワークの user コンテナにだけ見せ、`ports` でホストへは公開しません。ホストからは user コンテナの `ai-desktop`（`aid`）が `127.0.0.1` で待ち受けて転送し、VS Code のポート転送経由で開きます。
- **App トークンの権限の最小化:** `create-github-app-token` は `permission-*` を指定しないと App installation の全権限を継承するため、ワークフローごとに必要な権限だけを指定しています。
  - renovate: Contents / Issues / Pull requests / Checks / Commit statuses / Workflows（write）、Dependabot alerts（read。`vulnerabilityAlerts` 用）
  - update-mise-lock / update-rulesync-lock / update-find-docs-skill: Contents（write）のみ。App 自体も Renovate とは分け、Contents:write だけを付与した lock 更新用の App を使います（秘密鍵が漏れても Renovate の App の権限までは渡らないように）。
- **PR のコードを実行するジョブと、書き込みトークンを扱うジョブの分離:** `update-mise-lock.yml`・`update-rulesync-lock.yml`・`update-find-docs-skill.yml` は、lock（またはスキル）を生成する `generate` ジョブと push する `push` ジョブを別 runner で実行します。同じ runner で PR のコードを実行した後にトークンを扱うと、`.git/hooks` 等を仕込まれてトークンを盗まれるおそれがあるためです。`push` ジョブは PR のコードを実行せず、受け取った lock（またはスキル）のファイル構成・形式・書き込み先（シンボリックリンクでないこと）を検証してから取り込みます。
- **publish は main からのみ:** `release-features.yml` の publish は `main` ブランチでのみ実行し、Environment `release` を使います。
- **ビルドキャッシュの書き出しは main からのみ:** 利用者のビルドに取り込まれるため、`publish-build-cache.yml` は `main` でのみ `packages: write` を使います。PR のビルド（`build-images.yml`）はキャッシュを読むだけです。
- **イメージ内の依存の固定:** mise のツールは `mise.lock`、Python パッケージと Azure CLI はハッシュ付き `requirements.txt`、Renovate CLI は `package-lock.json`、ブラウザ操作 CLI のスキルは `rulesync.lock` で固定しています。
