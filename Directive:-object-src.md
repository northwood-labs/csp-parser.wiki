## Overview

The `object-src` directive specifies valid sources for the <[object]>, <[embed]>, and <[applet]> elements. This was originally paired with [[ plugin-types | Directive: plugin-types ]] to determine which media types (née mime types) were permitted.

As of 2023, no browser supports traditional _plugins_ anymore (browser "extensions" are a completely different thing). However, browsers continue have support for the [PDF format], which _used to_ require a plugin. If PDF files can be displayed inline then `application/pdf` and `text/pdf` content is allowed, as per the [HTML specification][html-spec-plugins].

> [!CAUTION]
> Elements controlled by `object-src` are perhaps coincidentally considered legacy HTML elements and aren't receiving new standardized features (such as the security attributes sandbox or allow for <[iframe]>). Therefore it is recommended to restrict this by explicitly setting `object-src 'none'`.

**Affects:** <[object]>; <[embed]>; <[applet]>

Required reading:

* [Can I use `object-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
object-src 'none'
```

```formatted
object-src 'self'
```

```formatted
object-src example.com
```

```formatted
object-src example.com example.org
```

```formatted
object-src https://*.example.com
```

```formatted
object-src https:
```

## Fallbacks

:white_check_mark: `object-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ object-src | Directive: object-src ]]

## Possible errors

> [ERROR] directive `object-src` has an invalid value

Possible allowed values for `object-src` are:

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
directive-name  = "object-src"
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
* [Can I use `object-src`?]

[applet]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/applet
[Can I use `object-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_object-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-object-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-object-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[embed]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/embed
[iframe]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/object-src
[object]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/object
[PDF format]: https://en.wikipedia.org/wiki/PDF
[html-spec-plugins]: https://html.spec.whatwg.org/multipage/system-state.html#pdf-viewer-plugin-objects
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
