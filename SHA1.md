Hash.SHA1 は、Uint8Array や String から SHA1 Hash の値を計算し返します。

## API

```js
Hash["SHA1"]           = SHA1;          // Hash.SHA1(source:Uint8Array):Uint8Array
Hash["SHA1String"]     = SHA1String;    // Hash.SHA1String(source:String):HexString
```


## Hash.SHA1

Hash.SHA1(source:Uint8Array):Uint8Array は SHA1 Hash を計算し返します。

```js
var source = Hash.STR_U8A("hello");
var hash = Hash.SHA1(source); // [170, 244, 198, 29, 220, 197, 232, 162, 218, 190, 222, 15, 59, 72, 44, 217, 174, 169, 67, 77]
```

## Hash.SHA1String

Hash.SHA1String(source:String):HexString は Hash.SHA1 の別バージョンです。  
source, 戻り値の型が異なります。

```js
var hash = Hash.SHA1String("hello"); // "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
```

