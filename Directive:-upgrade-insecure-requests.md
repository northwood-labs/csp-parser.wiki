## Overview

> [!NOTE]
> This is an _extension_ to CSP, which is defined in [W3C: Mixed Content].

The `upgrade-insecure-requests` directive instructs user agents to treat all of a site's insecure URLs (those served over HTTP) as though they have been replaced with secure URLs (those served over HTTPS). This directive is intended for websites with large numbers of insecure legacy URLs that need to be rewritten.

The `upgrade-insecure-requests` directive will NOT ensure that users visiting your site via links on third-party sites will be upgraded to HTTPS for the top-level navigation and thus does not replace the [Strict-Transport-Security] (HSTS) header, which should still be set with an appropriate `max-age` to ensure that users are not subject to SSL stripping attacks.

> [!IMPORTANT]
> The `upgrade-insecure-requests` directive is evaluated before `block-all-mixed-content` and if it is set, the latter is effectively a no-op. Since `block-all-mixed-content` is **obsolete**, this should be used instead.

## Usage examples

It is either on or off. It has no value.

```formatted
upgrade-insecure-requests
```

## Fallbacks

:x: `upgrade-insecure-requests` **does not** fallback to `default-src`.

## Possible errors

None

## References

* [W3C: Mixed Content]
* [MDN Web Docs reference]
* [Can I use upgrade-insecure-requests?]

[Can I use upgrade-insecure-requests?]: https://caniuse.com/mdn-http_headers_content-security-policy_upgrade-insecure-requests
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/upgrade-insecure-requests
[W3C: Mixed Content]: https://www.w3.org/TR/mixed-content/
[Strict-Transport-Security]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security
