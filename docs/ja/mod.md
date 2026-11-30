---
url: /ja/mod.md
---
# `x <mod>`

> Functional modules provided by X-CMD, invoked using the `x <mod>`, For more information [get-started](/ja/mod/get-started.md)

## Modules

### AI & Agent 🌟

- [x claw 🔥](/ja/mod/claw.md): x-cmd AI メッセージボット
- [x agent 🔥](/ja/mod/agent.md): x-cmd AI エージェント統合ツール
- [x skill0 🔥](/ja/mod/skill0.md): シードスキルのコレクションと管理ツール: 手法とベストプラクティスで LLM のポテンシャルを引き出す
- [x skill](/ja/mod/skill.md): Skill 管理
- [x repo](/ja/mod/repo.md): コードリポジトリマネージャー（エージェント間共有）
- [x abox](/ja/mod/abox.md): AI Agent Box - Docker コンテナ管理モジュール
- [x slash](/ja/mod/slash.md): Agent Slash Command マネージャー
- [x ask](/ja/mod/ask.md): AI 質問応答アシスタント
- [x gram](/ja/mod/gram.md): すべてのエージェントプロセスを強制終了し、メモリデータをアーカイブして元のファイルを消去します。
- [x whisper](/ja/mod/whisper.md): whisper.cpp 用の拡張モジュール
- [x claude](/ja/mod/claude.md): Claude Code 用の強化コマンドラインモジュール
- [x codex](/ja/mod/codex.md): Codex 向けの拡張コマンドラインモジュール
- [x openai](/ja/mod/openai.md): OpenAI API を統合し、ChatGPT との会話、テキスト生成、画像生成、音声変換など powerful な AI 機能を提供します
- [x gemini](/ja/mod/gemini.md): Gemini AI モデルを使う
- [x deepseek](/ja/mod/deepseek.md): DeepSeek AI モデルを使用する
- [x moonshot](/ja/mod/moonshot.md): Moonshot が提供する AI サービスを利用する。Moonshot の大規模言語モデルは Kimi と呼ばれている
- [x kimi](/ja/mod/kimi.md): kimi-cli 用の強化コマンドラインモジュール
- [x zhipu](/ja/mod/zhipu.md): Zhipu AI モデルを使用
- [x doubao](/ja/mod/doubao.md): Volcano Ark プラットフォーム経由で Doubao 大規模言語モデルにアクセス
- [x mistral](/ja/mod/mistral.md): Mistral が提供する AI サービスを利用する
- [x grok](/ja/mod/grok.md): xAI grok モデルを使う
- [x clawhub](/ja/mod/clawhub.md): ClawHub スキルマーケットプレイス クライアント
- [x openclaw](/ja/mod/openclaw.md): OpenClaw 向けのコマンドライン拡張モジュール
- [x crush](/ja/mod/crush.md): crush 向けの強化コマンドラインモジュール
- [x aider](/ja/mod/aider.md): aider 向けの拡張コマンドラインモジュール
- [x lms](/ja/mod/lms.md): LM Studio コマンドライン
- [x llmf](/ja/mod/llmf.md): llamafile に基づく依存関係ゼロのローカル LLM ランナー
- [x ollama](/ja/mod/ollama.md): Ollama のコマンドラインクライアントツール。ローカルで大規模言語モデルを実行するためのオープンソースフレームワークです。
- [x writer](/ja/mod/writer.md): AI テキスト処理モジュール
- [x jina](/ja/mod/jina.md): jina.ai 用の CLI。ウェブサイトのコンテンツ取得、ベクトルデータの生成などを提供します。
- [x buse](/ja/mod/buse.md): browser-use 用の拡張モジュール
- [x openspec](/ja/mod/openspec.md): openspec コマンドの拡張機能
- [x speckit](/ja/mod/speckit.md): Spec Kit 用の拡張モジュール

### 標準ライブラリ

