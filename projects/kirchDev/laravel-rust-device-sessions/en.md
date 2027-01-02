# Remember-me per device for Laravel for Rust, with a device list

laravel-rust-device-sessions stores a separate remember-me token for each device. Users see where they are signed in and can revoke individual devices.

## why

Laravel for Rust stores one remember-me token per user, shared by all browsers. If a laptop is lost, its token cannot be revoked on its own. There is no list of signed-in devices either.

The package assigns each token to a device, which it recognises by a cookie. Your login handlers stay unchanged, and the device list fills up with use.

## quickstart

```rust
use laravel_device_sessions::{list_devices, rename_device, revoke_device, revoke_other_devices};

let devices = list_devices(&user).await?;                  // active devices, last seen first
revoke_device(&user, &device_id).await?;                   // revoke one device
revoke_other_devices(&user, current_id.as_deref()).await?; // keep only the current device
rename_device(&user, &device_id, "Work laptop").await?;
```

You call these from your own handlers. user.current_device_id() tells you the current device, so you can mark it in the list.

## features

- **One token per device** — Each device has one active remember-me token, renewed at login. Signing out on one device leaves the others signed in.
- **Device list** — Name, operating system, shortened IP address and last access are stored for each device. Users can rename devices and revoke them one by one or together.
- **Shortened IP addresses** — By default, only the /24 network of an IPv4 address and the /48 network of an IPv6 address are stored.
- **Two-factor login** — With the built-in two-factor login, the device stays assigned while the user enters the code. Connect a flow of your own with bind_device.
- **Your own implementations** — Device detection, cookies, IP shortening and token hashing can be replaced with your own code.
- **Event on access** — DeviceTouched reports the last access of a device, at most once a minute by default. You can use it to update a field of your own on the user, for example.
- **Shared database** — A PHP application with laravel-device-sessions and a Rust application can use the same device list. A revoked device is revoked in both; users sign in to each application separately.

## scope

Revoking ends remember-me, but not an open session. To sign other browsers out right away, call Auth::logout_other_devices; the package then revokes their devices too.

You build the routes and the interface yourself. Revoked devices are deleted by the device-sessions:prune command, which you schedule yourself.

## install

```bash
cargo add laravel-rust-device-sessions
```

```rust
impl RemembersDevices for User {
    fn set_remember_token(&mut self, token: Option<RememberToken>) {
        self.remember_token = token;
    }
}

Application::configure()
    .with_providers(|providers| {
        providers.add(DeviceSessionsServiceProvider::<User>::new());
    })
    .with_auth(|auth, _| {
        auth.session::<DeviceAwareUsers<model::Users<User>>>();
    })
    .run()
```

The package requires Rust 1.99 or later. Enable the database driver in your application through laravel-rust. Add the TrackDevice middleware to the routes for signed-in users. Set table names and key types before the first migration, because they become part of the schema.
