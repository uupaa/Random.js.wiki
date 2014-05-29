Random.js は [Xorshift](http://www.jstatsoft.org/v08/i14/paper) を JavaScript で実装したものです。

## Math.random が抱える3つの課題

JavaScript の乱数生成機能( Math.random )は3つの課題を抱えています。

1. 種(ランダムシード)を設定できません
2. 乱数に再現性がなく、再現テストができません
3. 乱数生成器(Random Generator)が一つしかなく、複数の乱数生成器を同時に扱う事ができません

乱数を使ったゲームをテストするには、Math.random のこれらの課題を克服した乱数生成器が必要になります。
  
## Random#value による課題の解決

[Random#value](#randomprototypevalue) を使うと、これらの課題を解決することができます。

Random#value には、以下の特徴があります

- 高品質で再現性のある乱数を素早く生成することができます
- 乱数生成器は初期状態で1つ存在し、共用の乱数生成器として利用できます  
  (Math.random のようにインスタンスを生成せず、手軽に利用できます)
- new [Random](#random) で、専用の新しい乱数生成器を作成できます

このように使います

```js
// デフォルトの乱数生成器を使って乱数を1つ生成する

Math.random();  // 0.11477049789391458  (0.0 〜 1.0 の値を生成します)
Random.value(); // 0.1202317695133388   (0.0 〜 1.0 の値を生成します)
```

```js
// 新しい乱数生成器を作り、乱数を100個まとめて生成する
var seed = 12;
var random = new Random(seed);
var spawn = random.values(100); // [0.9261128846555948, ...]
```

```js
// Uint32(0 ~ 0xffffffff) の乱数を作成する
var rand = Random.value(true); // 3701687786 
```

```js
// 乱数生成器をコピーし、同じ乱数を取得する
function copy(random) { // @arg Random - source
                        // @ret Random
                        // @desc 同じ seed と index を持つ乱数生成器を作成する
    return new Random(random.seed(), random.index());
}

var baseRandomGenerator = new Random(2);
var spawn = baseRandomGenerator.values(100); // 100個まとめて作成する(random index が100になる)
var copiedRandomGenerator = copy(baseRandomGenerator);

console.log( baseRandomFactory.value()   ); // -> 0.4567410342860967
console.log( copiedRandomFactory.value() ); // -> 0.4567410342860967
```

## API

- 共用の乱数生成器を使い乱数を生成する静的関数群です
    - [Random.seed](#randomseed)():Integer
    - [Random.index](#randomindex)():Integer
    - [Random.value](#randomvalue)(decimal:Boolean = 0):Number
    - [Random.values](#randomvalues)(length:Integer = 0, decimal:Integer = 0):NumberArray
- 新しい乱数生成器を生成し乱数を生成するメソッド群です
    - new [Random](#random)(randomSeed:Integer = 0, startIndex:Integer = 0)
    - [Random#seed](#randomprototypeseed)():Integer
    - [Random#index](#randomprototypeindex)():Integer
    - [Random#value](#randomprototypevalue)(decimal:Boolean = false):Number
    - [Random#values](#randomprototypevalues)(length:Integer = 0, decimal:Boolean = false):NumberArray


## Random
new Random(randomSeed:Integer = 0, startIndex:Integer = 0) は、
randomSeed の値で新しい乱数生成器を作成します。

randomSeed はランダムシードの指定です。指定可能な値は、0 から 35 までの整数です。

startIndex はindexの初期値の指定です。指定可能な値は 0 以上の値です。  
100 を指定すると、乱数を100個生成した後の状態になります。

```js
function Random(randomSeed,   // @arg Integer = 0 - random seed. from 0 to 35
                startIndex) { // @arg Integer = 0
//{@dev
    Valid(Valid.type(randomSeed, "Integer|omit"), Random, "randomSeed");
    if (randomSeed) {
        Valid(randomSeed >= 0 && randomSeed <= 35, Random, "randomSeed");
    }
    Valid(Valid.type(startIndex, "Integer|omit"), Random, "startIndex");
    if (startIndex) {
        Valid(startIndex >= 0, Random, "startIndex");
    }
//}@dev

    randomSeed = randomSeed || 0;
    startIndex = startIndex || 0;

    var pattern = "123456789362436069521288629088675123" +
                  "123456789362436069521288629088675123";

    this._randomSeed = randomSeed;
    this._seed = {
        x: parseInt(pattern.slice(randomSeed +  0, randomSeed +  9), 10),
        y: parseInt(pattern.slice(randomSeed +  9, randomSeed + 18), 10),
        z: parseInt(pattern.slice(randomSeed + 18, randomSeed + 27), 10),
        w: parseInt(pattern.slice(randomSeed + 27, randomSeed + 36), 10)
    };

    this._index = 0;
    for (var i = 0, iz = startIndex; i < iz; ++i) {
        this.value();
    }
}
```

```js
var random = new Random();
random.values(5, true); // [3701687786, 458299110, 2500872618, 3633119408, 516391518]

var random = new Random(1);
random.values(5, true); // [3761443873, 1919982996, 4250388539, 479442217, 1685665926]

var random = new Random(2);
random.values(5, true); // [4073518514, 3577947686, 2697817496, 983391382, 2942918418]

var random = new Random(0, 1000);
random.values(5, true); // [2042394876, 79143924, 4035721375, 3799627523, 2023245864]
```


## Random.prototype.value

Random#value(decimal:Boolean = false):Number は、乱数を生成し返します。

decimal に true を指定すると整数値(0x00000000 〜 0xffffffff)を返し、
false を指定すると小数値(0.0 〜 1.0)を返します。

```js
function Random_value(decimal) { // @arg Boolean = false - false -> devimal values. [0x00000000, 0xffffffff, ...]
                                 //                      - true  -> floating point values. [0.0, 1.0, ...]
                                 // @ret Number - RandomNumber
//{@dev
    Valid(Valid.type(decimal, "Boolean|omit"), Random_value, "decimal");
//}@dev

    decimal = decimal || false;

    ++this._index;

    var t = (this._seed.x ^ (this._seed.x << 11)) >>> 0;

    this._seed.x = this._seed.y;
    this._seed.y = this._seed.z;
    this._seed.z = this._seed.w;
    this._seed.w = (((this._seed.w ^ ( this._seed.w >>> 19 )) >>> 0) ^
                    ((t ^ ( t >>> 8 )) >>> 0)) >>> 0;
    if (decimal) {
        return this._seed.w;
    }
    return this._seed.w / 0x100000000;
}
```


## Random.prototype.values

Random#values(length:Integer = 0, decimal:Boolean = false):NumberArray は、
要素数が length の乱数の配列を返します。

decimal に true を指定すると整数値(0x00000000 〜 0xffffffff)を返し、
false を指定すると小数値(0.0 〜 1.0)を返します。

```js
function Random_values(length,    // @arg Integer = 0 - array length.
                       decimal) { // @arg Boolean = false - false -> devimal values. [0x00000000, 0xffffffff, ...]
                                  //                      - true  -> floating point values. [0.0, 1.0, ...]
                                  // @ret NumberArray - [RandomNumber, ...]
//{@dev
    Valid(Valid.type(length, "Integer|omit"), Random_values, "length");
    if (length) {
        Valid(length >= 0, Random_values, "length");
    }
    Valid(Valid.type(decimal, "Boolean|omit"), Random_values, "decimal");
//}@dev

    length  = length  || 0;
    decimal = decimal || false;

    var result = [];

    for (var i = 0; i < length; ++i) {
        result.push( this.value(decimal) );
    }
    return result; // [Number, ...]
}
```

```js
var random = new Random();

random.values(10, true); // [3701687786, 458299110, 2500872618, 3633119408, 516391518, 2377269574, 2599949379, 717229868, 137866584, 395339113]
random.value(true); // 1301295572
random.value(true); // 1728310821
```


## Random.prototype.seed

Random#seed():Integer は、乱数生成器を初期化するために使用した randomSeed を返します。


```js
function Random_seed() { // @ret Integer - random seed.
    return this._randomSeed;
}
```


## Random.prototype.index

Random#index():Integer は、現在までの乱数生成回数(index)の値を返します。

seed と index を指定し、new [Random](#random)(seed, index) とすると、
同じ乱数を生成する乱数生成器を複製できます。

```js
function Random_index() { // @ret Integer - value index.
    return this._index;
}
```

```js
var seed = 2;

// --------------------
var random1 = new Random(seed);
    random1.values(1000);

var value1 = random1.value(); // 1001 value
var index1 = random1.index(); // 1001
var seed1  = random1.seed();

// --------------------
var random2 = new Random(seed1, index1 - 1);
var value2 = random2.value(); // 1001 value
var index2 = random2.index(); // 1001
var seed2  = random2.seed();
```

## Random.value

スタティック関数 Random.value(decimal:Boolean = false):Number は、共用の乱数生成器を使って乱数を生成します。

スタティック関数版の Random.value() は共用の乱数生成器を使って乱数を生成します。  
メソッド版の [new Random().value()](#randomprototypevalue) とは使用する乱数生成器が異なります。間違えないようにしてください。 

```js
Random.value(); // -> 0.1202317695133388
```

## Random.values

スタティック関数 Random.values(length:Integer = 0, decimal:Boolean = false):NumberArray は共用の乱数生成器を使って乱数の配列を生成します。

```js
Random.values(100); // -> [0.5535012050531805, ...]
```

## Random.seed

スタティック関数 Random.seed():Integer は、共用の乱数生成器の randomSeed を返します。この関数は常に 0 を返します。

## Random.index

スタティック関数 Random.index():Integer は、共用の乱数生成器の、現在までの乱数生成回数(index)を返します。

## C言語版の XORShift と互換性があります

以下は、XORShift のC言語版の実装です。  
C言語版の Xorshift と [Random.value()](#randomvalue), [Random#value()](#randomprototypevalue) は同じ値を生成します。

```c
uint32_t xorshift(void) { 
  static uint32_t x = 123456789;
  static uint32_t y = 362436069;
  static uint32_t z = 521288629;
  static uint32_t w = 88675123; 
  uint32_t t;

  t = x ^ (x << 11);
  x = y; y = z; z = w;
  return w = (w ^ (w >> 19)) ^ (t ^ (t >> 8));
}
```