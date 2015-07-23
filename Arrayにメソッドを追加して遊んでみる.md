# Array#secondを実装してみる
array.cのrb_ary_firstの実装を参考に書いてみる。

https://github.com/ore-public/ruby/commit/07edb808c9f0b141046b5ef1afc80c86eb6d7473

# rbenv管理になるようにインストールする
```sh
% autoconf
% ./configure --prefix=$HOME/.rbenv/versions/array_second
% make
% make install
```

# 動かしてみる
```sh
% rbenv shell array_second
% irb
irb(main):001:0> [1,2].second
=> 2
irb(main):002:0> [1].second
=> nil
irb(main):003:0>
```

だいたい出来てる。面白い。

# 引数のチェック
Array#firstは引数を0 or 1個取るメソッド。2個以上のメソッドを渡すとArgumentErrorとなる。
```
irb(main):007:0> [1].first(1,2,3,4,5)
ArgumentError: wrong number of arguments (5 for 1)
	from (irb):7:in `first'
	from (irb):7
	from ./bin/irb:11:in `<main>'
```


Array#secondは引数をいくら渡してもエラーにならない。
```
irb(main):006:0> [1].second(1,2,3,4,5)
=> nil
```
ArgumentErrorはどこで、どう実装されているのか調べてみる。
Array#secondは引数無しの仕様ということにするので、一つ以上引数を渡したら同じようにエラーを出したい。

# 実装を追いかけてみる
Array#firstの実装を見る。
```c
/* array.c */
static VALUE
rb_ary_first(int argc, VALUE *argv, VALUE ary)
{
    if (argc == 0) {
        if (RARRAY_LEN(ary) == 0) return Qnil;
        return RARRAY_AREF(ary, 0);
    }
    else {
        return ary_take_first_or_last(argc, argv, ary, ARY_TAKE_FIRST);
    }
}
```

引数がある時は、ary_take_first_or_lastが呼ばれている。
そっちの実装を探してみる。

```C
/* array.c */
static VALUE
ary_take_first_or_last(int argc, const VALUE *argv, VALUE ary, enum ary_take_pos_flags last)
{
    VALUE nv;
    long n;
    long len;
    long offset = 0;

    rb_scan_args(argc, argv, "1", &nv);
    n = NUM2LONG(nv);
    len = RARRAY_LEN(ary);
    if (n > len) {
        n = len;
    }
    else if (n < 0) {
        rb_raise(rb_eArgError, "negative array size");
    }
    if (last) {
        offset = len - n;
    }
    return ary_make_partial(ary, rb_cArray, offset, n);
}
```

rb_scan_argsって関数が名前的に怪しい気がする。

http://docs.ruby-lang.org/ja/2.2.0/function/rb_scan_args.html

このドキュメント見た感じ、やっぱりこれが該当っぽい。

# Array#secondの実装に、勘を交えつつ入れてみる。

https://github.com/ore-public/ruby/commit/3e3f8de72fbeb04d34c680a56bc56f75450b25b2

これで、ビルドして動かしてみる。
```sh
irb(main):003:0> [1,2].second(1)
ArgumentError: wrong number of arguments (1 for 0)
	from (irb):3:in `second'
	from (irb):3
	from ./bin/irb:11:in `<main>'
```

OK!

具体的にどういう処理をしているのか気になるの

# さらにrb_scan_argsの実装を追いかけてみる。

