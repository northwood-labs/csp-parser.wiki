## Overview

> [ERROR] token-pair `%s` has a key with invalid characters [CSP-0514]

This means that the key/name (left) side of the `=` symbol contains characters that are disallowed. Valid token characters are documented in [RFC 9110] § 5.6.2.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
* [[ Reporting-Endpoints | Header: Reporting-Endpoints ]]

[RFC 9110]: https://datatracker.ietf.org/doc/html/rfc9110#section-5.6.2
