# 0007: Open-source barcode scanning, Scandit only as fallback

**Status:** Agreed 2026-12-02 (Albert).

**Decision:** Scanning in Ops uses open source: the browser's BarcodeDetector (Android) and zxing-wasm (iPhone), reading QR/Data Matrix labels in continuous camera mode. We don't buy Scandit.

**Why:**
- Our labels are clean, printed QR/Data Matrix codes scanned one at a time. Open source handles that well.
- Scandit's offer (2026-12-02): minimum tier of up to 10 devices for 900 EUR/year. We need about 3.
- Multi-code scanning, the one clear extra, can be avoided by giving each crate its own label.

**Fallback:** if open source is too slow or unreliable on real labels, get a self-serve 30-day Scandit trial (scandit.com/trial), compare, and go back to Scandit sales. They've been told we may come back.