- [x tailer](/ja/mod/tailer.md): メッセージキューのテール
- [x service](/ja/mod/service.md): システムサービスマネージャー
- [x worker](/ja/mod/worker.md): ワーカープロセスマネージャー
- [x sudo](/ja/mod/sudo.md): ユーザーの PATH と環境変数を保持したまま、権限を上げてコマンドを実行する
- [x os](/ja/mod/os.md): オペレーティングシステムの情報
- [x is](/ja/mod/is.md): 値が期待どおりかを確認する
- [x tmp](/ja/mod/tmp.md): 一時ファイルとディレクトリマネージャー
- [x ccmd](/ja/mod/ccmd.md): コマンド結果キャッシュ
- [x tee](/ja/mod/tee.md): 出力をファイルと標準出力にリダイレクトする（終了コードを保持）
- [x str](/ja/mod/str.md): 文字列操作ツール
- [x rand](/ja/mod/rand.md): ランダムデータジェネレーター
- [x uuid](/ja/mod/uuid.md): UUID ジェネレーター
- [x assert](/ja/mod/assert.md): テストのアサーションモジュール - 期待される動作を検証
- [x date](/ja/mod/date.md): 日付と時刻
- [x cron](/ja/mod/cron.md): cron ジョブスケジューラ
- [x epoch](/ja/mod/epoch.md): Unix エポック時刻のユーティリティ
- [x humantime](/ja/mod/humantime.md): 人間可読な時間への変換
- [x timeout](/ja/mod/timeout.md): 時間制限付きでコマンドを実行する
- [x tmo](/ja/mod/tmo.md): タイムアウト付きでコマンドを実行する
- [x sleep](/ja/mod/sleep.md): スリープとタスクのスケジュール
- [x fsiter](/ja/mod/fsiter.md): ファイルシステムのイテレータと検索ツール
- [x seq](/ja/mod/seq.md): 数列を出力または処理する
- [x cutt](/ja/mod/cutt.md): cut に似ており、表形式のデータ入力から出力する行と列の範囲を選択するために使用されます
- [x line](/ja/mod/line.md): 行指向の場面のための関数
- [x column](/ja/mod/column.md): テーブル整列ツール
- [x bakman](/ja/mod/bakman.md): バックアップマネージャー
- [x root](/ja/mod/root.md): x-cmd ルートディレクトリの管理
- [x shortcut](/ja/mod/shortcut.md): シェル横断エイリアスマネージャー
- [x notify](/ja/mod/notify.md): システム通知を送信する

### ターミナル最適化

- [x theme](/ja/mod/theme.md): ターミナルのコマンドラインプロンプトのテーマを変更する
- [x tmux](/ja/mod/tmux.md): 強化された tmux コマンド
- [x advise](/ja/mod/advise.md): advise jso に基づくコマンド補完を生成する
- [x starship](/ja/mod/starship.md): starship のために設計された拡張モジュール
- [x ohmyposh](/ja/mod/ohmyposh.md): oh-my-posh 向けに設計された拡張モジュール
- [x font](/ja/mod/font.md): フォントツールキット
- [x cd](/ja/mod/cd.md): 強化版 cd コマンド
- [x hotkey](/ja/mod/hotkey.md): ホットキーに紐づくウィジェットを管理
- [x colr](/ja/mod/colr.md): カラーファインダー
- [x pick](/ja/mod/pick.md): ターミナルで動作する対話型 GREP ツール
- [x cowsay](/ja/mod/cowsay.md): ASCII アート画像モジュール

### OS 管理

- [x termux](/ja/mod/termux.md): Termux Android 環境
- [x mac](/ja/mod/mac.md): macOS のユーティリティ
- [x ps](/ja/mod/ps.md): プロセスを表示
- [x neo](/ja/mod/neo.md): ASCII アートのロゴ付きでシステム情報を表示する (neofetch 風)
- [x top](/ja/mod/top.md): インタラクティブなUIを備えたプロセスビューア
- [x btop](/ja/mod/btop.md): システムリソースモニター
- [x htop](/ja/mod/htop.md): htop 用の拡張モジュール
- [x id](/ja/mod/id.md): ユーザー識別情報を表示する
- [x uname](/ja/mod/uname.md): システム情報を表示する
- [x sysctl](/ja/mod/sysctl.md): sysctl 用の拡張モジュール
- [x uptime](/ja/mod/uptime.md): システムの稼働時間とロード平均を表示する
- [x kill](/ja/mod/kill.md): kill コマンドの拡張
- [x last](/ja/mod/last.md): ユーザーのログイン履歴を表示する
- [x pb](/ja/mod/pb.md): クロスプラットフォームのクリップボードツール

### ハードウェア

- [x hw](/ja/mod/hw.md): ハードウェア周辺機器の概要
- [x free](/ja/mod/free.md): メモリ使用状況を表示
- [x cpu](/ja/mod/cpu.md): CPU 情報、統計、検出
- [x gpu](/ja/mod/gpu.md): GPU の情報、統計、ディスプレイの詳細
- [x df](/ja/mod/df.md): ディスク容量の使用状況を表示
- [x smart](/ja/mod/smart.md): smartctl コマンドの拡張
- [x ncdu](/ja/mod/ncdu.md): ncdu 用の拡張モジュール
- [x disk](/ja/mod/disk.md): ディスク情報、ファイルシステムの使用率、パーティション一覧
- [x wifi](/ja/mod/wifi.md): WiFi インターフェース情報、ネットワークスキャン、接続管理
- [x usb](/ja/mod/usb.md): USB デバイス情報と一覧
- [x display](/ja/mod/display.md): ディスプレイの 情報と状態を 監視

