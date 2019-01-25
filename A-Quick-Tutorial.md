Using Pusheh is really easy. Read this simple tutorial to get familiar with it.

Ready? First, let us create a directory:

```php
use MAChitgarha\Component\Pusheh;

Pusheh::createDir(__DIR__ . "/src");
```

You can create nested directories, which means that the directories will be created one by one to until reaching the last directory:

```php
Pusheh::createDirRecursive(__DIR__ . "/lib/cache/app");
```

Do want to clear a directory, but keep the directory itself?

```php
Pusheh::clearDir("/tmp");
```

You can also remove a directory:

```php
// Removing an empty directory
Pusheh::removeDir("config");

// Removing a directory with all of its contents, i.e. a non-empty directory
Pusheh::removeDirRecursive(__DIR__ . "bin");
```

__CAUTION__: Use the latest methods (e.g. `Pusheh::removeDirRecursive()`) at your own risk. The operation cannot be undone. Be careful.