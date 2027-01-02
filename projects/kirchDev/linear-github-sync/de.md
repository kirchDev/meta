# Ergänzung zur Synchronisation zwischen Linear und GitHub

linear-github-sync überträgt Angaben, die bei der eingebauten Synchronisation von Linear und GitHub fehlen, etwa die Priorität eines Issues. Der Dienst läuft als Cloudflare Worker.

## why

Linear kann Issues und Labels mit GitHub synchronisieren. Die Priorität ist in Linear aber ein eigenes Feld, für das es auf GitHub keine Entsprechung gibt. Synchronisieren mehrere Repositories mit demselben Linear-Team, ist dort außerdem nicht zu sehen, aus welchem Repository ein Issue stammt.

Der Worker ergänzt diese Angaben als Labels. Dazu prüft er ein Issue bei jeder Änderung in Linear und schreibt nur, was auf einer der beiden Seiten abweicht.

## features

- **Priorität** — Die in Linear gesetzte Priorität erscheint auf GitHub als Label. Hat ein neues GitHub-Issue bereits ein solches Label, übernimmt Linear den Wert.
- **Herkunft** — Synchronisierte Issues erhalten in Linear ein Label mit dem Namen ihres Repositories.
- **Status von Coding-Agenten** — Coding-Agenten markieren ihren Bearbeitungsstand mit Labels. Der Worker setzt den passenden Status in Linear und überträgt das Label auf offene Pull Requests.
- **Triage** — Wird ein Issue auf GitHub eingeordnet, verlässt es auch in Linear die Triage.
- **Regelmäßiger Abgleich** — Änderungen verarbeitet der Worker sofort über einen Webhook. Alle fünf Minuten holt er Ereignisse nach, die dabei verloren gegangen sind.

## scope

Die Issues selbst überträgt weiterhin die GitHub-Integration von Linear. Der Worker nutzt die Verknüpfungen, die sie anlegt, und erstellt keine eigenen.
