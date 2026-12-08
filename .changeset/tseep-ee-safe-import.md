---
"@vampgg/utils": patch
---

Use `tseep/lib/ee-safe` for the transport event emitters so the published package never calls `new Function`. The default `tseep` entry builds emit paths with `unsafe-eval`; the safe entry keeps the same `EventEmitter` API and works under a strict Content Security Policy.
