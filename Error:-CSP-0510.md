## Overview

> [ERROR] token-pair `%s` does not contain an `=` character [CSP-0510]

The `Reporting-Endpoints` header SHOULD return one or more `{endpoint-name}="{URL}"` pairs. This error means that there was a response value that was not a pairing with `=` as a delimiter.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
* [[ Reporting-Endpoints | Header: Reporting-Endpoints ]]
