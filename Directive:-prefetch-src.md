## Overview

> [!CAUTION]
> **Obsolete:** The `prefetch-src` directive existed in an earlier draft of the [CSP Level 3][CSP3] (Draft) specification, but was removed.

The `prefetch-src` directive was meant to restrict [link rel=prefetch] and [link rel=prerender] before it was removed from the spec — the latter of which has been removed from the HTML specification. In its place, see the [Speculation Rules API].

**Affects:** <[link rel=prefetch]> and <[link rel=prerender]>

Required reading:

* [Can I use `prefetch-src`?]
* [MDN Web Docs reference]

## Fallbacks

:white_check_mark: `prefetch-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ prefetch-src | Directive: prefetch-src ]]

## Possible errors

> [ERROR] directive `prefetch-src` was experimental in CSP3, but should now be removed from CSP policies

At present, `prefetch-src` is not part of any CSP specification and should be removed.

## References

* [MDN Web Docs reference]
* [Can I use `prefetch-src`?]

[Can I use `prefetch-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_prefetch-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[link rel=prefetch]: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/prefetch
[link rel=prerender]: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel/prerender
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/prefetch-src
[Speculation Rules API]: https://developer.mozilla.org/en-US/docs/Web/API/Speculation_Rules_API
