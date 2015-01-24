## 01 関数を追加する(GUIなし)

### hello_test_func()という関数を作成する場合

1. m_glob.c の glob_init() にメッセージハンドラを宣言する.

	`class_addmethod(glob_pdobject, (t_method)hello_test_func, gensym("hello_test_func"), 0);`
	
2. 同じソースの冒頭に関数プロトタイプ宣言しておく.

	`void hello_test_func(t_pd *dummy);`
	
3. 適当なソースに関数の実装を書く.
    ```
    void hello_test_func(t_pd *dummy){
        fprintf(stdout, "[testOut]hello.\n");
        fprintf(stderr, "[testErr]hello.\n");
        // 本当にやりたい処理を書くべし
    }
    ```

3. コンパイルして、コマンドラインから pd を起動しよう. 

4. pd にメッセージ `hello_test_func;` を送信して、コマンドラインにログが出力されることを確認するべし.パッチウィンドウ内でメッセージ送信してもよいし、`Cmd+Shft+m` で呼び出しできるメッセージ送信のGUIを使ってもよい.
    `[ pd hello_test_func; (`

***

## 02 関数を追加する(GUIイベントあり)
※ 未作成

***

## 11 プリントデバッグする

    pd がメッセージを捌く箇所である binbuffer の内容を逐一 print してやると便利.
    具体的には m_binbuf.c の `void binbuf_eval(t_binbuf*, t_pd*, int, t_atom*)` で　
    t_binbuf を参照すればよい.
    コミット c9b3fa8fad0a902e56e91d9aed2d38fdfd76d993 こんな感じで出力される.

    `binbuf_eval: bufNum[6] text[pd key 0 63233 0;]`


