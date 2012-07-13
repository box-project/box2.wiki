# Table of Contents

- [create](#create)
- [extract](#extract)
- [update](#update)
- [verify](#verify)

## <a name="create"></a>create

```bash
$ php box.phar create
```

The `create` command will generate a new PHAR.  If a PHAR with the configured name already exists, the existing PHAR will be deleted.  By default, Box will check `box.json`, and then `box.dist.json` for configuration settings.  You may specify an alternative location or name for the configuration file by using the `--config` option.

## <a name="extract"></a>extract

```bash
$ php box.phar extract name.phar
```

The `extract` command will extract the contents of the specified PHAR.  By default, using the example above, the contents of the PHAR will be extracted to `name.phar-contents`.  You may change where the contents are extracted to by using the `--out` option.

## <a name="update"></a>update

```bash
$ php box.phar update
```

The `update` command will check this repository for a new version of Box.  If an update is found, the update will be loaded and the new Box application will replace the current one.

> Note: Because no "stable" version has been released yet, all updates will be for the latest development release.

## <a name="verify"></a>verify

```bash
$ php box.phar verify name.phar
```

The `verify` command will verify the PHAR's signature.  If the PHAR is signed using OpenSSL, be sure that the corresponding public is properly named in the same directory as the PHAR.