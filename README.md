# lyrics-helper-old

**Archiviert – Vorgänger von new-helper ([github.com/crisin/nesthelper](https://github.com/crisin/nesthelper)).**
Hier wird nicht mehr entwickelt. Der letzte Commit ist vom 28. August 2025.

## Was es war

Der erste Lyrics Helper: eine einzelne HTML-Seite hinter einem kleinen Express-Server.
Entstanden aus Spotifys Beispiel für den Authorization-Code-Flow (`web-api-auth-examples`);
`package.json` trägt noch dessen Namen und Autor.

Nach dem Login mit Spotify kann die Seite (`app/public/index.html`):

- zum laufenden Song eine Google-Suche „Artist + Titel + lyrics“ in einem neuen Tab öffnen
  und den Song dabei an eine Playlist anhängen. Die Playlist-ID steht fest im Code.
- dasselbe für das laufende Album: Google-Suche „Artist + Album + lyrics“
- zum nächsten oder vorherigen Song springen
- ein neues Access-Token holen

Lyrics werden nicht gespeichert. Es gibt keine Datenbank und keine Konten außer dem
Spotify-Login.

Der Server (`app/app.js`) hat drei Routen: `/login`, `/callback` und `/refresh_token`.

## Stack

- Node.js, Express 4, `request`, `cookie-parser`, `cors`
- Frontend: statisches HTML mit jQuery, Handlebars und Bootstrap 5 von CDNs
- Start über `env-cmd`, im Dev-Betrieb mit `nodemon`
- `app/app.json` (Heroku-Buildpack) und `_config.yml` (Jekyll-Theme) sind Reste früherer
  Deployments

## Zur Not noch starten

```
yarn install
yarn dev      # env-cmd -f .env.local nodemon app/app.js
yarn start    # env-cmd -f .env.prod node app/app.js
```

Danach `http://localhost:8888` öffnen, sofern `PORT` nicht gesetzt ist.

Umgebungsvariablen:

| Variable | Wofür |
| --- | --- |
| `HOST` | Basis-URL der App. Daraus wird die Redirect-URI `HOST + /callback`, die auch in der Spotify-App eingetragen sein muss. Steht in `.env.local` und `.env.prod`; beide Dateien sind eingecheckt |
| `PORT` | Port des Servers, ohne Angabe 8888 |

Client-ID und Client-Secret der Spotify-App liest der Server nicht aus der Umgebung. Sie
stehen als Konstanten oben in `app/app.js`. Wer den Prototyp mit einer eigenen Spotify-App
starten will, trägt dort die eigenen Werte ein.

Ob der Start mit heutigen Node-Versionen und der heutigen Spotify-API noch gelingt, ist
nicht geprüft.

## Branches

- `main` ist der Default-Branch.
- `render` ist der zuletzt bearbeitete Branch. Er liegt sechs Commits vor `main`
  (Umstieg auf yarn, Host-URL für ein Deployment).
