# procspy-catalog

Plain-language descriptions of macOS processes, used by Process Lens.

- `catalog.json`: descriptions, families and symbols, keyed by app bundle identifier (`bundles`) and by program file name (`programs`). `serial` rises with every published copy.
- `catalog.json.sig`: the ed25519 signature of `catalog.json`, in hex.

Process Lens uses a copy only when its signature matches the key built into the app and its serial is higher than the one it already has. Changes made here without a matching signature are ignored.
