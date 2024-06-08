## Overview

The `font-src` directive specifies valid sources for fonts loaded using [@font-face].

**Affects:** [@font-face]

Required reading:

* [Can I use `font-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
font-src 'none'
```

```formatted
font-src 'self'
```

```formatted
font-src example.com
```

```formatted
font-src example.com example.org
```

```formatted
font-src https://fonts.google.com
```

```formatted
font-src https:
```

## Fallbacks

:white_check_mark: `font-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ font-src | Directive: font-src ]]

## Possible errors

> [ERROR] directive `font-src` has an invalid value

Possible allowed values for `font-src` are:

1. `'none'`
1. A scheme like `https:`
1. A host like `example.com` ([internationalized domain names] are not permitted and must be converted to [punycode] first)
1. A keyword like `'self'`
1. A nonce (although this is highly unusual)
1. A `sha256` hash (although this is highly unusual)

This error message means that the value does not match expected/correct patterns for any of these types.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "font-src"
directive-value = serialized-source-list
```

See [[ ABNF: serialized-source-list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `font-src`?]

[@font-face]: https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face
[Can I use `font-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_font-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-font-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-font-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/font-src
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
