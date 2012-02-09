Predis 0.7.1 (2011-12-27) - Release notes
================================================================================

[Predis](http://github.com/nrk/predis) is a flexible and feature-complete PHP client library for [Redis](http://redis.io/).

This is a maintenance release for the 0.7 series that fixes some minor glitches and adds a couple of new features. What follows is an overview of the new features introduced in this new release. For a more in-depth list of changes please see the [CHANGELOG](http://github.com/nrk/predis/blob/v0.7.1/CHANGELOG.md)..

New features and changes
--------------------------------------------------------------------------------

### New PEAR channel ###

We still want to have PEAR as one of the methods to distribute Predis, but unfortunately [PearHub](http://pearhub.com/) seems to be unmaintained and the generation of new PEAR packages is currently stuck. To overcome this issue we set up a [new PEAR channel](http://pear.nrk.io) that will host past and future releases of Predis.

### Master / slave replication ###

This one has been [a long-standing feature request](http://github.com/nrk/predis/issues/21) but master / slave replication configurations are now supported at client level, which means that it is now possible to configure a group of connections with one master server and one or more slave servers. Commands performing read operations (such as `GET`) are executed against one of the slaves and the client switches to the master only upon commands performing write operations (such as `SET`). The configuration of a new client instance for replication is easy, just set the `replication` client option to `true` and specify at least two connections, with one of them being the master (see `alias=master`):

```
$parameters = array(
    'tcp://127.0.0.1:6379?alias=master',
    'tcp://127.0.0.1:6380?alias=slave1',
);

$options = array('replication' => true);

$client = new Predis\Client($parameters, $options);
```

Redis transactions (`MULTI` / `EXEC`) force the client to switch to the master server even when the transaction contains read-only operations. The same applies to pipelines, but in this case it is is an implementation detail that could change in future releases.

`EVAL` and `EVALSHA` are considered _write commands_ by default since it is not possible for the client to know when a script performs read-only operations or not. Developers can still override this behaviour on a script-basis with a slightly more complex configuration using the `replication` client option:

```
$options = array(
    'replication' => function() {
        $replication = new Predis\Network\MasterSlaveReplication();
        $replication->setScriptReadOnly("return redis.call('GET', KEYS[1])");

        return $replication;
    },
);
```

You can see [this example](http://github.com/nrk/predis/blob/v0.7.1/examples/MasterSlaveReplication.php) for a complete script using a simple configuration and [this one](http://github.com/nrk/predis/blob/v0.7.1/examples/MasterSlaveReplicationComplex.php) for a more complex one.

Additional notes
--------------------------------------------------------------------------------

### Downloads ###
 - [TGZ](http://github.com/nrk/predis/tarball/v0.7.1)
 - [ZIP](http://github.com/nrk/predis/zipball/v0.7.1)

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

  * [Predis v0.7.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.7.0)
  * [Predis v0.6.6](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.6)
  * [Predis v0.6.5](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.5)
  * [Predis v0.6.4](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.4)
  * [Predis v0.6.3](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.3)
  * [Predis v0.6.2](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.2)
  * [Predis v0.6.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.1)
  * [Predis v0.6.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.0)
