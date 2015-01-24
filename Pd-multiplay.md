## 01 関数を追加する(GUIイベントなし)
### hello_test_func()という関数を作成する場合
1. m_glob.c の glob_init() でメッセージハンドラを宣言する.
>   	class_addmethod(glob_pdobject, (t_method)hello_test_func, gensym("hello_test_func"), 0);
2. m_glob.c の冒頭で関数プロトタイプ宣言
> void hello_test_func(t_pd *dummy);
3. 適当な箇所に実装を作成してincludeする。
void hello_test_func(t_pd *dummy){
	fprintf(stdout, "[testOut]hello.\n");
	fprintf(stderr, "[testErr]hello.\n");	
	// 本当にやりたい処理を書くべし
}

## 02 関数を追加する(GUIイベントあり)