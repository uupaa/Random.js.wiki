Random.js は 再現性を備えた Random 値を生成する機能を提供します。

Random.js の内部ロジックは [Xorshift](http://www.jstatsoft.org/v08/i14/paper) を JavaScript で実装したものです。

## Math.random が抱える課題

JavaScript の乱数生成器( Math.random )は幾つかの課題を抱えています。

1. ランダムシードを与えられないため、再現性がありません(つまりテストできません)
2. 乱数生成器(Random Generator)が一つしかなく、複数の乱数生成器を同時に扱う事ができません

乱数を使ったゲームをテストするには、これらを克服した乱数生成器が必要になります。  
この課題を解決するのが Random.js です。

## 使い方

このように使います。

```js
// 乱数生成器を作成し、UINT32 の乱数を1つ生成する

var rand = new Random();
rand.next(); // 3701687786   (値の範囲は 0x00000000 - 0xFFFFFFFF になります)

// float 値で値を取得する
rand.next(true); // 0.8618663498200476
```

```js
// 新しい乱数生成器を seed = 12 で作成する
var rand = new Random(12);
rand.next(true); // 0.9261128846555948
```

```js
// 同じ乱数が生成される過程を再現する
var seed = Date.now();

var rand1 = new Random(seed);
for (var i = 0; i < 100; ++i) { // 100回ランダム値を作成する
    rand1.next();
}
var result1 = rand1.next(); // 101個目の値を取得する

var rand2 = new Random(seed, 100); // 100個読み飛ばす
var result2 = rand2.next(); // 101個目の値を取得する

console.log( rand1.next() === rand2.next() ); // -> true
```

