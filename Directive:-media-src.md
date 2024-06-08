## Overview

The `media-src` directive specifies valid sources for loading media using the <[audio]> and <[video]> elements.

**Affects:** <[audio]> and <[video]>, along with their nested <[source]> and <[track]> elements.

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
1. A host like `example.com` ([internationalized domain names] are not permitted and must be converted to [punycode] first)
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

[audio]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio
[Can I use `media-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_media-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-media-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-media-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/media-src
[source]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/source
[track]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/track
[video]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
