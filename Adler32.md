Adler32 は、Uint8Array や String から Adler32 を計算し返します。

## API

```js
Hash["Adler32"] = Adler32; // Hash.Adler32(source:Uint8Array|String, seed:Integer = 1, hex:Boolean = false):UINT32|HexString
```

## Hash.Adler32

Hash.Adler32(source:Uint8Array|String, seed:Integer = 1, hex:Boolean = false):UINT32|HexString は Adler32 を計算し返します。

```js
Hash.Adler32("0123456789abcdef", 1, true); // "1f6b0463"
Hash.Adler32("0123456789abcdef");          //  527107171
```
