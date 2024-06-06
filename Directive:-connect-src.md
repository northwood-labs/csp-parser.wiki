## Overview

The `connect-src` directive restricts the URLs which can be loaded using script interfaces.

**Affects:** [fetch()], [XMLHttpRequest]; [WebSocket]; [EventSource]; [&lt;a ping&gt;]; the [navigator.sendBeacon()] method.

Required reading:

* [Can I use `connect-src`?]
* [MDN Web Docs reference]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
connect-src 'none'
```

```formatted
connect-src 'self'
```

```formatted
connect-src example.com
```

```formatted
connect-src example.com example.org
```

```formatted
connect-src https://*.example.com
```

```formatted
connect-src https:
```

## Fallbacks

:white_check_mark: `connect-src` will fallback to `default-src` if it is undefined.

* [[ default-src | Directive: default-src ]]
  * [[ connect-src | Directive: connect-src ]]

## Possible errors

> [ERROR] directive `connect-src` has an invalid value

Possible allowed values for `connect-src` are:

1. `'none'`
1. A scheme like `https:`
1. A host like `example.com`
1. A keyword like `'self'`
1. A nonce (although this is highly unusual)
1. A `sha256` hash (although this is highly unusual)

This error message means that the value does not match expected/correct patterns for any of these types.

## For developers

### ABNF ([CSP3])

```abnf
directive-name  = "connect-src"
directive-value = serialized-source-list
```

See [[ ABNF: serialized‐source‐list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `connect-src`?]

[&lt;a ping&gt;]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#ping
[Can I use `connect-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_connect-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-connect-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-connect-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[EventSource]: https://developer.mozilla.org/en-US/docs/Web/API/EventSource
[fetch()]: https://developer.mozilla.org/en-US/docs/Web/API/fetch
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/connect-src
[navigator.sendBeacon()]: https://developer.mozilla.org/en-US/docs/Web/API/Navigator/sendBeacon
[WebSocket]: https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
[XMLHttpRequest]: https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest
