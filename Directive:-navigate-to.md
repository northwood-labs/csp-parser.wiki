## Overview

> [!CAUTION]
> **Obsolete:** The `navigate-to` directive existed in an earlier draft of the [CSP Level 3][CSP3] (Draft) specification, but was removed.

The `navigate-to` directive specifies the allowed locations that the page can navigate to.

## Fallbacks

:x: `navigate-to` **does not** fallback to `default-src`.

## Possible errors

* [[ CSP-0803 | Error: CSP-0803 ]] — [ERROR] directive `%s` was experimental in CSP3, but should now be removed from CSP policies

[CSP3]: https://www.w3.org/TR/2024/WD-CSP3-20240424/
