# Candidate Issue: next/image cache poisoning when CDN ignores Vary: Accept

## Summary
The image optimizer selects output format based on the request Accept header
(AVIF/WebP/JPEG/etc). Responses are cached using a URL that does not encode
the negotiated format and rely on "Vary: Accept". If a CDN ignores Vary,
clients can be served a cached image in a format they do not support.

## Affected area
- packages/next/src/server/image-optimizer.ts

## Preconditions
- A CDN or cache layer that ignores the Vary header.
- Image optimization enabled (default in Next.js).

## Impact
- Cache poisoning across clients: unsupported image formats, broken images.
- Possible availability impact for user agents without AVIF/WebP support.

## Root cause
The cache key for /_next/image is based on URL (href, width, quality, mimeType),
but the URL does not include the negotiated format. Next relies on Vary: Accept
to separate caches. If Vary is not respected, responses collide.

## PoC (local verification of format variance)
1) Run a Next app with an image in public/ (for example, public/test.png).
2) Request the optimized image with different Accept headers:

```
curl -I "http://localhost:3000/_next/image?url=/test.png&w=1200&q=75" \
  -H "Accept: image/avif"

curl -I "http://localhost:3000/_next/image?url=/test.png&w=1200&q=75" \
  -H "Accept: image/webp"
```

3) Observe different Content-Type values (image/avif vs image/webp), while the
URL is identical.

## PoC (cache poisoning on a CDN that ignores Vary)
1) Ensure the CDN does not respect Vary headers.
2) Prime the cache:

```
curl -I "https://target.example/_next/image?url=/test.png&w=1200&q=75" \
  -H "Accept: image/avif"
```

3) Request the same URL without AVIF support:

```
curl -I "https://target.example/_next/image?url=/test.png&w=1200&q=75" \
  -H "Accept: image/png"
```

If the CDN ignores Vary, the second request receives image/avif.

## Suggested fix / mitigation
- Include negotiated format in the URL (e.g., add a "f=avif|webp|jpeg" param),
  similar to the _rsc cache-busting approach for app router requests.
- Alternatively, add a cache-busting search param derived from Accept.
- For platforms that cannot honor Vary reliably, consider Cache-Control: private
  for /_next/image when content negotiation is used.

## References
- packages/next/src/server/image-optimizer.ts:L466-L467 (format selection)
- packages/next/src/server/image-optimizer.ts:L1141-L1147 (Vary: Accept)
