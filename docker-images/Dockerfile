# hadolint global ignore=DL3008,DL3013
###########################################################################
# Build args (共通)
###########################################################################
ARG ARG_BASE_IMAGE_REPOSITORY="debian"
ARG ARG_BASE_IMAGE_TAG="13.7-slim"
ARG ARG_BASE_IMAGE_DIGEST="sha256:a72b4433de1cf7d6bae0c4cee74d0547f58601a643b3375f070c51600d63b6b2"

###########################################################################
# mise:
#   mise 本体の取得元。公式イメージからバイナリだけを取り出す。
#   タグと digest は Renovate が更新する（digest 固定ですり替えを防ぐ）。
#   公式イメージ（jdxcode/mise:<版>）は、mise のバイナリと CA 証明書だけの空のイメージ。
#   バイナリは静的リンク（musl）のため、base（debian 13）の glibc に依存しない。
#   update-mise-lock / update-rulesync-lock ワークフローも、ここに書かれたイメージから
#   同じバイナリを取り出して lock を作る。
###########################################################################
FROM jdxcode/mise:2026.12.12@sha256:3119e488a7f5f3b7eee6d31dda8ce7f78709bdc3c84c17619ee8c9dbcc59cd3e AS mise

###########################################################################
# base:
#   最小土台。
#   OS / ロケール / tzdata / ca-certificates / 非rootユーザのみ。
#   開発ツール(mise, git, build-essential等)や Python/Node は含めない。
###########################################################################
FROM ${ARG_BASE_IMAGE_REPOSITORY}:${ARG_BASE_IMAGE_TAG}@${ARG_BASE_IMAGE_DIGEST} AS base

ARG UID=1000
ARG GID=1000
ARG USER_NAME=dev
ARG TZ="Asia/Tokyo"

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    USER_NAME="${USER_NAME}" \
    PATH="/home/${USER_NAME}/.local/bin:${PATH}"

# 必要最小限のシステムパッケージ
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        tzdata \
        locales && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# 日本語ロケール / タイムゾーン
RUN ln -snf "/usr/share/zoneinfo/${TZ}" /etc/localtime && \
    echo "${TZ}" > /etc/timezone && \
    sed -i -E 's/# (ja_JP.UTF-8)/\1/' /etc/locale.gen && \
    sed -i -E 's/# (en_US.UTF-8)/\1/' /etc/locale.gen && \
    locale-gen

ENV TZ="${TZ}" \
    LANG=ja_JP.UTF-8 \
    LANGUAGE=ja_JP:ja \
    LC_NUMERIC=en_US.UTF-8 \
    LC_TIME=en_US.UTF-8

# 非rootユーザ作成（素の作成のみ。sudo設定はここでは行わない）
RUN groupadd --gid "${GID}" "${USER_NAME}" && \
    useradd --uid "${UID}" --gid "${GID}" --shell /bin/bash --create-home "${USER_NAME}" && \
    mkdir -p "/home/${USER_NAME}/.config" && \
    chown -R "${USER_NAME}:${USER_NAME}" "/home/${USER_NAME}/.config"

WORKDIR "/home/${USER_NAME}"

###########################################################################
# dev-base:
#   開発共通の土台。base に開発ツール一式と mise、mise 経由の
#   Python / Node / uv 等を追加する。ai / user 双方の親。
#   Python / Node のバージョンは dev-base/etc/mise/config.toml で管理する。
###########################################################################
FROM base AS dev-base

ARG USER_NAME=dev

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# 開発用システムパッケージ
#   bind9-dnsutils: dig / nslookup（DNS の確認）
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        git \
        build-essential \
        curl \
        wget \
        unzip \
        less \
        vim \
        procps \
        openssh-client \
        bind9-dnsutils && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# -------------------------------------------------------------------
# Google Chrome（Google の apt リポジトリから導入する。amd64 / arm64 とも提供されている）。
#   ai はデスクトップで AI エージェントが操作するブラウザとして、user は VS Code の拡張機能
#   （Markdown Preview Enhanced の PDF・PNG のエクスポートなど）がヘッドレスで使うブラウザとして使う。
#   日本語・絵文字を表示できるよう、フォント（fonts-noto-cjk / fonts-noto-color-emoji）も入れる。
#   版を固定せず更新されにくい層のため、mise install より前に置く。
# -------------------------------------------------------------------
#   リポジトリの署名鍵はビルド時に取得し、主鍵のフィンガープリントを照合してから使う。
#   鍵ファイルをリポジトリに置かないのは、Google が署名用のサブ鍵をほぼ毎年追加するため
#   （置いた鍵が古くなると、新しいサブ鍵で署名されたリポジトリを検証できずビルドが落ちる）。
#   照合用の gpg はこの RUN の中でだけ入れて消す。gpg-agent は入れないため、鍵は取り込まず
#   （--import は gpg-agent を起動しようとして失敗する）、--show-keys で中身を表示して照合し、
#   取得した ASCII 形式の鍵（.asc）をそのまま apt の Signed-By に渡す。
#   サブ鍵が主鍵に正しく結び付いているかは apt の署名検証（sqv）が確かめる。
#   Debian のパッケージと同じく版は固定しない（この層を作り直したときの stable が入る）。
#   Google のリポジトリは古い版の .deb を残さないため、版と sha256 を固定すると、
#   新しい版が出た時点で固定した版を取得できなくなりビルドが落ちる。
#
#   起動オプションは Debian の Chromium（/etc/chromium.d/）のように設定ファイルで渡せないため、
#   ラッパー（/usr/local/bin/google-chrome）で付ける。ラッパーは共通のもの（dev-base/usr/local/bin/）を
#   ここで置き、ai ステージでリモートデバッグ等を付ける ai 用のもの（ai/usr/local/bin/）に置き換える。
#   /usr/bin/google-chrome-stable を dpkg-divert で退避してラッパーを指すようにし、google-chrome / x-www-browser の
#   alternatives やデスクトップファイル（xdg-open）から起動しても同じ設定になるようにする。
#   postinst の update-alternatives は google-chrome-stable が存在しないと失敗するため、
#   ラッパーとリンクはインストールより前に置く。
#
#   /etc/default/google-chrome の repo_add_once="false":
#     postinst が独自の apt ソース（google-chrome.sources）を追加しないようにする。
#     このイメージでは導入後にリポジトリ設定を残さない（コンテナ内の apt では更新せず、
#     イメージを作り直して更新するため。ai には root も無い）。
#     postinst は repo_add_once に関係なく /usr/share/keyrings/google-chrome.gpg を書き出すため、
#     ビルド時に用意したソース・鍵とあわせて消す（dpkg の管理外のファイルで、purge 時に消されるだけ）。
#   chrome-sandbox の setuid ビットを外す:
#     コンテナ内では SUID のサンドボックスも使えず（--no-sandbox で起動する）、
#     root への権限昇格の経路になり得る SUID バイナリを置かないため。
COPY --chown=root:root dev-base/usr/local/bin/google-chrome /usr/local/bin/google-chrome
ARG GOOGLE_LINUX_SIGNING_KEY_FPR="EB4C1BFD4F042F6DDDCCEC917721F63BD38B4796"
RUN chmod 0755 /usr/local/bin/google-chrome && \
    arch="$(dpkg --print-architecture)" && \
    keyring="/usr/share/keyrings/google-linux-signing-key.asc" && \
    sources="/etc/apt/sources.list.d/google-chrome-build.sources" && \
    tmp_dir="$(mktemp -d)" && \
    apt-get update && \
    apt-get install -y --no-install-recommends gpg && \
    curl --proto '=https' --tlsv1.2 -fsSL -o "${keyring}" \
      https://dl.google.com/linux/linux_signing_key.pub && \
    export GNUPGHOME="${tmp_dir}/gnupg" && \
    install -d -m 0700 "${GNUPGHOME}" && \
    fprs="$(gpg --batch --with-colons --show-keys "${keyring}" | awk -F: '$1 == "pub" { p = 1; next } p && $1 == "fpr" { print $10; p = 0 }')" && \
    if [ "${fprs}" != "${GOOGLE_LINUX_SIGNING_KEY_FPR}" ]; then \
      echo "Google の署名鍵のフィンガープリントが一致しません: ${fprs}" >&2; exit 1; \
    fi && \
    chmod 0644 "${keyring}" && \
    printf '%s\n' \
      'Types: deb' \
      'URIs: https://dl.google.com/linux/chrome/deb/' \
      'Suites: stable' \
      'Components: main' \
      "Architectures: ${arch}" \
      "Signed-By: ${keyring}" >"${sources}" && \
    echo 'repo_add_once="false"' >/etc/default/google-chrome && \
    dpkg-divert --local --rename --divert /usr/bin/google-chrome-stable.real \
      --add /usr/bin/google-chrome-stable && \
    ln -s /usr/local/bin/google-chrome /usr/bin/google-chrome-stable && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        google-chrome-stable \
        fonts-noto-cjk \
        fonts-noto-color-emoji && \
    chmod 0755 /opt/google/chrome/chrome-sandbox && \
    /opt/google/chrome/chrome --version && \
    apt-get purge -y --auto-remove gpg && \
    rm -f "${sources}" "${keyring}" /usr/share/keyrings/google-chrome.gpg && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* "${tmp_dir}"

