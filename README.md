# procspy-catalog

Plain-language descriptions of macOS processes, used by ProcSpy.

- `catalog.json`: descriptions, families and symbols, keyed by app bundle identifier (`bundles`) and by program file name (`programs`). `serial` rises with every published copy.
- `catalog.json.sig`: the ed25519 signature of `catalog.json`, in hex.

ProcSpy uses a copy only when its signature matches the key built into the app and its serial is higher than the one it already has. Changes made here without a matching signature are ignored.

## IP locations

`geo/procspy-geo.bin` is a compact file of where IP address ranges are and who owns their networks, and `geo/procspy-geo.bin.sig` its ed25519 signature, in hex. ProcSpy downloads them once a day at most, like the catalogue, and uses a copy only when its signature matches. It is built from DB-IP's free Lite databases: IP Geolocation by [DB-IP](https://db-ip.com), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Coordinates are rounded to 0.1°; nothing else is changed. It is rebuilt each month, when DB-IP publishes new data.
