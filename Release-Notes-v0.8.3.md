Predis 0.8.3 (2013-02-18) - Release notes
================================================================================

[Predis](http://github.com/nrk/predis) is a flexible and feature-complete PHP (>= 5.3.2) client library for [Redis](http://redis.io/).

This is a maintenance release for the 0.8 series shipping some new features and minor micro-optimizations. What follows is an overview of the new features and changes introduced in this new release, for a more in-depth list of changes please see the [CHANGELOG](https://github.com/nrk/predis/blob/v0.8.3/CHANGELOG.md#v083-2013-02-18).

New features and changes
--------------------------------------------------------------------------------

### CLIENT SETNAME and CLIENT GETNAME ###

Thanks to [Raphael Stolt](https://github.com/raphaelstolt)'s [pull request](https://github.com/nrk/predis/issues/102) you can now use [`CLIENT SETNAME`](http://redis.io/commands/client-setname) and [`CLIENT GETNAME`](http://redis.io/commands/client-getname).

### New stream-based phpiredis connection backend ###

We've had a [connection backend](https://github.com/nrk/predis/blob/v0.8.3/lib/Predis/Connection/PhpiredisConnection.php) based on the [phpiredis extension](https://github.com/nrk/phpiredis) for quite some time now, but it required the `socket` extension to be loaded in order to work. Now there's a [new connection backend](https://github.com/nrk/predis/blob/v0.8.3/lib/Predis/Connection/PhpiredisStreamConnection.php) which still relies on phpiredis to parse and serialize the Redis protocol, but internally uses PHP's native streams. One of the benefits of using streams is that they support persistent connections when used with plain FastCGI or php-fpm processes. Client configuration to make use of this connection backend is the same as usual, you just need to specify the `Predis\Connection\PhpiredisStreamConnection` class:

```php
<?php
$client = new Predis\Client('tcp://127.0.0.1', array(
    'connections' => array(
        'tcp'  => 'Predis\Connection\PhpiredisStreamConnection',
        'unix' => 'Predis\Connection\PhpiredisStreamConnection',
    ),
);
```

### TCP_NODELAY with stream-based connections (PHP >= 5.4.0 only) ###

One of the historic downsides of using stream-wrapped sockets has always been the impossibility of tinkering with socket options, but luckily for us the introduction of [socket_import_stream()](http://php.net/manual/function.socket-import-stream.php) in PHP 5.4 removed this limitation. This make it possible to set the `TCP_NODELAY` socket option to enable or disable [Nagle's algorithm](http://en.wikipedia.org/wiki/Nagle's_algorithm) using the `tcp_nodelay` connection parameter:

```php
<?php
$client = new Predis\Client('tcp://127.0.0.1?tcp_nodelay=0');
```

You can effectively set any kind of [socket option](http://www.php.net/manual/en/function.socket-get-option.php) by yourself in your library or application's code with something like:

```php
<?php
$client = new Predis\Client('tcp://127.0.0.1');
$socket = socket_import_stream($client->getConnection()->getResource());
socket_set_option($socket, SOL_TCP, TCP_NODELAY, 0);
```

### Callable objects for`$parameters` in client constructor ###

Additionally to strings, arrays or even instances of `Predis\Connection\ConnectionInterface`, now the first argument of `Predis\Client::__construct()` can accept callable objects returning instances of `Predis\Connection\ConnectionInterface`. This may appear as an unnecessary addition, but it can reveal itself useful to create custom and self-contained solutions to handle complex configuration scenarios. As an (admittedly) extreme example, we [relied on this feature](https://gist.github.com/nrk/4959926#file-example-php) to wrap the code needed to use client-side sharding to distribute keys among virtual nodes of replicated Redis instances without further changing the library's code.

### Minor non-breaking change in Lua scripting abstraction ###

When instructing [scripted commands](https://github.com/nrk/predis/blob/v0.8.3/examples/ServerSideScripting.php) to use all the arguments to populate the `ARGV` table and leave `KEYS` empty on Lua's side, developers were required to return `FALSE` (strictly boolean) from `getKeysCount()` in their command implementation. This choice didn't make much sense and now you can simply return `0`. This change does not break existing code since `0 == FALSE` in PHP.

### Changes in redis-cluster distribution ###

[Salvatore](http://antirez.com) recently started working again on redis-cluster (that alone is an awesome news!) and commited a change [raising the number of hash slots](https://github.com/antirez/redis/commit/ebd666d) used for distribution, from 4096 to 16384. Our [aggregated connection for redis-cluster](https://github.com/nrk/predis/blob/v0.8.3/lib/Predis/Connection/RedisCluster.php) has been updated accordingly, so __pay attention__ when upgrading both Redis and Predis if you were brave enough having something based on it.


Additional notes
--------------------------------------------------------------------------------

### Downloads ###
- [Packagist](http://packagist.org/packages/predis/predis)
- [PEAR](http://pear.nrk.io/)
- [TGZ](https://github.com/nrk/predis/tarball/v0.8.3)
- [ZIP](https://github.com/nrk/predis/zipball/v0.8.3)

### Useful links ###

- [Project repository](https://github.com/nrk/predis)
- [Issue tracker](https://github.com/nrk/predis/issues)
- [Wiki](https://wiki.github.com/nrk/predis)
- [Other downloads](https://github.com/nrk/predis/tags)

### Release notes for previous versions ###

* [Predis v0.8.2](https://github.com/nrk/predis/wiki/Release-Notes-v0.8.2)
* [Predis v0.8.1](https://github.com/nrk/predis/wiki/Release-Notes-v0.8.1)
* [Predis v0.8.0](https://github.com/nrk/predis/wiki/Release-Notes-v0.8.0)
* [Predis v0.7.3](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.3)
* [Predis v0.7.2](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.2)
* [Predis v0.7.1](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.1)
* [Predis v0.7.0](https://github.com/nrk/predis/wiki/Release-Notes-v0.7.0)
