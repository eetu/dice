# Self-hosting

dice is one container that serves the page, the API and the WebSocket from a
single address.

```sh
docker run -p 3040:3040 ghcr.io/eetu/dice:1
```

The image runs on `linux/amd64` and `linux/arm64`. Pick a tag by how much you
want to be updated:

| Tag      | Follows                             |
| -------- | ----------------------------------- |
| `1.0.9`  | one release                         |
| `1.0`    | the newest `1.0.x` release          |
| `1`      | the newest `1.x` release            |
| `latest` | the newest release                  |
| `main`   | the newest build of the main branch |

`GET /status` returns `{ service, version, rooms }`, so a health check can use
it.

## Put it on the internet

dice has no login, and anyone with a game's code can join it. That is also why
it shouldn't sit behind an auth proxy: guests would be asked to sign in. Let a
reverse proxy handle HTTPS in front of it.

The server limits how often each client address can create and join games, so it
has to know whose address it is looking at. `DICE_TRUST_PROXY` tells it.

**Behind a reverse proxy**, turn it on and let only the proxy reach the port:

```sh
docker run -p 127.0.0.1:3040:3040 -e DICE_TRUST_PROXY=true ghcr.io/eetu/dice:1
```

Without `DICE_TRUST_PROXY`, every request seems to come from the proxy and all
your players share one limit. The port is closed to everyone else because a
client that reaches it directly could claim any address. If the proxy runs on
another machine, publish the port on an address it can reach and block the rest
with a firewall. With host networking or no container at all, set
`DICE_BIND=127.0.0.1:3040` instead.

The proxy must set `X-Real-IP` to the client's address, replacing any value the
client sent, because the server trusts that header first. Traefik does this on
its own. nginx passes the client's own header through until you tell it
otherwise, and needs to be told about WebSockets too:

```nginx
location / {
    proxy_pass http://127.0.0.1:3040;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

**Without a proxy**, leave `DICE_TRUST_PROXY` off. If it is on, a client can
write any address into the header and avoid the limits.

A venue full of phones often shares one public address. The default limits leave
room for that, but for a large crowd on one network, raise `DICE_WS_PER_IP` and
`DICE_RL_JOIN_PER_MIN`. The limits stop one source from taking the server over.
They don't stop a distributed attack, which has to be handled in front of dice.

## Keep games through a restart

Games are in memory, so a restart ends them all. To carry them over, point
`DICE_STATE_FILE` at a path the server can write:

```sh
mkdir -p state && sudo chown 1000 state
docker run -p 3040:3040 -v "$PWD/state:/state" \
  -e DICE_STATE_FILE=/state/games.json ghcr.io/eetu/dice:1
```

The path has to be on a mounted volume, because the container's own files are
replaced when you update it. The server runs as user 1000, so that user needs
write access to the directory.

When the server is asked to stop, as in an update or a reboot, it writes the
running games to the file. It reads them back on the next start, deletes the
file, and the players' pages reconnect by themselves.

- **The file holds the players' secret tokens**, since that is how they get back
  in. It is written readable by its owner only (`0600`). Keep it out of any
  directory that a web server publishes.
- Games are lost if the server crashes, runs out of memory or loses power,
  because it only writes the file when it stops normally.
- After an update that changes the file's format, the old file is discarded and
  its games are lost.

## Change the link previews

A link shared in a chat shows a title and a picture. Their addresses have to be
absolute, so they are written into
[`frontend/src/app.html`](../frontend/src/app.html) with
`https://dice.invinite.tech`. Change `og:image` and `twitter:image` there and
build your own image if you want the preview to come from your host.

## Collect metrics and logs

dice can send OpenTelemetry metrics and logs to a collector over OTLP/HTTP. It
sends nothing until you name one:

```sh
OTEL_EXPORTER_OTLP_ENDPOINT=http://collector:4318
```

[Configuration](configuration.md#telemetry) lists what is sent. The logs are
worth having because they include the reason when a page fails to start on
someone's phone.
