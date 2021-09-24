You can use this plugin as a composer library.

If you are a theme developer, this approach might work well.

## Install

```
composer require kunoichi/ga-communicator
```


## Include

From your theme or plugin, include the composer's autoloader.

```
// This path will be changed depending on your use case.
require __DIR__ . '/vendor/autload.php';
```

## Run Boostrap

Calling the bootstrap function will register all hooks.

```
\Kunoichi\GaCommunicator::get_instance();
```

Now your code is ready to run.

## Network Installation

If your site is under network, define constant `GA_COMMUNICATOR_NETWORK_ACTIVE` to `true`.

```
define( 'GA_COMMUNICATOR_NETWORK_ACTIVE', true );
```

The constant above will affect:

- The setting screen will move to Network Admin > Setting.
- All sites under the network will share the setting.