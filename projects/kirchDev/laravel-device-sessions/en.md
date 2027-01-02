# Remember-me per device for Laravel, with a device list

laravel-device-sessions stores a separate remember-me token for each device. Users see where they are signed in and can revoke individual devices.

## why

Laravel stores one remember-me token per user, shared by all browsers. If a laptop is lost, its token cannot be revoked on its own. There is no list of signed-in devices either.

The package assigns each token to a device, which it recognises by a cookie. Your login controllers stay unchanged, and the device list fills up with use.

## quickstart

```php
use KirchDev\DeviceSessions\Actions\{ListUserDevices, RevokeUserDevice, RevokeOtherUserDevices, UpdateUserDeviceName};

$devices = app(ListUserDevices::class)->execute($user);          // active devices, last seen first
app(RevokeUserDevice::class)->execute($user, $deviceId);         // revoke one device
app(RevokeOtherUserDevices::class)->execute($user, $currentId);  // keep only the current device
app(UpdateUserDeviceName::class)->execute($user, $deviceId, 'Work laptop');
```

You call these from your own controllers. $user->currentDevice() tells you the current device, so you can mark it in the list.

## features

- **One token per device** — Each device has one active remember-me token, renewed at login. Signing out on one device leaves the others signed in.
- **Device list** — Name, operating system, shortened IP address and last access are stored for each device. Users can rename devices and revoke them one by one or together.
- **Shortened IP addresses** — By default, only the /24 network of an IPv4 address and the /48 network of an IPv6 address are stored.
- **Two-factor login** — With Laravel Fortify, the device stays assigned while the user enters the code. For other flows you write your own bridge.
- **Your own implementations** — Device detection, cookies, IP shortening and token hashing can be replaced with your own code.
- **Event on access** — DeviceTouched reports the last access of a device, at most once a minute by default. You can use it to update a field of your own on the user, for example.

## scope

Revoking ends remember-me, but not an open session. To sign other browsers out right away, call Auth::logoutOtherDevices(); the package then revokes their devices too.

You build the routes and the interface yourself. Revoked devices are deleted by the device-sessions:prune command, which you schedule yourself.

## install

```bash
composer require kirchdev/laravel-device-sessions
php artisan vendor:publish --tag=device-sessions-config
php artisan vendor:publish --tag=device-sessions-migrations
php artisan migrate
```

```php
// config/auth.php
'providers' => [
    'users' => [
        'driver' => 'device-aware-eloquent', // previously 'eloquent'
        'model' => App\Models\User::class,
    ],
],
```

The package requires PHP 8.4 or later and Laravel 13. Check table names and key types in config/device-sessions.php before you migrate, because they become part of the schema. Then add the HasDeviceSessions trait to your user model and the TrackAuthenticatedUserDevice middleware to the routes for signed-in users.
