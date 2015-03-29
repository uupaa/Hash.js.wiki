Hash.HMAC は HMAC-SHA1 と HMAC-MD5 ハッシュを計算する機能を提供します。  
HMACの概要は http://en.wikipedia.org/wiki/HMAC をご覧ください。

## API

```js
Hash["HMAC"] = HMAC; // Hash.HMAC(method:String, key:Uint8Array|String, message:Uint8Array|String, hex:Boolean = false):Uint8Array|HexString
```

## Hash.HMAC

Hash.HMAC(method:String, key:Uint8Array|String, message:Uint8Array|String, hex:Boolean = false):Uint8Array|HexString は key と message を元に Hash 値を計算し返します。

method には "SHA1" または "MD5" を指定可能です。

```js
var message = "The quick brown fox jumps over the lazy dog";

Hash.HMAC("MD5", "key", message, true);  // "80070713463e7749b90c2dc24911e275"
Hash.HMAC("MD5", "key", message);        // [128, 7, 7, 19, 70, 62, 119, 73, 185, 12, 45, 194, 73, 17, 226, 117]

Hash.HMAC("SHA1", "key", message, true); // "de7c9b85b8b78aa6bc8a7a36f70a90701c9db4d9"
Hash.HMAC("SHA1", "key", message);       // [222, 124, 155, 133, 184, 183, 138, 166, 188, 138, 122, 54, 247, 10, 144, 112, 28, 157, 180, 217]
```


