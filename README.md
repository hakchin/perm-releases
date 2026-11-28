# perm

Release binaries of `perm`. Install or update:

```sh
curl --proto '=https' --tlsv1.2 -fsSL https://get.ppoppo.com/perm | sh
```

The script checks the archive against `SHA256SUMS` before it runs the binary, places it in
`~/.local/bin` (`PPOPPO_INSTALL_DIR` to change it) and never uses `sudo`. Set `PPOPPO_VERSION`
to a tag such as `v1.2.3` on the `sh` side of the pipe to install that release.

Once installed:

```sh
perm self status
perm self update
perm self uninstall
```

Each release attaches one `perm-<triple>.tar.gz` per platform and `SHA256SUMS`:

- `aarch64-apple-darwin`
- `x86_64-apple-darwin`

## Licence

`perm` is distributed under the MIT licence. Each archive carries
`THIRD-PARTY-LICENSES`, the notices of the libraries it links.
