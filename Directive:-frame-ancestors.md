## Overview

The `frame-ancestors` directive specifies valid parents that may embed a page using <[frame]>, <[iframe]>, <[object]>, or <[embed]>. Resources can use this directive to avoid many [UI Redressing attacks] by avoiding being embedded into potentially hostile contexts. Sites can use this to avoid [click-jacking] attacks, by ensuring that their content is not embedded into other sites.

> [!NOTE]
> `frame-ancestors` allows you to specify what parent source may embed a page. This differs from [[ frame-src | Directive: frame-src ]], which allows you to specify where iframes in a page may be loaded from.

In order for this to be most effective across a large swath of newer and older browsers, use this together with the [X-Frame-Options] header.

| X-Frame-Options | frame-ancestors |
|-----------------|-----------------|
| `DENY`          | `'none'`        |
| `SAMEORIGIN`    | `'self'`        |

**Affects:** <[frame]>; <[iframe]>; <[object]>; <[embed]>

Required reading:

* [Can I use `frame-ancestors`?]
* [Can I use `X-FRAME-OPTIONS`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
frame-ancestors 'none'
```

```formatted
frame-ancestors 'self'
```

```formatted
frame-ancestors example.com
```

```formatted
frame-ancestors example.com example.org
```

```formatted
frame-ancestors https://*.example.com
```

```formatted
frame-ancestors https:
```

## Fallbacks

:x: `frame-ancestors` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `frame-ancestors` has an invalid value

Possible allowed values for `frame-ancestors` are:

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
directive-name  = "frame-ancestors"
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
* [Can I use `frame-ancestors`?]
* [Can I use `X-FRAME-OPTIONS`?]

[Can I use `frame-ancestors`?]: https://caniuse.com/mdn-http_headers_content-security-policy_frame-ancestors
[Can I use `X-FRAME-OPTIONS`?]: https://caniuse.com/x-frame-options
[click-jacking]: https://developer.mozilla.org/en-US/docs/Web/Security/Types_of_attacks#click-jacking
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-frame-ancestors
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-frame-ancestors
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[embed]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed
[frame]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame
[iframe]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/frame-ancestors
[object]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object
[UI Redressing attacks]: https://www.w3.org/TR/UISecurity/
[X-Frame-Options]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
