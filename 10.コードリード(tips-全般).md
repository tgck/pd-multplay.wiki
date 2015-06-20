## 01 関数を追加する(GUIなし)

### hello_world()という関数を作成する場合

1. **m_glob.c** の **glob_init()** にメッセージハンドラを宣言する.

	`class_addmethod(glob_pdobject, (t_method)hello_world, gensym("hello_test_func"), 0);`
	
2. 同じソースの冒頭に関数プロトタイプ宣言しておく.

	`void hello_world(t_pd *dummy);`
	
3. 適当なソースに関数の実装を書く.
    ```
    void hello_world(t_pd *dummy){
        fprintf(stdout, "[testOut]hello.\n");
        fprintf(stderr, "[testErr]hello.\n");
        // 本当にやりたい処理を書くべし
    }
    ```

3. コンパイルして、コマンドラインから pd を起動しよう. 

4. pd にメッセージ `hello_world;` を送信して、コマンドラインにログが出力されることを確認するべし.パッチウィンドウ内でメッセージ送信してもよいし、`Cmd+Shft+m` で呼び出しできるメッセージ送信のGUIを使ってもよい.

    `[ pd hello_world; (`

***

## 02 関数を追加する(GUIイベントあり)
※ 未作成

***

## 11 プリントデバッグする

pd がメッセージを捌く箇所である **binbuffer** の内容を逐一 print してやると便利.

具体的には **m_binbuf.c** の 

    void binbuf_eval(t_binbuf*, t_pd*, int, t_atom*)

あたりで　**t_binbuf** の中身を取り出せばよい.

こんな感じで出力される.

    binbuf_eval: bufNum[6] text[pd key 0 63233 0;]


### 11.1 シンボル

symbol\*型の変数 s に対して **s->s_name** とすることで, シンボルの文字列表現がとれる.

    
    t_class *class_new(t_symbol *s, t_newmethod newmethod, t_method freemethod,
        size_t size, int flags, t_atomtype type1, ...) {
        fprintf(stderr, "class_new with symbol[%s]\n", s->s_name);
	...
    }
    // -->  "class_new with symbol[mtof~]"
    

### 11.2 クラス

クラスの名前もシンボルである. 
したがって class\*型の変数 c に対して **c->c_name** とすることで, クラス名のシンボル型表現がとれる.

    void class_addmethod(t_class *c, t_method fn, t_symbol *sel, t_atomtype arg1, ...) {
        fprintf(stderr, "-- class_addmethod to [%s] with selector [%s]\n",
                c->c_name->s_name,    // クラス名(シンボル)の文字列表現
                sel->s_name);         // セレクタ(シンボル)の文字列表現
        ...
    }
    // -->  "-- class_addmethod to [mtof~] with selector [dsp]"

### 11.3 セレクタ

クラスがメッセージを受信することで, なんらかのクラス内処理が実行されることになる.
そのメッセージのことを指す. クラスは0〜複数のセレクタを持つことができる.

定義する時は, シンボルとそれに対する振る舞い(メソッド)をセットで定義する.

### 11.4 キャンバス

### 11.5 エディタ

### 11.6 オブジェクト

### 11.7 グローバルオブジェクト(pdオブジェクト)

    fprintf(stdout, "%s\n", class_getname(glob_pdobject));
    //-> "pd"
