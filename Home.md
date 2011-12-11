h2. About Predis

Predis is a flexible and feature-complete PHP client library for the "Redis":http://code.google.com/p/redis/ key-value database. It is entirely written in PHP and thus can be used without the need to build and/or install a native extension for your interpreter. This also makes it really easy and fast to hack in new features, which is cool given how fast the development of Redis is proceeding.

h3. Version 0.7.0 is the latest stable release.

This is a whole new release that brings some breaking changes with the previous v0.6 series. You can read more about it in the "release notes":http://gist.github.com/1461665. Everything in this wiki should be considered outdated, we are working to a whole new wiki with a comprehensive documentation and examples on how to leverage certain features of Predis. Stay tuned!

h2. Compatibility

    * *PHP interpreter*: although the target version of PHP is officially set to >= 5.3 for the mainline library, Predis will support a backport to PHP 5.2 (you can find early works in the "php5.2_backport":http://github.com/nrk/predis/tree/php5.2_backport). The reason behind this choice is simply that PHP 5.3 is the future of PHP and should be adopted as soon as possibile, though it is obvious that it is not easy and quick for everyone to migrate.
    * *Redis server*: Redis is being developed at an amazing rate and new features are being added with every release. New releases of Predis will always support the latest stable version of Redis as a default, but you can force the compatibility to older versions of the server or even to the current unstable version (the development of Predis closely tracks all the new commands/features introduced in the unstable versions of Redis).

h2. Features

    * *Lazy connections*: connections are estabilished only when needed.
    * *Pipelining*: send a whole set of commands in one go and get the replies from the server when finished.
    * *Client-side sharding*: data can be distributed over multiple server instances.
    * *Consistent hashing*: adding or removing servers in a cluster does not affect your pre-existing data distribution.
    * *Key tags*: you can choose to hash only a portion of a key to have major control over the distribution of your data.
    * *Server profiles*: profiles allow you to manage the differences that may exist among various versions of Redis.
    * *Extending supported commands*: you can define your own set of commands or change the behaviour of the existing ones.

h2. Quick tour

See how Predis can be used with this [[quick tour]] that provides an overview of each feature by means of examples.

h2. Frameworks integration

    * Full integration with the *"Symfony":http://www.symfony-project.org/* framework is provided by the excellent *"sfRedisPlugin":http://redmine.y-0.net/projects/sfredisplugin* created and maintained by Benjamin Viellard. This plugin uses the PHP 5.2 backport.
    * Integration with *"Symfony2":http://symfony-reloaded.org/* is provided as a bundle by *"RedisBundle":https://github.com/snc/SncRedisBundle*. This bundle uses the mainline library since Symfony2 does not support versions of PHP older than PHP 5.3.2.

h2. Contributing

The recommended way to contribute to Predis is to fork the project on GitHub, fix or add features on your newly created repository and then submit issues on the Predis issue tracker with a link to your repository. Obviously, you can use any other Git hosting provider of you preference. Diff patches will be accepted too, even though they are not the preferred way to contribute to Predis. When modifying Predis please be sure that no warnings or notices are emitted by PHP by running the interpreter in your development environment with the "error_reporting" variable set to E_ALL.