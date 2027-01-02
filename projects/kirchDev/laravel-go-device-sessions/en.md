# Remember-me per device for Laravel for Go, with a device list

laravel-go-device-sessions stores a separate remember-me token for each device. Users see where they are signed in and can revoke individual devices.

## why

Laravel for Go stores one remember-me token per user, shared by all browsers. If a laptop is lost, its token cannot be revoked on its own. There is no list of signed-in devices either.

The package assigns each token to a device, which it recognises by a cookie. Your login handlers stay unchanged, and the device list fills up with use.

## quickstart

```go
s := devicesessions.From(r)
userID := auth.ID(r)

devices, err := s.List(r, userID)                                  // active devices, last seen first
ok, err := s.Revoke(r, userID, deviceID)                           // revoke one device
err = s.RevokeOthers(r, userID, devicesessions.CurrentDeviceID(r)) // keep only the current device
device, err := s.Rename(r, userID, deviceID, "Work laptop")
```

You call these from your own handlers. CurrentDeviceID tells you the current device, so you can mark it in the list.

## features

- **One token per device** — Each device has one active remember-me token, renewed at login. Signing out on one device leaves the others signed in.
- **Device list** — Name, operating system, shortened IP address and last access are stored for each device. Users can rename devices and revoke them one by one or together.
- **Shortened IP addresses** — By default, only the /24 network of an IPv4 address and the /48 network of an IPv6 address are stored.
- **Two-factor login** — With the built-in two-factor login, the device stays assigned while the user enters the code. Connect a flow of your own with BindDevice.
- **Your own implementations** — Device detection, cookies, IP shortening and token hashing can be replaced with your own code.
- **Event on access** — DeviceTouched reports the last access of a device, at most once a minute by default. You can use it to update a field of your own on the user, for example.
- **Shared database** — A PHP application with laravel-device-sessions and a Go application can use the same device list. A revoked device is revoked in both; users sign in to each application separately.

## scope

Revoking ends remember-me, but not an open session. To sign other browsers out right away, call auth.LogoutOtherDevices; the package then revokes their devices too.

You build the routes and the interface yourself. Revoked devices are deleted by the device-sessions:prune command, which you schedule yourself.

## install

```bash
go get github.com/kirchDev/laravel-go-device-sessions
```

```go
// bootstrap/app.go
Packages: []laravel.Package{devicesessions.New[models.User]()},
Users: []laravel.UserProvider{
	laravel.Users[models.User](devicesessions.Users[models.User]{}), // previously auth.ModelUsers
},
```

The package requires Go 1.27 or later. Add the devicesessions.Track middleware to the routes for signed-in users. Set table names and key types before you run laravel migrate, because they become part of the schema.
