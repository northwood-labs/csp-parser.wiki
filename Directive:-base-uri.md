## Overview

The `base-uri` directive restricts the URLs that can be used to specify the document's [base] element.

**Affects:** <[base]>

Required reading:

* [Can I use `base-uri`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
base-uri 'none'
```

```formatted
base-uri 'self'
```

```formatted
base-uri example.com
```

```formatted
base-uri example.com example.org
```

```formatted
base-uri https://*.example.com
```

```formatted
base-uri https:
```

## Fallbacks

:x: `base-uri` **does not** fallback to `default-src`.

## Possible errors

> [ERROR] directive `base-uri` has an invalid value [CSP-0100]

See [[ CSP-0100 | Error: CSP-0100 ]] for an explanation of this issue.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "base-uri"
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
* [HTML &lt;base&gt; element]
* [Can I use `base-uri`?]

[base]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/base
[Can I use `base-uri`?]: https://caniuse.com/mdn-http_headers_content-security-policy_base-uri
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-base-uri
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-base-uri
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[HTML &lt;base&gt; element]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/base
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/base-uri
