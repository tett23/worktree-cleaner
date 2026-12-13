# 仕様

worktree-cleaner はローカルの Git リポジトリに登録された linked worktree を列挙し、リポジトリ名、パス、判定、理由を表示する。
探索の起点はカレントディレクトリまたは `--root` で指定したディレクトリとする。
リポジトリ内ならそのリポジトリを、リポジトリ外なら直下の主 worktree を調べる。
登録先が起点の外でも判定対象に含める。

既定の削除候補は、基準ブランチに取り込まれたローカルブランチ上の clean な linked worktree とする。
基準は各リポジトリの origin/HEAD に対応するローカルブランチ、または `--base` で指定したローカルブランチとする。
`--remote-base` を指定したときは、後述のとおり origin のリモート追跡ブランチを基準にする。
既定ではロック、作業中の変更、無視ファイルを含む未追跡ファイル、入れ子のリポジトリ、サブモジュール、進行中の Git 操作があれば保持する。
主 worktree、基準ブランチ自身、現在地を含む worktree、判定に失敗した worktree も保持する。

既定では一覧を表示する。
`--remove PATH` は探索範囲内の一件、`--remove-all` は探索範囲内の全候補について削除直前に再検査し、候補の作業ディレクトリと登録を削除する。
ブランチ参照は保持する。
再検査から削除が終わるまでは、対象での並行作業を止める必要がある。
判定条件とテスト設計は [ADR 0001](adr/0001-worktree-cleanup.md) に記載する。

既定では、最近 Git の管理ファイルが更新された worktree も保持する。
最終操作時刻は、管理ディレクトリ（`<共通ディレクトリ>/worktrees/<名前>`）の `HEAD`、`index`、`logs/HEAD` のうち、存在するファイルの更新時刻の最新とする。
経過は、検査の時点の現在時刻から最終操作時刻を引いた長さとする。
`--min-idle <時間数>` は、この保護の期間を 0 以上の十進の整数の時間数で指定し、既定は 24 とする。
経過がその時間数に満たない worktree と、最終操作時刻が現在時刻より後の worktree は保持する。
3 つのファイルがどれもない worktree と、存在するファイルの更新時刻を読めない worktree も保持する。
理由欄には、経過を切り捨てた時間数か、保持の原因を出す。

この保護の検査は、ロックの検査の後、基準の解決の前に行う。
そのため、最近の操作がある worktree は、detached HEAD、基準ブランチ自身、基準の解決の失敗、未マージ、clean でない、のどれに当たってもこの理由で保持する。
削除の直前の再検査では、現在時刻を読み直して同じ判定を行う。

`--min-idle 0` はこの保護を使わず、ファイルの更新時刻も読まない。
`--min-idle` の値が数字だけの並びでないとき（`-1`、`+1`、`1.5`、`24h`、空など）と、64 ビットの符号なし整数にあふれるときは、一覧も削除もせずに終了コード 1 で終わる。
判定条件は [ADR 0010](adr/0010-keep-recently-active-worktrees.md) に記載する。

`--include-unmerged` は、未マージの HEAD を同じローカルブランチで保持でき、ほかの保護条件を満たす worktree を候補に加える。
削除直前にブランチ名とコミット ID を照合し、削除後もブランチを保持する。
追加条件は [ADR 0002](adr/0002-include-unmerged-worktrees.md) に記載する。

`--allow-ignored` を指定すると、無視ファイルを保持の理由にしない。
インデックスにないファイルがすべて無視され、ほかの保護条件を満たす worktree を候補にし、削除では無視ファイルごと作業ディレクトリを消す。
無視されない未追跡ファイル、作業中の変更、無視されたディレクトリの中の入れ子のリポジトリと特別なファイルがあれば、指定しても保持する。
指定したときは、候補と削除の行の理由に、削除する無視ファイルの数を `; deletes N ignored files` の形で添える。
数は、作業ディレクトリのルートの `.git` を除く、インデックスにないファイルとシンボリックリンクの数とし、無視ファイルがなければ 0 とする。
削除直前の再検査でも同じ判定をし、無視されない未追跡ファイルが増えていれば保持する。
数は表示だけに使い、選択から削除までの照合には使わない。
`--include-unmerged`、`--include-detached`、`--github-merged`、`--reclaim-agent-locks`、`--remote-base` と組み合わせられる。
指定しないときは、無視ファイルがあれば保持する。
詳細は [ADR 0008](adr/0008-allow-ignored-files.md) に記載する。