### ファイル/ストレージ

- [x zuz](/ja/mod/zuz.md): ファイルの圧縮・展開と、ファイル内容の表示
- [x ls](/ja/mod/ls.md): 強化された ls コマンド
- [x ll](/ja/mod/ll.md): リスト情報
- [x lsof](/ja/mod/lsof.md): lsof の拡張モジュール
- [x path](/ja/mod/path.md): コマンドラインで PATH 変数を管理する
- [x stat](/ja/mod/stat.md): ファイルまたはファイルシステムの状態を表示する
- [x facl](/ja/mod/facl.md): ファイルアクセス制御リスト (ACL) を取得する

### ネットワーク

- [x gg](/ja/mod/gg.md): Google Gemini AI 検索ツール
- [x ping](/ja/mod/ping.md): ping 用の拡張モジュール
- [x tping](/ja/mod/tping.md): TCPポートにping
- [x hi](/ja/mod/hi.md): HTTP 情報を出力する
- [x ip](/ja/mod/ip.md): IP アドレスを問い合わせる
- [x arp](/ja/mod/arp.md): ARP テーブルを取得する
- [x dns](/ja/mod/dns.md): DNS ユーティリティ
- [x nets](/ja/mod/nets.md): netstat の拡張モジュール
- [x host](/ja/mod/host.md): /etc/hosts ファイルを基にしたホストテーブルの管理
- [x hostname](/ja/mod/hostname.md): システムのホスト名管理
- [x route](/ja/mod/route.md): ルーティングテーブルを取得する
- [x proxy](/ja/mod/proxy.md): プロキシを設定するためのツール

### XaaS

- [x ossinsight](/ja/mod/ossinsight.md): ossinsight の CLI
- [x umami](/ja/mod/umami.md): umami の CLI
- [x mirror](/ja/mod/mirror.md): 開発用のミラーソースを設定する
- [x hub](/ja/mod/hub.md): スクリプトを安全にクラウドへアップロード、保管、共有する
- [x ws](/ja/mod/ws.md): ワークスペース管理ツール

### 情報

- [x tldr](/ja/mod/tldr.md): コンソールコマンド用の共同チートシート
- [x tlfz](/ja/mod/tlfz.md): TLDR FZF - fzf を使った対話的 TLDR ブラウザ
- [x man](/ja/mod/man.md): 拡張版 man コマンド
- [x mankier](/ja/mod/mankier.md): ManKier の man ページを検索・閲覧する
- [x cht](/ja/mod/cht.md): 開発者向けチートシート
- [x dbnomics](/ja/mod/dbnomics.md): DBnomics 経済データ API クライアント
- [x hn](/ja/mod/hn.md): コマンドラインの対話型テーブルインターフェースで Hacker News を閲覧
- [x se](/ja/mod/se.md): Stack Exchange を検索・閲覧する
- [x wkp](/ja/mod/wkp.md): ウィキペディアを検索し、要約を取得する
- [x ddgo](/ja/mod/ddgo.md): インターネット検索エンジン DuckDuckGo の CLI
- [x rfc](/ja/mod/rfc.md): RFC ドキュメントのために設計されたモジュール
- [x gtb](/ja/mod/gtb.md): グーテンベルク・プロジェクトで書籍を検索・閲覧する
- [x coin](/ja/mod/coin.md): 暗号資産マーケットビューア (CoinPaprika データソース)
- [x coincap](/ja/mod/coincap.md): CoinCap 暗号資産マーケットプラットフォームビューアー
- [x ascii](/ja/mod/ascii.md): ASCII に関するタスクを扱う
- [x wttr](/ja/mod/wttr.md): 天気を確認する
- [x emoji](/ja/mod/emoji.md): 絵文字を一覧表示
- [x hua](/ja/mod/hua.md): 中国詩リーダー

### カレンダー

- [x ccal](/ja/mod/ccal.md): 中国农历
- [x gcal](/ja/mod/gcal.md): GNU gcal カレンダーユーティリティ用の拡張モジュール
- [x cal](/ja/mod/cal.md): 既定でグレゴリオ暦を使用する、より優れた cal コマンド

### データ処理

