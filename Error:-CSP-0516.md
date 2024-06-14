## Overview

> [ERROR] token-pair `%s` URL is not enclosed in double quotes [CSP-0516]

The `Reporting-Endpoints` header SHOULD return one or more `{endpoint-name}="{URL}"` pairs. This error means that the URL is not wrapped in double-quotes.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
* [[ Reporting-Endpoints | Header: Reporting-Endpoints ]]
