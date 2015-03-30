Hash.MurMur は Uint8Array や String から MurMur Hash を計算します。

## API

```js
Hash.CRC32(source:Uint8Array|String, offset:UINT32 = 0, length:UINT32 = 0, crc:UINT32 = 0, hex:Boolean = false):UINT32|HexString

```


## Hash.CRC32

Hash.CRC32(source:Uint8Array|String, offset:UINT32 = 0, length:UINT32 = 0, crc:UINT32 = 0, hex:Boolean = false):UINT32|HexString は CRC32 を計算し返します。

```js
Hash.CRC32("hello", 0, true); // "883c9b06"
Hash.CRC32("hello");          //  2285673222
```