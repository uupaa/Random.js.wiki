Random.js は 再現性のある Random 生成関数です。

Random.js の内部ロジックは [Xorshift](http://www.jstatsoft.org/v08/i14/paper) を JavaScript で実装したものです。

## Math.random が抱える課題

JavaScript の乱数生成機能( Math.random )は幾つかの課題を抱えています。

1. ランダムシードを与えられないため、再現性がありません(つまりテストできません)
2. 乱数生成器(Random Generator)が一つしかなく、複数の乱数生成器を同時に扱う事ができません

乱数を使ったゲームをテストするには、これらを克服した乱数生成器が必要になります。  
この課題を解決するのが Random.js です。
