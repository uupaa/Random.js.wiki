## Namespace

Random オブジェクトは、WebModule 名前空間以下に配置(`WebModule.Random`)されています。  

Random.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
Random オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

- [new Random](#new-random)(...)
- [Random#next](#randomprototypenext)(...)


## new Random
new Random(seeds:UINT32Array = [123456789, 362436069, 521288629, 88675123], startIndex:UINT32 = 0) は、
seeds の値で新しい乱数生成器を作成します。

startIndex は読み飛ばす乱数の数を指定します。
100 を指定すると、乱数を100個生成した後の状態になり、Random#next() を実行すると 101個目の値が取れてきます。

```js
var rand = new Random();
rand.next(); // -> 3701687786
rand.next(); // ->  458299110
rand.next(); // -> 2500872618
rand.next(); // -> 3633119408
rand.next(); // ->  516391518

var rand = new Random([ 234567893, 624360695, 212886290, 886751231 ]);
rand.next(); // -> 3761443873
rand.next(); // -> 1919982996
rand.next(); // -> 4250388539
rand.next(); // ->  479442217
rand.next(); // -> 1685665926

var rand = new Random([], 1000);
rand.next(); // -> 2042394876
rand.next(); // ->   79143924
rand.next(); // -> 4035721375
rand.next(); // -> 3799627523
rand.next(); // -> 2023245864
```


## Random.prototype.next

Random#next(floatValue:Boolean = false):UINT32|Number は、乱数を生成し返します。

floatValue に true を指定すると小数値(0.00000 〜 1.00000)を返します。
false を指定すると UINT32 の整数値(0x00000000 〜 0xffffffff)を返します
