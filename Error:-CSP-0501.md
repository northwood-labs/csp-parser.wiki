## Overview

> [ERROR] directive `report-to` may only have a single value [CSP-0501]

Although the `report-uri` directive accepted multiple endpoints, the `report-to` directive may only reference a single identifier from the `Reporting-Endpoints` header. If there is more than one, then this error will occur.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
