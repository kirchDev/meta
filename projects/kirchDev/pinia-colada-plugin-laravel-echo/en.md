# Live data for Pinia Colada with Laravel Echo

The plugin connects Pinia Colada queries to Laravel Echo channels. Events from the server update the cache, and after an interrupted connection the data is loaded again.

## why

Without the plugin, every component has to subscribe to its channel, adjust the cache on events and leave the channel again. If the WebSocket connection drops, all events from that time are missing as well. The outdated data in the cache then goes unnoticed.

The plugin handles the subscription and takes the state of the connection into account. During an interruption the query refetches by its normal rules. Once the connection is back, the plugin invalidates it once so that it fetches the changes it missed.

## quickstart

```ts
useQuery({
  key: () => ['notifications', 'list', userId.value],
  query: () => $fetch('/me/notifications'),
  echo: {
    channel: () => `App.Models.User.${userId.value}`,
    listen: {
      '.NotificationBroadcasted': (payload, { setQueryData }) =>
        setQueryData<Notification[]>((old) => [payload, ...(old ?? [])])
    }
  }
});
```

Every new notification is added to the top of the list in the cache. Values the channel name depends on also belong in the key of the query.

## features

- **Subscription per cache entry** — The plugin subscribes to the channel when the entry is created and leaves it when the entry is removed.
- **Shared channels** — If several queries use the same channel, it stays open until the last one is removed.
- **Fewer requests** — You can set a separate staleTime for the time while the connection is up.
- **Your own handling** — Your handlers receive the event data and access to the cache. You decide how they change the cache.
- **All Echo connections** — The plugin works with Reverb, Pusher, Ably and Socket.io.

## scope

The plugin only affects queries with the echo option. You set up the events, the backend and the authentication for private channels in your application.

## install

```pnpm
pnpm add @kirchdev/pinia-colada-plugin-laravel-echo
```

```npm
npm install @kirchdev/pinia-colada-plugin-laravel-echo
```

```yarn
yarn add @kirchdev/pinia-colada-plugin-laravel-echo
```

```bun
bun add @kirchdev/pinia-colada-plugin-laravel-echo
```

It requires @pinia/colada, laravel-echo and vue. Pass your Echo instance to the plugin when you set up Pinia Colada:

```ts
app.use(PiniaColada, {
  plugins: [PiniaColadaLaravelEcho({ echo: myEchoInstance })]
});
```
