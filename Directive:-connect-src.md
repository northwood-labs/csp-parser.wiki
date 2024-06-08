## Overview

The `connect-src` directive restricts the URLs which can be loaded using script interfaces.

**Affects:** [fetch()], [XMLHttpRequest]; [WebSocket]; [EventSource]; <[a ping]>; the [navigator.sendBeacon()] method.

<!--
Safari 16: https://wpt.fyi/results/content-security-policy/connect-src/connect-src-websocket-self.sub.html?label=stable&label=master&max-count=1&to=2022-09-14T00%3A00%3A00.000Z

Chrome 71: https://wpt.fyi/results/content-security-policy/connect-src/connect-src-websocket-self.sub.html?label=stable&label=master&max-count=1&to=2018-12-06T00%3A00%3A00.000Z

Firefox: https://wpt.fyi/results/content-security-policy/connect-src/connect-src-websocket-self.sub.html?label=experimental&label=master&max-count=1&to=2018-09-19T00%3A00%3A00.000Z
-->

> [!NOTE]
> Older versions of Chrome and Safari [had an issue](https://github.com/w3c/webappsec-csp/issues/7) where `connect-src: 'self'` did not cover WebSockets (`ws:` and `wss:`) when the page was served over `https:`. This was fixed in [Chrome 71](https://chromium.googlesource.com/chromium/src/+log/71.0.3554.4..71.0.3559.6?pretty=fuller&n=10000) (Sept 2018), [Safari Technology Preview 144](https://webkit.org/blog/12629/release-notes-for-safari-technology-preview-145/) (May 2022), and [Safari 16](https://webkit.org/blog/13152/webkit-features-in-safari-16-0/) (Sept 2022).
>
> If you need to support those older browsers, work around this by including `wss:` and the specific domain (replacing `example.com` with your own domain).
>
> ```formatted
> connect-src 'self' wss://example.com ws://example.com
> ```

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
1. A host like `example.com` ([internationalized domain names] are not permitted and must be converted to [punycode] first)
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

See [[ ABNF: serialized-source-list ]]

### Type

* [source-list](https://www.w3.org/TR/CSP2/#source_list) in CSP2
* [serialized-source-list](https://www.w3.org/TR/2024/WD-CSP3-20240424/#grammardef-serialized-source-list) in CSP3

## References

* [CSP Level 2 reference]
* [CSP Level 3 reference]
* [MDN Web Docs reference]
* [Can I use `connect-src`?]

[a ping]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#ping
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
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
