The folder storing a Discuz! X2.5 uploaded attachements usually contains:
* [dir] album (may not appear in early X2.5 versions)
* [dir] block (may not appear in the final X2.5 version)
* [dir] category (may not appear in early X2.5 versions)
* [dir] common (may not appear in early X2.5 versions)
* [dir] forum <---- This is the place where we will import the attachments.
* [dir] group (may not appear in early X2.5 versions)
* [dir] image (may not appear in the final X2.5 version)
* [dir] portal
* [dir] profile (may not appear in early X2.5 versions)
* [dir] swfupload (may not appear in early X2.5 versions)
* [dir] temp
* [file] index.htm (may not appear in early X2.5 versions)

The importer will check path or URL defines in order. If one is not empty, the importer will use it as a path or URL to the old Discuz! X2.5 attachments root. Otherwise, it will get `attachdir` and `attachurl` from the Discuz! database, and use it.
* `DXZ25_CONVERTER_DZX_UPLOAD_PATH`: It should be set to the Discuz! attachments root path that the web server can access, with a trailing slash. Path of a absolute or relative one is accepted. A path starts with `./` is considered relative to the MyBB Merge System.
* `DXZ25_CONVERTER_DZX_UPLOAD_URL`: It should be set to the Discuz! attachments root URL that the web server can access, with a trailing slash.
* [DB] `attachdir`:
* [DB] `attachurl`: