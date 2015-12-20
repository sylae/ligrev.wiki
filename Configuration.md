As of version 0.3, Ligrev uses a slightly-less stupid format for configuration. To set up Ligrev, you can simply copy the included config file and edit using your preferred text editor:

```bash
cp config.sample.php config.php
nano config.php
```

The sample config includes the bare minimum amount of config options needed to get Ligrev up and running, and is pretty self-explanatory. Simply plug in values for the database, the XMPP connection, and some rooms to join, and you're set!

Most config options support defining a global default, or a room-by-room setting. For instance, see the following example:

```php
$config['exampleOption'] = true;
$config['rooms']['example@conference.example.com'] = array(
  'exampleOption' => false,
);
```

In this example, `exampleOption` will be true, except when involved with the `example@conference.example.com` MUC room, where it will be false.

# General Config
## db
* Default: `'mysqli://user:password@localhost/database'`
* String
* Required
* Global-only

This value will be passed on to DBAL to connect to the SQL database. Any [URL accepted by DBAL](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html#connecting-using-a-url) should work fine.

Available since commit 8bf3f466783562dec6770307a7dde784eb26e2f4

## jaxl
* Default:
```php
array(
  'jid' => 'ligrev@example.net',
  'pass' => 'rainbowdashisactuallybestpony',
  'host' => 'example.net',
)
```
* Array
* Required
* Global-only

This array will be passed directly on to JAXL's constructor. Any [option accepted by JAXL](http://jaxl.readthedocs.org/en/latest/users/jaxl_instance.html#constructor-options) should work fine. Only the `jid`, `pass`, and `host` options are required for Ligrev to function.

Available since commit eb5128036c40657ecf5a4890c1b2d2985cea7353

# Ligrev Config
## rooms
* Default: `array()`
* Array
* Required
* Global-only

An array of arrays describing all the MUC rooms to join. Each sub-array is a single room, with the key corresponding to the JID of the room, and the value corresponding to an array of overrides for the global config.

Available since commit eb5128036c40657ecf5a4890c1b2d2985cea7353.

* Format changed in commit dc34f70b8d9508260c39b59eec20a78fd6ab27e3. Before this, `rooms` was simply an array of `id (unused) => jid` pairs.

## botname
* Default: `"Ligrev"`
* String

the room nickname for Ligrev to log in as.

Available since commit eb5128036c40657ecf5a4890c1b2d2985cea7353.

## announceOnStart
* Default: `true`
* Boolean

If true, Ligrev will send a small message to the room(s) upon joining them.

Available since commit 733d5f396f12887fbd35dcdeba3006b03ce9d1d6.

## defaultTellDomain
* Default: `false`
* String|Boolean

Specifies a default domain to append to recipients in :tell commands if no domain is specified (for example, `:tell sylae message` would become `:tell sylae@example.net message`). If false (default), will use the domain of the current room. 

Available since commit bb5c31fb270da58fa80dd378aaa58bb9d77a12ee.

## tellCaseSensitive
* Default: `false`
* Boolean

If true, :tell will check case when looking at recipients of messages. By default, this is false, to comply with XMPP specs. If you are working with a buggy server that uses case-insensitive names, set this to true to avoid messages being mistakenly delivered to the wrong user.

Available since commit bb5c31fb270da58fa80dd378aaa58bb9d77a12ee.