## 01 関数を追加する(GUIなし)

### hello_test_func()という関数を作成する場合
1. m_glob.c の glob_init() でメッセージハンドラを宣言する.

	`class_addmethod(glob_pdobject, (t_method)hello_test_func, gensym("hello_test_func"), 0);`
	
2. m_glob.c の冒頭で関数プロトタイプ宣言する.

	`void hello_test_func(t_pd *dummy);`
	
3. 適当なソースに関数の実装を書く.

    ```
    void hello_test_func(t_pd *dummy){
        fprintf(stdout, "[testOut]hello.\n");
        fprintf(stderr, "[testErr]hello.\n");
        // 本当にやりたい処理を書くべし
    }
    ```
	
4. コマンドラインから pd を起動する.

5. pd に "hello_test_func;" を送信してコマンドラインにログが出力されることを確認するべし.

パッチウィンドウ内でメッセージ送信してもよいし、
"Cmd+Shft+m" で呼び出しできるメッセージ送信のGUIを使ってもよい.
    `[ pd hello_test_func; (`

## 02 関数を追加する(GUIイベントあり)