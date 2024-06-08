## Overview

The `worker-src` directive specifies valid sources for [Worker], [SharedWorker], or [ServiceWorker] scripts.

**Affects:** [Web Workers] — [Worker], [SharedWorker], and [ServiceWorker]

Required reading:

* [Can I use `worker-src`?]
* [MDN Web Docs reference]
* [Using web workers with CSP]

## Usage examples

Accepts one or more schemes or hosts, the `'self'` keyword, or the `'none'` keyword.

```formatted
worker-src 'none'
```

```formatted
worker-src 'self'
```

```formatted
worker-src example.com
```

```formatted
worker-src example.com example.org
```

```formatted
worker-src https://*.example.com
```

```formatted
worker-src https:
```

## Fallbacks

:white_check_mark: `worker-src` will fallback to `child-src`, which will fallback to `script-src`, which will fallback to `default-src` if it is undefined. Except for Chromium browsers, which will skip the `child-src` stage.

* [[ default-src | Directive: default-src ]]
  * [[ script-src | Directive: script-src ]]
    * [[ child-src | Directive: child-src ]] ← Chromium skips this
      * [[ worker-src | Directive: worker-src ]]

## Possible errors

> [ERROR] directive `worker-src` has an invalid value

Possible allowed values for `worker-src` are:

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
directive-name  = "worker-src"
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
* [Using web workers with CSP]
* [Can I use `worker-src`?]

[Can I use `worker-src`?]: https://caniuse.com/mdn-http_headers_content-security-policy_worker-src
[CSP Level 2 reference]: https://www.w3.org/TR/CSP2/#directive-worker-src
[CSP Level 3 reference]: https://www.w3.org/TR/2024/WD-CSP3-20240424/#directive-worker-src
[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
[MDN Web Docs reference]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/worker-src
[ServiceWorker]: https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorker
[SharedWorker]: https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker
[Web Workers]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers
[Worker]: https://developer.mozilla.org/en-US/docs/Web/API/Worker
[Using web workers with CSP]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers#content_security_policy
[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
