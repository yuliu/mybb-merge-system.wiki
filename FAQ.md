# Character Encoding
If your MyBB installation has `UTF-8` setting turned on, you'd better check the "convert to UTF-8 encoding" option on in database configuration page. However, the encoding can still mess up.

I do see some Chinese characters get translated into ill-formed strings. So I modified `./merge/resources/functions.php` to let `mb*` related functions to use encodings when functioning. It does mitigate a lot. You should check functions `fetch_iconv_encoding()` and even `fetch_mbstring_encoding()`.

For Chinese users, if you use GBK version of Discuz!, or your Discuz!/UCenter tables have `gbk_*_*` charset, use PHP version >= 5.4.0 and change these functions like this:
```
function fetch_mbstring_encoding($mysql_encoding)
{
	$mysql_encoding = explode("_", $mysql_encoding);
	switch($mysql_encoding[0])
	{
		case "utf8":
		case "utf8mb4":
			return "UTF-8";
			break;
		case "latin1":
			return "ISO-8859-1";
			break;
		case "gbk":
			return "GB18030";	// Use "GB18030" instead of GB2312, and use PHP >= 5.4.0
			break;
		default:
			return strtoupper($mysql_encoding[0]);
	}
}
```

**Applies to:**\
Discuz! GBK versions