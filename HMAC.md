Hash.HMAC は HMAC-SHA1 と HMAC-MD5 ハッシュを計算する機能を提供します。  
HMACの概要は http://en.wikipedia.org/wiki/HMAC をご覧ください。

## API

```js
Hash["HMAC"]           = HMAC;          // Hash.HMAC(method:String, key:Uint8Array, message:Uint8Array):Uint8Array
Hash["HMACString"]     = HMACString;    // Hash.HMACString(method:String, key:String, message:String):String
```

## Hash.HMAC

Hash.HMAC(method:String, key:Uint8Array, message:Uint8Array):Uint8Array は key と message を元に計算した16進文字列(0-9,a-f)を返します。
method には "SHA1" または "MD5" を指定します。

```js
var key = Hash.STR_U8A("key");
var message = Hash.STR_U8A("The quick brown fox jumps over the lazy dog");
var hash = Hash.HMAC("SHA1", key, message); // [222, 124, 155, 133, 184, 183, 138, 166, 188, 138, 122, 54, 247, 10, 144, 112, 28, 157, 180, 217]
```


## Hash.HMACString

Hash.HMACString(method:String, key:String, message:String):String は Hash.HMAC の別バージョンです。  
key, message, 戻り値の型が異なります。

```js
var hash = Hash.HMACString("MD5", "key", "The quick brown fox jumps over the lazy dog"); // "80070713463e7749b90c2dc24911e275"
```
