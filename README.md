# FrameMarket Catalog

The curated catalog of free community apps and tools for the Steam Frame, shown in the
**FrameMarket** tab of the Steam library.

Every push to `main` builds `catalog.json`, signs it with the FrameMarket Ed25519 key and
publishes it to GitHub Pages:

- https://cryorig.github.io/FrameMarket-Catalog/catalog.json
- https://cryorig.github.io/FrameMarket-Catalog/catalog.sig

The client only accepts a catalog whose signature matches its built-in public key
(`dYf+pcg4qMRrRNf3YER/DsA9yZ8NP6EmszQ41gxUE98=`) and whose `sequence` is not older than the
one it already has.

## Layout

```
offers/<offer id>/offer.yaml    what to download (pinned) and how to install, detect, uninstall
offers/<offer id>/compat.yaml   optional compatibility reports and known incompatibilities
schema/                         JSON schemas for editor support
```

The validator and signer come from [CryoRig/FrameMarket](https://github.com/CryoRig/FrameMarket),
pinned to one commit (`FRAMEMARKET_TOOLS_VERSION` in the workflows). To update them, change
that commit in both `validate.yml` and `publish.yml`.

The folder name must equal the offer `id`.

## Adding or updating an offer

1. Open an [offer request](../../issues/new?template=offer-request.yml), or directly a pull request
   adding `offers/<id>/offer.yaml`. Copy an existing offer as a starting point.
2. Pin the download to a release, tag or full commit and include each file's `sha256` and `size`.
3. Validate locally (Go 1.24 or newer; use the commit from `FRAMEMARKET_TOOLS_VERSION`):

   ```sh
   go run github.com/CryoRig/FrameMarket/cmd/offercheck@2069bc13514bf8a122c49cb87ff9d83acb6c5523 offers
   ```

4. The **Validate offers** check must pass before merging.

Compatibility reports go through the [compatibility report](../../issues/new?template=compat-report.yml)
form and end up in `compat.yaml`.

## Verifying the published catalog

```sh
go run github.com/CryoRig/FrameMarket/cmd/catalogverify@2069bc13514bf8a122c49cb87ff9d83acb6c5523 \
  --catalog https://cryorig.github.io/FrameMarket-Catalog/catalog.json \
  --signature https://cryorig.github.io/FrameMarket-Catalog/catalog.sig \
  --public-key dYf+pcg4qMRrRNf3YER/DsA9yZ8NP6EmszQ41gxUE98=
```

## Repository setup (maintainers)

- Settings → Pages → Source: **GitHub Actions**.
- Secret `FRAMEMARKET_CATALOG_PRIVATE_KEY`: base64 of the 64-byte Ed25519 private key
  (repository secret or `github-pages` environment secret). The publish job refuses to sign if
  it does not match the public key in `.github/workflows/publish.yml`.
