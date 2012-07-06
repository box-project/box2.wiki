To configure Box for your PHP ARchive (PHAR), you will need to create a `box.json` file.

- [box.json](#example)
    - [algorithm](#algorithm)
    - [alias](#alias)
    - [base-path](#basepath)
    - [directories](#directories)
    - [files](#files)
    - [finder](#finder)
    - [git-version](#gitversion)
    - [main](#main)
    - [output](#output)
    - [replacements](#replacements)
    - [stub](#stub)

## <a name="example"></a>box.json

> This is an example box.json file that uses all of the available settings.

```json
{
    "algorithm": 2,
    "alias": "example.phar",
    "base-path": "/path/to/app",
    "directories": [
        "dir/one",
        "dir/two"
    ],
    "files": [
        "file/one.php",
        "file/two.php"
    ],
    "finder": [
        {
            "name": "*.php",
            "in": "lib/one"
        },
        {
            "name": "*.php",
            "exclude": "Tests",
            "in": "lib/one"
        }
    ],
    "git-version": "package_version",
    "main": "bin/main.php",
    "output": "example.phar",
    "replacements": {
        "tag1": "Value 1",
        "tag2": "Value 2"
    },
    "stub": "src/stub.php"
}
```

### <a name="algorithm"></a>algorithm

The `algorithm` option is used to set what signature algorithm you want to use.  By default, this option is set to **Phar::SHA1**.  You may find other available algorithms at the [Phar constants][PharAlgorithms] page.  The decimal value of the constant is expected in the configuration file.  You can use the following table as a guide:

- `Phar::MD5`: 1
- `Phar::SHA1`: 2
- `Phar::SHA256`: 3
- `Phar::SHA512`: 4
- `Phar::OPENSSL`: 5

> A [request](/kherge/Box/issues/2) has been opened for a better way of setting algorithms.

> A [request](/kherge/Box/issues/3) has been opened to support using OpenSSL for signing.

### <a name="alias"></a>alias

The `alias` is the name of the stream used for loading files from within the PHAR.  The name of the alias is registered using the [`Phar::mapPhar()`][mapPhar] method when used with the Box generated stub.  The default alias is **default.phar**.

```php
#!/usr/bin/env php
<?php

    Phar::mapPhar('default.phar');

    __HALT_COMPILER();

```

### <a name="basepath"></a>base-path
### <a name="directories"></a>directories
### <a name="files"></a>files
### <a name="finder"></a>finder
### <a name="gitversion"></a>git-version
### <a name="main"></a>main
### <a name="output"></a>output
### <a name="replacements"></a>replacements
### <a name="stub"></a>stub

[mapPhar]: http://us2.php.net/manual/en/phar.mapphar.php
[PharAlgorithms]: http://us3.php.net/manual/en/phar.constants.php#phar.constants.signature