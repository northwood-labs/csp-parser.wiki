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

* [[ CSP-0100 | Error: CSP-0100 ]] — [ERROR] directive `%s` has an invalid value `%s`
* [[ CSP-0802 | Error: CSP-0802 ]] — [ERROR] directive `child-src` is deprecated; use `frame-src` and/or `worker-src` instead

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
