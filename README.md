# test.northhammockskeepers.org

The board's preview of the full site, served by GitHub Pages from this
repository's `main` branch. Every page carries a "board preview" banner,
`noindex`, and `robots.txt` keeps crawlers out. Anyone with the address can
open it.

The public domain (www.northhammockskeepers.org) shows only a holding page
until launch on December 10; that is served by Azure Static Web Apps from the
`live` branch of the private repository `5thfl/northhammockskeepers`.

## Refreshing this site

The source of truth is the private repository's `main` branch. From a clone
of it, with this repository cloned beside it:

```
tools/sync-test.sh ../northhammockskeepers.org
cd ../northhammockskeepers.org && git add -A && git commit -m "Refresh test site" && git push
```

Pages redeploys within a minute or two.

## DNS

At the registrar: `CNAME  test  5thfl.github.io`. GitHub reads the custom
domain from the `CNAME` file in this repository.

## Launch day

Copy the private `main` into the private `live` branch (or point Azure at
`main`), then either delete this repository or leave the test site up for
staging the next round of changes.
