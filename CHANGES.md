# CHANGELOG

## 0.1.0

 * Allow Guzzle 8. Guzzle 8 throws a `NetworkException` instead of a `ConnectException` when the connection is lost after it was opened (e.g. read timeout): check your `catch` blocks
 * Drop Guzzle 6 and PHP 7, which are no longer maintained. PHP 8.2 is now required
 * Fix the PHP 8.4 deprecation of the implicitly nullable `$endpoint` parameter

## 1.0.0-b1 (2021-03-10)

 * initial beta release
