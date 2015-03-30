XXHash は Uint8Array や String から [xxHash](https://code.google.com/p/xxhash/) 値を計算し返します。

## API

```js
Hash["XXHash"] = XXHash; // Hash.XXHash(source:Uint8Array|String, seed:Integer = 0, hex:Boolean = false):UINT32|HexString
```

## Hash.XXHash

Hash.XXHash(source:Uint8Array|String, seed:Integer = 0, hex:Boolean = false):UINT32|HexString は xxHash を計算し返します。

```js
Hash.XXHash("0123456789abcdef", 0, true); // "c2c45b69"
Hash.XXHash("0123456789abcdef");          // 3267648361
```
