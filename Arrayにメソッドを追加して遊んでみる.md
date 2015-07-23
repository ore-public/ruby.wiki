# Array#secondを実装してみる
array.cのrb_ary_firstの実装を参考に書いてみる。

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