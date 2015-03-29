Hash.MD5 は Uint8Array や String から MD5 Hash を計算します。

## API

```js
Hash["MD5"] = MD5; // Hash.MD5(source:Uint8Array|String):Uint8Array|HexString
```


## Hash.MD5

Hash.MD5(source:Uint8Array|String, hex:Boolean = false):Uint8Array|HexString は MD5 Hash を計算し返します。

```js
var hallo = new Uint8Array([104, 101, 108, 108, 111]);
Hash.MD5(hallo, true); // "5d41402abc4b2a76b9719d911017c592"
Hash.MD5("hello", true); // "5d41402abc4b2a76b9719d911017c592"
Hash.MD5("hello"); // [93, 65, 64, 42, 188, 75, 42, 118, 185, 113, 157, 145, 16, 23, 197, 146]

```