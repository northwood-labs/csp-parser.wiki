## Overview

> [ERROR] directive `%s`: URL `%s` is missing a SCHEME, which is required [CSP-0402]

For directives which are classified as _reporting URIs_, they MUST be valid URLs.

We use a [URL parser] which aligns with the [WHATWG URL Living Standard] ([2023-05-24 snapshot](https://url.spec.whatwg.org/commit-snapshots/eee49fdf4f99d59f717cbeb0bce29fda930196d4/)). We use this to validate that the URL is, in fact, a URL. If not, this error will be returned.

This error is presented when the `reporting-uri` URL is missing a _scheme_ (e.g., `https://`, `wss://`, `webdav://`).

## Directives which may trigger this error

* [[ report-uri | Directive: report-uri ]]

[URL parser]: https://github.com/nlnwa/whatwg-url
[WHATWG URL Living Standard]: https://url.spec.whatwg.org
