## Overview

The `media-src` directive specifies valid sources of images and favicons.

**Affects:** <[img]>; <[link rel=icon]>; <[picture]> → <[source]>

Required reading:

* [Can I use `media-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
media-src 'none'
```

```formatted
media-src 'self'
```

```formatted
media-src example.com
```

```formatted
media-src example.com example.org
```

```formatted
media-src https://*.example.com
```

```formatted
media-src https:
```

## Fallbacks

:white_check_mark: `media-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ media-src | Directive: media-src ]]

## Possible errors

> [ERROR] directive `media-src` has an invalid value

Possible allowed values for `media-src` are:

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
directive-name  = "media-src"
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
* [Can I use `media-src`?]

[Can I use `media-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_media-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-media-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-media-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[img]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/img
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/media-src
[link rel=icon]: https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel#icon
[picture]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture
[source]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source
