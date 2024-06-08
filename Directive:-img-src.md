## Overview

The `img-src` directive specifies valid sources of images and favicons.

**Affects:** <[img]>; <[link rel=icon]>; <[picture]> → <[source]>

Required reading:

* [Can I use `img-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
img-src 'none'
```

```formatted
img-src 'self'
```

```formatted
img-src example.com
```

```formatted
img-src example.com example.org
```

```formatted
img-src https://*.example.com
```

```formatted
img-src https:
```

## Fallbacks

:white_check_mark: `img-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ img-src | Directive: img-src ]]

## Possible errors

> [ERROR] directive `img-src` has an invalid value

Possible allowed values for `img-src` are:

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
directive-name  = "img-src"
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
* [Can I use `img-src`?]

[Can I use `img-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_img-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-img-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-img-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[img]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/img-src
[link rel=icon]: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel#icon
[picture]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture
[source]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
