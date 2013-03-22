When using the Phar, you will want to require `Slim.phar` instead of `Slim/Slim.php`.

Using box.phar
--------------

```json
{
    "directories": [
        "Slim",
        "vendor"
    ],
    "main": "vendor/autoload.php",
    "output": "Slim.phar",
    "stub": true
}
```