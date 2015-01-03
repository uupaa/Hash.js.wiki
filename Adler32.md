## Hash.Adler32

Hash.Adler32(source:Uint8Array):UINT32 は xxHash を計算し返します。

```js
var source = Hash.STR_U8A("0123456789abcdef");
var hash = Hash.Adler32(source).toString(16); // "1f6b0463"
```

## Hash.Adler32String

Hash.Adler32String(source:String):HexString は Hash.XXHash の別バージョンです。  
source, 戻り値の型が異なります。

```js
var hash = Hash.Adler32String("0123456789abcdef"); // "1f6b0463"
```
