## Overview

> [ERROR] directive `%s`: URL `%s` includes a FRAGMENT, which is disallowed [CSP-0403]

We use a [URL parser] which aligns with the [WHATWG URL Living Standard] ([2023-05-24 snapshot](https://url.spec.whatwg.org/commit-snapshots/eee49fdf4f99d59f717cbeb0bce29fda930196d4/)). We use this to validate that the URL is, in fact, a URL. If not, this error will be returned.

This error is presented when the `reporting-uri` URL includes a _fragment_ (e.g., `#fragment`). URL fragments are disallowed in `reporting-uri` URLs.

## Directives which may trigger this error

* [[ report-url | Directive: report-url ]]

[URL parser]: https://github.com/nlnwa/whatwg-url
[WHATWG URL Living Standard]: https://url.spec.whatwg.org
