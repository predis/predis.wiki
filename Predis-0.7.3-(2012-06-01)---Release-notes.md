Predis 0.7.3 (2012-06-01) - Release notes
================================================================================

[Predis](http://github.com/nrk/predis) is a flexible and feature-complete PHP client library for [Redis](http://redis.io/).

This is a maintenance release for the 0.7 series. What follows is an overview of the new features introduced in this new release. For a more in-depth list of changes please see the [CHANGELOG](https://github.com/nrk/predis/blob/v0.7.3/CHANGELOG.md#v073-2012-06-01).

New features and changes
--------------------------------------------------------------------------------

### New commands in the Redis 2.6 server profile ###

Two new commands have been added to Redis 2.6: [`BITOP`](http://redis.io/commands/bitop) and [`BITCOUNT`](http://redis.io/commands/bitcount).

### Scripting abstraction improvements ###

It is now possible to use negative numbers in the `getKeysCount()` method to tell `Predis\Commands\ScriptedCommand` to calculate the actual number of keys used to populate the `KEYS` array for `EVAL` starting from the end of the arguments list. You can [read this comment](https://github.com/nrk/predis/issues/68#issuecomment-5327373) for a description of a use case.

We also fixed a bug in `Predis\Commands\ServerEvalSHA::getScriptHash()`.

Additional notes
--------------------------------------------------------------------------------

### Downloads ###
 - [TGZ](http://github.com/nrk/predis/tarball/v0.7.3)
 - [ZIP](http://github.com/nrk/predis/zipball/v0.7.3)

### Related projects ###

- [SncRedisBundle](http://github.com/snc/SncRedisBundle) for [Symfony2](http://symfony.com/).
- [PredisServiceProvider](http://github.com/nrk/PredisServiceProvider) for [Silex](http://silex.sensiolabs.org/).

### Useful links ###

- [Project repository](http://github.com/nrk/predis)
- [Issue tracker](http://github.com/nrk/predis/issues)
- [Wiki](http://wiki.github.com/nrk/predis)
- [Other downloads](http://github.com/nrk/predis/tags)
- [Project page on Packagist](http://packagist.org/packages/predis/predis)
- [PEAR channel](http://pear.nrk.io/)

### Release notes for previous versions ###

  * [Predis v0.7.2](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.2)
  * [Predis v0.7.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.1)
  * [Predis v0.7.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.0)
  * [Predis v0.6.6](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.6)
  * [Predis v0.6.5](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.5)
  * [Predis v0.6.4](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.4)
  * [Predis v0.6.3](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.3)
  * [Predis v0.6.2](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.2)
  * [Predis v0.6.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.1)
  * [Predis v0.6.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.0)