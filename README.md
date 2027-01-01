# squid-lang.org

The website of [Squid](https://github.com/bilateralco/squid-lang), written in Squid: the generator of the pages, the server, the typeface,
the pictures, and the programs that run in the browser as WebAssembly. The few scripts in `live/` only start those programs.

## Build

The language is the submodule `squid/`, at the commit that the site is built from. Its compiler is built first; that needs Zig 0.16.

```sh
git clone --recurse-submodules https://github.com/bilateralco/squid-lang.org && cd squid-lang.org
(cd squid && zig build && zig-out/bin/squidc run self/pack.sq)
export PATH="$PWD/squid/zig-out/bin:$PATH"

squidc test . && squidc test film    # the tests
squidc run . -- build                # the pages, into out/
squidc run . -- dev                  # http://127.0.0.1:4173/, follows your changes
```

`python3 tests/live.py` tries the running server, after `squidc build . -o build/site`. `tests/image.sh IMAGE` tries the image as it runs in
public, and `tests/browser.cjs` looks at the pages in real browsers (it needs Playwright).

## What comes from the language

The guide and the book (`squid/docs`), the pages of the library (`squid/compiler/lib/std`), the examples (`squid/examples`), the changelog
(`squid/CHANGELOG.md`), the installer (`squid/tools/install.sh`), and the compiler behind "Try Squid". To build the site from a newer Squid:

```sh
git -C squid fetch && git -C squid checkout COMMIT
git add squid && git commit
```

The build stops if a page links to a file that is not there, in this repository or in that commit.

## Going live

A push to `main` builds the image, tries it, and publishes it as `ghcr.io/bilateralco/squid-lang.org`; the summary of the run names its
digest. A pull request is built and tried, and not published.

MIT or Apache 2.0, as you like.
