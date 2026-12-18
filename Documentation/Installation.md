# Installation

## Requirements

This extension supports TYPO3 v12.4, v13.4, v14.3 and v15. It requires PHP 8.1+, the PHP extension
`php-redis`, and a Redis server.

## Installation

Install this extension via composer:

```bash
composer require b13/distributed-locks
```

Now add the following lines to `config/system/additional.php` to activate Redis Locking.

```php
$GLOBALS['TYPO3_CONF_VARS']['SYS']['locking']['redis'] = [
    'hostname' => '127.0.0.1',
    'database' => 12
];
```

`hostname` and `database` are required. All other options are described in
[Configuration](Configuration.md).