# -------------------------------------------------------------------
# mise 本体
# -------------------------------------------------------------------
# root 所有で配置し、ユーザ（特に ai）からは書き換えられないようにする。
COPY --from=mise --chown=root:root /usr/local/bin/mise /usr/local/bin/mise

# ベース共通のツール定義（system スコープ）。
# root 所有で配置し、ユーザは読み取りのみ。mise.lock も同梱し、
# settings.locked により lock に無いツールはインストールさせない。
# パーミッションはビルドコンテキスト側に依存させず明示する
# （mise lock は mise.lock を 0600 で書き出すため、そのままでは一般ユーザが読めない）。
# COPY --chmod はレガシービルダー（BuildKit 無効）で使えないため RUN で設定する。
COPY --chown=root:root dev-base/etc/mise /etc/mise

# Debian の /etc/profile はログイン時に ENV の PATH を上書きするため、
# /etc/profile.d で mise shims を戻す（ai / user 共通）。
COPY --chown=root:root dev-base/etc/profile.d/mise.sh /etc/profile.d/mise.sh

# entrypoint もユーザから書き換えられないよう root 所有・実行権限付きで配置する。
COPY --chown=root:root dev-base/usr/local/bin/entrypoint.sh /usr/local/bin/entrypoint.sh

# Worktrunk の共通設定（worktree の配置先。user / ai 共通）。
COPY --chown=root:root dev-base/etc/xdg/worktrunk /etc/xdg/worktrunk

# Python パッケージと Azure CLI の定義（ハッシュ付き requirements.txt）。root 所有・読み取り専用。
COPY --chown=root:root dev-base/opt/python /opt/python
COPY --chown=root:root dev-base/opt/azure-cli /opt/azure-cli

RUN chmod -R u=rwX,go=rX /etc/mise /opt/python /opt/azure-cli /etc/xdg/worktrunk && \
    chmod 0644 /etc/profile.d/mise.sh && \
    chmod 0755 /usr/local/bin/mise /usr/local/bin/entrypoint.sh

# ツール本体はユーザの data dir（既定: ~/.local/share/mise）に入り、shims 経由で PATH に載る。
# ワークスペース側の mise.toml（実行時に足したツール）は mise が自動で読み込む。
#   → 実行中に足したツールは立て直しても消えない。
#     恒久化したくなったらイメージ側の config.toml へ昇格する。
ENV PATH="/home/${USER_NAME}/.local/share/mise/shims:${PATH}"

# WRANGLER_SEND_METRICS: Wrangler が Cloudflare へ送る利用状況のテレメトリを止める
#   （ai の CTX7_TELEMETRY_DISABLED と同じ考え方）。エラー報告（Sentry）は Wrangler の既定で送らない。
ENV WRANGLER_SEND_METRICS=false

USER ${USER_NAME}

# ベース共通ツールをインストール（Python / Node / uv / Wrangler を含む）
RUN mise install && \
    mise --version && \
    wt --version && \
    lmm --version && \
    session-manager-plugin --version && \
    wrangler --version && \
    python --version && \
    node --version

# -------------------------------------------------------------------
# Python パッケージ
#   requirements.txt は推移的依存まで含めてバージョンとハッシュを固定している
#   （dev-base/opt/python/requirements.in から uv pip compile --generate-hashes で生成）。
#   --require-hashes により、ハッシュの無いパッケージや不一致のパッケージは拒否される。
#   --system は PATH 上の python（mise の Python）へ入れる。
#   mise の Python（python-build-standalone）は EXTERNALLY-MANAGED ではないため
#   --break-system-packages は不要。
# -------------------------------------------------------------------
RUN uv pip install --system --require-hashes -r /opt/python/requirements.txt

# -------------------------------------------------------------------
# Azure CLI（az）
#   PyPI の azure-cli を、ハッシュ付きの requirements.txt（dev-base/opt/azure-cli）で専用の venv に入れる。
#   azure-cli は依存の版を細かく固定しているため、上の Python パッケージと同じ環境には入れない。
#   venv は mise の Python で作る（Python の版を上げるとこの層も作り直される）。
#   venv の bin/az は venv の Python を直接指すため、PATH 上の ~/.local/bin にリンクを置くだけで使える。
#   依存が多く wheel のキャッシュが大きいため、uv のキャッシュは使わない（層に残さない）。
#   版の確認は一時的な設定ディレクトリで行い、~/.azure をイメージに残さない。
#
#   AZURE_CORE_COLLECT_TELEMETRY: Azure CLI が Microsoft へ送る利用状況のテレメトリを止める
#     （Wrangler の WRANGLER_SEND_METRICS と同じ考え方）。
#   AZURE_CORE_SURVEY_MESSAGE: Azure CLI がときどき表示するアンケートの案内を止める。
# -------------------------------------------------------------------
ENV AZURE_CORE_COLLECT_TELEMETRY=false \
    AZURE_CORE_SURVEY_MESSAGE=false

