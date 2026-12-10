# pretty-time-zsh

> Convert seconds to a human readable string: `165392` → `1d 21h 56m 32s`

## Install

Add `zpm load zpm-zsh/pretty-time-zsh` to your `.zshrc`.

## Usage

```sh
$ pretty-time 165392
1d 21h 56m 32s
```

The input is an integer number of seconds; fractions are truncated.

## Related

See [`pretty-ms`](https://github.com/sindresorhus/pretty-ms) for a JavaScript version that converts from milliseconds.

## License

MIT © [Sindre Sorhus](https://sindresorhus.com)
