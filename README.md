# TX–XRPL Bridge Relayer Releases

Official relayer binaries for the TX–XRPL bridge. Download them from the [Releases](../../releases) page.

## Install / upgrade
1. Download the binary for your platform and `checksums.txt` from the release.
2. Verify: `sha256sum -c checksums.txt --ignore-missing` (must print `OK`).
3. Replace your relayer binary (e.g. `/usr/local/bin/tx-xrpl-bridge-relayer`) and restart the service.
4. Check: `tx-xrpl-bridge-relayer version` shows the release tag.

Keys, keyring and `relayer.yaml` stay the same between upgrades unless the release notes say otherwise.
Always compare the checksums with the ones announced in the operators' channel.
