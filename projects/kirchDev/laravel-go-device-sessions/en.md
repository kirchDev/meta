# Device-bound login sessions for Laravel for Go

One remember-me token per device instead of a single one per user, with a device list, targeted revoke and rename, on the same schema as the PHP package laravel-device-sessions.

## why

A single remember token per user, in one column of the users table, means two annoyances: signing out on your phone signs you out on your desktop too, and nobody can see which devices are signed in at all. After a lost laptop all you can do is change the password and hope.

This package wraps your user provider so each remember token is bound to a device row and a cookie, without touching your login handlers. The device list fills itself and single devices can be revoked. Tables and token hashing match laravel-device-sessions, so a device created by a PHP application shows up in the Go one and the other way round.

## quickstart

```go
s := devicesessions.From(r)
userID := auth.ID(r)

devices, err := s.List(r, userID)                                  // active devices, last seen first
ok, err := s.Revoke(r, userID, deviceID)                           // revoke one, along with its tokens
err = s.RevokeOthers(r, userID, devicesessions.CurrentDeviceID(r)) // keep only this device
device, err := s.Rename(r, userID, deviceID, "Work laptop")
```

Every operation is a method on the service, so the response shape stays yours; CurrentDeviceID marks the device the request runs on.

## features

- **Device-bound remember-me** — one live token per device, rotated at every login.
- **Where am I signed in** — list active devices with OS, a friendly name, a masked IP and last seen; revoke one, revoke all others, or rename.
- **Privacy-respecting** — IP addresses are masked by default, IPv4 to /24 and IPv6 to /48.
- **Login-flow-agnostic** — works under any login handler; BindDevice bridges a two-factor step so the token later binds to the same device.
- **Swappable collaborators** — name parsing, OS detection, cookie policy, IP masking, token hashing and device resolution are interfaces with sensible defaults.
- **Fits the schema you have** — table names, the user foreign key and key types id, uuid or ulid, so the foreign key lines up with your users table.
- **Event-driven** — DeviceTouched fires on a real, throttled last-seen write, so you can react without the package assuming anything about your schema.
- **Shared database with laravel-device-sessions** — same tables, same migration names, same token hashing; a PHP and a Go application share devices and tokens.

## scope

Revoking a device ends remember-me, not a live session: that browser cannot come back through its cookie, but a session still open there keeps running. To sign other browsers out right away, LogoutOtherDevices ends their sessions through auth.UpdatePassword after the password is confirmed. Nor does the package ship routes or views, and the prune command for revoked devices ships unscheduled; when it runs is up to your schedule.

## install

```bash
go get github.com/kirchDev/laravel-go-device-sessions
```

```go
// bootstrap/app.go
Packages: []laravel.Package{devicesessions.New()},
Users: []laravel.UserProvider{
	laravel.Users[models.User](devicesessions.Users[models.User]{}), // previously auth.ModelUsers
},
```

Then add devicesessions.Track to the middleware of your authenticated routes. Table names and key types belong in the config before the next migrate, because the migrations bake them into the schema.
