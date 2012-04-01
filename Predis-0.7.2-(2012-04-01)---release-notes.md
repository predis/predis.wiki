Predis 0.7.2 (2012-04-01) - Release notes
================================================================================

[Predis](http://github.com/nrk/predis) is a flexible and feature-complete PHP client library for [Redis](http://redis.io/).

This is a maintenance release for the 0.7 series. What follows is an overview of the new features introduced in this new release. For a more in-depth list of changes please see the [CHANGELOG](http://github.com/nrk/predis/blob/v0.7.2/CHANGELOG.md)..

New features and changes
--------------------------------------------------------------------------------

### New server profile for Redis 2.6 ###

While `2.4` is still the default server profile, you can now use `2.6` instead of `dev` to use the new commands and features (such as scripting) implemented in Redis 2.6:

```
$client = new Predis\Client('tcp://127.0.0.1', array('profile' => '2.6'));
```

The `dev` profile will target Redis `2.8`.

### MONITOR and Redis 2.6 ###

The output of `MONITOR` in Redis 2.6 has been slightly changed resulting in the inability for `Predis\MonitorContext` to work properly. Now Predis can handle the new output automatically and will add the `client` field to the returned message object when connected to Redis >= 2.6.

### Serializable connections ###

Connection instances can be serialized and unserialized using `serialize()` and `unserialize()`. While probably not useful in most scenarios, this can be handy for example with client-side clustering or replication to lower the overhead of initializing a connection object with many sub-connections since unserializing them can be up to 5x times faster.

```
$client1 = new Predis\Client();
$serializedConnection = serialize($client->getConnection());

$unserializedConnection = unserialize($serializedConnection);
$client2 = new Predis\Client($unserializedConnection);
```

Additional notes
--------------------------------------------------------------------------------

### Downloads ###
 - [TGZ](http://github.com/nrk/predis/tarball/v0.7.2)
 - [ZIP](http://github.com/nrk/predis/zipball/v0.7.2)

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

  * [Predis v0.7.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.1)
  * [Predis v0.7.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.0)
  * [Predis v0.6.6](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.6)
  * [Predis v0.6.5](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.5)
  * [Predis v0.6.4](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.4)
  * [Predis v0.6.3](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.3)
  * [Predis v0.6.2](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.2)
  * [Predis v0.6.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.1)
  * [Predis v0.6.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.0)