RUN venv="/home/${USER_NAME}/.local/share/azure-cli" && \
    uv venv --no-cache --python "$(mise which python)" "${venv}" && \
    uv pip install --no-cache --python "${venv}/bin/python" --require-hashes -r /opt/azure-cli/requirements.txt && \
    mkdir -p "/home/${USER_NAME}/.local/bin" && \
    ln -s "${venv}/bin/az" "/home/${USER_NAME}/.local/bin/az" && \
    config_dir="$(mktemp -d)" && \
    AZURE_CONFIG_DIR="${config_dir}" az version && \
    rm -rf "${config_dir}"

ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

###########################################################################
# ai:
#   AIエージェント環境。Claude Code / Codex / Copilot / Kiro CLI / Antigravity CLI を持つ。
#   AI エージェントが操作するブラウザ用のデスクトップ（KasmVNC）も持つ。
#   sudo なし / AWS認証情報なし / docker.sock なし（意図的に権限を絞る）。
#   user コンテナからは ssh（ai コマンド）で入る。ssh サーバーは root を使わずに動かす。
###########################################################################
FROM dev-base AS ai

ARG USER_NAME=dev

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

USER root

# -------------------------------------------------------------------
# デスクトップ（KasmVNC + Openbox + Google Chrome）
#   AI エージェントがブラウザを操作する画面を、user コンテナ経由（ai-desktop）で
#   ホストのブラウザから見るためのもの。ポートは compose.yml で user コンテナ向けにだけ公開する。
#   更新の早い AI ツール（mise install）より前に置き、日々の更新で作り直されないようにする。
# -------------------------------------------------------------------
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        dbus-x11 \
        xdg-utils \
        x11-xserver-utils \
        xauth \
        openbox \
        python3-xdg \
        idesk \
        stterm \
        fcitx5 \
        fcitx5-mozc \
        fcitx5-frontend-gtk3 && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# KasmVNC（Debian のパッケージが無いため GitHub のリリースから導入する）。
#   ダウンロードした .deb は sha256 で検証する（アーキテクチャごとに値が異なる）。
#   【更新するとき】KASMVNC_VERSION と両アーキテクチャの sha256 を合わせて書き換える。
#   sha256 はリリースの各アセットの digest で確認できる:
#     curl -fsSL https://api.github.com/repos/kasmtech/KasmVNC/releases/tags/v<版> \
#       | jq -r '.assets[] | select(.name | test("trixie")) | "\(.name) \(.digest)"'
ARG KASMVNC_VERSION="1.5.0"
ARG KASMVNC_SHA256_AMD64="80b241de7dfe53bba2b7e1cc5ac8c5246d72271efa16be2d4f76607f30fab1c4"
ARG KASMVNC_SHA256_ARM64="fbb11589958a2acccd2d67f67944be79ac1e8e3a1d6172c0e6db6dc59e55a919"
RUN arch="$(dpkg --print-architecture)" && \
    case "${arch}" in \
      amd64) sha256="${KASMVNC_SHA256_AMD64}" ;; \
      arm64) sha256="${KASMVNC_SHA256_ARM64}" ;; \
      *) echo "KasmVNC: 未対応のアーキテクチャです: ${arch}" >&2; exit 1 ;; \
    esac && \
    deb="kasmvncserver_trixie_${KASMVNC_VERSION}_${arch}.deb" && \
    tmp_dir="$(mktemp -d)" && \
    curl --proto '=https' --tlsv1.2 -fsSL -o "${tmp_dir}/${deb}" \
      "https://github.com/kasmtech/KasmVNC/releases/download/v${KASMVNC_VERSION}/${deb}" && \
    echo "${sha256}  ${tmp_dir}/${deb}" | sha256sum -c - && \
    apt-get update && \
    apt-get install -y --no-install-recommends "${tmp_dir}/${deb}" && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* "${tmp_dir}"

# 1Password（デスクトップアプリ）。git の署名を 1Password の SSH エージェントで行うために使う
#   （AI エージェント用の 1Password のユーザーでサインインし、秘密鍵をファイルや .env に置かずに署名する。
#     設定は setup-git-signing、手順は README の「git の署名」）。
#   arm64 の apt リポジトリにはデスクトップアプリが無い（CLI だけ）ため、両アーキテクチャとも
#   公式の tar.gz を使う。tar.gz の署名（.sig）を sqv で検証し、署名した鍵のフィンガープリント
#   （sqv が出力する）を ONEPASSWORD_SIGNING_KEY_FPR と照合する。鍵は配布元から取得するため、
#   取得した鍵ではなく、実際に署名した鍵で照合する。
#   Google Chrome と同じく版は固定しない（latest の tar.gz を使い、この層を作り直したときの版が入る）。
#   付属の after-install.sh は実行しない。chrome-sandbox への SUID、BrowserSupport / 1password-mcp への
#   SGID の付与と、apt リポジトリの追加を行うため。ai には SUID / SGID のバイナリを置かない
#   （Chrome の chrome-sandbox と同じ。サンドボックスは使えないため、ラッパー（/usr/local/bin/1password）が
#   --no-sandbox を付ける）。ブラウザ連携（BrowserSupport）と MCP サーバーはこの用途では使わない。
#   依存は 1Password の .deb の Depends と同じもの（trixie での名前。多くは Chrome のために入っている）。
#   版の固定されない大きな層のため、更新の早い AI ツール（mise install）より前に置く。
#   DL3064（ARG に機密情報）は、名前の ONEPASSWORD が PASSWORD を含むための誤検知
#   （中身は公開されている署名鍵のフィンガープリント）。
# hadolint ignore=DL3064
ARG ONEPASSWORD_SIGNING_KEY_FPR="3FEF9748469ADBE15DA7CA80AC2D62742012EA22"
RUN arch="$(dpkg --print-architecture)" && \
    case "${arch}" in \
      amd64) op_arch="x86_64" ;; \
      arm64) op_arch="aarch64" ;; \
      *) echo "1Password: 未対応のアーキテクチャです: ${arch}" >&2; exit 1 ;; \
    esac && \
    url="https://downloads.1password.com/linux/tar/stable/${op_arch}/1password-latest.tar.gz" && \
    tmp_dir="$(mktemp -d)" && \
    curl --proto '=https' --tlsv1.2 -fsSL -o "${tmp_dir}/1password.tar.gz" "${url}" && \
    curl --proto '=https' --tlsv1.2 -fsSL -o "${tmp_dir}/1password.tar.gz.sig" "${url}.sig" && \
    curl --proto '=https' --tlsv1.2 -fsSL -o "${tmp_dir}/1password.asc" \
      https://downloads.1password.com/linux/keys/1password.asc && \
    signer="$(sqv --keyring="${tmp_dir}/1password.asc" \
      --signature-file="${tmp_dir}/1password.tar.gz.sig" "${tmp_dir}/1password.tar.gz")" && \
    if [ "${signer}" != "${ONEPASSWORD_SIGNING_KEY_FPR}" ]; then \
      echo "1Password の署名鍵のフィンガープリントが一致しません: ${signer}" >&2; exit 1; \
    fi && \
    mkdir "${tmp_dir}/x" && \
    tar -xzf "${tmp_dir}/1password.tar.gz" -C "${tmp_dir}/x" --no-same-owner --no-same-permissions && \
    mv "${tmp_dir}"/x/1password-*/ /opt/1Password && \
    chown -R root:root /opt/1Password && \
    chmod -R u=rwX,go=rX /opt/1Password && \
    if [ -n "$(find /opt/1Password -perm /6000)" ]; then \
      echo "1Password: SUID / SGID の付いたファイルがあります" >&2; exit 1; \
    fi && \
    test -x /opt/1Password/1password && \
    cp -r /opt/1Password/resources/icons/hicolor /usr/share/icons/ && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        libasound2t64 \
        libatk-bridge2.0-0t64 \
        libatk1.0-0t64 \
        libcurl4t64 \
        libdrm2 \
        libgbm1 \
        libgtk-3-0t64 \
        libnotify4 \
        libnss3 \
        libudev1 \
        libxcb-shape0 \
        libxcb-xfixes0 \
        libxshmfence1 \
        xdg-utils && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* "${tmp_dir}"