`--github-merged` を指定すると、ローカルで未マージと判定した clean なブランチについて gh で GitHub.com に問い合わせる。
現在の HEAD とマージ済み PR の先端、対象リポジトリ、基準ブランチが一致し、PR のマージコミットが基準から到達可能な場合を統合済みと扱う。
削除前には同じ証拠を再取得する。
判定の条件は [ADR 0003](adr/0003-reclaim-agent-locks-and-check-merged-prs.md) に記載する。
`--include-unmerged` と組み合わせると、ロックのない worktree は、照会に失敗しても保持せず、未マージの候補とする。
照会の失敗には、origin の URL が github.com の既知の形式でないこと、gh の失敗、PR のマージコミットがローカルにないことを含む。
その理由は `clean unmerged branch <ブランチ>; GitHub check failed: <原因>` と表示する。
削除直前の再照会で条件を満たす PR が見つかったときは、証拠が変わったので保持する。
ロック付きの worktree と、`--include-unmerged` を指定しない実行では、照会の失敗は保持の理由になる。
詳細は [ADR 0014](adr/0014-unmerged-candidates-despite-github-failures.md) に記載する。

`--remote-base` を指定すると、各リポジトリで基準の名前を同じ方法で決め、到達の判定には `refs/remotes/origin/<名前>` を使う。
この参照は利用者が最後に fetch した時点の値であり、worktree-cleaner は fetch もローカルの基準ブランチの更新も行わない。
`origin/<名前>` に取り込まれた worktree の理由は `clean and integrated into origin/<名前>` と表示する。
HEAD が `refs/heads/<名前>` を指す worktree は、ローカルブランチ `<名前>` の有無にかかわらず保持する。
`refs/remotes/origin/<名前>` がないリポジトリの worktree は理由を示して保持し、ほかのリポジトリの処理を続ける。
`--include-unmerged` と組み合わせると、`origin/<名前>` から到達できない HEAD を未マージとして扱う。
`--github-merged` と組み合わせると、GitHub に渡す基準の名前は `<名前>` とし、PR のマージコミットが `origin/<名前>` から到達可能であることを求める。
削除直前の再検査でも同じ参照を使う。
指定しないときは、ローカルの基準ブランチを使う。
詳細は [ADR 0009](adr/0009-remote-tracking-base.md) に記載する。

`--include-detached` を指定すると、HEAD がコミットを直接指す detached HEAD の worktree のうち、そのコミットが基準の先端と同じか祖先であるものを候補に加える。
基準は既定の基準、または `--remote-base` を指定したときの `origin/<名前>` とする。
候補の理由は `clean detached HEAD <コミット ID> is integrated into <基準の短い名前>` と表示する。
コミット ID は 40 桁の 16 進数で、基準の短い名前は `<名前>` か `origin/<名前>` である。
HEAD がブランチでもコミットでもなければ `worktree HEAD is neither a branch nor a commit` で保持する。
管理ディレクトリの `refs/` の下にファイルがあれば、worktree 固有の参照が消えるため `worktree has worktree-specific refs` で保持する。
基準に含まれない detached HEAD の worktree は、`--include-unmerged` を指定しても保持する。
ロック付きの detached HEAD の worktree は、`--reclaim-agent-locks` を指定しても保持する。
`--github-merged` を指定しても、detached HEAD の worktree については gh を起動しない。
ほかの保護条件は、ブランチ上の worktree と同じく適用する。
`--allow-ignored` と組み合わせると、無視ファイルだけを持つ detached HEAD の worktree も候補にし、理由の末尾に削除する無視ファイルの数を付ける。
削除直前の再検査では、HEAD がまだ detached で、コミット ID が初回の判定と同じで、基準に含まれることを確かめる。
指定しないときは、detached HEAD の worktree を `worktree HEAD is detached` で保持する。
詳細は [ADR 0011](adr/0011-include-detached-integrated-worktrees.md) に記載する。

`--reclaim-agent-locks` は同じ Mac で作成した専用の作業ディレクトリを対象とする。
認識できる Claude エージェントのロックで、所有者の終了とブランチの統合を確認できた場合に限り、削除時に解除する。
開始時刻にはタイムゾーンが記録されないため、PID 再利用の証拠には新旧の開始日時に 48 時間を超える差を求める。
解除後に保護条件が変われば保持し、削除失敗時には残った同じ登録に元のロックを復元する。
ほかのプロセスによる同時操作を止めて実行する。
判定と復旧の条件は [ADR 0003](adr/0003-reclaim-agent-locks-and-check-merged-prs.md) に記載する。

