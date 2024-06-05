## Overview

The HTTP [Content-Security-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy) `base-uri` directive restricts the URLs which can be used in a document's [&lt;base&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/base) element.

* If this directive is defined, the user agent will use the value in the [&lt;base&gt;](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/base) element.
* If this value is absent, then any URI is allowed.

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
base-uri 'none'
```

```formatted
base-uri 'self'
```

```formatted
base-uri example.com
```

```formatted
base-uri example.com example.org
```

```formatted
base-uri https://*.example.com
```

```formatted
base-uri https:
```

## Fallbacks

:x: `base-uri` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `base-uri` has an invalid value

Possible allowed values for `base-uri` are:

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
directive-name  = "base-uri"
directive-value = serialized-source-list
```

See [[ ABNF: serialized‐source‐list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 2 reference](https://www.w3.org/TR/CSP2/#directive-base-uri)
* [CSP Level 3 reference](https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-base-uri)
* [MDN Web Docs reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/base-uri)
* [HTML &lt;base&gt; element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/base)
* [Can I use base-uri?](https://caniuse.com/mdn-http_headers_content-security-policy_base-uri)

[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
