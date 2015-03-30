Hash.MurMur は Uint8Array や String から MurMur Hash を計算します。

## API

```js
Hash["Murmur"] = Murmur; // Hash.Murmur(source:Uint8Array|String, seed:Integre = 0, hex:Boolean = false):Uint8Array|HexString
```


## Hash.Murmur

Hash.Murmur(source:Uint8Array|String, seed:Integre = 0, hex:Boolean = false):Uint8Array|HexString は Murmur Hash を計算し返します。

```js
Hash.Murmur("abcdefg", 0, true); // "883c9b06"
Hash.Murmur("abcdefg");          //  2285673222
```