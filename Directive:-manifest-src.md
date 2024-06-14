## Overview

The `manifest-src` directive specifies which [Web app manifests] can be applied to the resource.

**Affects:** [Web app manifests]

Required reading:

* [Can I use `manifest-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
manifest-src 'none'
```

```formatted
manifest-src 'self'
```

```formatted
manifest-src example.com
```

```formatted
manifest-src example.com example.org
```

```formatted
manifest-src https://*.example.com
```

```formatted
manifest-src https:
```

## Fallbacks

:white_check_mark: `manifest-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ manifest-src | Directive: manifest-src ]]

## Possible errors

> [ERROR] directive `manifest-src` has an invalid value

See [[ CSP-0100 | Error: CSP-0100 ]] for an explanation of this issue.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "manifest-src"
directive-value = serialized-source-list
```

See [[ ABNF: serialized-source-list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `manifest-src`?]

[Can I use `manifest-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_manifest-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-manifest-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/manifest-src
[Web app manifests]: https://developer.mozilla.org/en-US/docs/Web/Manifest
