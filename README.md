# Zero Hour Assault sound pack

Versioned sound packs for the Zero Hour Assault Android client. The client never
ships the pack inside the APK; it downloads it on first start and keeps it up to
date from here.

## How the client updates

1. At every start the client reads `sounds_manifest.txt` from the newest release:
   `https://github.com/wada96596-sys/zero-hour-assault-sounds/releases/latest/download/sounds_manifest.txt`
2. It compares the `version` in that file with the version it already has.
3. If the version differs and the pack on the phone is not already the published
   file (checked by sha256), it downloads `sounds.dat` in the background, on Wi-Fi
   only unless the player allows mobile data.
4. The download is checked against `size` and `sha256` before it is kept, and it
   is used on the next start. A running game keeps the pack it opened.
5. A download that fails or does not match is thrown away; the old pack stays.

## Publishing a new pack

1. Upload the new `sounds.dat` as the asset of a new release, tagged `v2`, `v3`, ...
2. Attach `sounds_manifest.txt` to the same release with the new `version`, the
   file's `size`, its `sha256`, and the download `url`.
3. The release must not be a draft or a pre-release, so `latest` points at it.

Small additions can keep using `sounds2.dat` on the game server instead; the big
pack only needs a new release when the pack itself changes.

## Backup: release `v1` is the original pack

**Release `v1` must never be deleted, re-tagged or have its assets replaced.**
It holds the pack the client used before any of the weapon sounds were redone:

| | |
|---|---|
| size | 179,803,812 bytes |
| sha256 | `25f57b227f61822006950145ab092da53b9233697a2f60aa0bf1907e5b52c357` |
| version in its manifest | `1` |

A second copy of that exact file is kept outside GitHub so the original survives
even if the release is ever lost. Check any copy against the sha256 above before
trusting it.

## Rolling back to the original sounds

The client compares the manifest `version` as text, not as a number, so a lower
version counts as a change just like a higher one. Rolling back therefore needs
no client update:

    gh release edit v1 --latest --repo wada96596-sys/zero-hour-assault-sounds

`latest/download/` then serves v1's own `sounds_manifest.txt` (`version=1`) and
v1's `sounds.dat`, and that pack matches the manifest's `size` and `sha256`.
Every phone on `2` fetches the original pack on its next start and keeps it.

Going forward again is the same command pointed at the newer release:

    gh release edit v2 --latest --repo wada96596-sys/zero-hour-assault-sounds

If `latest` should stay on the newer release, publish instead a manifest with
`version=1` and an absolute `url` that points at the v1 asset
(`.../releases/download/v1/sounds.dat`). The client throws away any pack whose
`sha256` does not match the manifest, so the `url` has to serve the v1 file
itself, not `latest/download/sounds.dat`.
