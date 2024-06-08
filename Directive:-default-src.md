## Overview

The `default-src` directive serves as a fallback for the other CSP [fetch directives](https://developer.mozilla.org/en-US/docs/Glossary/Fetch_directive) (directives containing `-src`).

Required reading:

* [Can I use `default-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
default-src 'none'
```

```formatted
default-src 'self'
```

```formatted
default-src example.com
```

```formatted
default-src example.com example.org
```

```formatted
default-src https://*.example.com
```

```formatted
default-src https:
```

```formatted
default-src 'nonce-r4nd0m'
```

## Fallbacks

:white_check_mark: `default-src` _is_ the fallback to all other directives with `-src` in the name.

## Possible errors

> [ERROR] directive `default-src` has an invalid value

Possible allowed values for `child-src` are:

1. `'none'`
1. A scheme like `https:`
1. A host like `example.com` ([internationalized domain names] are not permitted and must be converted to [punycode] first)
1. A keyword like `'self'`
1. A nonce
1. A `sha256` hash

This error message means that the value does not match expected/correct patterns for any of these types.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "default-src"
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
* [Can I use `default-src`?]

[Can I use `default-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_default-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-default-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-default-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/default-src
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
