# Rustmium-open

Chromium with Google's background services, AI features and ad APIs turned off, Manifest V2 kept, and a few
memory and DOM fixes. It is the generic part of the Chromium fork behind the Halo browser, published so anyone
can read, reuse or build it.

## Branches

- `upstream`: Chromium release snapshots without history, tagged by version (`160.0.8195.19`).
- `rustmium-<version>`: the patches below on that release, one commit each. The newest is the default branch.

## Patches

| # | What it does |
|---|---|
| 0001 | Feature defaults: AI mode, Lens, Gemini rollout, optimization hints, passage embeddings, permission predictions, the Topics ad API and the warm spare renderer off; Global Privacy Control on every request |
| 0002 | Memory and stability: V8 semi-space 16 MB (from 32), back/forward cache 2 pages (from 6), survivable checks log instead of crashing |
| 0003 | Privacy defaults: DNS over HTTPS with Cloudflare as fallback, HTTPS-First, WebRTC on the public interface only, third-party cookies blocked |
| 0004 | Extensions: Manifest V2 stays enabled; `chrome.storage.managed` never hangs |
| 0005 | No Google services: only Widevine, the subresource filter, CRLSet and PKI metadata components; no on-device AI models, Dictation, Glic, search preconnect, network time, ListAccounts or update pings |
| 0006 | Translate only when asked |
| 0007 | Blink DOM fast paths: `textContent` and `compareDocumentPosition` |

Each file here is what Halo builds, with only comments and three constant names reworded. This set on its own has
not been built separately; if a patch fails to build without the rest of Halo, please open an issue.

## Rust

Chromium already ships Rust implementations of several parsers and decoders. Halo runs with them on:

```
--enable-features=RustyJpegFeature,RustyIcoFeature,HttpChunkedDecoderInRust,RustBrotliInNet,OrbSniffersInRust,PdfEnableFontations,UseRustCsvPasswordParser,SafeBrowsingRustDmgParser
```

## Build

Follow Chromium's [checkout and build instructions](https://chromium.googlesource.com/chromium/src/+/main/docs/mac_build_instructions.md),
then, in `src`:

```
git fetch https://github.com/songjiun10-collab/Rustmium-open rustmium-160.0.8195.19
git checkout FETCH_HEAD
gclient sync -D
gn gen out/Release --args='is_debug=false'
autoninja -C out/Release chrome
```

## Contributing

Pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md). A change is built as part of Halo before it
lands here, with you credited as co-author. Report vulnerabilities privately: [SECURITY.md](SECURITY.md).

## License

Chromium's BSD-style license ([LICENSE](../LICENSE)), the same as upstream.
