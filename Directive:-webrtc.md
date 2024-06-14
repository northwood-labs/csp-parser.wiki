## Overview

The `webrtc` directive restricts whether connections may be established via WebRTC.

No local ICE candidates will be surfaced, as no STUN checks will be made against the ICE server provided to the peer connection negotiated below; No connectivity-checks will be attempted to any remote candidates provided by JS; The connectionState will never transition to "connected" and instead transition directly from its initial state of "new" to "failed" shortly.

## Usage examples

It supports a value of `'allow'` or `'block'`.

```formatted
webrtc 'allow'
```

## Fallbacks

:x: `webrtc` **does not** fallback to `default-src`.

## Possible errors

* [[ CSP-0600 | Error: CSP-0600 ]] — [ERROR] directive `%s` has an invalid value `%s`
* [[ CSP-0601 | Error: CSP-0601 ]] — [ERROR] directive `webrtc` may only have a single value

> [ERROR] directive `webrtc` may only have a single value [CSP-0601]

This error occurs when the `webrtc` directive has multiple values.

> [ERROR] directive `webrtc` has an invalid value [CSP-0600]

This error occurs when the `webrtc` directive has a value that is not literally `'allow'` or `'block'` (with single quotes).

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "webrtc"
directive-value = "'allow'" / "'block'"
```

## References

* [CSP Level 3 reference]
<!-- * [Can I use webrtc?] -->
<!-- * [MDN Web Docs reference] -->

[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-webrtc
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
<!-- [Can I use webrtc?]: https://caniuse.com/mdn-http_headers_content-security-policy_webrtc -->
<!-- [MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/webrtc -->
