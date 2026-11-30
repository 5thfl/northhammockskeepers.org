# northhammockskeepers.org

This repository is what the public sees at **northhammockskeepers.org**, served
by GitHub Pages from the `main` branch. Right now that is a single "site under
construction" page.

The full site is drafted in the private repository `5thfl/northhammockskeepers`
(branch `main`). Nothing there is public until it is copied here.

## Launch day

From a clone of the private repository, with this repository as a second
remote called `public`:

```
git fetch public
git push public main:main --force
```

or, by hand: copy every file from the private `main` into this repository,
commit, push. Pages redeploys within a minute or two.

## DNS

The `CNAME` file sets the custom domain. At the registrar:

| Type  | Host | Value            |
|-------|------|------------------|
| A     | @    | 185.199.108.153  |
| A     | @    | 185.199.109.153  |
| A     | @    | 185.199.110.153  |
| A     | @    | 185.199.111.153  |
| CNAME | www  | 5thfl.github.io  |

## Unlisted preview of the full site

`preview-8d77b385/` is a copy of the private repository's `main` for review in a
real browser: https://www.northhammockskeepers.org/preview-8d77b385/

It is not linked from anywhere, carries `noindex,nofollow`, and `robots.txt`
asks crawlers to stay out, but anyone with the address can open it. Refresh it
by copying the private `main` over it (the `sed` line adds the noindex tag):

```
for f in index islands what-we-do board get-involved contact; do
  sed 's#<meta charset="utf-8">#<meta charset="utf-8">\n  <meta name="robots" content="noindex,nofollow">#' \
    ../northhammockskeepers/$f.html > preview-8d77b385/$f.html
done
cp -r ../northhammockskeepers/{css,js,images} preview-8d77b385/
```

Delete the folder on launch day.
