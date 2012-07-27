## Available Commands

- [create](#create)
- [extract](#extract)
- [info](#info)
- [update](#update)
- [validate](#validate)
- [verify](#verify)
- Edit PHARs
    - [Add](#edit-add)
    - [Remove](#edit-remove)
- Private Key
    - [Create](#priv-create)
    - [Extract](#priv-extract)

### <a name="create"></a>create

> Requires that the `phar.readonly` PHP INI setting be disabled (i.e. set to `0`).

```bash
$ php box.phar create
```

The `create` command is used to create a new PHAR.

By default, the command will attempt to locate one of two possible configuration files in the current working directory.  First, it will check for `box.json`, and if that does not exist, it will check for `box.dist.json`.  If neither of these files could not be found, the command will exit with an error message.  If you have placed your configuration file elsewhere, or have named it something else, you may use the `--config` option to tell Box which file to use.

### <a name="extract"></a>extract

> Requires that the `phar.readonly` PHP INI setting be disabled (i.e. set to `0`).

```bash
$ php box.phar extract PHAR
```

The `extract` command will extract the contents of a `PHAR` file.

By default, everything in the PHAR will be extracted.  You may cherry pick which files, or directories, you want by using the `--want` option (one or more times).  The value expected by the `--want` option is the relative path in the PHAR.

Also by default, the contents are extracted to a directory called `PHAR-contents`, where `PHAR` is the name of the PHAR file.  The new directory will be in the same one as the `PHAR` file, overwriting an existing files.  You may change where the contents are extracted to by using the `--out` option.  Note that if you use the `--want` option, the files will be placed in their relative location in the `--out` path.

### <a name="info"></a>info

```bash
$ php box.phar info [PHAR]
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

The `update` command will update the Box application.

By default, the application will not update itself if it is already current.  To force an update, you will need to use the `--force`.

### <a name="validate"></a>validate

```bash
$ php box.phar validate
```

The `validate` command will validate the configuration file.

By default, and like the `create` command, the command will check for `box.json` and then `box.dist.json` for validation.  You may specify the configuration file's location by using the `--config` option.

The command will first check if the file contains valid JSON data.  If it is valid, it will then check for invalid configuration settings.  Any error messages should provide enough information to help you narrow down and fix any configuration issues.

### <a name="verify"></a>verify

```bash
$ php box.phar verify `PHAR`
```

The `verify` command verifies the `PHAR`'s signature.

If the `PHAR` has been signed using a private key, you will need to have the `openssl` extension installed and available.  Also be sure to have the `PHAR`'s public key in the same directory with the appropriate name name (`PHAR`.pubkey).

### Edit PHARs

Box can also edit existing PHARs.

#### <a name="edit-add"></a>Add

```bash
$ php box.phar edit:add PHAR FILE RELATIVE
```

The `edit:add` command will add, or replace an existing, `FILE` to the `PHAR`.

Like creating a new PHAR, the command will process the file before inserting it.  If the file is a binary file, you will need to use the `--bin` option to prevent it from becoming corrupt.  If the file is a stub, you will need to use the `--stub` option to replace the PHAR's stub.

By default, the command will attempt to locate one of two possible configuration files in the current working directory.  First, it will check for `box.json`, and if that does not exist, it will check for `box.dist.json`.  If neither of these files could not be found, the command will exit with an error message.  If you have placed your configuration file elsewhere, or have named it something else, you may use the `--config` option to tell Box which file to use.

#### <a name="edit-remove"></a>Remove

```bash
$ php box.phar edit:remove PHAR RELATIVE
```

The `edit:remove` command will remove an existing file in the `PHAR`.

The `RELATIVE` path is the relative path of the file inside the `PHAR`.

### Private Key

Box includes a couple of simple commands to create private keys and extract their public keys.

#### <a name="priv-create"></a>Create

```bash
$ php box.phar key:create
```

The `key:create` command will generate a new private key.

By default, the command will create a generate an RSA 1024-bit key in PEM format and save it to a file called `private.key` in the current working directory.  To change the key type, you may use the `--type` option.  To change the key size by using the `--bits` option.  You may also change where the generated private key is saved to by using the `--out` option.

The command will prompt for a new passphrase, which you can skip by simply not entering one and hitting <ENTER>.  If you would like to specify the passphrase as a command line option, you may use the `--passphrase` option.

#### <a name="priv-extract"></a>Extract

```bash
$ php box.phar key:extract
```

The `key:extract` command will extract the public key from an existing private key.

By default, the command will use the `private.key` file in the current working directory and output the public key to a file called `public.key` in the current working directory.  You may specify where the private key is by using the `--in` option.  You may also specify where you want the public key to be saved to by using the `--out` option.

The command will prompt for the private key's passphrase, which you can skip, if the private key does not have one, by simply not entering one and hitting <ENTER>.  If you would like to specify the passphrase as a command line option, you may use the `--passphrase` option.