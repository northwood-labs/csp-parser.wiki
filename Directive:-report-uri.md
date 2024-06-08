## Overview

The `report-uri` directive instructs the user agent to report attempts to violate the Content Security Policy. These violation reports consist of JSON documents sent via an HTTP POST request to the specified URI.

> [!WARNING]
> In [CSP Level 3][CSP3], the `report-uri` directive is deprecated in favor or [[ report-to | Directive: report-to ]] which has a _different syntax_. Not all browsers support `report-to` yet, so we recommend using BOTH until browser support for `report-to` improves.

Required reading:

* [Can I use `report-uri`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more fully-qualified URLs, without username, password, or fragment.

```formatted
report-uri https://ryanparman.report-uri.com/r/d/csp/wizard
```

```formatted
report-uri https://ryanparman.report-uri.com/r/d/csp/wizard wss://ryanparman.report-uri.com/r/d/csp/wizard
```

## Fallbacks

:x: `report-uri` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `report-uri` has an invalid value

Possible allowed values for `report-uri` are:

1. `'none'`
1. A scheme like `https:`
1. A host like `example.com`
1. A keyword like `'self'`
1. A nonce (although this is highly unusual)
1. A `sha256` hash (although this is highly unusual)

This error message means that the value does not match expected/correct patterns for any of these types.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "report-uri"
directive-value = uri-reference *( required-ascii-whitespace uri-reference )
```

See [[ ABNF: uri-reference ]]

### Type

* [uri-reference](https://datatracker.ietf.org/doc/html/rfc3986#section-4.1) in [RFC 3986] § 4.1

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `report-uri`?]

[Can I use `report-uri`?]: https://caniuse.com/mdn-http_headers_content-security-policy_report-uri
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-report-uri
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-report-uri
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/report-uri
[RFC 3986]: https://datatracker.ietf.org/doc/html/rfc3986
