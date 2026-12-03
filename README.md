# Phaser Demo

A small browser program written in JavaScript with [Phaser](https://phaser.io): the
letters of "TELETYPE GAMES" ride a sine wave with drop shadows, cycling through a
five-colour palette. It is the demo of the WarpEngine `phaser` platform, and it is in
the catalog as `phaserdemo`.

## Build

```sh
make build      # checks the syntax of src/*.js
make web        # the page with Phaser into dist/web/
make serve      # the same, served on http://localhost:8000
```

The CI (`.woodpecker.yaml`, `platform: phaser`) builds the web build; a version tag
releases it.

## License

MIT, see `LICENSE`.
