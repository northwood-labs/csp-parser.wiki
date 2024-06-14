## Overview

> [ERROR] directive `%s` has an invalid value `%s` [CSP-0100]

For directives which are classified as _source expressions_, they allow the following types of values:

1. `'none'`
1. A scheme like `https:` or `wss:`
1. A host like `example.com` ([internationalized domain names] are not permitted and must be converted to [punycode] first)
1. A keyword like `'self'`
1. A nonce (although this is highly unusual except for <[script]> or <[style]> elements)
1. A `sha256` hash of the content (although this is highly unusual except for <[script]> or <[style]> elements)

This error message means that the value does not match expected/correct patterns for any of these types.

## Directives which may trigger this error

* [[ base-uri | Directive: base-uri ]]
* [[ child-src | Directive: child-src ]]
* [[ connect-src | Directive: connect-src ]]
* [[ default-src | Directive: default-src ]]
* [[ font-src | Directive: font-src ]]
* [[ frame-src | Directive: frame-src ]]
* [[ img-src | Directive: img-src ]]
* [[ manifest-src | Directive: manifest-src ]]
* [[ media-src | Directive: media-src ]]
* [[ object-src | Directive: object-src ]]
* [[ worker-src | Directive: worker-src ]]

[internationalized domain names]: https://en.wikipedia.org/wiki/Internationalized_domain_name
[punycode]: https://en.wikipedia.org/wiki/Punycode
[script]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script
[style]: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/style
