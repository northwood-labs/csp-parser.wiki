## Overview

> [ERROR] token-pair `%s` URL is not a valid URL [CSP-0517]

We use a [URL parser] which aligns with the [WHATWG URL Living Standard] ([2023-05-24 snapshot](https://url.spec.whatwg.org/commit-snapshots/eee49fdf4f99d59f717cbeb0bce29fda930196d4/)). We use this to validate that the URL is, in fact, a URL. If not, this error will be returned.

This URL is also not permitted to contain a URL _fragment_, and if it does, it will fail validation and return this error.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
* [[ Reporting-Endpoints | Header: Reporting-Endpoints ]]

[URL parser]: https://github.com/nlnwa/whatwg-url
[WHATWG URL Living Standard]: https://url.spec.whatwg.org
