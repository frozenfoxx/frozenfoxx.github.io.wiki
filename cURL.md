[cURL](https://curl.haxx.se/) is a powerful and popular tool for transfering data using URLs.

# Basic Operations
* __Basic HTTP Auth:__ `curl -u [name]:[password] [URL]`
* __Basic HTTP Auth w/Data:__ `curl [url] -u [name]:[password] -d [data]`
* __Download from FTP server:__ `curl -u [ftpuser]:[ftppass] -O ftp://[host]/[path]/[file name]`
* __Download by proxy server:__ `curl -x [proxy url]:[port] [url]`
* __Ignore SSL Cert:__ `curl -k [URL]`

# Advanced Operations
* __JSON POST:__ `curl -X POST -H "Content-Type: application/json" -H "Authorization: [type] [key]" -d '{"key1":"value1","key2":"value2","key3":literal3,"list4":["listval1","listval2","listval3"]}' [URL]`
* __Use ranges to download or list according to a range:__ `curl ftp://[url]/[path]/[a-z]/`
 * __Note:__ in this case the `[a-z]` is literal and will look for files named `a` to `z`.

# Hacks
## Local
* __Copy Files Locally:__ `curl -o [destination] FILE://[source]`
 * *Example*:  `curl -o targetfile.txt FILE://mnt/somewhere/targetfile.txt`

## FTP
* __List FTP server contents:__ `curl -u [ftpuser]:[ftppass] -O ftp://[host]/[path]/`
* __Upload a file to an FTP server:__ `curl -u [ftpuser]:[ftppass] -T [filename] ftp://[url]`
* __Upload multiple files to an FTP server:__ `curl -u [ftpuser]:[ftppass] -T "{[file1],[file2]}" ftp://[url]`
* __Upload a file from STDIN to an FTP server:__ `curl -u [ftpuser]:[ftppass] -T - ftp://[url]/[path]/[filename]`
