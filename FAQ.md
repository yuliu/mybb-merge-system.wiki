# Character Encoding
~~If your MyBB installation has `UTF-8` setting turned on, you'd better check the "convert to UTF-8 encoding" option on in database configuration page. However, the encoding can still mess up.~~

~~I do see some Chinese characters get translated into ill-formed strings. So I modified `./merge/resources/functions.php` to let `mb*` related functions to use encodings when functioning. It does mitigate a lot. You should check functions `fetch_iconv_encoding()` and even `fetch_mbstring_encoding()`.~~

Now, the `dzucenter` and `dzx25` converters can handle `GBK`, `BIG5`, `UTF-8` encodings well, or mostly well. They have their own `encode_to_utf8()` functions that call their own versions of `fetch_mbstring_encoding()`. See the convert's board file for detail. Any problem, please create a issue.

**Applies to:**\
Board converter: `dzucenter`, `dzx25`.\
Discuz! all versions.