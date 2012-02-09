Predis 0.6.5 (2011-02-12) - Release notes
================================================================================

Predis is a flexible and feature-complete PHP client library for [Redis](http://redis.io/). This is a maintenance release for the 0.6 series exclusively aimed to fix a bug introduced in v0.6.4 when reading zero-length bulk replies from the server. For a complete list of the new features introduced in Predis v0.6.4 you can read the [related release notes](http://gist.github.com/823727).

New features and changes
--------------------------------------------------------------------------------

### Fix for the zero-length bulk replies bug

Due to a minor change introduced in Predis v0.6.4 that was not covered by any test, zero-length bulk replies were being incorrectly handled, which resulted in protocol desynchronization errors. Here is a snippet to reproduce the issue with v0.6.4:

```
$redis->set('foo', '');
$foo1 = $redis->get('foo'); // correct value returned, but wrong protocol handling
$foo2 = $redis->get('foo'); // desynchronization error ensues with the successive read op.    
```

Notes
--------------------------------------------------------------------------------

### Credits

Thanks to [Jordi Boggiano](http://github.com/Seldaek) for quickly spotting the above-mentioned bug and providing a patch to fix the issue.

### Downloads

  - __PHP 5.3__ (mainline): 
    [TGZ](http://github.com/nrk/predis/tarball/v0.6.5) or
    [ZIP](http://github.com/nrk/predis/zipball/v0.6.5)
  - __PHP 5.2__ (backport): 
    [TGZ](http://github.com/nrk/predis/tarball/v0.6.5-PHP5.2) or 
    [ZIP](http://github.com/nrk/predis/zipball/v0.6.5-PHP5.2)

### Useful links

  * [Project repository](http://github.com/nrk/predis)
  * [Issue tracker](http://github.com/nrk/predis/issues)
  * [Wiki](http://wiki.github.com/nrk/predis)
  * [Other downloads](http://github.com/nrk/predis/downloads)
  * [Project page on PearHub](http://pearhub.org/projects/predis)

### Release notes for previous versions

  * [Predis v0.6.4](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.4)
  * [Predis v0.6.3](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.3)
  * [Predis v0.6.2](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.2)
  * [Predis v0.6.1](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.1)
  * [Predis v0.6.0](http://github.com/nrk/predis/wiki/Release-Notes-v0.6.0)
