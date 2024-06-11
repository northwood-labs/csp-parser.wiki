## Overview

> [!CAUTION]
> **Obsolete:** This feature is no longer recommended. While the specification doesn't use the word _deprecated_, you are strongly advised to use [[ worker-src | Directive: worker-src]] for Web Worker management, and [[ frame-src | Directive: frame-src]] for nested browsing contexts (e.g., [frame] and [iframe]).
>
> Support for both modern directives has been available for many years, so we've changed this from a :warning: Warning to an :no_entry_sign: Error.

The `child-src` directive governs the creation of nested browsing contexts (e.g., [frame] and [iframe]) as well as `Worker` execution contexts.

**Affects:** <[frame]> and <[iframe]> elements; [Web Workers] (in some browsers).

Required reading:

* [Can I use `child-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
child-src 'none'
```

```formatted
child-src 'self'
```

```formatted
child-src example.com
```

```formatted
child-src example.com example.org
```

```formatted
child-src https://*.example.com
```

```formatted
child-src https:
```

## Fallbacks

:white_check_mark: `child-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ child-src | Directive: child-src ]]

## Possible errors

> [WARN] recommend to avoid directive `child-src`; use `frame-src` and/or `worker-src` instead

If `child-src` is part of the CSP policy, this warning will be returned _no matter what_. A "warning" is not an "error", as it is informational and intended for you to watch carefully. Once support for `frame-src` and `worker-src` reaches widespread adoption, this will become an error.

> [ERROR] directive `child-src` has an invalid value

Possible allowed values for `child-src` are:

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
directive-name  = "child-src"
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
* [Can I use `child-src`?]

[Can I use `child-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_child-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-child-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-child-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[frame]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/frame
[iframe]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/child-src
[Web Workers]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
