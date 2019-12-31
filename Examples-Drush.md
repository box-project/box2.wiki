These are configuration settings that can be used to build the [Drush 10](https://github.com/drush/drush) Phar, a command line tool for the PHP framework Drupal.

1. Create an empty directory and change into it: 
````bash
if [[ $(basename $(pwd)) != 'drush-phar' ]]; then mkdir drush-phar; cd drush-phar; fi
````
2. Download the code: 
````bash
ls composer.lock || composer require drush/drush
````
3. Create a `box.json` configuration file with the following content:
````json
{
    "alias": "drush-10.1.1.phar",
    "chmod": "0755",
    "directories": ["vendor"],
    "finder": [
        {
            "name": "*.php",
            "exclude": ["Tests"],
            "in": "vendor"
        }
    ],
    "main": "vendor/drush/drush/drush.php",
    "output": "drush-10.1.1.phar",
    "stub": true
}
````
4. Run Box build: `php box.phar build`

You will now have a file called `composer.phar` which should be identical in functionality, and nearly identical in file size (if not smaller) than the original Phar.

Using box.phar
--------------

```json
{
    "alias": "composer.phar",
    "chmod": "0755",
    "directories": ["src"],
    "files": [
        "LICENSE",
        "res/composer-schema.json",
        "res/spdx-identifier.json"
    ],
    "finder": [
        {
            "name": "*.php",
            "exclude": ["Tests"],
            "in": "vendor"
        }
    ],
    "git-version": "package_version",
    "main": "bin/composer",
    "output": "composer.phar",
    "stub": true
}
```

Using kherge/box (Composer)
---------------------------

```json
{
    "alias": "composer.phar",
    "chmod": "0755",
    "directories": ["src"],
    "files": [
        "LICENSE",
        "res/composer-schema.json",
        "res/spdx-identifier.json",
        "vendor/herrera-io/file-system-functions/src/lib/fs_functions.php",
        "vendor/herrera-io/json/src/lib/json_version.php",
        "vendor/herrera-io/phar-update/src/lib/constants.php"
    ],
    "finder": [
        {
            "name": "*.php",
            "exclude": [
                "herrera-io",
                "kherge",
                "phpseclib",
                "phpunit",
                "Tests",
                "yaml"
            ],
            "in": "vendor"
        }
    ],
    "git-version": "package_version",
    "main": "bin/composer",
    "output": "composer.phar",
    "stub": true
}
```