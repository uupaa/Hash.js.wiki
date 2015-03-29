Hash.SHA1 は、Uint8Array や String から SHA1 Hash の値を計算し返します。

## API

```js
Hash["SHA1"] = SHA1; // Hash.SHA1(source:Uint8Array|String, hex:Boolean = false):Uint8Array|HexString
```


## Hash.SHA1

Hash.SHA1(source:Uint8Array|String):Uint8Array|HexString は SHA1 Hash を計算し返します。

```js
var hallo = new Uint8Array([104, 101, 108, 108, 111]);
Hash.SHA1(hallo, true); // "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
Hash.SHA1("hello", true); // "aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d"
Hash.SHA1("hello"); // [170, 244, 198, 29, 220, 197, 232, 162, 218, 190, 222, 15, 59, 72, 44, 217, 174, 169, 67, 77]
```