# ssh サーバー（user コンテナの ai コマンドの接続先）。
#   sshd は root を使わず、コンテナのユーザーのまま start-sshd が起動する（ai には root が無いため）。
#   パッケージの導入時に作られるホスト鍵（/etc/ssh/ssh_host_*）は消す。使わないうえ、
#   公開しているビルドキャッシュを通じて全利用者で同じ秘密鍵になるため。
#   ホスト鍵は start-sshd がコンテナごとに作る。
#   /var/lib/ai-ssh/{client,host} は鍵を受け渡す volume のマウント先（compose.yml）。
#     volume は最初にマウントしたときにイメージのディレクトリの権限を引き継ぐ。user コンテナの
#     ユーザーは Dev Containers がホストに合わせて UID を変えることがあり、所有者では書き込みを
#     許せないため、0777 にする。sticky ビット（1777）は付けない。付けると、UID が変わった後に
#     前の UID が書いた鍵のファイルを置き換えられなくなる。どちらの volume も、書き込める
#     （rw でマウントする）のは片方のコンテナだけのため、sticky ビットで守る相手はいない。
RUN apt-get update && \
    apt-get install -y --no-install-recommends openssh-server && \
    rm -f /etc/ssh/ssh_host_* && \
    install -d -m 0755 /var/lib/ai-ssh && \
    install -d -m 0777 /var/lib/ai-ssh/client /var/lib/ai-ssh/host && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# draw.io の Web 資材（d-png-cli が AWS・Google Cloud・Azure などの draw.io 図形を描くのに使う。D_PNG_DRAWIO_WEB_PATH）
#   d-png-cli の同梱資材は基本図形だけで、draw.io の図形（mxgraph.*）や画像で描く図形（image=img/lib/...）は
#   draw.io 本体の資材が無いと描けない。jgraph/drawio の webapp 全体は 100MB を超えるため、
#   d-png-cli の vscode レンダラー（既定）での描画に必要なパス（約31MB）だけを取得する。
#   下の d-png-cli のライブラリ（@drawio/*）も、この資材のサイドバーのコードから作る。
#   取得するパスは ai/opt/drawio-webapp/sparse-checkout に書き、git の sparse checkout と
#   partial clone（--filter=blob:none）で固定したコミットの該当ファイルだけを取り出す。
#   中身はコミット SHA で固定され、git がオブジェクトのハッシュを検証する。取得後に HEAD が
#   DRAWIO_WEBAPP_COMMIT と一致することも確かめる。
#   DRAWIO_WEBAPP_COMMIT は d-png-cli の vscode レンダラーが互換性を確認した上流コミット（draw.io 26.0.2。
#   VS Code の draw.io 拡張 1.9.0 と同じ）。d-png-cli の README の記載に合わせて手で更新する
#   （Renovate の対象外。パスを選んだ経緯・更新手順・raw / desktop-compat での制限は docs/MAINTAINING.md）。
#   版の固定された資材で、更新の早い AI ツール（mise install）より前に置く。
ARG DRAWIO_WEBAPP_COMMIT="96a916a337d13fc8bf622c8a67d422bd284eabe5"
COPY --chown=root:root ai/opt/drawio-webapp/sparse-checkout /tmp/drawio-webapp.sparse-checkout
RUN tmp_dir="$(mktemp -d)" && \
    git -C "${tmp_dir}" init -q && \
    git -C "${tmp_dir}" remote add origin https://github.com/jgraph/drawio.git && \
    git -C "${tmp_dir}" sparse-checkout set --no-cone --stdin < /tmp/drawio-webapp.sparse-checkout && \
    git -C "${tmp_dir}" fetch -q --depth 1 --filter=blob:none origin "${DRAWIO_WEBAPP_COMMIT}" && \
    git -C "${tmp_dir}" -c advice.detachedHead=false checkout -q FETCH_HEAD && \
    test "$(git -C "${tmp_dir}" rev-parse HEAD)" = "${DRAWIO_WEBAPP_COMMIT}" && \
    mv "${tmp_dir}/src/main/webapp" /opt/drawio-webapp && \
    mv "${tmp_dir}/LICENSE" /opt/drawio-webapp/LICENSE && \
    chown -R root:root /opt/drawio-webapp && \
    chmod -R u=rwX,go=rX /opt/drawio-webapp && \
    rm -rf "${tmp_dir}" /tmp/drawio-webapp.sparse-checkout

# D-Bus のセッションバス・デスクトップ・ssh サーバーの起動スクリプト、git の署名の設定スクリプトと、ai 用の google-chrome（ラッパー）。
#   google-chrome は dev-base で置いた共通のラッパーを、リモートデバッグ等を付ける ai 用のものに置き換える。
#   1password は 1Password のデスクトップアプリのラッパー、git-sign-1password は git の SSH 署名
#   （gpg.ssh.program）で 1Password の SSH エージェントを使わせるもの。
COPY --chown=root:root ai/usr/share/icons/st /usr/share/icons/st
COPY --chown=root:root ai/usr/local/bin /usr/local/bin

RUN chmod -R u=rwX,go=rX /usr/share/icons/st && \
    chmod 0755 /usr/local/bin/start-dbus /usr/local/bin/start-desktop /usr/local/bin/start-sshd /usr/local/bin/ai-entrypoint.sh \
               /usr/local/bin/sync-home-defaults /usr/local/bin/setup-git-signing /usr/local/bin/google-chrome \
               /usr/local/bin/1password /usr/local/bin/git-sign-1password

