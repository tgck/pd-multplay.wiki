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