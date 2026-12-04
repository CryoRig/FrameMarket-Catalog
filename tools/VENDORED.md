# Vendored tools

These sources are copied from the FrameMarket client repository (`internal/catalog`,
`cmd/offercheck`, `cmd/catalogbuild`, `cmd/catalogverify`) so the catalog can be validated and
published without depending on another repository. Tests live upstream.

Do not edit them here; change them in FrameMarket and copy them over. Once the FrameMarket
repository is public, these can be replaced with a pinned `go run <module>/cmd/...@<commit>`.
