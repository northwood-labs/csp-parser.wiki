## Overview

> [ERROR] directive `block-all-mixed-content` is obsolete; use `upgrade-insecure-requests` instead [CSP-0801]

If `block-all-mixed-content` is part of the CSP policy, this warning will be returned _no matter what_.

Remove `block-all-mixed-content` from your CSP policy. If your policy is missing `upgrade-insecure-requests`, that directive should be added instead.

## Directives which may trigger this error

* [[ block-all-mixed-content | Directive: block-all-mixed-content ]]