- [x jq](/ja/mod/jq.md): jq 向けの拡張モジュール
- [x yq](/ja/mod/yq.md): yq 用の拡張モジュール
- [x sed](/ja/mod/sed.md): sed 向けの強化モジュール
- [x sd](/ja/mod/sd.md): sd 用の拡張モジュール
- [x grep](/ja/mod/grep.md): 対話機能を備えたパターン検索
- [x rg](/ja/mod/rg.md): rg 向けの拡張モジュール
- [x find](/ja/mod/find.md): AIエージェント向けのfindのシェルラッパ。デフォルトでノイズディレクトリを除外します。除外は3つの観点（隠しディレクトリ、プロジェクトノイズ、HOME配下のプラットフォームディレクトリ）で管理されます。
- [x bfind](/ja/mod/bfind.md): デフォルトの剪枝を行う BFS ラッパー。浅い階層を優先し、AI エージェント向けに設計

### パッケージ管理

- [x install](/ja/mod/install.md): ソフトウェアやスキルなどをインストールするクロスプラットフォームのインストーラー
- [x uninstall](/ja/mod/uninstall.md): ソフトウェアアンインストーラ
- [x env](/ja/mod/env.md): 環境管理
- [x pkg](/ja/mod/pkg.md): パッケージマネージャー
- [x eget](/ja/mod/eget.md): プロジェクトの公式リポジトリから第一級の実行可能なバイナリを直接取得。最新から過去バージョンまで任意のバージョンに対応。加えて素の名前のワンステップインストール — sudo 不要、中国地域向けの組み込みホスト型アクセラレーション付き
- [x cosmo](/ja/mod/cosmo.md): Cosmopolitan でビルドされたアプリケーションを実行する
- [x asdf](/ja/mod/asdf.md): adsf を強化するために設計されました
- [x pixi](/ja/mod/pixi.md): pixi の拡張モジュール
- [x pkgx](/ja/mod/pkgx.md): pkgx 用の拡張モジュール
- [x apt](/ja/mod/apt.md): apt コマンドの拡張
- [x pacman](/ja/mod/pacman.md): pacman コマンドの拡張
- [x aur](/ja/mod/aur.md): AUR のアプリケーションを検索・閲覧する
- [x paru](/ja/mod/paru.md): paru コマンドの拡張機能
- [x dnf](/ja/mod/dnf.md): dnf コマンドの拡張機能
- [x yum](/ja/mod/yum.md): yum コマンドの拡張機能
- [x brew](/ja/mod/brew.md): Homebrew パッケージマネージャのラッパー
- [x apk](/ja/mod/apk.md): apk コマンドの拡張機能
- [x scoop](/ja/mod/scoop.md): Windows パッケージ管理ツール
- [x choco](/ja/mod/choco.md): オープンソースソフトウェア向けのサードパーティ Windows パッケージマネージャー。
- [x winget](/ja/mod/winget.md): Microsoftが公式にWindowsパッケージマネージャーをリリース

### メッセージ配信

- [x weixin](/ja/mod/weixin.md): WeChat iLink ボット
- [x qywx](/ja/mod/qywx.md): x qywx を使って WXwork のメッセージを送信・受信する。
- [x discord](/ja/mod/discord.md): Discord グループボットを使ってメッセージを送信する
- [x telegram](/ja/mod/telegram.md): Telegram グループボットを使ってメッセージを送信する
- [x feishu](/ja/mod/feishu.md): x feishu を使用して Feishu メッセージを送信します。
- [x dingtalk](/ja/mod/dingtalk.md): Dingtalk グループボットを使用してメッセージを送信する

### マルチメディア

- [x ffmpeg](/ja/mod/ffmpeg.md): マルチメディアの変換・加工・配信
- [x gm](/ja/mod/gm.md): graphicsmagick 向けの強化モジュール
- [x pandoc](/ja/mod/pandoc.md): pandoc の拡張モジュール

### セキュリティと暗号 🌟

