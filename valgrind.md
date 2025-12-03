`valgrind --leak-check=full --trace-children=yes --track-fds=yes ./minishell`

minishell> cat hoge
# 各種シグナルテスト
```
- `leak-check=full`
- メモリリーク詳細チェック
- リーク箇所（ソースコード行）を表示
- リースサイズと詳細表示
- どこでmallocしたメモリが開放されていないかを追跡

```
# 例: 出力イメージ
==12345== 40 bytes in 1 blocks are definitely lost in loss record 1 of 1

==12345==    at malloc (vg_replace_malloc.c:299)

==12345==    by main (minishell.c:25)

```
- `-trace-children=yes`
- 子プロセスも追跡する
- forkやexecで生成されたプロセスもチェック
- パイプやリダイレクトの子プロセスも対象
```

# minishellから実行される全コマンドも監視
minishell> /bin/ls    # ← これも監視される
minishell> cat | grep # ← 子プロセス両方とも監視

```
- `-track-fds=yes`
‐ ファイルディスクリプタの追跡
- 閉じ忘れたfdを検出
- パイプやファイルの open/close 漏れをチェック
- fd番号と開いた場所を表示
```

# 例: fd漏れ検出
==12345== FILE DESCRIPTORS: 4 open at exit.

==12345== Open file descriptor 3: /dev/pts/1

==12345==    at open (syscall-template.S:78)

==12345==    by main (minishell.c:45)