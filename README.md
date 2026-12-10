# Microgame TX

Microgame TX is a static browser tool that wraps any text you paste, such as the source of a tiny HTML game, in a SHA-256 hashed JSON envelope (the text under `content`, plus a fixed `render` label) and shows the envelope size against the 4,096-byte Solana transaction v1 limit.

Open it at https://nirholas.github.io/microgame-tx/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it packages and runs no game. It has no rules, provenance or manifest fields, and it never parses, minifies, sandboxes or executes the text. What it does give a game author is the size: pasted source is JSON-escaped (newlines become `\n`, quotes become `\"`), the output is pretty-printed, and the meter measures that, so you see how much room the wrapped copy takes.

## What it does

1. You edit a text box. Any text. The default is a one-sentence placeholder (a "tiny monochrome artifact about being early"), not a game.
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `microgame-tx-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not run, validate, minify or package a game, or write anything to a chain. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/microgame-tx
cd microgame-tx
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Microgame TX?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores pasted text under `content` in a SHA-256 hashed JSON envelope and shows how it sizes against the Solana transaction v1 and legacy limits.

### Can I paste a whole HTML game and see if it fits a transaction?

You can paste it, and the meter then shows the size of the pretty-printed JSON around it, with a fixed 320-byte allowance for v1. Quotes and newlines are escaped and indentation is added, so the JSON is larger than the source. The tool never runs the game.

### Does it support rules, provenance or a game manifest?

No. There are no such fields. Anything you want recorded has to be part of the pasted text. The only fields outside it are `createdAt`, `contentHash` and the constant `render` label.

### What does render: "svg-or-data-uri" do?

Nothing. It is a fixed label in every envelope. The page never renders the content, as an SVG, a data URI or otherwise.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as one `content` string, and nothing is parsed: rules or provenance lines have no special meaning.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/microgame-tx&type=Date)](https://www.star-history.com/#nirholas/microgame-tx&Date)

<!-- three.ws:growth -->
## Support the project

If microgame-tx saves you time, **[star it on GitHub](https://github.com/nirholas/microgame-tx)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=microgame-tx%3A%20Wrap%20pasted%20game%20source%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmicrogame-tx) · [Share on Bluesky](https://bsky.app/intent/compose?text=microgame-tx%3A%20Wrap%20pasted%20game%20source%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fmicrogame-tx) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmicrogame-tx) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmicrogame-tx&t=microgame-tx%3A%20Wrap%20pasted%20game%20source%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fmicrogame-tx&title=microgame-tx%3A%20Wrap%20pasted%20game%20source%20in%20a%20hashed%20JSON%20envelope%20sized%20for%20Solana%20v1)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/microgame-tx` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/microgame-tx/issues) or [start a discussion](https://github.com/nirholas/microgame-tx/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/microgame-tx)](https://github.com/nirholas/microgame-tx/graphs/contributors)

<!-- /three.ws:growth -->
