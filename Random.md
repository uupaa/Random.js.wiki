Random.js は [Xorshift](http://www.jstatsoft.org/v08/i14/paper) を JavaScript で実装したものです。    

特徴は以下の2点です

- 高品質なランダム値を素早く生成することができます
- 乱数の生成を再現できます。ランダム性のある処理のテストが可能になりますあ

[Random](#Random) クラスは2通りの使い方ができます。

- 最初から存在するインスタンスを使って ランダム値を生成する [Random.value](#randomvalue), [Random.values](#randomvalues)
- [new Random()](#random) で個別のシードを持ったRandomクラスのインスタンスを複数生成し、ランダム値を生成する

# Index

- 最初から存在するインスタンスを使ってランダム値を生成する
    - [Random.seed](#randomseed)();
    - [Random.index](#randomindex)();
    - [Random.value](#randomvalue)(decimal:Integer = 0):Number
    - [Random.values](#randomvalues)(length:Integer = 0, decimal:Integer = 0):NumberArray
- 新しいインスタンスを生成してランダム値を生成する
    - new [Random](#random)(randomSeed:Integer = 0, startIndex:Integer = 0)
    - [Random#seed][](#randomprototypeseed)():Integer
    - [Random#index][](#randomprototypeindex)():Integer
    - [Random#value][](#randomprototypevalue)(decimal:Boolean = false):Number
    - [Random#values][](#randomprototypevalues)(length:Integer = 0, decimal:Boolean = false):NumberArray


## Random
new Random(randomSeed:Integer = 0, startIndex:Integer = 0) は、randomSeed の値(0〜35)で乱数生成器を初期化します。

startIndex を指定すると [Random#values(startIndex)](#randomprototypevalues) を使い startIndex に指定された数だけ読み飛ばしを行います。


```js
function Random(randomSeed,   // @arg Integer = 0 - random seed. from 0 to 35
                startIndex) { // @arg Integer = 0
//{@dev
    Valid(Valid.type(randomSeed, "Integer|omit"), Random, "randomSeed");
    Valid(Valid.type(startIndex, "Integer|omit"), Random, "startIndex");
    if (randomSeed && (randomSeed < 0 || randomSeed > 36)) { throw new Error("Random(randomSeed) invalid value"); }
    if (startIndex && (startIndex < 0))                    { throw new Error("Random(startIndex) invalid value"); }
//}@dev

    randomSeed = randomSeed || 0;

    var pattern = "123456789362436069521288629088675123" +
                  "123456789362436069521288629088675123";

  //this._seed = { x: 123456789, y: 362436069, z: 521288629, w: 88675123 };
    this._seed = {
        x: parseInt(pattern.slice(randomSeed +  0, randomSeed +  9), 10),
        y: parseInt(pattern.slice(randomSeed +  9, randomSeed + 18), 10),
        z: parseInt(pattern.slice(randomSeed + 18, randomSeed + 27), 10),
        w: parseInt(pattern.slice(randomSeed + 27, randomSeed + 36), 10)
    };
    this._randomSeed = randomSeed;
    this._index = 0;
    if (startIndex) {
        for (var i = 0, iz = startIndex; i < iz; ++i) {
            this.value();
        }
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

Random#value(decimal:Boolean = false):Number は、ランダム値を生成し返します。

decimal に true を指定すると整数値(0x00000000 〜 0xffffffff)を返し、false を指定すると小数値(0.0 〜 1.0)を返します。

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

Random#values(length:Integer = 0, decimal:Boolean = false):NumberArray は、要素数が length のランダム値の配列を返します。

decimal に true を指定すると整数値(0x00000000 〜 0xffffffff)を返し、false を指定すると小数値(0.0 〜 1.0)を返します。

```js
function Random_values(length,    // @arg Integer = 0 - array length.
                       decimal) { // @arg Boolean = false - false -> devimal values. [0x00000000, 0xffffffff, ...]
                                  //                      - true  -> floating point values. [0.0, 1.0, ...]
                                  // @ret NumberArray - [RandomNumber, ...]
//{@dev
    Valid(Valid.type(length, "Integer|omit"), Random_values, "length");
    Valid(Valid.type(decimal, "Boolean|omit"), Random_values, "decimal");
    if (length && length < 0) {
        throw new Error("Random_values(length) is invalid value");
    }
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

Random#seed():Integer は、ランダム値を生成するために使用した seed を返します。


```js
function Random_seed() { // @ret Integer - random seed.
    return this._randomSeed;
}
```


## Random.prototype.index

Random#index():Integer は、ランダム値を生成するたびに +1 される index値を返します。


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
``

## XORShift のオリジナルコード

以下は、XORShift のC言語版の実装です。  
C言語版の Xorshift と Random#value() は同じ値を返します。

```c
uint32_t xor128(void) { 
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
