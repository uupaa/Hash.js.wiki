XXHash は Uint8Array や String から [xxHash](https://code.google.com/p/xxhash/) の値を計算し返します。

## API

```js
Hash["XXHash"]         = XXHash;        // Hash.XXHash(source:Uint8Array, seed:Integer = 0):UINT32
Hash["XXHashString"]   = XXHashString;  // Hash.XXHashString(source:String, seed:Integer = 0):HexString
```

## Hash.XXHash

Hash.XXHash(source:Uint8Array):UINT32 は xxHash を計算し返します。

```js
var source = Hash.STR_U8A("0123456789abcdef");
var hash = Hash.XXHash(source).toString(16); // "c2c45b69"
```

## Hash.XXHashString

Hash.XXHashString(source:String):HexString は Hash.XXHash の別バージョンです。  
source, 戻り値の型が異なります。

```js
var hash = Hash.XXHashString("0123456789abcdef"); // "c2c45b69"
```
