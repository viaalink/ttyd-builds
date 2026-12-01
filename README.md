# Viaalink `ttyd` Builds

Verified, statically linked `ttyd` binaries (`ttyd.x86_64`, `ttyd.aarch64`, `ttyd.win32.exe`) with `SHA256SUMS.txt`, built for [Viaalink CLI](https://github.com/viaalink/cli) from our maintained `tsl0922/ttyd` fork.

## Upstream Attribution & License

`ttyd` is created by Shuanglei Tao ([`tsl0922/ttyd`](https://github.com/tsl0922/ttyd)) and distributed under the **MIT License** (see [`LICENSE`](./LICENSE)).

Each release tag in this repository records:
- Exact upstream `tsl0922/ttyd` base commit SHA
- Any cherry-picked upstream PRs / security fixes included (with links to the original upstream issues & PRs)
- Reproducible `SHA256SUMS.txt` verified by Viaalink CLI's fail-closed installer
