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
```
irb(main):007:0> [1].first(1,2,3,4,5)
ArgumentError: wrong number of arguments (5 for 1)
	from (irb):7:in `first'
	from (irb):7
	from ./bin/irb:11:in `<main>'
```

```
irb(main):006:0> [1].second(1,2,3,4,5)
=> nil
```

引数をいくら渡してもエラーにならない。ArgumentErrorはどこで、どう実装されているのか調べてみる。
Array#secondは引数無しの仕様ということにするので、一つ以上引数を渡したら同じようにエラーを出したい。

