## Overview

> [ERROR] directive `%s` refers to undefined reporting endpoint `%s` [CSP-0502]

The `report-to` directive MUST reference an identifier from the `Reporting-Endpoints` header. If the name was misspelled, or was a URL instead of a name, this error will occur.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
