# playwright-cli

[English README](./README.md)

SKILLS に対応した Playwright CLI です。

### Playwright CLI と Playwright MCP の違い

このパッケージは、Playwright を CLI から利用するためのインターフェースを提供します。**コーディングエージェント**を使う場合に特に適しています。

- **CLI**: 最近の**コーディングエージェント**は、MCP よりも SKILL として公開された CLI ベースのワークフローを好む傾向があります。CLI 呼び出しはトークン効率が高く、大きなツールスキーマや冗長なアクセシビリティツリーをモデルのコンテキストに読み込む必要がないためです。エージェントは、簡潔で目的特化のコマンドで行動できます。これにより、ブラウザ自動化・大規模コードベース・テスト・推論を限られたコンテキストウィンドウ内で両立する必要がある高スループットなコーディングエージェントに、CLI + SKILLS はより適しています。

- **MCP**: MCP は、永続状態・豊富な内部情報の参照・ページ構造に対する反復的推論が有効な、特化したエージェントループで引き続き有用です。たとえば探索的自動化、自己修復テスト、継続的なブラウザコンテキスト維持がトークンコストより重要な長時間の自律ワークフローなどです。詳しくは [Playwright MCP](https://github.com/microsoft/playwright-mcp) を参照してください。

### 主な機能

- **トークン効率が高い**。ページデータを LLM に強制的に渡しません。

### 必要要件
- Node.js 18 以上
- Claude Code、GitHub Copilot、またはその他のコーディングエージェント

## はじめに

## インストール

```bash
npm install -g @playwright/cli@latest
playwright-cli --help
```

### スキルのインストール

Claude Code、GitHub Copilot などはローカルにインストールされたスキルを利用します。

プロジェクトのルートディレクトリで次のコマンドを実行してください。

```bash
playwright-cli install --skills
```

### スキルなしでの利用

エージェントに CLI を直接使わせることもできます。`playwright-cli --help` からスキル情報を自力で読み取ります。

```
Test the "add todo" flow on https://demo.playwright.dev/todomvc using playwright-cli.
Check playwright-cli --help for available commands.
```

## デモ

```
> Use playwright skills to test https://demo.playwright.dev/todomvc/.
  Take screenshots for all successful and failing scenarios. 
```

エージェントはコマンドを実行しますが、手動で操作できないわけではありません。

```
playwright-cli open https://demo.playwright.dev/todomvc/ --headed
playwright-cli type "Buy groceries"
playwright-cli press Enter
playwright-cli type "Water flowers"
playwright-cli press Enter
playwright-cli check e21
playwright-cli check e35
playwright-cli screenshot
```

## ヘッド付きモード

Playwright CLI はデフォルトでヘッドレス動作です。ブラウザ画面を表示したい場合は、`open` に `--headed` を渡します。

```bash
playwright-cli open https://playwright.dev --headed
```

## セッション

Playwright CLI はデフォルトで専用の永続プロファイルを使用します。
つまり、Cookie やその他のストレージ状態は呼び出し間で保持されます。
セッションを使うことで、プロジェクトごとに別々のブラウザインスタンスを使い分けることができます。

次の例では、分離されたプロファイルを持つ 2 つのブラウザが利用可能になります。
特定のブラウザに対してコマンドを送るには `-s=` を付けて実行します。

```bash
playwright-cli open https://playwright.dev
playwright-cli -s=example open https://example.com
playwright-cli list
```

コーディングエージェントを `PLAYWRIGHT_CLI_SESSION` 環境変数付きで実行することもできます。

```bash
PLAYWRIGHT_CLI_SESSION=todo-app claude .
```

または、呼び出し時に `-s=` を先頭に付けるよう指示してください。

セッション管理コマンド:

```bash
playwright-cli list                     # すべてのセッションを一覧表示
playwright-cli close-all                # すべてのブラウザを閉じる
playwright-cli kill-all                 # すべてのブラウザプロセスを強制終了
```

<!-- BEGIN GENERATED CLI HELP -->

## コマンド

### Core

```bash
playwright-cli open [url]               # open browser, optionally navigate to url
playwright-cli goto <url>               # navigate to a url
playwright-cli close                    # close the page
playwright-cli type <text>              # type text into editable element
playwright-cli click <ref> [button]     # perform click on a web page
playwright-cli dblclick <ref> [button]  # perform double click on a web page
playwright-cli fill <ref> <text>        # fill text into editable element
playwright-cli drag <startRef> <endRef> # perform drag and drop between two elements
playwright-cli hover <ref>              # hover over element on page
playwright-cli select <ref> <val>       # select an option in a dropdown
playwright-cli upload <file>            # upload one or multiple files
playwright-cli check <ref>              # check a checkbox or radio button
playwright-cli uncheck <ref>            # uncheck a checkbox or radio button
playwright-cli snapshot                 # capture page snapshot to obtain element ref
playwright-cli snapshot --filename=f    # save snapshot to specific file
playwright-cli eval <func> [ref]        # evaluate javascript expression on page or element
playwright-cli dialog-accept [prompt]   # accept a dialog
playwright-cli dialog-dismiss           # dismiss a dialog
playwright-cli resize <w> <h>           # resize the browser window
```

### Navigation

```bash
playwright-cli go-back                  # go back to the previous page
playwright-cli go-forward               # go forward to the next page
playwright-cli reload                   # reload the current page
```

### Keyboard

```bash
playwright-cli press <key>              # press a key on the keyboard, `a`, `arrowleft`
playwright-cli keydown <key>            # press a key down on the keyboard
playwright-cli keyup <key>              # press a key up on the keyboard
```

### Mouse

```bash
playwright-cli mousemove <x> <y>        # move mouse to a given position
playwright-cli mousedown [button]       # press mouse down
playwright-cli mouseup [button]         # press mouse up
playwright-cli mousewheel <dx> <dy>     # scroll mouse wheel
```

### Save as

```bash
playwright-cli screenshot [ref]         # screenshot of the current page or element
playwright-cli screenshot --filename=f  # save screenshot with specific filename
playwright-cli pdf                      # save page as pdf
playwright-cli pdf --filename=page.pdf  # save pdf with specific filename
```

### Tabs

```bash
playwright-cli tab-list                 # list all tabs
playwright-cli tab-new [url]            # create a new tab
playwright-cli tab-close [index]        # close a browser tab
playwright-cli tab-select <index>       # select a browser tab
```

### Storage

```bash
playwright-cli state-save [filename]    # save storage state
playwright-cli state-load <filename>    # load storage state

# Cookies
playwright-cli cookie-list [--domain]   # list cookies
playwright-cli cookie-get <name>        # get a cookie
playwright-cli cookie-set <name> <val>  # set a cookie
playwright-cli cookie-delete <name>     # delete a cookie
playwright-cli cookie-clear             # clear all cookies

# LocalStorage
playwright-cli localstorage-list        # list localStorage entries
playwright-cli localstorage-get <key>   # get localStorage value
playwright-cli localstorage-set <k> <v> # set localStorage value
playwright-cli localstorage-delete <k>  # delete localStorage entry
playwright-cli localstorage-clear       # clear all localStorage

# SessionStorage
playwright-cli sessionstorage-list      # list sessionStorage entries
playwright-cli sessionstorage-get <k>   # get sessionStorage value
playwright-cli sessionstorage-set <k> <v> # set sessionStorage value
playwright-cli sessionstorage-delete <k>  # delete sessionStorage entry
playwright-cli sessionstorage-clear     # clear all sessionStorage
```

### Network

```bash
playwright-cli route <pattern> [opts]   # mock network requests
playwright-cli route-list               # list active routes
playwright-cli unroute [pattern]        # remove route(s)
```

### DevTools

```bash
playwright-cli console [min-level]      # list console messages
playwright-cli network                  # list all network requests since loading the page
playwright-cli run-code <code>          # run playwright code snippet
playwright-cli tracing-start            # start trace recording
playwright-cli tracing-stop             # stop trace recording
playwright-cli video-start              # start video recording
playwright-cli video-stop [filename]    # stop video recording
```

### Install

```bash
playwright-cli install --skills         # install skills
playwright-cli install-browser          # install browser
```

### Configuration

```bash
playwright-cli config [options]         # configure session settings
playwright-cli open --browser=chrome    # use specific browser
playwright-cli open --extension         # connect via browser extension
playwright-cli open --persistent        # use persistent profile
playwright-cli open --profile=<path>    # use custom profile directory
playwright-cli open --config=file.json  # use config file
playwright-cli close                    # close the browser
playwright-cli delete-data              # delete user data for default session
```

### Sessions

```bash
playwright-cli -s=name <cmd>            # run command in named session
playwright-cli -s=name close            # stop a named browser
playwright-cli -s=name delete-data      # delete user data for named browser
playwright-cli list                     # list all sessions
playwright-cli close-all                # close all browsers
playwright-cli kill-all                 # forcefully kill all browser processes
```
<!-- END GENERATED CLI HELP -->

## 設定ファイル

Playwright CLI は JSON 設定ファイルで構成できます。設定ファイルは `--config` オプションで指定します。

```bash
playwright-cli --config path/to/config.json open example.com
```

デフォルトでは `playwright-cli.json` から設定を読み込むため、毎回指定する必要はありません。

<details>
<summary>設定ファイルのスキーマ</summary>

```typescript
{
  /**
   * The browser to use.
   */
  browser?: {
    /**
     * The type of browser to use.
     */
    browserName?: 'chromium' | 'firefox' | 'webkit';

    /**
     * Keep the browser profile in memory, do not save it to disk.
     */
    isolated?: boolean;

    /**
     * Path to a user data directory for browser profile persistence.
     * Temporary directory is created by default.
     */
    userDataDir?: string;

    /**
     * Launch options passed to
     * @see https://playwright.dev/docs/api/class-browsertype#browser-type-launch-persistent-context
     *
     * This is useful for settings options like `channel`, `headless`, `executablePath`, etc.
     */
    launchOptions?: playwright.LaunchOptions;

    /**
     * Context options for the browser context.
     *
     * This is useful for settings options like `viewport`.
     */
    contextOptions?: playwright.BrowserContextOptions;

    /**
     * Chrome DevTools Protocol endpoint to connect to an existing browser instance in case of Chromium family browsers.
     */
    cdpEndpoint?: string;

    /**
     * CDP headers to send with the connect request.
     */
    cdpHeaders?: Record<string, string>;

    /**
     * Timeout in milliseconds for connecting to CDP endpoint. Defaults to 30000 (30 seconds). Pass 0 to disable timeout.
     */
    cdpTimeout?: number;

    /**
     * Remote endpoint to connect to an existing Playwright server.
     */
    remoteEndpoint?: string;

    /**
     * Paths to TypeScript files to add as initialization scripts for Playwright page.
     */
    initPage?: string[];

    /**
     * Paths to JavaScript files to add as initialization scripts.
     * The scripts will be evaluated in every page before any of the page's scripts.
     */
    initScript?: string[];
  },

  /**
   * If specified, saves the Playwright video of the session into the output directory.
   */
  saveVideo?: {
    width: number;
    height: number;
  };

  /**
   * The directory to save output files.
   */
  outputDir?: string;

  /**
   * Whether to save snapshots, console messages, network logs and other session logs to a file or to the standard output. Defaults to "stdout".
   */
  outputMode?: 'file' | 'stdout';

  console?: {
    /**
     * The level of console messages to return. Each level includes the messages of more severe levels. Defaults to "info".
     */
    level?: 'error' | 'warning' | 'info' | 'debug';
  },

  network?: {
    /**
     * List of origins to allow the browser to request. Default is to allow all. Origins matching both `allowedOrigins` and `blockedOrigins` will be blocked.
     */
    allowedOrigins?: string[];

    /**
     * List of origins to block the browser to request. Origins matching both `allowedOrigins` and `blockedOrigins` will be blocked.
     */
    blockedOrigins?: string[];
  };

  /**
   * Specify the attribute to use for test ids, defaults to "data-testid".
   */
  testIdAttribute?: string;

  timeouts?: {
    /*
     * Configures default action timeout: https://playwright.dev/docs/api/class-page#page-set-default-timeout. Defaults to 5000ms.
     */
    action?: number;

    /*
     * Configures default navigation timeout: https://playwright.dev/docs/api/class-page#page-set-default-navigation-timeout. Defaults to 60000ms.
     */
    navigation?: number;
  };

  /**
   * Whether to allow file uploads from anywhere on the file system.
   * By default (false), file uploads are restricted to paths within the MCP roots only.
   */
  allowUnrestrictedFileAccess?: boolean;

  /**
   * Specify the language to use for code generation.
   */
  codegen?: 'typescript' | 'none';
}
```

</details>

<details>
<summary>環境変数による設定</summary>

| 環境変数 |
|-------------|
| `PLAYWRIGHT_MCP_ALLOWED_HOSTS` このサーバーが提供を許可されるホストのカンマ区切りリスト。デフォルトはサーバーがバインドしているホスト。`*` を渡すとホストチェックを無効化。 |
| `PLAYWRIGHT_MCP_ALLOWED_ORIGINS` ブラウザがリクエストを許可される「信頼済み」オリジンのセミコロン区切りリスト。デフォルトはすべて許可。重要: これはセキュリティ境界にはならず、リダイレクトにも影響しない。 |
| `PLAYWRIGHT_MCP_ALLOW_UNRESTRICTED_FILE_ACCESS` ワークスペースルート外のファイルへのアクセスを許可。`file://` URL への無制限アクセスも許可。デフォルトではファイルアクセスはワークスペースルート（未設定時は cwd）内に制限され、`file://` への遷移はブロック。 |
| `PLAYWRIGHT_MCP_BLOCKED_ORIGINS` ブラウザからのリクエストをブロックするオリジンのセミコロン区切りリスト。ブロックリストは許可リストより先に評価。許可リストなしで使う場合、ブロック対象以外は許可。重要: これはセキュリティ境界にはならず、リダイレクトにも影響しない。 |
| `PLAYWRIGHT_MCP_BLOCK_SERVICE_WORKERS` Service Worker をブロック。 |
| `PLAYWRIGHT_MCP_BROWSER` 使用するブラウザまたは Chrome チャンネル。指定可能: chrome, firefox, webkit, msedge。 |
| `PLAYWRIGHT_MCP_CAPS` 有効化する追加機能のカンマ区切りリスト。指定可能: vision, pdf。 |
| `PLAYWRIGHT_MCP_CDP_ENDPOINT` 接続先 CDP エンドポイント。 |
| `PLAYWRIGHT_MCP_CDP_HEADER` 接続リクエストに送る CDP ヘッダー（複数指定可）。 |
| `PLAYWRIGHT_MCP_CODEGEN` コード生成に使う言語。指定可能: `typescript`, `none`。デフォルトは `typescript`。 |
| `PLAYWRIGHT_MCP_CONFIG` 設定ファイルへのパス。 |
| `PLAYWRIGHT_MCP_CONSOLE_LEVEL` 返すコンソールメッセージのレベル: `error`, `warning`, `info`, `debug`。上位レベルはより重大なメッセージを含む。 |
| `PLAYWRIGHT_MCP_DEVICE` エミュレートするデバイス（例: `iPhone 15`）。 |
| `PLAYWRIGHT_MCP_EXECUTABLE_PATH` ブラウザ実行ファイルへのパス。 |
| `PLAYWRIGHT_MCP_EXTENSION` 実行中ブラウザインスタンスに接続（Edge/Chrome のみ）。`Playwright MCP Bridge` 拡張機能が必要。 |
| `PLAYWRIGHT_MCP_GRANT_PERMISSIONS` ブラウザコンテキストに付与する権限のリスト（例: `geolocation`, `clipboard-read`, `clipboard-write`）。 |
| `PLAYWRIGHT_MCP_HEADLESS` ヘッドレスモードで実行（デフォルトはヘッド付き）。 |
| `PLAYWRIGHT_MCP_HOST` サーバーをバインドするホスト。デフォルトは localhost。全インターフェースにバインドするには `0.0.0.0`。 |
| `PLAYWRIGHT_MCP_IGNORE_HTTPS_ERRORS` HTTPS エラーを無視。 |
| `PLAYWRIGHT_MCP_INIT_PAGE` Playwright の page オブジェクト上で評価する TypeScript ファイルのパス。 |
| `PLAYWRIGHT_MCP_INIT_SCRIPT` 初期化スクリプトとして追加する JavaScript ファイルのパス。ページ内のあらゆるスクリプトより前に評価される。複数指定可。 |
| `PLAYWRIGHT_MCP_ISOLATED` ブラウザプロファイルをメモリ内に保持し、ディスク保存しない。 |
| `PLAYWRIGHT_MCP_IMAGE_RESPONSES` クライアントへ画像レスポンスを送るかどうか。`allow` または `omit`。デフォルトは `allow`。 |
| `PLAYWRIGHT_MCP_NO_SANDBOX` 通常サンドボックス対象のすべてのプロセスタイプでサンドボックスを無効化。 |
| `PLAYWRIGHT_MCP_OUTPUT_DIR` 出力ファイル保存ディレクトリのパス。 |
| `PLAYWRIGHT_MCP_OUTPUT_MODE` スナップショット・コンソールメッセージ・ネットワークログをファイル保存するか標準出力へ出すか。`file` または `stdout`。デフォルトは `stdout`。 |
| `PLAYWRIGHT_MCP_PORT` SSE トランスポートの待受ポート。 |
| `PLAYWRIGHT_MCP_PROXY_BYPASS` プロキシをバイパスするドメインのカンマ区切りリスト（例: `.com,chromium.org,.domain.com`）。 |
| `PLAYWRIGHT_MCP_PROXY_SERVER` プロキシサーバー指定（例: `http://myproxy:3128` または `socks5://myproxy:8080`）。 |
| `PLAYWRIGHT_MCP_SAVE_SESSION` Playwright MCP セッションを出力ディレクトリに保存するか。 |
| `PLAYWRIGHT_MCP_SAVE_TRACE` Playwright Trace を出力ディレクトリに保存するか。 |
| `PLAYWRIGHT_MCP_SAVE_VIDEO` セッション動画を出力ディレクトリに保存するか（例: `--save-video=800x600`）。 |
| `PLAYWRIGHT_MCP_SECRETS` dotenv 形式でシークレットを含むファイルへのパス。 |
| `PLAYWRIGHT_MCP_SHARED_BROWSER_CONTEXT` 接続されたすべての HTTP クライアント間で同一ブラウザコンテキストを再利用。 |
| `PLAYWRIGHT_MCP_SNAPSHOT_MODE` レスポンス用スナップショット取得時のモード。`incremental`, `full`, `none`。デフォルトは `incremental`。 |
| `PLAYWRIGHT_MCP_STORAGE_STATE` 分離セッション用ストレージステートファイルのパス。 |
| `PLAYWRIGHT_MCP_TEST_ID_ATTRIBUTE` test id に使う属性名。デフォルトは `data-testid`。 |
| `PLAYWRIGHT_MCP_TIMEOUT_ACTION` アクションタイムアウト（ミリ秒）。デフォルトは 5000ms。 |
| `PLAYWRIGHT_MCP_TIMEOUT_NAVIGATION` ナビゲーションタイムアウト（ミリ秒）。デフォルトは 60000ms。 |
| `PLAYWRIGHT_MCP_USER_AGENT` ユーザーエージェント文字列を指定。 |
| `PLAYWRIGHT_MCP_USER_DATA_DIR` ユーザーデータディレクトリのパス。未指定時は一時ディレクトリを作成。 |
| `PLAYWRIGHT_MCP_VIEWPORT_SIZE` ブラウザ表示領域サイズ（ピクセル）を指定（例: `1280x720`）。 |
</details>

## 具体的なタスク

インストールされるスキルには、よくあるタスク向けの詳細なリファレンスガイドが含まれます。

* **リクエストモッキング** — ネットワークリクエストをインターセプトしてモック
* **Playwright コード実行** — 任意の Playwright スクリプトを実行
* **ブラウザセッション管理** — 複数ブラウザセッションを管理
* **ストレージ状態（Cookie、localStorage）** — ブラウザ状態の保存と復元
* **テスト生成** — 操作内容から Playwright テストを生成
* **トレース** — 実行トレースの記録と解析
* **動画記録** — ブラウザセッション動画を保存
