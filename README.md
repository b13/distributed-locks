# Distributed Locks for TYPO3—Redis Locking for Several Frontend Nodes

> 📖 **Full documentation:** [b13.com/typo3-extensions/distributed-locks/documentation](https://b13.com/typo3-extensions/distributed-locks/documentation?utm_source=readme&utm_medium=referral&utm_campaign=distributed-locks)

TYPO3 has three built-in locking strategies (semaphore, simple, and file). On a multi-tier system with several
frontend nodes and a shared NFS file system, none of them works well. Redis is our weapon of choice for handling
multi-node scenarios, and works just fine with TYPO3 and Caching.

This extension provides a Redis Locking mechanism to store the locks in a (shared) Redis database. If Redis
is unavailable, the site keeps running with TYPO3's file locking.

## Compatibility

TYPO3 v12.4, v13.4, v14.3, and v15, PHP 8.1+, the PHP extension `php-redis`, and a Redis server.

## Installation

```bash
composer require b13/distributed-locks
```

Then add the following lines to `config/system/additional.php`:

```php
$GLOBALS['TYPO3_CONF_VARS']['SYS']['locking']['redis'] = [
    'hostname' => '127.0.0.1',
    'database' => 12
];
```

## Documentation

The [documentation on b13.com](https://b13.com/typo3-extensions/distributed-locks/documentation?utm_source=readme&utm_medium=referral&utm_campaign=distributed-locks)
covers all options, switching the strategy off per context, and what happens when Redis is unavailable.
The same chapters are in the [Documentation](Documentation/Index.md) folder.

## Credits

Distributed Locks was created by Benni Mack and is maintained by
[b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=distributed-locks), Stuttgart, Germany.

Thanks to Alexander Miehe for the initial extension and the conceptual work.

[Read the Distributed Locks documentation on b13.com](https://b13.com/typo3-extensions/distributed-locks/documentation?utm_source=readme&utm_medium=referral&utm_campaign=distributed-locks) or
[find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=distributed-locks)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
