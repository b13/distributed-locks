# Introduction

TYPO3 has three built-in Locking Strategies, that are chosen at runtime which fits best for the current system
setup.

* SemaphoreLockStrategy
* SimpleLockStrategy
* FileLockStrategy

However, when dealing with a multi-tier system and a shared file system with multiple frontend nodes with a NFS
filesystem, it is especially helpful to use a better suitable format. Redis is our weapon of choice for handling
multi-node scenarios, and works just fine with TYPO3 and Caching.

This extension provides a Redis Locking mechanism to store the locks in a (shared) Redis database.

## Future Development

Should be switched to `symfony/lock` to allow distributed redis services and other lockers.

## Background

Inspiration was taken from the now unmaintained extension "redis_lock_strategy" which we used several times, however
with some drawbacks:

* No stable version for TYPO3 v9 in composer mode
* No maintainer available for releases anymore
* Destroying an object did not remove locks, ending in certain dead lock scenarios in broken scripts

Thanks to Alexander Miehe for the initial extension and the conceptual work.
