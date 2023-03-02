## THIS PAGE IS A ROUGH DRAFT FOR THE [PENDING 3.0 RELEASE](https://github.com/predis/predis/pull/1084) ##

As of v3.0, Predis comes with a native integration for the [Relay](https://github.com/cachewerk/relay) PHP extension, which brings major performance gains by:

1. caching a partial replica of the Redis dataset in PHP shared runtime memory
2. supporting fast data compression to reduce network and Redis memory usage by ~75%

## Using Relay

Using Relay is as simple as [installing the extension](https://relay.so/docs/installation) and defining the connection:

```php
$client = new Predis\Client('tcp://127.0.0.1', [
    'connections' => 'relay',
]);
```

## Compatibility

When using Relay, please note that:

- Relay treats all connections as persistent and the `persistent` option is ignored
- Relay will ignore `exceptions = false`, it will always throw
- The Predis integration has not been tested with aggregate connections (such as Sentinel or Cluster)
- There are some incompatibilities:
  - `MONITOR`
  - `WATCH` / `UNWATCH`
  - `UNSUBSCRIBE_Test` SUBSCRIBE_Test
  - `PUNSUBSCRIBE_Test` / PSUBSCRIBE_Test
  - `PUBLISH`
  - `COMMAND_Test`
  - Search for `relay-incompatible`: https://github.com/predis/predis/search?q=relay-incompatible&type=code
  - ...

## Data serialization

- supported algorithms: php, json, msgpack, igbinary
- mention that serializing php objects needs php/igbinary
- works in combination with `compression` option

## Data compression

- supported algorithms: lzf, lz4, zstd
- works in combination with `serializer` option

## Event callbacks

- Supports [event callbacks](https://relay.so/docs/1.x/events) 

```php
$client = new Predis\Client('tcp://127.0.0.1', [
    'connections' => 'relay',
]);

$client->getConnection()
    ->getClient()
    ->listen(function (\Relay\Event $event) {
        match ($event->type) {
            $event::Flushed => flushLocalCache(),
            $event::Invalidated => deleteKeyFromCache($event->key),
        };
    });
```
