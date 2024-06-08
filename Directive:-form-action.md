## Overview

The `form-action` directive restricts the URLs which can be used as the target of form submissions via <[form action]>.

**Affects:** <[form action]>

Required reading:

* [Can I use `form-action`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
form-action 'none'
```

```formatted
form-action 'self'
```

```formatted
form-action example.com
```

```formatted
form-action example.com example.org
```

```formatted
form-action https://*.example.com
```

```formatted
form-action https:
```

## Fallbacks

:x: `form-action` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `form-action` has an invalid value

Possible allowed values for `form-action` are:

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
directive-name  = "form-action"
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
* [Can I use `form-action`?]

[Can I use `form-action`?]: https://caniuse.com/mdn-http_headers_content-security-policy_form-action
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-form-action
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-form-action
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/form-action
[form action]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form#action
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
