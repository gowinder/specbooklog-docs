# Privacy and the zero-upload claim

SpecBookLog parses the PDF inside your browser tab. The file never becomes a network request. This page explains how that is implemented, how it was verified, and how you can check it yourself.

## 1. How it is implemented

- The file is read with `FileReader` and handed to a Web Worker. Parsing happens in that worker, on your machine.
- There is no upload endpoint in the product. Not a disabled one, not a hidden one — the parsing code has no network path at all.
- Both tool routes (submittal log and addendum diff) ship a Content-Security-Policy whose effective directive for network calls is `connect-src 'none'`. With that directive in force the browser blocks `fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource` and `sendBeacon` to any origin, so a stray request would be blocked even if the code tried.
- Exports are produced locally: the `.xlsx` and the CSVs are generated in the tab and handed to you as a download.

## 2. How it was verified

End-to-end, on a production licence activation run:

- Outbound requests during parsing: **0**
- CSP violations reported: **0**

The activation itself is an offline check: the licence is an ECDSA P-256 signature verified in the browser, which is why activation works with the network switched off. If activation still works with the network off, no remote entitlement call is required to use the paid features.

An honest detail about the response headers: the tool routes currently send more than one Content-Security-Policy header, and browsers apply them as an intersection. The effective policy contains `connect-src 'none'`, which is consistent with the measured 0 outbound requests. If you inspect the headers with a plain `curl -I`, read all of the policy headers rather than only the first one.

## 3. Verify it yourself

See <https://specbooklog.com/guides/verify-offline-csi-spec-parsing> for the step-by-step procedure. In short:

1. Open the browser DevTools Network panel, clear it.
2. Load a text-based spec book into <https://specbooklog.com/spec-book-submittal-log>.
3. Do not filter the panel — watch every request, including XHR, fetch and WebSocket frames.
4. Confirm no request carries the file, its bytes, or a hash of it.
5. Optionally disable networking (DevTools offline mode) after the page loads and run a parse again. Parsing is local, so it still completes.

You can also read the response headers for the route:

```
curl -sSI https://specbooklog.com/spec-book-submittal-log | grep -i content-security-policy
```

## 4. What is stored, and where

- **The PDF and its parsed content:** only in the tab. Nothing is persisted server-side because there is no server-side parse.
- **The licence key:** stored in your browser and verified offline. There is no account.
- **Local preferences:** kept in the browser.
- **Payments:** handled by Waffo.com Limited as merchant of record. Card data never reaches this product.

## 5. What this page does not claim

- It does not claim the site as a whole makes no requests. The marketing pages, pricing and licence recovery are ordinary web pages and do load assets and call the licence service for lookup.
- It does not claim the product works in an air-gapped machine on first load; the page and the app shell have to load once.
- Offline reload behaviour is verified in Chromium-family browsers. Firefox offline reload is **UNMEASURED**.

## 6. Honest limits that are not privacy

Text-based PDFs only: scanned pages are detected by a text-density threshold and listed as `Low-Text / Possible Scan`, and there is no OCR path in the product. See [BENCHMARK-METHODOLOGY.md](BENCHMARK-METHODOLOGY.md) for the full `UNMEASURED` list.

## 7. Contact

support@specbooklog.com — privacy, support, refunds and procurement invoices.
