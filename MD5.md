Hash.MD5 は Uint8Array や String から MD5 Hash を計算します。

## API

```js
Hash["MD5"]            = MD5;           // Hash.MD5(source:Uint8Array):Uint8Array
Hash["MD5String"]      = MD5String;     // Hash.MD5String(source:String):HexString
```


## Hash.MD5

Hash.MD5(source:Uint8Array):Uint8Array は MD5 Hash を計算し返します。

```js
var source = Hash.STR_U8A("hello");
var hash = Hash.MD5(source); // [93, 65, 64, 42, 188, 75, 42, 118, 185, 113, 157, 145, 16, 23, 197, 146]
```

## Hash.MD5String

Hash.MD5String(source:String):HexString は Hash.MD5 の別バージョンです。  
source, 戻り値の型が異なります。

```js
var hash = Hash.MD5String("hello");  // "5d41402abc4b2a76b9719d911017c592"
```
