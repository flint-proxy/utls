# oviron/utls, branch `oviron-refraction`

Fork of [refraction-networking/utls](https://github.com/refraction-networking/utls)
for [oviron/Throne](https://github.com/oviron/Throne), whose Xray core imports this
module. The module path stays `github.com/refraction-networking/utls`, so consumers
pull it in with a `replace` directive.

Branch `oviron-refraction` = upstream `master` (`a13c59f`, past v1.8.2) plus:

- `HelloFirefox_158`, and `HelloFirefox_Auto` pointing at it
  (refraction-networking/utls#427). It matches the Firefox 158 capture in
  `testdata/firefox158_clienthello.{hex,md}` field by field.
- A 240-byte GREASE ECH payload for Firefox 158, as Firefox 155+ sends (NSS 3.127).
- Bug fixes from open upstream pull requests, picked with their authors:
  - #445: the TLS 1.3 `Certificate` message is hashed into the transcript as
    received, so a server whose message re-encodes differently no longer fails
    with `invalid signature by the server certificate`;
  - #429: when the server rejects ECH, the outer certificate is verified
    against the ECH `public_name`, and the rejection callback gets the chain;
  - #431: the key share private keys (about 8 KiB with ML-KEM) are dropped
    from `HandshakeState` once the handshake is done;
  - #415: randomized hellos keep `X25519MLKEM768` in `supported_groups` and
    `key_share` consistent;
  - #418: no panic on a cached TLS 1.2 session with a spec that has no
    session ticket extension;
  - #417: no TLS 1.2 resumption when the extended_master_secret of the
    session and of the server disagree;
  - #457: TLS 1.3 ALPS settings follow the negotiated ALPN protocol.
- `github.com/klauspost/compress` v1.20.4 instead of v1.20.1: before v1.20.2 a
  crafted zstd stream panics the decoder on its own goroutine
  ([GHSA-fpmh-frq8-7rj8](https://github.com/klauspost/compress/security/advisories/GHSA-fpmh-frq8-7rj8)),
  and this package decompresses zstd-compressed certificates, which Firefox 158
  offers.

`HelloChrome_Auto` is Chrome 155 on this base, as in upstream `master`;
`HelloFirefox_120` is unchanged.

Branch `oviron` carries the same changes on metacubex/utls for consumers of that
module (mihomo).

Tags: `v1.8.3-refraction.<n>`, after the version Go gives commits past v1.8.2
(`v1.8.3-0.<date>-<hash>`). To move to a newer upstream `master`, rebase the
branch onto it, run `go test ./...`, tag the next number, and drop the picks that
upstream has merged.
