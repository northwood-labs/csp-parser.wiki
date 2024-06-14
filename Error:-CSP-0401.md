## Overview

> [ERROR] directive `%s`: could not parse as a URL: `%s` [CSP-0401]

For directives which are classified as _reporting URIs_, they MUST be valid URLs.

We use a [URL parser] which aligns with the [WHATWG URL Living Standard] ([2023-05-24 snapshot](https://url.spec.whatwg.org/commit-snapshots/eee49fdf4f99d59f717cbeb0bce29fda930196d4/)). We use this to validate that the URL is, in fact, a URL. If not, this error will be returned.

This error is presented when the `reporting-uri` URL cannot be validated as a URL.

## Directives which may trigger this error

* [[ report-url | Directive: report-url ]]

[URL parser]: https://github.com/nlnwa/whatwg-url
[WHATWG URL Living Standard]: https://url.spec.whatwg.org
