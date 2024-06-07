## Overview

> [!CAUTION]
> **Obsolete:** The `referrer` directive existed in an earlier draft of the [CSP Level 3][CSP3] (Draft) specification, but was removed.

The `referrer` directive was meant to specify information in the `Referer` header (with a single `r` as this was a typo in the original spec) for links away from a page. This is deprecated and removed from browsers. In its place, see the [Referrer-Policy] header.

Required reading:

* [Can I use `referrer`?]
* [MDN Web Docs reference]

## Fallbacks

:x: `referrer` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `referrer` was experimental in CSP3, but should now be removed from CSP policies

At present, `referrer` is not part of any CSP specification and should be removed.

## References

* [MDN Web Docs reference]
* [Can I use `referrer`?]

[Can I use `referrer`?]: https://caniuse.com/mdn-http_headers_content-security-policy_referrer
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/referrer
[Referrer-Policy]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy
