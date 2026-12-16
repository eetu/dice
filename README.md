# dice

**▶ [Live demo](https://dice.invinite.tech)**

![Two glowing neon dice beside the word dice in gold script](frontend/static/og.png)

Roll dice together from your own phones and laptops. One person starts a game
and shares its code or QR code, the others join, and everyone rolls in turns.
Nobody needs an account or an app, and each roll appears on every screen as it
happens.

## What you can do with it

- **Play a game or just roll.** Besides plain dice there are Liar's Dice, Yatzy
  and Farkle, and the server keeps the score.
- **Fill the table with bots.** They can be easy, hard or sneaky, and anyone in
  the game can add one.
- **Throw the dice.** Flick them with the mouse, shake the phone or tap, and
  they tumble in 3D and land with a clack.
- **Change the look.** The dice come in ivory, gold, fire and water among
  others, or as glowing [nixie tubes](https://github.com/eetu/glowbox), and the
  table has a choice of surfaces.
- **Change the game as you go.** The number of dice and the order of turns can
  change between rolls.

The page can be installed as an app, and it speaks English and Finnish.

## Run your own

```sh
docker run -p 3040:3040 ghcr.io/eetu/dice:latest
```

Then open http://localhost:3040. Games live in memory, so there is no database
to set up.

- [Self-hosting](docs/self-hosting.md) covers running behind a proxy and keeping
  games through a restart. Read it before you put dice on the internet.
- [Configuration](docs/configuration.md) lists every setting and limit.
- [SECURITY.md](SECURITY.md) explains what keeps an open game server from being
  abused.

## Develop

You need Rust, Node (the version is in
[`frontend/.node-version`](frontend/.node-version)),
[just](https://just.systems) and [bacon](https://dystroy.org/bacon/).

```sh
just install    # the frontend's packages
just dev        # the app on http://localhost:5173, the server on :3040
just check      # lint, formatting, types, and whether older browsers can run the build
just test       # Rust and frontend tests
```

To try a game, open the app in two windows, create a game in one and join it
with the code in the other. `just dev host` also serves it to your network over
HTTPS, which a phone needs before it lets you shake the dice.

[CLAUDE.md](CLAUDE.md) describes how the code is organised and how releases are
made.
