## THIS PAGE IS A ROUGH DRAFT FOR THE [PENDING 2.2 RELEASE](https://github.com/predis/predis/pull/1263) ##

Predis v2.2 comes with a native integration for the [Relay](https://github.com/cachewerk/relay) extension for PHP, which brings major performance gains by:

1. caching a partial replica of the Redis dataset in PHP's shared runtime memory
2. allowing fast data compression to reduce network and Redis memory usage by ~75%

## Using Relay

Using Relay is as simple as [installing the extension](https://relay.so/docs/installation) and telling Predis to use it:

```php
$client = new Predis\Client('tcp://127.0.0.1', [
    'connections' => 'relay',
]);
```

## Compatibility

When using Relay, please note that:

- Relay will ignore the `exceptions` option and always throw when errors occur
- Relay treats all connections as persistent and the `persistent` option is ignored
- The Predis integration has not been tested with aggregate connections (such as Sentinel or Cluster)
- Some commands are currently unsupported:
  - `MONITOR`
  - `WATCH` / `UNWATCH`
  - `SUBSCRIBE` / `UNSUBSCRIBE`
  - `PSUBSCRIBE` / `PUNSUBSCRIBE_Test`
  - `PUBLISH`
  - `COMMAND` (WIP)

Search for the [`relay-incompatible`](https://github.com/predis/predis/search?q=relay-incompatible&type=code) group in the test suite to see which tests exactly don't pass.

## Serialization

Relay supports various serializers (`php`, `json`, `msgpack`, `igbinary`). Please note that only `php` and `igbinary` will store PHP types such as serialized class instances. The `serializer` connection parameter works in combination with `compression`.

```php
$client = new Predis\Client([
    'host' => '127.0.0.1',
    'serializer' => 'php',
], [
    'connections' => 'relay',
]);
```

## Data compression

Relay supports various compression algorithms (`lzf`, `lz4`, `zstd`) to reduce the amount of bytes sent over the network. The `compression` connection parameter works in combination with `serializer`.

```php
$client = new Predis\Client([
    'host' => '127.0.0.1',
    'compression' => 'lz4',
], [
    'connections' => 'relay',
]);
```

## Events

Relay supports powerful [event listeners](https://relay.so/docs/events) that can be useful for long-running processes or highly concurrent applications. Event listeners can be used to avoid race conditions and stale caches.

```php
$client = new Predis\Client('tcp://127.0.0.1', [
    'connections' => 'relay',
]);

$client->getConnection()->listen(function (\Relay\Event $event) {
    match ($event->type) {
        $event::Flushed => flushLocalCache(),
        $event::Invalidated => deleteKeyFromCache($event->key),
    };
});
```

See the [`relay_events.php`](https://github.com/predis/predis/blob/v2.x/examples/relay_events.php) example.
