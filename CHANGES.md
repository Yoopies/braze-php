# CHANGELOG

## 0.1.0

 * Allow Guzzle 8. Guzzle 8 throws a `NetworkException` instead of a `ConnectException` when the connection is lost after it was opened (e.g. read timeout): check your `catch` blocks
 * Drop Guzzle 6, which is no longer maintained. PHP 7.2.5 is now required, as in Guzzle 7
 * Fix the PHP 8.4 deprecation of the implicitly nullable `$endpoint` parameter

## 1.0.0-b1 (2021-03-10)

 * initial beta release
