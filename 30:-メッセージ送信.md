# オブジェクトの作成

## 方法
キャンバスに対して所定のキーワード(シンボル)を指定すればよい

    ;.x219630 numbox  // ナンバーボックス
    ;.x219630 toggle  // トグル
    ;.x219630 bng     // bang
    ;.x219630 text    // コメント 
    ;.x219630 obj     // (空の)オブジェクト

## 参考
g_canvas_setup @ g_canvas.c をみれば
キャンバスが受付けできるシンボルが列挙されているのがわかる

    /* -------------- IEMGUI: button, toggle, slider, etc.  ------------ */
    class_addmethod(canvas_class, (t_method)canvas_bng, gensym("bng"), A_GIMME, A_NULL);
    class_addmethod(canvas_class, (t_method)canvas_toggle, gensym("toggle"), A_GIMME, A_NULL);
