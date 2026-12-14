# ClaraAgent

ローカルの **Ollama** を頭脳にした、自分専用のシステム管理・開発デスクトップエージェント。

- 💬 **チャット** — ローカル LLM（Ollama）と会話して、管理対象システムの相談・調査・設計を行う
  - **スレッド分離**: 左の一覧で会話を切り替え／新規作成／削除（チャットごとに文脈が独立）
  - **複数リポジトリ指定**: スレッドごとに「対象」リポジトリを複数選べる。選択したリポジトリは
    システムプロンプトと委譲先の判定に使われる
  - 生成中は「停止」で途中までを確定、会話は自動保存され次回起動時も残る
  - 送る履歴は件数と文字数の上限で自動的に絞る（コンテキスト溢れ防止）
- ✨ **Muse** — Meta のパーソナル AI エージェント [muse.ai](https://muse.ai/) をアプリ内の埋め込みブラウザで開く（ログインもアプリ内で完結し、次回起動時も維持される）
- 🗂 **システム管理** — ローカルの git リポジトリを登録し、ブランチ・差分・コミット履歴を確認
- ▶ **開発委譲** — 依頼内容から「コード修正が必要」と Ollama が判断したら、生成した作業指示を **OpenCode CLI** に渡して実行し、ログをストリーム表示
- ⚙ **バージョン管理** — GitHub Releases を参照し、新バージョンがあればアプリ起動時に通知

## 構成

| レイヤー | 技術 |
| --- | --- |
| デスクトップ | Tauri 2 (Rust) |
| UI | React 19 + TypeScript + Vite |
| LLM | Ollama (`/api/chat`) |
| Muse タブ | WebView2（Tauri の子 WebView。iframe は muse.ai の `X-Frame-Options` で不可） |
| コーディングエージェント | OpenCode CLI（外部プロセス） |
| 通知 | GitHub Releases API |

処理の流れ:

```
ユーザー入力
  └─> Ollama が応答（ストリーミング）
       └─> トリアージ（同じ Ollama に JSON 形式で判定させる）
            ├─ 開発不要  -> チャットで完結
            └─ 開発必要  -> 作業指示を生成
                            └─> OpenCode CLI を対象リポジトリ内で起動
                                 └─> 実行ログを UI にストリーム表示
```

## Muse タブ

Muse タブは、muse.ai を **Tauri の子 WebView** としてアプリ内に埋め込んで表示します。

- `src-tauri/src/muse.rs` — 子 WebView の生成・位置同期・再読み込み
- `src/components/MuseView.tsx` — 枠の矩形を計測して Rust 側に渡し、リサイズに追従（`ResizeObserver` + `rAF`）
- タブを離れると WebView は破棄せず **非表示** にするため、ログイン状態とページの状態はタブを往復しても維持されます
- ログイン用 Cookie は WebView2 のユーザーデータに保存され、アプリを再起動しても維持されます

制約:

- `<iframe>` は使えません（muse.ai が `X-Frame-Options: SAMEORIGIN` / CSP `frame-ancestors 'self'` を返すため）
- 子 WebView はネイティブの描画面なので、トーストなど React 側の UI より手前に描画されます
- `window.open` によるポップアップは開きません。ログインがポップアップ前提で進まない場合は「外部ブラウザで開く」を使ってください
- muse.ai とデータをやり取りする連携（API 呼び出し）は行いません。画面を開くだけです

## 必要なもの

- Node.js 20+ / Rust 1.92+
- [Ollama](https://ollama.com/) が起動していること（既定 `http://127.0.0.1:11434`）
  - 例: `ollama pull qwen2.5:7b-instruct`
- 開発委譲を使う場合は **OpenCode CLI** をインストールし、`opencode` に PATH が通っていること
  - コマンドや固定引数は 設定 → 「開発委譲（OpenCode）」で変更可能

## 開発

```powershell
npm install
npm run tauri dev
```

### アプリアイコン

`docs/bot_クララ.png` を差し替えたら、次で **Windows の .ico を含むアイコン一式**を再生成します
（白背景の外周だけを透過させる処理も含みます）。

```powershell
.\scripts\make-icon.ps1
```

## ビルド

```powershell
npm run tauri build
```

出力: `src-tauri/target/release/bundle/`

## リリースとアップデート通知

ソースはこのリポジトリ（プライベート）で管理し、**インストーラの公開は専用の公開リポジトリ
`hashimotok-delien/ClaraAgentRelease`** で行います。

理由: プライベートリポジトリの `/releases/latest` は未認証だと **404** を返すため、
アプリの更新確認では「更新なし」と区別できません。公開リポジトリなら認証なしで
200 が返り、インストーラもそのままダウンロードできます。

### リリース手順

```powershell
.\release.cmd 0.2.2
```

`release.cmd` は [scripts/release.ps1](./scripts/release.ps1) を呼び出し、次を実行します。

1. バージョンの入力と検証（形式チェック）
2. `tauri.conf.json` / `package.json` / `Cargo.toml` の `version` を更新（任意でコミット）
3. 公開リリース用リポジトリを `.release\<repo>` に用意
   - 初回は公開リポジトリを作成（README だけの初期化）→ clone
   - `README.md` を同期して commit / push
4. `npm ci` → `npm run tauri build`
   - 開発用の `npm run tauri dev`（およびアプリ本体）が起動していると `node_modules` を
     掴んで `EPERM` で失敗するため、実行前に検知して**停止を確認**します
5. `bundle` 配下の `*.msi` / `*-setup.exe` を GitHub Release として公開
   （リリースノートは前回タグからのコミット履歴で自動生成）

主なオプション:

| オプション | 意味 |
| --- | --- |
| `-Version 0.2.2` | バージョンを引数で指定（省略すると対話入力） |
| `-SkipInstall` | `npm ci` を省略 |
| `-SkipBuild` | ビルドを省略し、既存の `bundle` を公開 |
| `-Push` | バージョン更新のコミットを push |
| `-NoCommit` | バージョン更新をコミットしない |
| `-Draft` | 下書きリリースとして作成（更新通知は出ない） |
| `-Bootstrap` | 公開リリースリポジトリの用意だけ行う |
| `-DryRun` | 何も変更せず手順だけ表示 |
| `-Yes` | 確認プロンプトを省略 |

### アプリ側の設定

アプリは起動時に **設定 → GitHub リポジトリ** で指定したリポジトリの最新リリースを確認し、
現在のバージョンより新しければ画面上部に通知バナーを表示します。

この値には公開リリースリポジトリを指定してください（例 `hashimotok-delien/ClaraAgentRelease`）。
プライベートリポジトリを指定すると 404 になり、更新なしとして扱われます。

### 手動でリリースする場合

```powershell
npm ci
npm run tauri build
$files = Get-ChildItem src-tauri\target\release\bundle -Recurse -Include *.msi,*-setup.exe |
  Select-Object -Expand FullName
gh release create v0.2.2 -R hashimotok-delien/ClaraAgentRelease `
  --title "ClaraAgent v0.2.2" --notes-file notes.md @files
```

`.github/workflows/release.yml` はタグ push で**このリポジトリ（プライベート）**に
リリースを作る設定です。公開リポジトリ側へ出す運用に切り替えた場合は、
このワークフローを無効化するか、ビルドのみに変更してください。

## 設定ファイル

`%APPDATA%\dev.keiga.claraagent\config.json` に保存されます（設定画面から編集可能）。

| キー | 説明 |
| --- | --- |
| `ollamaUrl` | Ollama のエンドポイント |
| `ollamaModel` | 使用モデル |
| `persona` | システムプロンプト |
| `maxHistory` | モデルへ送り返す過去メッセージの件数（既定 24、最大 200） |
| `opencodeCommand` / `opencodeArgs` | 開発委譲コマンド（プロンプトは末尾引数として渡す） |
| `autoDelegate` | 開発タスク検出時に確認なしで自動実行するか |
| `githubRepo` | アップデート確認する GitHub リポジトリ（`owner/name`） |
| `scanRoot` / `scanDepth` | 一括スキャンの起点と深さ |
| `repos` | 管理対象リポジトリの一覧 |

会話履歴は同じフォルダの `threads.json` に保存されます（スレッド一覧と各メッセージ）。
以前の単一履歴 `history.json` が残っている場合は、起動時に 1 スレッドとして引き継ぎます。

## ログ

アプリのログは設定ファイルと同じ場所に出力されます（開発ビルドは Debug、リリースは Info）。

- Windows: `%APPDATA%\dev.keiga.claraagent\logs\claraagent.log`
- 2MB を超えると `claraagent-<日時>.log` に退避し、直近 3 世代を保持

不具合時はこのファイルを確認してください。更新確認の 404（プライベートリポジトリ・設定ミス）も
ここに警告として残ります。
