Here's an incomplete table showing encoding/charest mapping between a MySQL charset, iconv encoding and `mb_` encoding. It may be useful when you need string encoding conversion.

| iconv encoding| MySQL Charset | `mb_` encoding |
| ------------- |:-------------:| ---------------|
| UTF-8         | utf8          |          UTF-8 |
| UTF-8         | utf8mb4       |          UTF-8 |
| --------------| **European**  | ---------------|
| ISO-8859-1    | latin1        |     ISO-8859-1 |
| ISO-8859-1    | latin2        |     ISO-8859-2 |
| --------------|   **Asian**   | ---------------|
| CP936         | gb2312        | EUC-CN / CP936 / GB2312 |
| GBK           | gbk           |       *(none)* |
| GB18030       | gb18030       |        GB18030 |
| BIG5          | big5          |          BIG-5 |



iconv:
* How [PHP iconv](https://www.php.net/manual/en/intro.iconv.php) works depends on the system's `iconv` implementation.
* See also [GNU libiconv](https://www.gnu.org/software/libiconv/).
* **ISO-8859-\***, * can be `1`, `2`, `3`, `4`, `5`, `7`, `9`, `10`, `13`, `14`, `15`, `16`.

MySQL:
* MySQL charset list: [5.5](https://dev.mysql.com/doc/refman/5.5/en/charset-charsets.html), [5.6](https://dev.mysql.com/doc/refman/5.6/en/charset-charsets.html), [5.7](https://dev.mysql.com/doc/refman/5.7/en/charset-charsets.html), [8.0](https://dev.mysql.com/doc/refman/8.0/en/charset-charsets.html).
* **GB18030** is supported by MySQL version `5.5`, `5.7`, `8.0`, but **not** *5.6*.

`mb_` functions:
* [Supported Character Encodings](https://www.php.net/manual/en/mbstring.supported-encodings.php).
* **ISO-8859-\***, * can be `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `13`, `14`, `15`, `16`.
* **GB2312** can still be used, which is used as [**EUC-CN**](https://en.wikipedia.org/wiki/Extended_Unix_Code#EUC-CN) and covered by [**CP936**](https://en.wikipedia.org/wiki/Code_page_936_(Microsoft_Windows)), although it's not listed in the supported encoding page.
* [**GB18030**](https://en.wikipedia.org/wiki/GB_18030) is supported since PHP 5.4.0, supports both Simplified Chinese and Traditional Chinese characters, covers **GBK**. A sequence in this encoding can probably be detected as a UTF-8 string by `mb_detect_encoding()` and vice versa, and thus a correct `mb_detect_order` matters.

