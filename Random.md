Random.js は [Xorshift](http://www.jstatsoft.org/v08/i14/paper) を JavaScript で実装したものです。

## Math.random の抱える3つの欠陥

JavaScript の乱数生成機能( Math.random )には3つの欠陥があります。

1. ランダムシードを設定できません
2. 乱数に再現性がありません
3. 乱数生成器が一つしかなく、複数の乱数ツリーを作成し、同時に扱う事ができません。

乱数を使ったゲームをテストするには、Math.random のこれらの欠陥を克服した乱数生成器が必要となります。
  
## Random#value による問題の解決

Random#value を使うことで、Math.random の抱える問題を解決することができます。

Random#value には、以下の特徴があります

- 高品質で再現性のある乱数を素早く生成することができます
- Random.value() は、Math.random と同様の使い方ができます(デフォルトの乱数生成器を使って乱数を生成します)
- new Random(seed).value() で新しい乱数生成器を作成し、乱数を生成することができます

## Index

- 最初から存在する乱数生成器を使い、乱数を生成する
    - [Random.seed](#randomseed)():Integer
    - [Random.index](#randomindex)():Integer
    - [Random.value](#randomvalue)(decimal:Boolean = 0):Number
    - [Random.values](#randomvalues)(length:Integer = 0, decimal:Integer = 0):NumberArray
- 新しい乱数生成器を生成し、乱数を生成する
    - new [Random](#random)(randomSeed:Integer = 0, startIndex:Integer = 0)
    - [Random#seed](#randomprototypeseed)():Integer
    - [Random#index](#randomprototypeindex)():Integer
    - [Random#value](#randomprototypevalue)(decimal:Boolean = false):Number
    - [Random#values](#randomprototypevalues)(length:Integer = 0, decimal:Boolean = false):NumberArray


## Random
new Random(randomSeed:Integer = 0, startIndex:Integer = 0) は、
randomSeed の値(0〜35)で乱数生成器を初期化します。

startIndex を指定された場合は乱数生成器の index を進めた状態にします。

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

Random#seed():Integer は、乱数生成器を初期化するために使用した randomSeed を返します。


```js
function Random_seed() { // @ret Integer - random seed.
    return this._randomSeed;
}
```


## Random.prototype.index

Random#index():Integer は、乱数を生成するたびに +1 される index の値を返します。

seed と index を指定し、new [Random](#random)(seed, index) すると、
同じ乱数を生成する乱数生成器の複製を作成できます。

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

## Random.seed

Random.seed は、常に 0 を返します。

## Random.index

Random.index は最初から存在する乱数生成器の index の値を返します。

## Random.value

Random.value(decimal:Boolean = false):Number は最初から存在する乱数生成器を使って乱数を生成します。

## Random.values

Random.values(length:Integer = 0, decimal:Boolean = false):NumberArray は最初から存在する乱数生成器を使って乱数の配列を生成します。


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