# ssh（user コンテナの ai コマンド）や docker exec で入ったシェルから起動した GUI アプリもデスクトップに表示する
# （ssh のセッションには start-sshd が ~/.ssh/environment で引き継ぐ）。
ENV DISPLAY=:1 \
    GTK_IM_MODULE=fcitx \
    QT_IM_MODULE=fcitx \
    XMODIFIERS=@im=fcitx

# Playwright CLI と agent-browser は同梱のブラウザをダウンロードせず、Google Chrome を使う。
#   google-chrome（ラッパー）は --remote-debugging-port=9222 や --user-data-dir を付け、
#   デスクトップの Chrome と衝突するため、実体を直接指定する。
#   agent-browser は指定しないと自動検出でラッパーの方を掴む。この指定により
#   `agent-browser install`（Chrome for Testing のダウンロード）も不要になる。
#   NO_UPDATE_NOTIFIER: 起動時に npm レジストリへ最新版を問い合わせる更新通知を止める。
#     バージョンは mise と Renovate で管理しており、通知の指示（npm install -g）は mise 管理外の
#     インストールを促すため。
#   CTX7_TELEMETRY_DISABLED: ctx7（Context7 CLI）が ctx7.com へ送るテレメトリを止める。
#     NO_UPDATE_NOTIFIER と同じ考え方。ctx7 の更新通知（npm レジストリへの問い合わせ）は
#     環境変数では止められない（対話端末のときだけ動くため、エージェントの実行では通常出ない）。
#   D_PNG_CHROME_PATH / D_PNG_CHROME_ARGS: d-png-cli が .drawio.png を描画する Chrome。
#     d-png-cli は PATH の google-chrome（ラッパー）を先に見つけるが、ラッパーの --remote-debugging-port や
#     --user-data-dir はデスクトップの Chrome と衝突するため、ほかと同じく実体を直接指定する。
#     実体を直接起動するとラッパーの起動オプションが付かないため、コンテナで必要なものを渡す
#     （d-png-cli は sandbox を自動で無効にしない。--no-sandbox が無いと SUID サンドボックスの検査で
#     起動直後に落ちる）。
#     d-png-cli は自前でヘッドレス・専用プロファイル・ループバック限定のデバッグポートを付ける。
#   D_PNG_DRAWIO_WEB_PATH: d-png-cli が描画に使う draw.io の Web 資材（上で配置した /opt/drawio-webapp）。
#     vscode レンダラー（既定）用の資材のため、--renderer raw / desktop-compat では AWS などの図形を描けない。
ENV AGENT_BROWSER_EXECUTABLE_PATH=/opt/google/chrome/chrome \
    PLAYWRIGHT_MCP_EXECUTABLE_PATH=/opt/google/chrome/chrome \
    NO_UPDATE_NOTIFIER=1 \
    CTX7_TELEMETRY_DISABLED=1 \
    D_PNG_CHROME_PATH=/opt/google/chrome/chrome \
    D_PNG_CHROME_ARGS="--no-sandbox --disable-dev-shm-usage --disable-gpu" \
    D_PNG_DRAWIO_WEB_PATH=/opt/drawio-webapp

# デスクトップと ssh サーバーを起動してから共通の entrypoint.sh に処理を渡す。
ENTRYPOINT ["/usr/local/bin/ai-entrypoint.sh"]

# ai 専用のツール定義（global スコープ）。dev-base の system 設定と合成される。
# root 所有・読み取り専用で配置する（パーミッションを明示する理由は dev-base と同じ）。
COPY --chown=root:root ai/opt/mise /opt/mise
ENV MISE_GLOBAL_CONFIG_FILE="/opt/mise/config.toml"

RUN chmod -R u=rwX,go=rX /opt/mise

USER ${USER_NAME}

# ai 専用ツールをインストール（Kiro CLI / Antigravity CLI / rulesync / Playwright CLI /
# Context7 CLI / d-png-cli / Dagu を含む）
#   バイナリの取得・検証は mise が行う。各 CLI の付属のセットアップコマンドは実行しない。
#
# Kiro CLI: `kiro-cli setup` は実行しない（シェル統合を入れない）。
#   シェル統合は ~/.bashrc から kiro-cli-term を `exec -a "bash (kiro-cli-term)"` で起動する。
#   PATH 上の kiro-cli-term は mise の shim で、shim は argv[0] で起動するツールを判別するため、
#   "bash (kiro-cli-term)" is not a valid shim で対話シェル自体が起動できなくなる。
#   kiro-cli chat などはシェル統合なしで使える。
#
# Antigravity CLI: `agy install` はシェルのプロファイルへ ~/.local/bin の PATH を追記するだけで、
#   PATH は base で設定済みのため実行しない（~/.local/bin に mise 管理外の agy を置かせないため）。
#
# Context7 CLI: `ctx7 setup` は実行しない。MCP の設定やルール（CLAUDE.md 等）を
#   各ツールのグローバル設定へ書き込むコマンドのため、イメージ（sync-home-defaults）が
#   管理する範囲と衝突する。find-docs スキル（下記）だけを rulesync 経由で展開する。
RUN mise install && \
    kiro-cli --version && \
    agy --version && \
    rulesync --version && \
    playwright-cli --version && \
    ctx7 --version && \
    d-png-cli --version && \
    dagu version

# Dagu: 初回起動時に DAG ディレクトリ（~/.config/dagu/dags）へサンプルの DAG を書き出させない。
ENV DAGU_SKIP_EXAMPLES=true

# d-png-cli のライブラリの取得元（file:/opt/d-png-libraries）
#   d-png-cli はライブラリ（図形・アイコン）を同梱せず、プロジェクトの .d-png/ か、ユーザー領域
#   （~/.config/d-png-cli/。グローバルのライブラリ）に取り込んだものだけを参照する。リポジトリには
#   ライブラリを置かず、ここで取得元を作り、ユーザーの config.toml
#   （ai/home-config/.config/d-png-cli/config.toml）でスコープに割り当てる。取得元の全ライブラリは
#   下の home-config の後でグローバルに取り込む。プロジェクトでも
#   `d-png-cli library install @drawio/aws4-compute` などで取り込める（版は lock.json に記録される）。
#   @drawio/<パレット>: draw.io のサイドバーの図形（VS Code の draw.io 拡張の図形パレットと同じもの）。
#     上で配置した Web 資材（拡張 1.9.0 と同じ draw.io 26.0.2）のサイドバーのコードを Chrome で動かし、
#     パレットごとにライブラリにする（ai/opt/d-png-libraries/build-drawio-libraries.py。約30秒）。
#     版は draw.io の版。draw.io のライセンス（Apache-2.0）を LICENSE-drawio として一緒に置く。
#   @simple-icons/simple-icons: Simple Icons の draw.io ライブラリ（mise で取得し、lock がチェックサムを
#     固定する）。版は mise の版。取得元はライセンス表記のファイルをリリースに含めないため、
#     リポジトリの LICENSE を ai/opt/d-png-libraries/ に置いて一緒に配置する。
#   配置中だけ一般ユーザーに書き込みを許可し、スキルの配置後に root 所有・読み取り専用へ戻す。
#   home-config（ユーザーの config.toml）より前に置き、設定の変更で作り直されないようにする。
USER root
RUN install -d -m 0755 -o "${USER_NAME}" -g "${USER_NAME}" /opt/d-png-libraries
USER ${USER_NAME}

