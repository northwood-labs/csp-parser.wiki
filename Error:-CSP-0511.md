## Overview

> [ERROR] `%s` appears to be missing a comma between token-pairs [CSP-0511]

The `Reporting-Endpoints` header SHOULD return one or more `{endpoint-name}="{URL}"` pairs. Multiple pairs MUST be delimited by a comma (`,`) character.

This can be resolved by delimiting them with a comma. Empty space (alone) is insufficient.

## Directives which may trigger this error

* [[ report-to | Directive: report-to ]]
* [[ Reporting-Endpoints | Header: Reporting-Endpoints ]]
