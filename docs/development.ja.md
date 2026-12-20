# 開発

[README](../README.ja.md)

## 準備と検査

<!-- standard:dev:start -->
[mise](https://mise.jdx.dev/) が必要です。ツールの版は `mise.toml` で固定しています。

```bash
make setup   # ツールチェーン (mise) と依存を取得する
make ci      # CI と同じ検査 (書き換えない)
```

| コマンド | 説明 |
|---|---|
| `make setup` | ツールチェーン (mise) と依存を取得する |
| `make build` | デバッグ版をビルドする |
| `make release` | リリース版をビルドする |
| `make test` | テストを実行する |
| `make lint` | clippy を警告ゼロで通す |
| `make fmt` | コードを整形する (書き換える) |
| `make fmt-check` | 整形済みかを確かめる (書き換えない) |
| `make check` | 整形と静的検査 (書き換えない) |
| `make ci` | CI と同じ検査 (書き換えない) |
| `make install` | リリース版を INSTALL_PATH (既定 /usr/local/bin) に入れる |
| `make uninstall` | INSTALL_PATH から取り除く |
| `make clean` | ビルド成果物を消す |

`make` でターゲットの一覧を表示します。リリースは GitHub Actions で行います (**Actions → Release → Run workflow**)。
<!-- standard:dev:end -->

## CI が確かめること

CI (`.github/workflows/ci.yml`) は Linux と macOS で `make setup` と `make ci` を実行します。確かめる内容は手元の `make ci` と同じで、整形、clippy (警告はエラー扱い)、テストです。そのあと、リリースのワークフローが配るすべてのターゲットについてリリース版をビルドします。

cargo のコマンドはすべて `--locked` を付けて実行するので、ビルドとテストはコミット済みの `Cargo.lock` をそのまま使います。Makefile はこのフラグを `CARGO_FLAGS` (既定値 `--locked`) で渡します。

最低限必要な Rust の版 (`Cargo.toml` の `rust-version`) は、`mise.toml` で固定した Rust の版の `major.minor` です。CI もこの版でテストします。

統合テストは Cargo の `CARGO_BIN_EXE_safe-rm` を使い、そのプロファイルと出力先にビルドしたバイナリを実行します。リリース版を検証するには `mise exec -- cargo test --locked --release` を実行します。`CARGO_TARGET_DIR` でビルド先を変えることもできます。

公開 API の `GitChecker::check_directory()` と `check_directory_with_cache()` は、ディスク上から消えた未コミットの削除も拒否します。まず実在する子孫を調べ、続いて指定ディレクトリを起点に Git ステータスを 1 回走査します。内部の再帰処理ではこの走査を繰り返しません。回帰テストでは、孫にある staged・未ステージの削除と、名前の前方が一致する隣のディレクトリとの区別を確認します。

## リリースの流れ

リリースのワークフロー (**Actions → Release → Run workflow**) は、次の版 (`yy.m.counter`) を決め、版を上げるコミットとタグを `main` に push します。続いてそのタグから全ターゲットをビルドし、`safe-rm-<バージョン>-<target>.tar.gz` と `SHA256SUMS-<バージョン>.txt` を公開します。dry run では版を決めて `Cargo.toml` と `Cargo.lock` の差分を表示するだけです。

## テストカバレッジ

- **ユニットテスト**: ライブラリ416件（macOS。Linux では macOS 専用の libproc のテスト 5 件を除く411件） + バイナリ30件のテストで全モジュールをカバー（CLI、config、error、path_checker、path_resolution、git_checker、git_lock、init）。Git API エラー時の fail-closed 検証、Git 管理メタデータの再帰探索エラー時の fail-closed 検証、worktree の canonicalize エラーと対象 metadata 種別判定エラーの伝播、`.git` と `.GIT` メタデータディレクトリの再帰検出、`convert_status()` が `WT_UNREADABLE` と未知のステータスフラグを `Modified` に倒し空ビット（`CURRENT`）のときだけ `Clean` を返す検証、`check_path_with_cache()` がディスク上に存在しない未コミットの削除（配下の `git rm` 済み=staged ファイルや worktree から削除済みの tracked ファイル）を含むディレクトリをブロックし、prefix が重なる別ディレクトリ（`dir` vs `dir2`）では誤ブロックしない検証、strict モードで対象を含む最も深い Git workdir を選択する検証、壊れた `.git` や読み取り不可の探索対象で `GitChecker::open()` が `Err(GitError)` を返し permissive 経路へ抜けないこと（`.git` 痕跡がなく、祖先確認にも成功した場合のみ `Ok(None)`）、`Config::load_from_path()` のフェイルクローズ検証（`read_to_string()` の結果で分岐し、設定位置不明・その他の I/O エラー・TOML パース失敗・最終または中間コンポーネントが dangling symlink の設定パスは strict モードへフォールバック、本当に存在しない場合と解決可能な symlink 配下の未作成 config のみ permissive を維持）、`link/child/../../victim` のようなネストした symlink 経由の `..` 親ディレクトリ参照拒否、dangling 中間 symlink のブロックと末尾 dangling symlink 自身の削除許可、`FileStatus::is_deletable()` 検証、未知の設定キーを拒否する検証、Unix における `SAFE_RM_CONFIG` の非 UTF-8 パス対応、キャッシュフォールバック動作、空リポジトリ対応、壊れた symlink 検出、複数ステータスの一括取得、キャッシュ使用時の ignored サブディレクトリチェック、`Status::CONFLICTED` を `Modified` にマッピングする検証（単独フラグおよび他フラグとの組み合わせ）、`touches_git_metadata_path`/`is_git_metadata_path` が現在のリポジトリの `.git` を指す symlink 自身の削除を許可しつつ symlink 経由のアクセスはブロックする検証、中間 symlink 経由の `.git`/bare リポジトリバイパス検出（symlink 配下の管理ファイルはブロック、symlink 自身の削除は許可）、`config` 破損で `Repository::open_bare()` が失敗する bare リポジトリを構造マーカーで検出する検証（`HEAD` が未作成 ref を指す symlink のケースを含む）、許可ディレクトリ内から許可範囲外を指す symlink を拒否する検証、`resolve_target_metadata()` が渡されたメタデータだけで判定しパスを stat し直さない検証（allowed_paths 判定と削除方式の判定が食い違わないことの保証）、空の `SAFE_RM_CONFIG` が設定位置なしとして strict モードへフォールバックする検証、空の `allowed_paths` エントリを 3 層で拒否する検証（TOML 解析エラー・`resolve_allowed_paths()` での除外・`path_matches_allowed_entry()` での拒否）により手組みの `Config` でも全パス許可にならないこと、チルダ展開が連続セパレータ（`~//`・`~//logs`・`~///deep/dir`）を畳んでホーム配下の許可がファイルシステム全体へ広がらないこと、セパレータを落としてもルートやドライブ接頭辞が残る指定（Windows の `~//C:/`・`~/C:logs`）は展開しないこと、`reject_root_operand()` が `/`・`//`・`/.` と cwd が `/` のときの `.` を拒否しつつ通常パスと空 operand は通すこと、`check_trailing_separator_operand()` が通常ファイルとファイルへの symlink を `Not a directory`、存在しないパスとリンク切れ symlink を `No such file or directory`、循環 symlink を I/O エラーとして返し、ディレクトリとディレクトリへの symlink は通すこと、共通のパス解決（`path_resolution`）が未作成セグメントの再結合・既存部分の別名の解決・末尾 symlink の保持と中間 symlink の解決を行うこと、綴りの違いを吸収する厳格モード判定（大文字小文字違いのディレクトリ `SRC` や、ディスク上だけ大文字小文字を変えたディレクトリでも配下の staged deletion をブロックすること、`core.ignorecase = false` の repo でも大文字小文字違いの変更済み・未追跡ファイルと symlink をブロックすること、NFD 名の変更済みファイルを NFD でも NFC でも、キャッシュの有無にかかわらずブロックすること、NFD 名のディレクトリ配下の変更済みファイルと staged deletion をブロックすること、clean な NFD 名のファイルは削除できること、symlink のエントリ名を device / inode で解決し、大文字小文字を区別する FS では `my_link` と `MY_LINK` を取り違えないこと（その inode のエントリが無い場合と、ハードリンクで複数ある場合は fail-closed でブロックすること）、純粋関数 `key_is_under_dir()`・`insert_canonical_equivalent_keys()`・`lookup_cached_status()` の検証（CJK 互換漢字と分解されたかなを両方含む名前を含む））を含む
- **統合テスト**: `tests/integration_test.rs` の、実際のGitリポジトリを使用した218件のテスト（許可/ブロックフロー、厳格モード、シンボリックリンク、repo symlink 別名の cwd からの相対実行を含むエイリアスパス対策、バッチ処理、ドライラン厳格モード、特殊ファイル名、forceフラグとダーティファイルの複合ケース、ネスト未追跡ディレクトリのブロック、ドライラン+フォース複合、空ディレクトリ処理、バッチセキュリティエラー優先、設定の複合テスト、strict mode + force フラグの複合テスト、`..` コンポーネントを含む相対パス検証、バッチ全ダーティの終了コード検証、allowed_paths ディレクトリ自体の削除挙動検証、2パスバッチの終了コード優先度検証、symlink-to-directory の非再帰削除、Git index 破損時の fail-closed 検証、設定ファイル読込/パースエラー時の strict モードフォールバック検証（読めない・壊れた・未知キーを含む config は permissive default に倒れず未追跡削除をブロックする）、3パスバッチの終了コード優先度検証、ドライランのファイルシステム非変更保証、設定ファイルのエッジケース、壊れた symlink のデフォルト/厳格モード対応、空リポジトリ厳格モード、バッチ force フラグ複合、allowed_paths ドライラン注釈、symlink 経由の `..` 親ディレクトリ参照拒否、dangling 中間 symlink のブロック、live 中間 symlink の包含ブロック、再帰削除時の `.GIT` メタデータブロック、中間 symlink で `.git`/bare リポジトリ配下を指す削除のブロック、プロジェクト外の symlink がプロジェクト内を指す場合の包含ブロック、`config` 破損で `Repository::open_bare()` が失敗する bare リポジトリでも HEAD 削除と全体再帰削除をブロックすること、厳格モードで配下に staged/worktree の削除を含むディレクトリの `-r` 削除をブロックすること（別ディレクトリの削除では clean なディレクトリの削除を阻害しない）、設定パスが最終・中間コンポーネントの dangling symlink のとき strict モードへフォールバックすること、allowed_paths 境界をまたぐ symlink の双方向（許可内から外を指すリンク、許可外から内を指すリンク）をいずれも削除せずブロックすること、`.` / `..` operand の拒否（非 Git ツリーで `-r .` がカレントディレクトリを消さないこと、Git リポジトリの孫ディレクトリからの `-r ..` が親を消さないこと、`-rf .` の force がバイパスにならないこと、`-r sub/..` で allowed_paths ディレクトリ全体を消せないこと、`.hidden` / `...` のような dot 始まりのファイル名は削除できること、`-r sub` のようなディレクトリ名の明示指定は従来どおり削除できること）、空文字 operand の扱い（`-r ""` が exit 1 の `No such file or directory` でカレントディレクトリを削除しないこと、`-r -f ""` が exit 0 で黙って無視すること）、operand なしの `-f` が設定を読まずに成功すること、空の `SAFE_RM_CONFIG` が strict モードへフォールバックすること、空の `allowed_paths` エントリが解析エラーとなりプロジェクト境界をバイパスしないこと、ルート operand の拒否（cwd が `/` のとき `-n -r /` が exit 2 になり削除対象として列挙もされないこと、`//` も同様に拒否されること）、末尾セパレータ付き operand の扱い（`clean.txt/` が exit 1 の `Not a directory`・`-f clean.txt//` が exit 0 でいずれもファイルを残すこと、`link_to_file/` がリンクもリンク先も残すこと、`danglink/` が exit 1 の `No such file or directory`・`-f danglink/` が exit 0 でいずれもリンクを残す一方、末尾スラッシュ無しの `danglink` は従来どおり削除できること、allowed_paths 配下でも `file.txt/` が拒否されること）、`~//` の allowed_paths エントリがプロジェクト外のファイルを許可しないこと、綴りの違いを吸収する厳格モード（`src` に staged deletion があると `-r SRC` が exit 2 になり、clean な `src` は削除できること、`core.ignorecase = false` の repo で `MOD.TXT` と `MY_LINK` が exit 2 になること、NFD 名の変更済みファイルと NFD 名のディレクトリが NFD・NFC どちらの指定でも exit 2 になること、clean な NFD 名のファイルは削除できること。前提に大文字小文字や正規化を区別しない FS が要るケースは、それ以外の FS ではスキップする））。また、ワイルドカードや相対パスを含む `allowed_paths` のエントリが警告を出しつつ、一致の結果は変わらないことも確かめる（ワイルドカードのエントリは、展開すれば一致するパスを今までどおり拒否する。相対パスのエントリは起動したディレクトリを基準に解決する（そのパスのどの部分も無い `proj` から起動すると何にも一致せず、親から起動すると解決して一致し、警告に解決先を出す）。絶対パスのエントリには警告しない）
- **git-lock のテスト**: `tests/git_lock_test.rs` の 31 件の統合テスト（Linux と macOS）で、実際のリポジトリに対して `safe-rm` を動かす。削除の側では、worktree のルート（削除後に `git reset` が通ること）、gitdir、カレントディレクトリからの相対パス、linked worktree（本体の worktree のロックは残すこと）、submodule、外出しの gitdir（親が他ユーザーの所有の `/tmp` 直下に置いたものを含む）からの削除、ドライランでロックが残ること、設定した `min_age_secs` が使われることを確かめる。拒否の側では、`--assume-quiescent` が無い、`enabled = false`、`min_age_secs = 0` と `[git_locks]` 内の未知のキー（どちらも設定エラーで git-lock が無効になる）、bare リポジトリ、`GIT_INDEX_FILE`（空文字でも）、サブディレクトリ（親を探索しない）、Git でないディレクトリ、中身のあるロック、symlink（リンク先は残す）、ディレクトリ、FIFO（開かない）、ハードリンク、新しすぎるロック（待ち時間の案内付き）、未来の最終更新時刻、別のプロセスが開いているロック、トップレベルの `-r` / `-f` / `-n` / `--allow-nested-git` を確かめる。`git-lock` の前に PATH を書いても何も削除しないこと（exit 2）、ロックが無いときは rm と同じく exit 1 になることも確かめる。通常の削除は `.git/index.lock` を git-lock の案内付きで拒否し（`allowed_paths` が `.git` を含んでも同じ）、`.git/HEAD` や gitdir 直下でない `index.lock` には案内を出さない。同じユーザーのプロセスが fd の検査を拒むため走査を最後までできない環境（GitHub Actions の Linux ランナーなど）では、削除の成功を確かめるテストは、代わりに `Permission denied` による「調べきれない」で拒否し、ロックを残すことを確かめる。ユニットテストでは、属性の判定（`min_age_secs` の境界と解釈できない最終更新時刻を含む）、削除直前の再確認がどちらの側の変化でも拒否すること、親を探索しない gitdir の解決、bare リポジトリと空の `--repo` の拒否、開いているプロセスの検査（note の文、所有者の判定、`git` / `git-*` の名前の判定、締め切りと締め切りを過ぎて終わった走査、走査の失敗より前に見つけた PID を残すこと、作った `/proc` の木での検出・検査用の fd だけの除外・閉じた fd と終了したプロセスの読み飛ばし・読めないディレクトリや無いディレクトリ・理由に添えるプロセスの名前と資格情報・調べきれないプロセスの後でもロックを開いたプロセスを報告すること、実際のプロセスでの検査用の fd の除外とファイルを開いた子プロセスの検出、macOS だけで動く libproc の結果の解釈・検査を拒むプロセスの分類・vnode の識別子が `fstat` と一致すること）、`[git_locks]` の解析と fail-closed のフォールバック、拒否のメッセージと終了コード、案内に出す gitdir のシェル向けの引用、`git-lock` の引数の解析を確かめる

- **プロジェクト構成テスト**: 1件の回帰テストで、`release` ターゲットが `$(CARGO_FLAGS)` を渡すことと、`CARGO_FLAGS` の既定値が `--locked` であることを確かめ、`make release` と `make install` が依存解決を暗黙に書き換えないことを検証