COPY --chown=${USER_NAME}:${USER_NAME} ai/opt/d-png-libraries /tmp/d-png-libraries
RUN set -eu; \
    python3 -I /tmp/d-png-libraries/build-drawio-libraries.py \
      --webapp /opt/drawio-webapp --chrome /opt/google/chrome/chrome \
      --scope drawio --to /opt/d-png-libraries; \
    simple_icons="$(mise where github:mondeja/simple-icons-drawio)"; \
    d-png-cli library pack "${simple_icons}/simple-icons.xml" \
      --name @simple-icons/simple-icons --version "$(basename "${simple_icons}")" \
      --to /opt/d-png-libraries > /dev/null; \
    install -m 0644 /opt/drawio-webapp/LICENSE /opt/d-png-libraries/LICENSE-drawio; \
    install -m 0644 /tmp/d-png-libraries/LICENSE-simple-icons-drawio.md /opt/d-png-libraries/; \
    rm -rf /tmp/d-png-libraries

# ai 用の home 初期ファイル（AI ツールの設定と、デスクトップ（Openbox / idesk / KasmVNC）の設定）
#   【注意】このうち AI ツールの設定（.claude / .codex / .kiro / .gemini 配下）は、
#   ステージの最後で rulesync が生成したスキルとともに /opt/ai-home-defaults へ原本として
#   取り込まれる。該当ディレクトリは compose.yml で volume にしてあるため、ここを変更しても
#   既存のコンテナには sync-home-defaults を実行するまで反映されない。
#   デスクトップの設定（.ideskrc / .idesktop / .vnc / .icons / .config）は volume ではないので、
#   イメージを作り直せばそのまま反映される。
COPY --chown=${USER_NAME}:${USER_NAME} ai/home-config "/home/${USER_NAME}"
RUN chmod 0755 "/home/${USER_NAME}/.vnc/xstartup"

