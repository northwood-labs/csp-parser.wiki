## Overview

> [!CAUTION]
> **Obsolete:** This feature is no longer recommended. This directive is marked as obsolete in the specification: all mixed content is now blocked if it can't be autoupgraded. Use [[ upgrade‐insecure‐requests | Directive: upgrade‐insecure‐requests ]] instead. \[[MIXED-CONTENT-STRICT]\]

This is an _extension_ to CSP, which is defined in [W3C: Mixed Content].

The HTTP [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) (CSP) `block-all-mixed-content` directive prevents loading any assets over HTTP when the page uses HTTPS.

All [mixed content](https://developer.mozilla.org/en-US/docs/Web/Security/Mixed_content) resource requests are blocked, including both active and passive mixed content. This also applies to [&lt;iframe&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) documents, ensuring the entire page is mixed content-free.

## Usage examples

It is either on or off. It has no value.

```formatted
block-all-mixed-content
```

## Fallbacks

:x: `block-all-mixed-content` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `block-all-mixed-content` is obsolete; use `upgrade-insecure-requests` instead

Remove `block-all-mixed-content` from your CSP policy. If your policy is missing `upgrade-insecure-requests`, you should add it.

## References

* [W3C: Mixed Content]
* [MDN Web Docs reference]
* [Can I use block-all-mixed-content?]

[Can I use block-all-mixed-content?]: https://caniuse.com/mdn-http_headers_content-security-policy_block-all-mixed-content
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/block-all-mixed-content
[MIXED-CONTENT-STRICT]: https://www.w3.org/TR/mixed-content/#strict-checking
[W3C: Mixed Content]: https://www.w3.org/TR/mixed-content/
