# Live-Daten für Pinia Colada mit Laravel Echo

Das Plugin verbindet Queries aus Pinia Colada mit Kanälen von Laravel Echo. Ereignisse vom Server aktualisieren den Cache, und nach einer unterbrochenen Verbindung werden die Daten neu geladen.

## why

Ohne Plugin muss jede Komponente ihren Kanal selbst abonnieren, den Cache bei Ereignissen anpassen und den Kanal wieder verlassen. Bricht die WebSocket-Verbindung ab, fehlen zudem alle Ereignisse aus dieser Zeit. Die veralteten Daten im Cache fallen dann nicht auf.

Das Plugin übernimmt das Abonnement und berücksichtigt den Zustand der Verbindung. Während einer Unterbrechung lädt die Query nach ihren normalen Regeln nach. Steht die Verbindung wieder, invalidiert das Plugin sie einmal, damit sie verpasste Änderungen nachlädt.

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

Jede neue Benachrichtigung landet am Anfang der Liste im Cache. Werte, von denen der Kanalname abhängt, gehören auch in den key der Query.

## features

- **Abonnement am Cache-Eintrag** — Das Plugin abonniert den Kanal, wenn der Eintrag entsteht, und verlässt ihn, wenn der Eintrag entfernt wird.
- **Gemeinsame Kanäle** — Nutzen mehrere Queries denselben Kanal, bleibt er offen, bis die letzte entfernt ist.
- **Weniger Anfragen** — Für die Zeit mit bestehender Verbindung lässt sich eine eigene staleTime festlegen.
- **Freie Verarbeitung** — Deine Handler erhalten die Daten des Ereignisses und Zugriff auf den Cache. Wie sie den Cache ändern, entscheidest du.
- **Alle Echo-Verbindungen** — Das Plugin funktioniert mit Reverb, Pusher, Ably und Socket.io.

## scope

Das Plugin wirkt nur bei Queries mit der Option echo. Die Ereignisse, das Backend und die Anmeldung an privaten Kanälen richtest du in deiner Anwendung ein.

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

Vorausgesetzt werden @pinia/colada, laravel-echo und vue. Übergib dem Plugin deine Echo-Instanz, wenn du Pinia Colada einrichtest:

```ts
app.use(PiniaColada, {
  plugins: [PiniaColadaLaravelEcho({ echo: myEchoInstance })]
});
```
