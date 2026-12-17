# nostr-book

The [Nostr Implementation Possibilities (NIPs)](https://github.com/nostr-protocol/nips), compiled into a readable book.

NIPs are the community's specs for how Nostr clients and relays interoperate. Upstream they live as numbered markdown files. This project leaves that text alone, groups related NIPs into chapters, and builds an ebook from the result.

The book is compiled by Adam Shannon. The NIPs are written by their original authors. Cover image by [@stl1988](https://github.com/stl1988), generated with Seedream v4.

![The web reader, with a chapter list on the left and NIP-01 on the right](images/web-reader.png)

## Get the book

- Read online: [nostr-book.org](https://nostr-book.org/) ([contents](https://nostr-book.org/book/))
- [ePUB](https://github.com/adamdecaf/nostr-book/raw/master/nostr-book.epub)
- [PDF](https://github.com/adamdecaf/nostr-book/raw/master/nostr-book.pdf)

## What's inside

Chapters, not NIP numbers:

1. Overview — NIP-01, the basic protocol
2. Communication — notes, articles, comments, media, DMs
3. Social — follows, identity, reactions, polls, bookmarks
4. Groups — public chat, relay-based groups, threads
5. Moderation — labels, lists, reports, proof of work
6. Relays — info documents, auth, discovery, sync
7. Clients — `nostr:` URIs, bech32 encodings
8. Payments — zaps, wallet connect, Cashu
9. Third Parties — gift wrap, remote signers, slash commands
10. Application Features — calendars, live streams, files, git, software apps, and other kinds
11. Security — keys, encryption, HTTP auth, vanish
12. Developers — browser and Android signers, app handlers

Unrecommended NIPs stay in the book, marked as such in the chapter intros. You will still meet them in the wild.

## Other books

Same idea, different specs. The spec text in each book is unchanged from upstream.

- [Lightning Book of BOLTs](https://github.com/adamdecaf/lightning-bolt-book) ([read](https://adamdecaf.github.io/lightning-bolt-book/))
- [Cashu Book of NUTs](https://github.com/adamdecaf/cashu-nuts-book) ([read](https://adamdecaf.github.io/cashu-nuts-book/))
- [Bitcoin Book of BIPs](https://github.com/adamdecaf/bitcoin-bips-book) ([read](https://adamdecaf.github.io/bitcoin-bips-book/))

## Contributing

Display, grouping, and wrapping-prose improvements are welcome.

Do **not** edit files under `nips/`. That tree is a clone of [nostr-protocol/nips](https://github.com/nostr-protocol/nips). If a NIP is wrong, unclear, or out of date, send the change upstream.

Editorial wrapping lives in `include/`. Reading order lives in `scripts/create.sh`.

## Development

You need [pandoc](https://github.com/jgm/pandoc/blob/main/INSTALL.md). PDF uses [WeasyPrint](https://weasyprint.org/) when it is installed (`xelatex` is a fallback). On macOS:

```
brew install pandoc weasyprint
```

Clone this repo, then pull the NIPs and build:

```
make setup    # clones or updates nostr-protocol/nips into ./nips
make epub
make pdf
make html     # writes the web book into docs/book/
```

`make setup` also writes the upstream git commit into `include/git.md` so the book records which snapshot it was built from.

## License

The code that generates this book is public domain (see [LICENSE](LICENSE)). NIP content follows the license of [nostr-protocol/nips](https://github.com/nostr-protocol/nips) (also public domain).
