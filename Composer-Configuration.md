A nice example of Box creating PHARs is by using it on [Composer][Composer], a very popular PHP package manager.  First you will need to clone Composer's [repository][repository] and install its dependencies.  You will then need to create a new file in the root of the repository, called `box.json`, with the following JSON data.

**box.json**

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

Once you have created the file, you will need to run the `create` command for Box.

    $ php box.phar create

This should be the same as calling Composer's own compiling program.

    $ bin/compile

[Composer]: http://getcomposer.org/
[repository]: http://github.com/composer/composer