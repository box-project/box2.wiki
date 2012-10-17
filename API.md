The Box class is an extension of the [PDO](http://php.net/class.pdo) class.

## API

### __construct($fname, $flags = 0, $alias = null)
### compactSource($source)
### createStub()
### doReplacements($source)
### importFile($absolute, $relative, $main = false)
### importSource($relative, $source, $main = false)
### setCompactor(Closure $compactor)
### setIntercept($toggle)
### setReplacements(array $replacements)
### setStubFile($file, $replace = false)
### usePrivateKeyFile($file, $pass = null)