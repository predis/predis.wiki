Predis 0.8.2 (2013-02-03) - Release notes
================================================================================

[Predis](http://github.com/nrk/predis) is a flexible and feature-complete PHP (>= 5.3.2) client library for [Redis](http://redis.io/).

This is a maintenance release for the 0.8 series. What follows is an overview of the new features and fixes introduced in this new release, for a more in-depth list of changes please see the [CHANGELOG](https://github.com/nrk/predis/blob/v0.8.2/CHANGELOG.md#v082-2013-02-03).

New features and changes
--------------------------------------------------------------------------------

### Fix for response parsing in pipelines ###

The main reason for this new patch release is to fix a bug introduced right before releasing v0.8.0 that prevented complex responses from Redis from being parsed correctly in command pipelines as reported on [this issue](https://github.com/nrk/predis/issues/101). This bug didn't affect correctness of the data stored or returned by Redis, but prevented replies to certain commands such as [HGETALL](http://redis.io/commands/hgetall) from being parsed by the client before returning to the user's code.

### Predis-based session handler ###

A new class [Predis\Session\SessionHandler](https://github.com/nrk/predis/blob/v0.8.2/lib/Predis/Session/SessionHandler.php) has been added to provide an easy way to use Predis as a backend to store PHP's sessions on Redis. This new class is mainly intended for PHP >= 5.4 since it implements [SessionHandlerInterface](http://php.net/manual/en/class.sessionhandlerinterface.php) but it can be used with PHP 5.3 if a polyfill for this interface is provided by you or an external package in your dependencies (such as [symfony/http-foundation](https://packagist.org/packages/symfony/http-foundation) just to name one).

```php
<?php
$client = new Predis\Client('tcp://127.0.0.1', array('prefix' => 'sessions:'));
$handler = new Predis\Session\SessionHandler($client);
$handler->register();
```

See a [more exhaustive example](https://github.com/nrk/predis/blob/v0.8.2/examples/SessionHandler.php).

### Predis service provider for Silex ###

Along with this release, the [official service provider](https://github.com/nrk/PredisServiceProvider#predisserviceprovider) for Silex has been finally updated to use Predis v0.8 with a new version bump that brings some breaking changes when dealing with multiple clients configuration. These changes was necessary to better fit with the boot mechanism for service providers that was introduced a few months ago in Silex.

Additional notes
--------------------------------------------------------------------------------

### Downloads ###
- [Packagist](http://packagist.org/packages/predis/predis)
- [PEAR](http://pear.nrk.io/)
- [TGZ](https://github.com/nrk/predis/tarball/v0.8.2)
- [ZIP](https://github.com/nrk/predis/zipball/v0.8.2)

### Useful links ###

- [Project repository](https://github.com/nrk/predis)
- [Issue tracker](https://github.com/nrk/predis/issues)
- [Wiki](https://wiki.github.com/nrk/predis)
- [Other downloads](https://github.com/nrk/predis/tags)

### Release notes for previous versions ###

* [Predis v0.8.1](https://github.com/nrk/predis/wiki/Release-Notes-v0.8.1)
* [Predis v0.8.0](https://github.com/nrk/predis/wiki/Release-Notes-v0.8.0)
* [Predis v0.7.3](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.3)
* [Predis v0.7.2](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.2)
* [Predis v0.7.1](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.1)
* [Predis v0.7.0](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.0)
* [Predis v0.6.6](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.6)
* [Predis v0.6.5](httsp://github.com/nrk/predis/wiki/Release-Notes-v0.6.5)
* [Predis v0.6.4](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.4)
* [Predis v0.6.3](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.3)
* [Predis v0.6.2](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.2)
* [Predis v0.6.1](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.1)
* [Predis v0.6.0](https://github.com/nrk/predis/wiki/Release-Notes-v0.6.0)