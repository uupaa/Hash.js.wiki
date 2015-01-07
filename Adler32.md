Adler32 は、Uint8Array や String から Adler32 を計算し返します。

## API

```js
Hash["Adler32"]        = Adler32;       // Hash.Adler32(source:Uint8Array, value:Integer = 1):UINT32
Hash["Adler32String"]  = Adler32String; // Hash.Adler32String(source:String, value:Integer = 1):HexString
```

## Hash.Adler32

Hash.Adler32(source:Uint8Array):UINT32 は Adler32 を計算し返します。

```js
var source = Hash.STR_U8A("0123456789abcdef");
var hash = Hash.Adler32(source).toString(16); // "1f6b0463"
```

## Hash.Adler32String

Hash.Adler32String(source:String):HexString は Hash.Adler32 の別バージョンです。  
source と戻り値の型が異なります。

```js
var hash = Hash.Adler32String("0123456789abcdef"); // "1f6b0463"
```
