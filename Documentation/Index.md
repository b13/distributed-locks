# Distributed Locks for TYPO3

Distributed Locks adds a Redis locking strategy to TYPO3. It stores the locks
for page generation in a shared Redis database, so several frontend nodes
behind a load balancer don't render the same page at the same time.

## Compatibility

TYPO3 v12.4, v13.4, v14.3, and v15, PHP 8.1+, the PHP extension `php-redis`,
and a Redis server.

## Contents

| Chapter | What It Covers |
|---|---|
| [Introduction](Introduction.md) | Why TYPO3's built-in locking strategies fall short on several nodes, and where the extension comes from |
| [Installation](Installation.md) | Composer, the minimal configuration in `config/system/additional.php` |
| [Configuration](Configuration.md) | All options, and switching the strategy off per context |
| [When Redis Is Unavailable](RedisUnavailable.md) | Graceful degradation, the fallback strategy, and the previous behavior |

## Where to Start

**Setting it up for the first time?** Read [Installation](Installation.md),
then check the options in [Configuration](Configuration.md).

**Worried about a Redis outage?** Read
[When Redis Is Unavailable](RedisUnavailable.md). By default the site keeps
running with TYPO3's file locking.