`--all` は、候補を広げる指定をまとめて有効にする。
`--all` を指定した実行は、`--include-unmerged --include-detached --github-merged --reclaim-agent-locks --allow-ignored --remote-base --min-idle 0` を指定した実行と同じ判定をする。
`--min-idle <時間数>` を一緒に指定したときは、`--min-idle 0` の代わりにその時間数を使う。
`--all` と、ほかの 6 つの指定のどれかを一緒に指定した実行は、`--all` だけを指定した実行と同じ判定をする。
`--all` を二度指定したときは、一覧も削除もせずに終了コード 1 で終わる。
`--all` を指定しても、主 worktree、基準ブランチ自身、現在地を含む worktree は保持する。
詳細は [ADR 0013](adr/0013-all-opt-in-candidates.md) に記載する。

削除候補の一件が再検査や削除に失敗しても、理由を keep 行に出して残りの候補を処理する。
部分削除の可能性と登録の残存状態、ロック復旧の結果を理由欄に含める。
削除処理後に試行、削除完了、失敗の件数を標準エラーに出し、一件以上失敗していれば終了コード 1 を返す。
初回検査で保持された対象は試行件数に含めない。
標準出力への書き込み失敗時には後続の削除を停止する。
一覧操作と候補選択自体の失敗では削除結果の集計を出さない。
詳細は [ADR 0004](adr/0004-continue-after-removal-failure.md) に記載する。

保持の理由は、保持した原因を区別できる文言で示す。
libgit2 の status で作業ツリーの状態を調べ、保持するときは、変更を追跡、未追跡、無視の 3 種類に分け、この順で最も前の種類の理由を出す。
理由はそれぞれ `tracked changes: <パス>`、`untracked file: <パス>`、`ignored file: <パス>` である。
パスは、その種類で libgit2 が最初に渡した項目の、worktree のルートからの相対パスである。
無視されたディレクトリは、末尾に `/` の付いたディレクトリのパスで示す。
`--allow-ignored` を指定したときは、無視の種類を変更として扱わず、追跡と未追跡の順で選ぶ。
status の後に作業ディレクトリのファイルを走査し、無視されない未追跡のファイルを見つけたときは、`untracked file: <絶対パス>` で保持する。

作業ディレクトリか `.git` ファイルがない登録は、ロックと最近の操作の有無や `--include-detached` の指定にかかわらず、理由を `worktree directory is missing` か `worktree .git file is missing` で始める。
続けて、登録の管理ディレクトリの `HEAD` が指すブランチと、そのブランチがあるかを書く。
`HEAD` がコミットを直接指すときは、そのコミットに到達できるローカルブランチかリモート追跡ブランチを一つ書くか、どれからも到達できないことを書く。
到達できる参照が複数あるときは、完全な参照名をバイト列として比べて最も小さいものを選ぶ。
シンボリック参照（`origin/HEAD` など）は、それ自身の先端を持たないので選ばない。
`HEAD` を読めないとき、`refs/heads/` の外の参照を指すとき、ブランチもコミットも指さないとき、ブランチの参照を引けないとき、到達の判定に失敗したときは、`cannot inspect HEAD: <エラー>` を書く。
libgit2 は、管理ディレクトリに `HEAD` ファイルがない登録を一覧に含めないため、その登録の行は出ない。

ほかの原因でも、理由に原因を添える。
ロックの所有者を判定できない理由には、`kill` の errno の名前（名前のない値は `errno <数>`）、`ps` の終了状態、`ps` の出力の不備、macOS 以外であることのどれかを添える。
gh が失敗したときは、標準エラーの最初の空でない行を、前後の空白を除いて 200 バイトまでに切って理由に添える。
PR のマージコミットがローカルにないときは、そのコミット ID と PR の URL を示し、origin の fetch を促す。
理由の文言は、判定に影響しない。
詳細は [ADR 0007](adr/0007-explain-keep-reasons-by-cause.md) に記載する。

## ADR の検査

CI は adr-guard v0.14.0 で ADR を検査する（[ADR 0015](adr/0015-update-adr-guard-to-v0.14.0.md)）。

## 文書変更時の CI

[CI](../.github/workflows/ci.yml) は、README、CONTRIBUTING、調査などの文書だけを更新したときに Rust のビルドとテストを省く。差分と ADR・記録の検査は続ける。