# d-png-cli のグローバルのライブラリ（~/.config/d-png-cli/libraries/）
#   取得元の全ライブラリ（@drawio/* と @simple-icons/simple-icons）を、ユーザーの config.toml の
#   スコープを通して `library install --global` で取り込む（v0.2.1 以降。約25秒・約18MB）。
#   プロジェクト（.d-png/）が無い場所でも参照でき、AI エージェントは init や取り込みをせずに
#   図形を使える。プロジェクトに同じ名前のライブラリがあれば、d-png-cli はそちらを使う。
#   依存はユーザーの config.toml の [dependencies]、版は ~/.config/d-png-cli/lock.json に記録される。
#   ~/.config は volume ではないため、イメージを作り直せば取得元と同じ版に揃う。
#   取得元はプロジェクトへの取り込みと library update で使うため残す。
#   取得元のキャッシュ（D_PNG_CACHE）は一時ディレクトリに置き、イメージに残さない。
RUN set -eu; \
    cache_dir="$(mktemp -d)"; \
    cd /opt/d-png-libraries; \
    set --; \
    for dir in @*/*/; do set -- "$@" "${dir%/}"; done; \
    D_PNG_CACHE="${cache_dir}" d-png-cli library install --global "$@" > /dev/null; \
    rm -rf "${cache_dir}"

# d-png-cli のライブラリと draw.io の Web 資材の確認
#   プロジェクトの無い一時ディレクトリで、グローバルのライブラリの参照（dpng-ref）で置いた図を Chrome で描く。
#   図は、AWS の図形（Lambda）、Azure のアイコン（img/lib の画像）、
#   Google Cloud のアイコン（図に埋め込まれた data: の画像）、Misc のアイコン（img/clipart の画像）、
#   Simple Icons のアイコン、MathJax の拡張を遅延ロードする数式（\color）を含む。
#   グローバルのライブラリの参照と、draw.io の Web 資材（/opt/drawio-webapp）で足りることを確かめる
#   （資材が欠けていると d-png-cli が ASSET_MISSING などで失敗する）。
RUN set -eu; \
    check_dir="$(mktemp -d)"; \
    cd "${check_dir}"; \
    printf '%s' '<mxfile><diagram id="p" name="p"><mxGraphModel math="1"><root><mxCell id="0"/><mxCell id="1" parent="0"/><mxCell id="aws" parent="1" dpng-ref="@drawio/aws4-compute/lambda"><mxGeometry as="geometry"/></mxCell><mxCell id="azure" parent="1" dpng-ref="@drawio/azure2-compute/function-apps"><mxGeometry x="100" as="geometry"/></mxCell><mxCell id="gcp" parent="1" dpng-ref="@drawio/gcp2-compute/compute-engine"><mxGeometry x="200" as="geometry"/></mxCell><mxCell id="misc" parent="1" dpng-ref="@drawio/misc/icon"><mxGeometry x="360" as="geometry"/></mxCell><mxCell id="si" parent="1" dpng-ref="@simple-icons/simple-icons/postgresql"><mxGeometry x="440" width="48" as="geometry"/></mxCell><mxCell id="math" value="$$\color{red}{x+y}$$" style="text;html=1;" vertex="1" parent="1"><mxGeometry x="520" width="80" height="40" as="geometry"/></mxCell></root></mxGraphModel></diagram></mxfile>' \
      | d-png-cli write -o "${check_dir}/check.drawio.png" > /dev/null; \
    rm -rf "${check_dir}"

# AI エージェント向けのスキルを、各 AI エージェントのグローバル設定へ展開する。
#   スキルの内容は自分では書かない。各 CLI・公式リポジトリが配布しているものをそのまま使い、
#   mise が固定したツールの版と一致させる（自作すると CLI 更新で陳腐化するため）。
#
#   playwright-cli: npm パッケージに SKILL.md が入っているのでイメージ内から取る。
#   agent-browser: GitHub リリースの素のバイナリにはスキルが入らないため、リポジトリから取る。
#     スキルは2層構造で、両方が必要。
#       skills/     … 各ツールへ渡す discovery stub（frontmatter に hidden: true）
#       skill-data/ … stub が `agent-browser skills get core` で読ませる本体。
#                     AGENT_BROWSER_SKILLS_DIR から CLI が配る。
#     skill-data 側は rulesync generate に通さない（core や slack という汎用名のスキルが
#     全ツールに並び、stub の案内とも二重になるため）。
#   find-docs（ctx7）: 本来は agent-browser と同じく git transport で公式リポジトリの
#     ctx7@<版> タグから取得すべきだが、rulesync 24.0.0 は注釈付きタグの解決に失敗する
#     既知の問題があり使えない。ai/opt/rulesync/.rulesync/skills/find-docs/SKILL.md に
#     vendoring している（取得元・置換の経緯は docs/MAINTAINING.md）。
#     COPY ai/opt/rulesync /opt/rulesync で配置され、rulesync install --frozen が
#     対象にしない（sources に無い）ため、そのまま generate --global に乗る。
#     取得元の版は ai/opt/rulesync/find-docs.version に記録し（.rulesync/skills/ の
#     外に置く。中に置くと generate が各ツールのスキルのディレクトリへそのファイルも
#     コピーしてしまう）、下の RUN で ctx7 --version と照合する。ずれていれば
#     ビルドを落とす（CLI の版だけが Renovate で上がり、スキルが古いまま残って
#     気づけない事態を防ぐ）。Renovate の PR では update-find-docs-skill ワークフローが
#     同じ版のタグからスキルを作り直して push し、この照合を通す。
#   d-png（d-png-cli）: find-docs と同じく、リリースタグ（v<版>）が注釈付きタグのため
#     rulesync で取得できず、ai/opt/rulesync/.rulesync/skills/d-png/ に SKILL.md と
#     LICENSE（MIT）を vendoring している。SKILL.md は案内だけで、手順の本文は
#     `d-png-cli skill` がインストール済みの d-png-cli から出力する（版によって変わらない作り）。
#     そのため版の照合はせず、下の RUN で `d-png-cli skill` が使えることだけを確かめる。
#
#   取得は rulesync の宣言的ソースで行い、rulesync.lock がコミット SHA と
#   成果物ごとのハッシュを固定する。--frozen により lock とズレたらビルドを落とす。
#   GitHub API はレート制限（匿名は60回/時）でビルドが落ちるため git transport を使う。
ENV AGENT_BROWSER_SKILLS_DIR="/opt/agent-browser/skills"

# /opt 配下の配置先は root で作成し、スキルの配置中だけ一般ユーザーに書き込みを許可する。
# 生成後は、下の処理で他の /opt 配下とともに root 所有・読み取り専用へ戻す。
USER root
RUN install -d -m 0755 -o "${USER_NAME}" -g "${USER_NAME}" "${AGENT_BROWSER_SKILLS_DIR}"
USER ${USER_NAME}

COPY --chown=${USER_NAME}:${USER_NAME} ai/opt/rulesync /opt/rulesync
COPY --chown=${USER_NAME}:${USER_NAME} ai/opt/agent-browser-skills /opt/agent-browser-skills

WORKDIR /opt/agent-browser-skills
RUN set -eu; \
    rulesync install --frozen; \
    cp -a .rulesync/skills/.curated/. "${AGENT_BROWSER_SKILLS_DIR}/"; \
    agent-browser skills get core > /dev/null

WORKDIR /opt/rulesync
RUN set -eu; \
    skill="$(find "$(mise where 'npm:@playwright/cli')" -path '*/skills/playwright-cli/SKILL.md' -print -quit)"; \
    if [ -z "${skill}" ]; then \
      echo "playwright-cli の SKILL.md が見つかりません（パッケージの構成が変わった可能性があります）" >&2; \
      exit 1; \
    fi; \
    mkdir -p .rulesync/skills/playwright-cli; \
    cp "${skill}" .rulesync/skills/playwright-cli/SKILL.md; \
    find_docs_version="$(cat find-docs.version)"; \
    ctx7_version="$(ctx7 --version)"; \
    if [ "${find_docs_version}" != "${ctx7_version}" ]; then \
      echo "find-docs スキル（vendoring、版 ${find_docs_version}）が ctx7（版 ${ctx7_version}）と揃っていません。" >&2; \
      echo "bash scripts/update-find-docs-skill.sh でスキルを作り直してください（PR 上では update-find-docs-skill ワークフローが行います。docs/MAINTAINING.md）。" >&2; \
      exit 1; \
    fi; \
    rulesync install --frozen; \
    rulesync generate --global; \
    test -f "/home/${USER_NAME}/.claude/skills/agent-browser/SKILL.md"; \
    test -f "/home/${USER_NAME}/.claude/skills/playwright-cli/SKILL.md"; \
    test -f "/home/${USER_NAME}/.claude/skills/find-docs/SKILL.md"; \
    test -f "/home/${USER_NAME}/.claude/skills/d-png/SKILL.md"; \
    d-png-cli skill > /dev/null; \
    if grep -qE 'npx ctx7|ctx7@latest|npm install -g' "/home/${USER_NAME}/.claude/skills/find-docs/SKILL.md"; then \
      echo "find-docs/SKILL.md に npx ctx7 / ctx7@latest / npm install -g が残っています（置換漏れ）。" >&2; \
      exit 1; \
    fi

# dev-base で設定した作業ディレクトリに戻す（最終イメージの既定を変えないため）
WORKDIR "/home/${USER_NAME}"

# 生成が済んだら、他の /opt 配下と同じく root 所有・読み取り専用にする。
USER root
RUN chown -R root:root /opt/rulesync /opt/agent-browser-skills /opt/agent-browser /opt/d-png-libraries && \
    chmod -R u=rwX,go=rX /opt/rulesync /opt/agent-browser-skills /opt/agent-browser /opt/d-png-libraries

# イメージが管理するホーム配下の設定の「原本」。
#   各 AI ツールのディレクトリは compose.yml で volume にしており、認証情報や
#   会話履歴がコンテナを作り直しても残る。ただし Docker が named volume へ
#   イメージの中身をコピーするのは volume が空のとき（初回作成時）だけなので、
#   そのままではここで作った設定が初回の版のまま固まり、イメージを更新しても
#   反映されない。原本を /opt に置き、sync-home-defaults で配る。
#   ここに入るのはビルド時点の中身だけ（各ツールの設定ファイルと、rulesync が
#   生成したスキル）。実行時に作られるものは対象にならないため、認証情報や
#   会話履歴は volume 側に残る。
RUN install -d /opt/ai-home-defaults && \
    cp -a "/home/${USER_NAME}/.claude" \
          "/home/${USER_NAME}/.codex" \
          "/home/${USER_NAME}/.copilot" \
          "/home/${USER_NAME}/.kiro" \
          "/home/${USER_NAME}/.gemini" \
          /opt/ai-home-defaults/ && \
    chown -R root:root /opt/ai-home-defaults && \
    chmod -R u=rwX,go=rX /opt/ai-home-defaults

# Kiro CLI は認証情報を ~/.local/share/kiro-cli/data.sqlite3（secret store）に置く。
# ここはイメージには無く実行時に作られるため、そのまま volume にすると root 所有の
# 空ディレクトリになり、ユーザーが書き込めない。先に作っておく。
RUN install -d -o "${USER_NAME}" -g "${USER_NAME}" "/home/${USER_NAME}/.local/share/kiro-cli"

