# Configuration

All options live in `$GLOBALS['TYPO3_CONF_VARS']['SYS']['locking']['redis']`, usually set in
`config/system/additional.php`.

| Option | Type | Default | Description |
|---|---|---|---|
| `hostname` | string | – | Host of the Redis server (required) |
| `database` | int | – | Redis database number (required) |
| `port` | int | `6379` | Port of the Redis server |
| `ttl` | int | `30` | Lifetime of a lock in seconds |
| `password` | string | – | Password, necessary for secure authentication if required by Redis |
| `username` | string | – | Username, if required by Redis |
| `priority` | int | `95` | Priority of this locking strategy, see the Locking API documentation of TYPO3 |
| `connectionTimeout` | float | `0.0` | Seconds to wait for the connection to the Redis server, `0.0` = no timeout |
| `persistentConnection` | bool | `false` | Use a persistent connection to the Redis server |
| `gracefulDegradation` | bool | `true` | Keep the site running if Redis is unavailable, see [When Redis Is Unavailable](RedisUnavailable.md) |
| `fallbackStrategy` | class name or `null` | `TYPO3\CMS\Core\Locking\FileLockStrategy` | Locking strategy to use while Redis is unavailable. Set to `null` to run without any locking in that case. |
| `disabled` | bool | `false` | Switch the Redis strategy off completely, see below |

If `typo3/cms-lowlevel` is installed, the password is blinded in the backend "Configuration" module.

## Disabling it in Certain Contexts

If you have different `TYPO3_CONTEXT` or environments and you want to switch off the complete redis
strategy (i.e. in your staging machine), you can set this in `config/system/additional.php`:

```php
$GLOBALS['TYPO3_CONF_VARS']['SYS']['locking']['redis']['disabled'] = true;
```
