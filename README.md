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