# Context7 CLI（ctx7）は認証情報を ~/.config/context7/credentials.json に置く
# （ctx7 login、または CONTEXT7_API_KEY を使わない場合は作られない）。
# Kiro CLI と同じ理由で、volume にする前に一般ユーザー所有で作っておく。
RUN install -d -o "${USER_NAME}" -g "${USER_NAME}" "/home/${USER_NAME}/.config/context7"

# 1Password のデスクトップアプリは、サインインの状態・設定・SSH エージェントの設定（ssh/agent.toml）を
# ~/.config/1Password に置く。Kiro CLI と同じ理由で、volume にする前に一般ユーザー所有で作っておく
# （保管庫の暗号化された複製も置かれるため、本人以外は読めない 0700 にする）。
RUN install -d -m 0700 -o "${USER_NAME}" -g "${USER_NAME}" "/home/${USER_NAME}/.config/1Password"

USER ${USER_NAME}

# アカウント情報とオンボーディング状態を持つ .claude.json は、既定ではホーム直下
# （~/.claude.json）に置かれ、~/.claude の volume に入らない。CLAUDE_CONFIG_DIR を
# 明示すると ~/.claude/.claude.json になり、volume に含まれる。
# 値は既定の場所と同じ ~/.claude を指しているため、設定やスキルの読み込み先は変わらない。
ENV CLAUDE_CONFIG_DIR="/home/${USER_NAME}/.claude"

# コンテナで共有する D-Bus のセッションバスのアドレス（起動時に start-dbus がこのアドレスで起動する）。
#   未設定だと、Go の D-Bus ライブラリを使うプログラム（keyring にトークンを探しに行く gh など）が、
#   実行のたびに dbus-launch で新しいバスを起動して残し、dbus-daemon が増え続ける。
#   ssh（~/.ssh/environment）・docker exec のシェルとデスクトップ（~/.vnc/xstartup）が同じバスを使う。
#   ビルド中の RUN（Chrome を使う処理など）の D-Bus の挙動を変えないよう、ステージの最後で設定する。
#   値は unix:path=/... の単純な形にする（理由は start-dbus を参照）。
ENV DBUS_SESSION_BUS_ADDRESS="unix:path=/home/${USER_NAME}/.local/state/ai-dbus/bus"

CMD ["sleep", "infinity"]

###########################################################################
# user:
#   作業者(あなた)の環境。sudo(パスワード関門) を持ち、AWS認証情報を扱う側。
#   ai コンテナへは ssh（ai コマンド）で入る。docker.sock は持たない
#   （ビルドなどで悪意あるスクリプトが動いても、ホストの Docker を操作させないため。
#     コンテナの操作はホストで行う）。
#   ai コンテナのデスクトップをホストへ転送する ai-desktop（aid）も持つ。
###########################################################################
FROM dev-base AS user
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# 【ビルドキャッシュのための順序】
#   利用者ごとに値が変わり得るビルド引数（USER_PASS）は、ステージの最後で宣言・使用する。
#   ARG は宣言以降のすべての RUN のキャッシュキーに含まれるため、途中で宣言すると
#   値を変えた利用者は以降の層（mise install / npm ci など）を CI のキャッシュから取得できない。
ARG USER_NAME=dev

# sudo はこの user ステージにのみ導入（攻撃面を ai から排除）
# socat は ai-desktop（aid）が ai コンテナのデスクトップへポートを転送するために使う。
USER root
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        sudo \
        socat && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# sudo はパスワード必須（パスワード自体はステージの最後で設定する）
RUN echo "${USER_NAME} ALL=(ALL:ALL) ALL" > "/etc/sudoers.d/${USER_NAME}" && \
    chmod 0440 "/etc/sudoers.d/${USER_NAME}" && \
    visudo -c -f "/etc/sudoers.d/${USER_NAME}"

# user 専用のツール定義（global スコープ）。dev-base の system 設定と合成される。
# root 所有・読み取り専用で配置する（パーミッションを明示する理由は dev-base と同じ）。
COPY --chown=root:root user/opt/mise /opt/mise
ENV MISE_GLOBAL_CONFIG_FILE="/opt/mise/config.toml"

# Renovate CLI の定義（package.json / package-lock.json）。
# npm ci はユーザの Node（mise）で実行するため、インストール中だけユーザに書き込ませ、
# 完了後に root 所有・読み取り専用へ戻す。
COPY --chown=root:root user/opt/renovate /opt/renovate

RUN chmod -R u=rwX,go=rX /opt/mise /opt/renovate && \
    chown "${USER_NAME}" /opt/renovate

USER ${USER_NAME}

# -------------------------------------------------------------------
# user 専用ツール（opt/mise/config.toml）と renovate (ローカル確認用。本番運用は GitHub Actions 側)
#   renovate は package-lock.json の integrity で依存を含めて固定し、npm ci で導入する。
#   インストールスクリプトは実行しない（re2 のネイティブ拡張は入らず、Renovate は
#   標準の RegExp にフォールバックする）。
# -------------------------------------------------------------------
RUN mise install && \
    npm ci --prefix /opt/renovate --ignore-scripts --no-audit --no-fund

USER root

# ai コンテナに ssh で入るコマンド（ai）。どのディレクトリからでも実行でき、
# カレントディレクトリと同じ ai コンテナ側のディレクトリで起動する。
COPY --chown=root:root user/usr/local/bin/ai /usr/local/bin/ai

# ai コンテナのデスクトップ（KasmVNC）をホストのブラウザで開くコマンド（ai-desktop / aid）。
COPY --chown=root:root user/usr/local/bin/ai-desktop /usr/local/bin/ai-desktop

# /var/lib/ai-ssh/{client,host} は ai コマンドが ssh の鍵を受け渡す volume のマウント先
# （compose.yml。権限を 0777 にする理由は ai ステージの ssh サーバーの説明を参照）。

RUN chown -R root:root /opt/renovate && \
    chmod -R u=rwX,go=rX /opt/renovate && \
    chmod 0755 /usr/local/bin/ai /usr/local/bin/ai-desktop && \
    ln -s ai-desktop /usr/local/bin/aid && \
    ln -s /opt/renovate/node_modules/.bin/renovate /usr/local/bin/renovate && \
    install -d -m 0755 /var/lib/ai-ssh && \
    install -d -m 0777 /var/lib/ai-ssh/client /var/lib/ai-ssh/host

# user 用の home 初期ファイル
COPY --chown=${USER_NAME}:${USER_NAME} user/home-config/ "/home/${USER_NAME}"

# -------------------------------------------------------------------
# sudo のパスワード（利用者ごとに変わるため最後の層で設定する）
# -------------------------------------------------------------------
ARG USER_PASS=dev
RUN echo "${USER_NAME}:${USER_PASS}" | /usr/sbin/chpasswd

# USER の値は引用符で囲まない。Dev Containers CLI は Feature を適用する際、
# 最後の USER からユーザー名を引用符ごと取り出すため、"dev" という存在しない
# ユーザーで起動しようとして失敗する（unable to find user "dev"）。
USER ${USER_NAME}
RUN renovate --version
