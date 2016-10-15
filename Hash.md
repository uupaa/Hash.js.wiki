## Namespace

Entity of Hash module is located in the global.WebModule.Hash.  
If you want [publish to global namespace](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> Hash モジュールの実体は、global.WebModule.Hash にあります。  
> [global 名前空間に直接公開](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)する事もできます。その場合は global.Hash でもアクセス可能になります。

## API

- [Hash.MD5](#hashmd5)
- [Hash.SHA1](#hashsha1)
- [Hash.HMAC](#hashhmac)
- [Hash.Adler32](#hashadler32)
- [Hash.XXHash](#hashxxhash)
- [Hash.Murmur](#hashmurmur)
- [Hash.CRC](#hashcrc)

## Hash.MD5

Hash.MD5(**source**:Uint8Array|String, **hex**:Boolean = false):Uint8Array|HexString は MD5 Hash を計算し返します。

```js
var hallo = new Uint8Array([104, 101, 108, 108, 111]);

Hash.MD5(hallo, true);   // "5d41402abc4b2a76b9719d911017c592"
Hash.MD5("hello", true); // "5d41402abc4b2a76b9719d911017c592"
Hash.MD5("hello");       // [93, 65, 64, 42, 188, 75, 42, 118, 185, 113, 157, 145, 16, 23, 197, 146]
```

## Hash.SHA1

Hash.SHA1(**source**:Uint8Array|String, **hex**:Boolean = false):Uint8Array|HexString は SHA1 Hash を計算し返します。

```js
var hallo = new Uint8Array([104, 101, 108, 108, 111]);

Hash.SHA1(hallo, true);   // "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
Hash.SHA1("hello", true); // "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
Hash.SHA1("hello");       // [170, 244, 198, 29, 220, 197, 232, 162, 218, 190, 222, 15, 59, 72, 44, 217, 174, 169, 67, 77]
```

## Hash.HMAC

Hash.HMAC(**method**:String, **key**:Uint8Array|String, **message**:Uint8Array|String, **hex**:Boolean = false):Uint8Array|HexString は key と message を元に HMAC-SHA1 Hash または HMAC-MD5 Hash 値を計算し返します。

method には "SHA1" または "MD5" を指定可能です。  
HMACの概要は http://en.wikipedia.org/wiki/HMAC を参照してください。

```js
var message = "The quick brown fox jumps over the lazy dog";

Hash.HMAC("MD5", "key", message, true);  // "80070713463e7749b90c2dc24911e275"
Hash.HMAC("MD5", "key", message);        // [128, 7, 7, 19, 70, 62, 119, 73, 185, 12, 45, 194, 73, 17, 226, 117]

Hash.HMAC("SHA1", "key", message, true); // "de7c9b85b8b78aa6bc8a7a36f70a90701c9db4d9"
Hash.HMAC("SHA1", "key", message);       // [222, 124, 155, 133, 184, 183, 138, 166, 188, 138, 122, 54, 247, 10, 144, 112, 28, 157, 180, 217]
```

## Hash.Adler32

Hash.Adler32(**source**:Uint8Array|String, **hex**:Boolean = false, **seed**:Integer = 1):UINT32|HexString は Adler32 を計算し返します。

```js
Hash.Adler32("0123456789abcdef", true); // "1f6b0463"
Hash.Adler32("0123456789abcdef");       //  527107171
```

## Hash.XXHash

Hash.XXHash(**source**:Uint8Array|String, **hex**:Boolean = false, **seed**:Integer = 0):UINT32|HexString は [xxHash](https://code.google.com/p/xxhash/) を計算し返します。

```js
Hash.XXHash("0123456789abcdef", true); // "c2c45b69"
Hash.XXHash("0123456789abcdef");       // 3267648361
```

## Hash.Murmur

Hash.Murmur(**source**:Uint8Array|String, **hex**:Boolean = false, **seed**:Integre = 0):Uint8Array|HexString は Murmur3  Hash を計算し返します。



```js
Hash.Murmur("abcdefg", true); // "883c9b06"
Hash.Murmur("abcdefg");       //  2285673222
```

## Hash.CRC

Hash.CRC(**source**:Uint8Array|String, **model**:CRCModelNumber, **options**:Object = {}):UINT32|HexString は CRC を計算し、UINT32 の数値か、16進文字列を返します。

| options                     |                       |
|-----------------------------|-----------------------|
| options.hex:Boolean = false | 16進文字列を返します     |
| options.offset:UINT32 = 0   | source の読み込み開始位置を指定します |
| options.length:UINT32 = source.length | source を長さを指定します |

CRCModelNumber に計算方法を指定します。以下の値を指定できます。

| CRCModelNumber   |                                               |
|------------------|-----------------------------------------------|
| Hash.CRC16_CCITT | X.25, V.41, CDMA, Bluetooth, HDLC, PPP, IrDA で使われている CRC-16-CCITT を計算します |
| Hash.CRC16_IBM   | SDLC, USB で使われている CRC-16-IBM を計算します |
| Hash.CRC32       | Zlib, PNG で使われている CRC-32 を計算します      |
| Hash.CRC32_MPEG2 | MPEG-2 TS で使われている CRC-32/MPEG2 を計算します |

```js
Hash.CRC("hello", Hash.CRC16_CCITT, { hex: true }); // -> "000032ac"
Hash.CRC("hello", Hash.CRC16_IBM,   { hex: true }); // -> "000034d2"
Hash.CRC("hello", Hash.CRC32,       { hex: true }); // -> "3610a686"
Hash.CRC("hello", Hash.CRC32);                      // -> 907060870
Hash.CRC("hello", Hash.CRC32_MPEG2);                // -> 3872299714
```


