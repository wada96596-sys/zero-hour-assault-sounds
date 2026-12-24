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
