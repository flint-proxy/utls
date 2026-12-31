# flint-proxy/utls

Fork of [metacubex/utls](https://github.com/MetaCubeX/utls) for
[flint-proxy/mihomo](https://github.com/flint-proxy/mihomo). The module path stays
`github.com/metacubex/utls`, so consumers pull it in with a `replace` directive.

Branch `oviron` = MetaCubeX branch `v1.9.0-mod-meta` plus:

- `HelloFirefox_158`, and `HelloFirefox_Auto` pointing at it
  (refraction-networking/utls#427). It matches the Firefox 158 capture in
  `testdata/firefox158_clienthello.{hex,md}` field by field.
- A 240-byte GREASE ECH payload for Firefox 158, as Firefox 155+ sends (NSS 3.127).
- `HelloChrome_155` from refraction-networking/utls master (6ebdceb, verified
  against a fresh Chrome 155 capture in `testdata/chrome155_clienthello.{hex,md}`).
  `HelloChrome_Auto` stays Chrome 133. This base has no ML-DSA, so the ML-DSA
  codepoints are declared only to be offered in signature_algorithms, and the
  upstream ML-DSA handshake test is dropped.
- Every classical key share keeps its private key, so a server that picks P-256
  over X25519 still completes the handshake (refraction-networking/utls#433).
- `github.com/klauspost/compress` v1.20.4 instead of v1.17.9: before v1.20.2 a
  crafted zstd stream panics the decoder on its own goroutine
  ([GHSA-fpmh-frq8-7rj8](https://github.com/klauspost/compress/security/advisories/GHSA-fpmh-frq8-7rj8)),
  and this package decompresses zstd-compressed certificates, which Firefox 158
  offers. v1.20.4 needs Go 1.25, so the `go` line goes from 1.20 to 1.25.

- Bug fixes from open upstream pull requests, picked with their authors:
  - refraction-networking/utls#445: the TLS 1.3 `Certificate` message is
    hashed into the transcript as received, so a server that sends it
    uncompressed in an unusual encoding no longer fails with
    `invalid signature by the server certificate`;
  - refraction-networking/utls#429: when the server rejects ECH, the outer
    certificate is verified against the ECH `public_name`, and the rejection
    callback gets the presented chain;
  - refraction-networking/utls#431: the key share private keys (about 8 KiB
    with ML-KEM) are dropped from `HandshakeState` once the handshake is done;
  - MetaCubeX/utls#6: a REALITY fallback passes the close of the target on to
    the client;
  - refraction-networking/utls#415: randomized hellos keep `X25519MLKEM768` in
    `supported_groups` and `key_share` consistent;
  - refraction-networking/utls#418: no panic on a cached TLS 1.2 session with
    a spec that has no session ticket extension;
  - refraction-networking/utls#417: no TLS 1.2 resumption when the
    extended_master_secret of the session and of the server disagree;
  - refraction-networking/utls#457: TLS 1.3 ALPS settings follow the
    negotiated ALPN protocol;
  - MetaCubeX/utls#16: Safari 26.3 hellos reserve an ECH slot when ECH is on.

`HelloChrome_Auto` (Chrome 133) and `HelloFirefox_120` are unchanged from the base.

Branch `oviron-refraction` carries the same changes on
[refraction-networking/utls](https://github.com/refraction-networking/utls) for
consumers of that module (Xray in [oviron/Throne](https://github.com/oviron/Throne)).

Tags: `v<base>-oviron.<n>`, for example `v1.9.0-oviron.1`. To move to a new base,
rebase `oviron` onto it, run `go test ./...`, tag the next number, and drop the
picks that upstream has merged.
