Here is a collection of example configuration files for a variety of popular PHAR projects.

- [Composer](#composer)
- [Silex](#silex)

## <a name="composer"></a>Composer

```json
{
    "alias": "composer.phar",
    "chmod": "0755",
    "directories": ["src"],
    "files": ["LICENSE"],
    "finder": [
        {
            "name": "*.php",
            "exclude": "Tests",
            "in": "vendor"
        }
    ],
    "git-version": "package_version",
    "main": "bin/composer",
    "output": "composer.phar",
    "stub": true
}
```

## <a name="silex"></a>Silex

> For this example, you will need to copy the stub in [this script](https://github.com/fabpot/Silex/blob/master/src/Silex/Util/Compiler.php) into a file called `stub.php`.  This example will also produce a "fat" Silex PHAR.

```json
{
    "alias": "silex.phar",
    "files": [
        "LICENSE"
    ],
    "finder": [
        {
            "name": "*.php",
            "notName": "Compiler.php",
            "exclude": ["Tests", "tests", "test-suite"],
            "in": [
                "src",
                "vendor"
            ]
        }
    ],
    "output": "silex.phar",
    "stub": "stub.php"
}
```