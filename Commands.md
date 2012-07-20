## Available Commands

- [create](#create)
- [extract](#extract)
- [info](#info)
- [update](#update)
- [validate](#validate)
- [verify](#verify)

### <a name="create"></a>create

```bash
$ php box.phar create
```

The `create` command will generate a new PHAR.  If a PHAR with the configured name already exists, the existing PHAR will be deleted.  By default, Box will check `box.json`, and then `box.dist.json` for configuration settings.  You may specify an alternative location or name for the configuration file by using the `--config` option.

### <a name="extract"></a>extract

```bash
$ php box.phar extract name.phar
```

The `extract` command will extract the contents of the specified PHAR.  By default, using the example above, the contents of the PHAR will be extracted to `name.phar-contents`.  You may change where the contents are extracted to by using the `--out` option.

### <a name="info"></a>info

```bash
$ php box.phar info
```

The `info` command, without any arguments, will display the PHAR extension's

- API version
- supported compression algorithms
- and supported signature algorithms

The command will accept one or more arguments, which are paths to PHAR files.  For each PHAR file, the

- used API version
- compression algorithm
- availability of metadata
- and signature algorithm

are shown.

### <a name="update"></a>update

```bash
$ php box.phar update
```

The `update` command will check this repository for a new version of Box.  If an update is found, the update will be loaded and the new Box application will replace the current one.

> Note: Because no "stable" version has been released yet, all updates will be for the latest development release.

### <a name="validate"></a>validate

```bash
$ php box.phar validate
```

The `validate` command will validate the configuration file in the current work directory for invalid configuration options or syntax.  An alternative configuration file path may be specified using the `--config` option.

### <a name="verify"></a>verify

```bash
$ php box.phar verify name.phar
```

The `verify` command will verify the PHAR's signature.  If the PHAR is signed using OpenSSL, be sure that the corresponding public is properly named in the same directory as the PHAR.