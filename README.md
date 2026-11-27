# TX–XRPL Bridge Relayer Releases

Official relayer binaries for the TX–XRPL bridge. Download them from the [Releases](https://github.com/tokenize-x/tx-xrpl-bridge-relayer-releases/releases) page.

## Install / upgrade
1. Download the binary for your platform and `checksums.txt` from the release.
2. Verify: `sha256sum -c checksums.txt --ignore-missing` (must print `OK`).
3. Replace your relayer binary (e.g. `/usr/local/bin/tx-xrpl-bridge-relayer`) and restart the service.
4. Check: `tx-xrpl-bridge-relayer version` shows the release tag.

Keys, keyring and `relayer.yaml` stay the same between upgrades unless the release notes say otherwise.
Always compare the checksums with the ones announced in the operators' channel.

## Run
The relayer runs with the same home directory, keyring and config as before:

```sh
tx-xrpl-bridge-relayer start --home <relayer-home> --keyring-backend <backend>
```

- `--home`: folder with your `relayer.yaml` and keys (default `~/.tx-xrpl-bridge`)
- `--keyring-backend`: the backend you already use (`os`, `file`, `kwallet`, `pass`, `test`; default `os`)

Example upgrade for a systemd setup:

```sh
sudo install -m 755 tx-xrpl-bridge-linux-amd64 /usr/local/bin/tx-xrpl-bridge-relayer
sudo systemctl restart <your-relayer-service>
tx-xrpl-bridge-relayer version
```
