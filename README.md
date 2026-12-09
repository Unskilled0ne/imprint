> **Moved.** This guard is now `imprint` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# imprint

**Third-party scripts pinned with Subresource Integrity — CDN tampering proven blocked both ways in CI.**

A page that loads a script from a CDN with no `integrity` attribute runs
whatever bytes the CDN returns. Compromise the CDN (or the account, or the path)
and the attacker's JavaScript runs in your origin — a supply-chain attack. SRI
pins the expected content: the browser refuses to run a fetched script unless its
hash matches the one you published. `imprint` shows a tampered script **loading**
with no integrity check, then shows SRI rejecting it — on every push.

```
verify_unsafe(tampered script)                 ─► loads (no integrity check)   → SUPPLY-CHAIN (the risk)
verify_safe(  tampered script, pinned sha384)  ─► rejected (hash mismatch)      → BLOCKED
verify_safe(  genuine script,  pinned sha384)  ─► accepted                      → OK
verify_safe(  genuine + 1 byte, pinned)        ─► rejected                      → hash-sensitive
```

## How it works

[`imprint.py`](imprint.py):

- **`compute_sri(content, algo)`** — returns the SRI token `sha384-<base64
  digest>` you put in the tag's `integrity` attribute.
- **`verify_safe(content, expected_sri)`** — recomputes the hash of the fetched
  bytes and compares it (constant-time) with the pinned token. Any change —
  tampering, or a one-byte difference — fails. This mirrors what the browser does
  for `<script integrity="…">`.
- **`verify_unsafe`** — "loads" unconditionally, included only to demonstrate the
  risk of an unpinned include in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_sri.sh
```

Expected tail:

```
 imprint subresource integrity: 9 passed, 0 failed
```

## Layout

```
imprint.py            compute_sri + verify_safe (pinned) + verify_unsafe (the demo)
tests/test_imprint.py the two-way proof (tampered loads unpinned, then rejected; genuine verifies; multi-algo)
tests/run_sri.sh      runs it in a pinned Python image
.github/workflows/    CI: the SRI proof + shellcheck
```

## Limits (what this does and does not prove)

- **SRI pins content, not availability.** If the pinned file legitimately
  changes (a new library version), the hash must be regenerated and the tag
  updated, or the resource stops loading. Pin specific, versioned URLs — never a
  "latest" path — and include `crossorigin="anonymous"`.
- **It covers scripts/styles, not dynamic imports by default.** `fetch`/dynamic
  `import()` need their own integrity handling; a `Content-Security-Policy` with
  `require-sri-for` (where supported) enforces SRI across includes (pairs with
  the companion `lintel` repo).
- **Self-host or review what you pin.** SRI stops *post-publish* tampering; it
  cannot vouch for a dependency that was malicious when you pinned it. Review and
  pin a known-good version.
- **`verify_unsafe` is a teaching device** — real pages must include the
  `integrity` attribute, which `verify_safe` models.

## License

MIT — see [LICENSE](LICENSE).
