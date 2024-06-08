## Overview

The `frame-src` directive specifies valid sources for nested browsing contexts loading HTML [frame] and [iframe] elements.

> [!NOTE]
> `frame-src` allows you to specify where iframes in a page may be loaded from. This differs from [[ frame-ancestors | Directive: frame-ancestors ]], which allows you to specify what parent source may embed a page.

**Affects:** <[frame]> and <[iframe]>

Required reading:

* [Can I use `frame-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
frame-src 'none'
```

```formatted
frame-src 'self'
```

```formatted
frame-src example.com
```

```formatted
frame-src example.com example.org
```

```formatted
frame-src https://*.example.com
```

```formatted
frame-src https:
```

## Fallbacks

:white_check_mark: `frame-src` will fallback to `child-src`, which will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ child-src | Directive: child-src ]]
    * [[ frame-src | Directive: frame-src ]]

## Possible errors

> [ERROR] directive `frame-src` has an invalid value

Possible allowed values for `frame-src` are:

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
directive-name  = "frame-src"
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
* [Can I use `frame-src`?]

[Can I use `frame-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_frame-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-frame-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-frame-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[frame]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame
[iframe]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-src
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