- [x keyring](/ja/mod/keyring.md): 暗号化されたローカルメモ — 再利用できる鍵 / 認証情報 / 重要な情報を OS の暗号化管理領域に保存。OS レベルの保護、セッションをまたいで取得可能
- [x cve](/ja/mod/cve.md): x-cmd を基盤とする CVE コマンドラインインターフェースが、curl 経由で x-cmd/cve から CVE インデックスを取得します。
- [x cwe](/ja/mod/cwe.md): x-cmd を裏で動かす CWE コマンドラインインターフェースは、curl 経由で MITRE CWE カタログを取得します。
- [x osv](/ja/mod/osv.md): OSV (Open Source Vulnerabilities) プロジェクトの CLI
- [x scorecard](/ja/mod/scorecard.md): OpenSSF scorecard プロジェクトのために設計されたモジュール
- [x shodan](/ja/mod/shodan.md): shodan のコマンドラインインターフェースは x-cmd により提供されており、主に posix shell、awk、curl を使用しています。
- [x kev](/ja/mod/kev.md): KEV カタログ（既知の悪用された脆弱性）
- [x hash](/ja/mod/hash.md): ファイルまたはパイプ入力の MD5、SHA1、SHA256、SHA384、SHA512 チェックサムを計算する
- [x hashdir](/ja/mod/hashdir.md): ディレクトリの内容のハッシュ値を計算する（すべてのファイルを走査）

### SSH

- [x ssh](/ja/mod/ssh.md): ssh 用の拡張モジュール
- [x cowrie](/ja/mod/cowrie.md): Docker を使って Cowrie をすばやく起動する
- [x endlessh](/ja/mod/endlessh.md): Docker を使って endlessh-go をすばやく起動する
- [x mosh](/ja/mod/mosh.md): mosh の拡張モジュール

### クラウドサービス

- [x bwh](/ja/mod/bwh.md): BandwagonHost VPS マネージャー
- [x gddy](/ja/mod/gddy.md): Godaddy ウェブサイトのコマンドラインマネージメントツール

### Git

- [x gh](/ja/mod/gh.md): コマンドラインから GitHub の作業を管理する
- [x gt](/ja/mod/gt.md): コマンドラインから Gitee を管理する
- [x gl](/ja/mod/gl.md): コマンドラインから GitLab の作業を管理する
- [x tea](/ja/mod/tea.md): コマンドラインから gitea の管理を行う
- [x cb](/ja/mod/cb.md): Codeberg 向けの軽量な CLI
- [x fjo](/ja/mod/fjo.md): コマンドラインから forgejo の作業を管理
- [x git](/ja/mod/git.md): git 用の強化モジュール
- [x gitconfig](/ja/mod/gitconfig.md): Git 設定の管理
- [x githook](/ja/mod/githook.md): Git フックの管理

### コンテナ

- [x docker](/ja/mod/docker.md): 強化された docker コマンド
- [x webtop](/ja/mod/webtop.md): linuxserver/webtop のために設計されたモジュール
- [x sb](/ja/mod/sb.md): 最小限の権限を持つサンドボックスのように、制限された環境でコマンドを安全に実行する
- [x lsio](/ja/mod/lsio.md): linuxserver.io がビルドした Docker イメージの照会用

### Shell

- [x nu](/ja/mod/nu.md): nushell 向けの拡張モジュール
- [x elv](/ja/mod/elv.md): elvish 向けの拡張モジュール
- [x fish](/ja/mod/fish.md): fish シェルを強化するために設計されたモジュール
- [x onsh](/ja/mod/onsh.md): xonsh 向けの拡張モジュール
- [x tcsh](/ja/mod/tcsh.md): tcsh 用の拡張モジュール
- [x pwsh](/ja/mod/pwsh.md): PowerShell コマンドライン管理ツール &lt;unstable&gt;

### エディター

- [x nano](/ja/mod/nano.md): nano コマンドのラッパー。必要に応じて GNU nano を自動的にインストールして使用する
- [x nanorc](/ja/mod/nanorc.md): nano の構文ハイライトと設定

### プログラミング言語

- [x zig](/ja/mod/zig.md): zig コマンドの拡張機能
- [x lua](/ja/mod/lua.md): Lua 強化モジュール
- [x luarocks](/ja/mod/luarocks.md): luarocks の拡張モジュール

### Python

- [x python](/ja/mod/python.md): 強化された python コマンド
- [x pip](/ja/mod/pip.md): 強化された pip コマンド

### JS

- [x node](/ja/mod/node.md): サーバーサイド JavaScript ランタイム
- [x npm](/ja/mod/npm.md): Node パッケージマネージャー
- [x npx](/ja/mod/npx.md): ローカルまたはリモートの npm パッケージからコマンドを実行する
- [x deno](/ja/mod/deno.md): モダンな JavaScript および TypeScript ランタイム
- [x bun](/ja/mod/bun.md): 高速なオールインワン JavaScript ランタイム

### Perl & Raku

- [x perl](/ja/mod/perl.md): 強化された perl コマンド
- [x raku](/ja/mod/raku.md): 強化された Raku コマンド

### Java

- [x java](/ja/mod/java.md): 拡張された java コマンド
- [x groovy](/ja/mod/groovy.md): 拡張された groovy コマンド
