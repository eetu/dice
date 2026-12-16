# Configuration

The server reads its settings from environment variables. If a number is invalid
or too small, the default is used.

## Server

| Variable           | Default                   | Meaning                                                                                                                                            |
| ------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DICE_BIND`        | `0.0.0.0:3040`            | Address and port to listen on                                                                                                                      |
| `DICE_TRUST_PROXY` | `false`                   | Take the client's address from `X-Real-IP` or `X-Forwarded-For`. [Set it right](self-hosting.md#put-it-on-the-internet) before exposing the server |
| `DICE_STATE_FILE`  | not set                   | File that [keeps games through a restart](self-hosting.md#keep-games-through-a-restart)                                                            |
| `STATIC_DIR`       | `./dist`                  | Directory of the built frontend. The image sets it                                                                                                 |
| `RUST_LOG`         | `info,dice_backend=debug` | What is logged, and exported when telemetry is on                                                                                                  |

## Games

| Variable            | Default | Meaning                                                                                    |
| ------------------- | ------- | ------------------------------------------------------------------------------------------ |
| `DICE_MAX_ROOMS`    | `5000`  | Games at once, which bounds memory                                                         |
| `DICE_MAX_PLAYERS`  | `16`    | Players in a game. Joining a full one returns 409                                          |
| `DICE_MAX`          | `8`     | Dice in a roll                                                                             |
| `DICE_TTL_SECS`     | `7200`  | Seconds a game may be idle before it ends, at least 1                                      |
| `DICE_BOT_DELAY_MS` | `1000`  | Roughly how long a bot thinks, in milliseconds. It pauses 3 to 4 times as long on a reveal |

A game ends when its last human player leaves, or after `DICE_TTL_SECS` without
activity. Closing the page doesn't count as leaving. When `DICE_MAX_ROOMS` is
reached, a new game replaces the one that has been idle the longest with nobody
connected. If someone is connected to every game, creating one returns 503.

A long `DICE_TTL_SECS` is therefore safe. The live demo uses 86400, so that a
link shared in the evening still works the next day.

A game keeps its last 500 rolls.

## Limits for each client

| Variable                     | Default | Limits                                                         |
| ---------------------------- | ------- | -------------------------------------------------------------- |
| `DICE_RL_CREATE_PER_MIN`     | `10`    | Games created per minute from one address                      |
| `DICE_RL_JOIN_PER_MIN`       | `60`    | Joins per minute from one address                              |
| `DICE_RL_CLIENT_ERR_PER_MIN` | `6`     | Browser error reports per minute from one address              |
| `DICE_WS_PER_IP`             | `24`    | Open WebSockets from one address                               |
| `DICE_MAX_WS`                | `20000` | Open WebSockets in total                                       |
| `DICE_WS_MSGS_PER_SEC`       | `20`    | Messages per second on one WebSocket, or twice that in a burst |

Going over a limit returns 429. Messages over the last one are dropped, and the
connection is closed if they keep coming. The per-minute limits can be used up
in one burst. A request body may be 16 KiB at most, and a larger one
returns 413.

## Telemetry

Telemetry uses the standard OpenTelemetry variables, such as
`OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_HEADERS` and
`OTEL_METRIC_EXPORT_INTERVAL`. It starts when `OTEL_EXPORTER_OTLP_ENDPOINT` is
set, or the endpoint for one signal: `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` or
`OTEL_EXPORTER_OTLP_LOGS_ENDPOINT`. Without one of them, nothing runs and
nothing is sent.

- **Metrics** count games, joins, rolls by game, bots, expired games and browser
  errors by kind, and measure how many games and sockets are open.
- **Logs** are the lines that `RUST_LOG` lets through, at every level. They can
  contain game codes.
- Traces aren't exported.

### Browser error reports

When the page fails to start or crashes, it posts a short report to
`POST /api/client-error`. The server logs its message, its URL and the browser's
User-Agent, and counts it in `dice.client.errors{kind}`. A report may be 1 KiB
at most and must be one of a fixed set of kinds. Its text is stripped of control
characters and cut to 200 characters before it is logged.
